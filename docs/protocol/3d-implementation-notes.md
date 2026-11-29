# 3D Implementation Notes

Our own implementation of the 3D client's UDP link, and what was checked against what. This
page is about our code, so every statement on it is labelled **ours-test** (our code and
tests; it shows our reader and writer agree with each other and with recorded vectors) or
**ours-live** (our client run against a live third-party server on 2026-11-29), apart from
the places that name a source note. The wire facts it relies on are on
[3D Client: Torque-Side Connection](3d-client-torque-connection.md) and
[3D Client: Torque Session](3d-client-session.md), with the same source labels (static, lab,
capture, inferred).

**GServer-v2 has no 3D support**, so none of this is a parity fix and none of it can be
checked against the reference. The server side is an extension of pygserver.

State at the time of writing (2026-11-29): the link library's client and server roles are
committed in `reborn-protocol` (`5c8b2f6`, `f5c4af0`); its prepared-object API and
pygserver's `world3d/` package are uncommitted.

## The three components

| Component | Where | Does |
|---|---|---|
| Link library | `reborn-protocol/reborn_protocol/link3d/` | Sans-IO: no sockets, clocks or threads. A client role (`Link3D`) and a server role (`ServerLink`) of the UDP link: bit stream, Huffman strings, handshake, notify layer, events, game section, ghosts, terrain, text channel, mission start. Time is passed in. |
| 3D client | `pyReborn/pyreborn3d/` | A UDP transport and a session (TCP login as a 5.12 client, then the link), a world model, a content pipeline for shapes and images, and a moderngl/glfw renderer. Run with `python -m pyreborn3d --host H --port P`. |
| 3D server side | `pygserver/pygserver/world3d/` | One world per server: the UDP endpoint, pairing of links to TCP players, the relay between players, the text channel, and the world file. Off unless the server options say so. |

Both ends use the same library, so the library's own tests cover the two roles against each
other (in memory, with a seeded lossy channel); that is a test of consistency, not of
agreement with a real client.

## How a session fits together

A 3D session is an ordinary TCP session plus a UDP link, as for the real client
([connection page](3d-client-torque-connection.md)):

1. The server lists itself with a `3 ` name prefix and HQ level 4 (ours-test,
   `pygserver/pygserver/listserver.py`). With `onlystaff` set it keeps the plain name and
   level 0, as the reference does for that option.
2. The client logs in on TCP as a 5.12 client (`G3D14097`), receives packet 190, and asks for
   the files the world names.
3. The client opens UDP to the game port **+ 1**. Our client does this after the TCP login has
   finished; the real client starts both together, and our server holds its accept either
   way by not answering until the TCP login exists.
4. The server pairs the link to the TCP player and accepts; the mission starts over the link.
5. When the TCP session ends, the link closes. When the link closes or times out, the TCP
   session is left alone (ours-test; the real client drops TCP when the link times out, see
   the connection page, and we do not copy that on the server).

### Pairing rules

A connect request becomes a link only when **exactly one** logged-in game client matches all
of these (`pygserver/pygserver/world3d/world3d.py`, `World3D.find_player`):

- the account name equals the first connect argument, case-insensitively;
- the player's TCP peer address equals the datagram's source address, compared as an IP
  (the port differs, of course);
- the password the TCP login carried equals the connect request's join password. The server
  keeps only a keyed digest of it, never the text.

A request that matches no one, or more than one player, or has the wrong password, gets
**no reply**: the client repeats the request, so a link made right after the login still
works. A second link for the same player replaces the first. Caps: two links per source IP,
and the server's `max_players` overall.

The third check is ours. The recorded real request has the account `guest` and a password
field of 8 characters ([connection page](3d-client-torque-connection.md)); pairing by account
and IP alone would let anyone behind the same NAT claim another player's link.

### Server options and the world file

Two options in `serveroptions.txt` (read once at start; ours-test,
`pygserver/pygserver/config.py`):

| Option | Default | Meaning |
|---|---|---|
| `enable3d` | `false` | `true` opens the UDP endpoint on `serverport + 1` and serves the world. With it off the server loads no 3D code and sends exactly the bytes it did before (a golden test pins this, `pygserver/tests/test_world3d_tcp.py`). |
| `world3dfile` | `config/world3d.json` | The world file. A relative path inside the server directory only: no absolute path, no `..`, and the real path (symlinks followed) must stay inside the real server directory and be a regular file. |

A world file that does not load, or a UDP port that cannot be bound, switches 3D off with an
error in the log; the server then runs and registers as a plain 2D server.

The TCP side answers two extra things for 3D clients: `heights.info` (generated from the
world's materials) and bare texture stems with no extension, resolved against the public
file folders by trying `.png`, `.jpg`, `.jpeg`, `.gif`, `.bmp`, `.tga` and `.dds`.

## The `world3d.json` format

pygserver's own format; the reference has none. It is read by
`pygserver/pygserver/world3d/config3d.py` (the module docstring is the schema). One JSON
object; only `spawn` is required.

```json
{
  "terrain": {
    "generator": {"type": "hills", "seed": 7, "base": 20, "amplitude": 12, "wavelength": 40},
    "squaresize": 8,
    "materials": ["grass", "rock"]
  },
  "sun": {"direction": [0.57, 0.57, -0.57], "color": [0.8, 0.8, 0.8, 1], "ambient": [0.3, 0.3, 0.35, 1]},
  "sky": {"textures": ["f", "r", "b", "l", "t", "d"], "visibledistance": 500},
  "objects": [{"name": "Crate", "shape": "crate.3ds", "position": [4, 4, 22]}],
  "spawn": [0, 0, 30],
  "camera": [0, -5, 2],
  "playershape": ""
}
```

| Key | Content |
|---|---|
| `terrain` | `squaresize` (integer, 1 to 64 metres per square) and `materials` (1 to 31 texture names, written to `heights.info`) are required. Exactly one of `generator` (`type` `hills`, `seed`, optional `base`, `amplitude`, `wavelength`; the same seed gives the same heights and chunk stamps) or `heightmap` (256 rows of 256 heights in metres, within +-4095). A `materialmap` (256 x 256 ids into `materials`) goes with a `heightmap` only. Optional `repeat` and `name` (default `Terrain`). The terrain is compiled into 256 settled chunks at load, so the stamps are stable (see the session page). |
| `sun` | optional `direction`, `color`, `ambient`, `name`; missing parts take defaults |
| `sky` | optional `textures` (exactly six bare names: front, right, back, left, top, bottom), `visibledistance`, `fogcolor`, `solidcolor`, `name` |
| `objects` | up to 1024 of `name` (unique, case-insensitive) and `position`, with optional `shape`, `skin`, `rotation` (axis and angle, axis not zero) and `scale` |
| `spawn` | where a player appears; must lie inside the terrain's extent (+-128 squares) |
| `camera` | optional offset of the follow camera |
| `playershape` | optional shape of every player's object |

The reader is strict: an unknown key, a wrong type, a non-finite or out-of-range number, a
grid of the wrong size or a name that is not a bare file name raises an error before anything
is built. Every name becomes a TCP file request, so file names must be bare (letters,
digits, `_`, `-`, `.`; no folder, no `..`). Limits: the file is at most 4 MiB, positions are
within +-100000 metres, scales up to 1000, names up to 64 characters (shapes 128). The file is
opened without following a final symlink and must be a regular file.

## The endpoint: rate limits, and why it never bans by IP

The endpoint is a public UDP port, so every datagram is hostile and its source address can be
forged (ours-test, `pygserver/pygserver/world3d/udp.py`; the module docstring lists the order
of checks). The central choice: **no ban of any kind**. A source IP is spoofable, so a ban
list would let an attacker evict a real player by sending junk with that player's address.
All limits are token buckets that only refill.

- A datagram from an address with an established link (exact IP and port) goes to that link
  under the link's own budget (about 100 a second, burst 200) and a per-tick allowance for
  all links together that unlinked traffic cannot spend. Past either it is dropped and
  counted. A forger who knows a player's IP but not the port cannot touch the link.
- A datagram from an address with no link is classified first (first bit, type and length,
  nothing allocated). A connect request whose digest is valid for its exact source address
  (one HMAC, checked before any string is decoded) skips the per-IP budget: only a host that
  received our challenge there can make one. A bad digest is dropped silently.
- Everything else from an unlinked address is charged to its source IP's bucket (100 a second,
  burst 200); a challenge request, which draws a 21-byte reply from a 5-byte request, to a
  smaller per-IP bucket (5 a second, burst 10) and a global one (200 a second, burst 400). A
  linked address's own challenge requests are charged to a bucket of that link alone (1 a
  second, burst 2), never to the IP bucket its NAT mates share.
- Data packets from an address with no link, and unusable types, get no reply. Per tick at
  most 2000 unlinked requests, 4000 linked datagrams and 4000 datagrams sent are handled.
  Up to 8192 source IPs are tracked, oldest forgotten first.
- One task polls every link at 20 Hz. An exception in one link closes that link and never
  stops the endpoint.

The digest scheme itself is the notes' (the challenge digest is recomputable from the sender's
address and a secret); the buckets and the budget order are ours.

## The relay

Each linked player is a `GameObject` named `Player_<account>` in the other links near it, with
the nickname and chat of the TCP player state (ours-test, `world3d.py`). The notes' author's
server ghosts everyone to everyone; ours scopes by distance:

- **Interest radius**: the sky's `visibledistance`, clamped to 32 to 2048 metres, 500 when the
  world has no sky. A player in view stays in view until it is 1.1 times that far, so one at
  the edge does not flicker.
- **Refresh**: each recipient's view and the positions in it are refreshed at most every
  100 ms (10 Hz). A player entering the radius is created there and one leaving it is deleted.
- **Cap**: the nearest 64 other players.
- Chat and nickname changes of a player already in view go out on the tick they happen, not
  at the next refresh.
- Each changed player's wire state is built and validated once per tick and shared between
  recipients.
- A client's reported position is never taken as is: it must be finite, it is limited by a
  per-session distance budget (40 metres a second, up to one second of it, plus 1 metre of
  slack) and clamped to the terrain's extent and a height band. A clamped position is sent
  back to the client as a server move.

## The text channel

The client's text channel goes through `pygserver/pygserver/world3d/textchannel.py`, which
maps it onto the TCP handlers of the same player, so a UDP peer can do nothing a TCP client of
that account cannot (ours-test). Only one message is accepted: the `events` message with the
first and third strings empty. Its lines are `s <name>=<value>` (the TCP flag-set handler,
with its rules), `t <action>` (the TCP trigger-action handler, at the player's 2D position)
and `w <weapon>` (a weapon the player already owns is announced once per link with
`addweapon`; anything else is ignored). Limits: 4096 bytes, 16 lines, 223 bytes a line, five
messages a second (burst 10), 256 announced weapons. We send no `weaponscript`: the bytes a
real client expects for it are not known.

## The client's asset pipeline and its limits

Every file and number the client receives is hostile (ours-test, `pyReborn/pyreborn3d/`).

- **Requests.** Assets the world names (shapes, skins of non-`.3ds` shapes, sky and cloud
  textures, water textures) and the textures found inside downloaded shapes are queued and
  requested a few at a time: four on the wire, 512 names a session, 128 texture names per
  shape, a 20 s timeout. Texture requests use the bare lower-cased stem, as described under
  Shape textures on the [session page](3d-client-session.md).
- **Decoding** runs on one worker thread with bounded queues, off the frame thread; the
  frame thread uploads what is ready under a time budget. A session has a budget of parse
  time (20 s for shapes, 40 s for images); once spent, later files count as failed without
  being read, and the object stays a box.
- **Shapes.** `.3ds` and static `.dts` (versions 19 to 24, default pose). Not read: `.dif`
  interiors and `.ft` trees, and no animation. Limits for a `.3ds`: 8 MiB, chunk nesting 8,
  400000 chunks, 65535 vertices or faces a mesh, 1000000 in all, 250000 triangles a shape, a
  0.15 s parse limit.
- **Images.** PNG, JPEG and GIF, sizes read from the header before anything is decoded:
  8 MiB, 4096 on a side, 4096 x 2048 pixels. 16-bit PNG, BMP, TGA and DDS are refused.
- **GPU side.** At most 64 shapes, 128 textures and 192 MiB of textures resident; per frame
  at most 1024 objects, 2048 draw calls and 64 labels, nearest first.
- **Terrain.** The 256 chunks are decoded as they arrive and the mesh is rebuilt a few
  chunks per frame. The world model also keeps a `WaterBlock`'s state; this page does not
  claim it is drawn.

## What is verified against what

| Against | What it shows | What it does not show |
|---|---|---|
| **Recorded vectors**: hex from the notes' real 5.12 lab run (`reborn-protocol/tests/fixtures/link3d_vectors.json`) | Our encoders reproduce the real client's connect request, first two data packets and challenge bit for bit; our decoders read the server vectors with no bits left over | The server vectors are the notes' own encoder's output: they prove a real client accepts that encoder, not that the notes' author's reading of the layout is the original's. For TerrainBlock, Camera, BigData and the terrain events the server writes, there is no vector at all, only round trips (`reborn-protocol/tests/test_link3d_server_vectors.py`) |
| **The notes' loopback test server** (a stdlib-only UDP server from the notes' repository, run from a scratch copy on loopback) | Our client reaches a control object and ghosts from a peer we did not write (ours-test; the plan and screenshots are in the workspace scratchpad; no automated test depends on it) | Same author as the vectors: a shared misreading would pass |
| **Our client against our server**: in memory with a seeded lossy channel (`reborn-protocol/tests/test_link3d_server_loopback.py`) and over real UDP against a running `GameServer` with `enable3d` on (`pygserver/tests/test_world3d_integration.py`: TCP login, link, control object, all 256 terrain chunks, TCP logout closes the link) | The two roles agree, survive loss, duplication and reordering, and the pairing, relay and limits behave as written | Nothing about a real client |
| **The live third-party server** (SharpServer 0.0.40, 2026-11-29) | Our client's handshake and session against an independently written server: the ghost-always handshake with the ready wait, a camera named before its ghost exists, a `Camera` as control object, and 52 of 52 requested shape textures served | One server, written independently but not an original; no terrain, no phases, so none of our mission, terrain or relay code ran against it |

## What only a real client can confirm

As far as the repository records, no real 5.12 or 5.00r7 client has linked to our server.
These stay unconfirmed until one does:

1. That a real client accepts our server's whole output: the handshake and class table, the
   phase order, the ghost section, and the order of control object and camera.
2. That a real client reaches login steps 5 and 6 on our server, and shows a drawn view.
3. The layouts we write with no vector: `TerrainBlock`, `Camera` (and its data in the game
   section), and the `fov` entry.
4. That a real client's streamed terrain from our chunks matches its cache stamps, so that
   chunks are not resent every visit.
5. What a real client sends while a `Camera` is its control object, and whether it writes a
   trailing ghost-section flag in its own packets (our server does not read one).
6. What a real guest puts in the connect request's password field, and whether it equals the
   TCP one (our pairing assumes it does).
7. Movement: what a real client sends while a script moves it, and the movetype and movement
   sections, which our server never sends.
8. The `events` text lines: the separators the real client expects and writes, and the bytes
   of `weaponscript`. We send neither.
9. That a freshly downloaded extension-less texture is applied by a 5.12 in the same
   session, and the `.3ds` texture request behaviour of 5.12 itself (the notes' lab was a
   4.20r6).
10. The `GhostAlwaysObjectEvent` flag, and a real 5.12's own `ConnectionMessageEvent` answers.
