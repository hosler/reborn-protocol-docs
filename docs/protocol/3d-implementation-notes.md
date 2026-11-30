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

State at the time of writing (2026-11-30): the link library's client and server roles, the
text-channel codec (`reborn-protocol` `7aea150`) and the shared script execution budget of the GS2
VM (`3b9bada`) are committed; so are pygserver's `world3d/` package with its script traffic
(`dd1f91a`) and the script host and shader work of `pyreborn3d` (`6b0313e`). Water drawing and
related link changes were still in the working trees. The script-facing wire facts are on
[3D Client: Text Channel and Scripts](3d-client-scripts.md).

## The three components

| Component | Where | Does |
|---|---|---|
| Link library | `reborn-protocol/reborn_protocol/link3d/` | Sans-IO: no sockets, clocks or threads. A client role (`Link3D`) and a server role (`ServerLink`) of the UDP link: bit stream, Huffman strings, handshake, notify layer, events, game section, ghosts, terrain, text channel, mission start. Time is passed in. |
| 3D client | `pyReborn/pyreborn3d/` | A UDP transport and a session (TCP login as a 5.12 client, then the link), a world model, a content pipeline for shapes and images, a host for the scripts a server sends (`scripts/`), and a moderngl/glfw renderer. Run with `python -m pyreborn3d --host H --port P`. |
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
| `terrain` | `squaresize` (integer, 1 to 64 metres per square) and `materials` (1 to 31 texture names, written to `heights.info`) are required. Exactly one of `generator` (`type` `hills`, `seed`, optional `base`, `amplitude`, `wavelength`; the same seed gives the same heights and chunk stamps) or `heightmap` (256 rows of 256 heights in metres, within +-4095). A `materialmap` (256 x 256 ids into `materials`) goes with a `heightmap` only. Optional `repeat` and `name` (default `Terrain`), `flatten` (circles that ease the ground toward a height) and `assign` (one material per square by height, slope and noise rules, plus painted paths; it excludes a `materialmap`). The terrain is compiled into 256 settled chunks at load, so the stamps are stable (see the session page). |
| `sun` | optional `direction`, `color`, `ambient`, `name`; missing parts take defaults |
| `sky` | optional `textures` (exactly six bare names: front, right, back, left, top, bottom), `visibledistance`, `fogcolor`, `solidcolor`, `name` |
| `objects` | up to 1024 of `name` (unique, case-insensitive) and `position`, with optional `shape`, `skin`, `rotation` (axis and angle, axis not zero), `scale` and `ground` (true: the z of `position` is metres above the terrain) |
| `spawn` | where a player appears; must lie inside the terrain's extent (+-128 squares); `groundspawn` true makes its z a height above the terrain |
| `weapons3d` | optional list of at most 64 weapon names (unique, case-insensitive) whose script the server sends over the link; see the script traffic section |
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

## Script traffic on the server side

Everything below is ours-test (`pygserver/pygserver/world3d/textchannel.py`, with the codec in
`reborn-protocol/reborn_protocol/link3d/textproto.py`); the wire facts and their evidence are on
[3D Client: Text Channel and Scripts](3d-client-scripts.md). It maps the text channel onto the
TCP handlers of the same player, so a UDP peer can do nothing a TCP client of that account
cannot.

**What the server accepts.** One message type: `events` with `s1` and `s3` empty. A message is
refused (and counted) when it is over 4096 bytes, holds 16 lines or more, or arrives over the
link's budget of five a second (burst 10). Lines are read by the shared codec and each refusal is
counted by reason, never raised:

| Line | What the server does |
|---|---|
| `s <name>=<value>` | The TCP flag-set handler of the player, with all its rules (protected `clientr.` and `serverr.` flags, `server.` flags, `dontaddserverflags`). |
| `t <kind>,<name>,<params>` | Routed **by kind**: `weapon` and `gui` become the action `serverside,<name>,<params>` and run the weapon's serverside script; `npc` becomes `servernpc,<name>,<params>` and runs the NPC's. Both go through the TCP trigger-action path of the same player, at the player's 2D position, so the same checks apply, and neither is relayed to the other players of the level as a TCP `triggerserver` is. `rc` and `torque` are dropped and counted; a kind no source names is counted apart. |
| `w <weapon>` | Answered like the weapon push below, once per link, for a weapon the world lists; ignored otherwise. |
| `o ...`, `g ...` | Refused by the codec and counted apart (`object_lines`, `getclass_lines`). |

An earlier revision of this server handed a `t weapon,...` line to the trigger handler
unchanged, so it never reached serverside dispatch; the routing table is the fix.

**Weapons are listed per world and sent only over the link.** The world file's `weapons3d` names
the weapons. After the control object is delivered the server queues each of them, once per
link: an `addweapon` (with the script's modification time as the stamp) and then a
`weaponscript` carrying the compiled GS2 container as the compiler wrote it. A weapon without
GS2 bytecode (GS1 only, or no compiler) is skipped with a log line. A 3D weapon is **never** added
to the account's weapons, never saved with the account and never announced over TCP, so a 2D
client of the same account does not receive it (`pygserver/tests/test_world3d_weapons_account.py`
saves a full session and finds no trace). Bounds: one script at most 128 KiB; per account at most
1 MiB in a 600 s window (the budget belongs to the account, so a reconnect does not send the
whole push again) and 64 KiB a second; a push that the link's queue cannot take is retried for
60 s and then dropped; at most 256 weapons announced per link.

**Flag mirror.** After the push, the server sends the player's own flags and the public server
flags as `set` messages (at most 64). Later, every flag the server sends the TCP player is
mirrored on the link as `set` or `unset`. A server flag `server.x` goes as `serverr.x`, because a
5.12 blanks reads of `server.*` (lab, notes). Server text for a weapon (the fields of the TCP
server-text packet) goes as a message with `s1` set to the weapon; the data is the remaining
fields in the packed form of the TCP packet, since the text channel allows no newline to join
them.

**What no client consumes yet.** Our own client acts on `addweapon`, `weaponscript` and
`setmaterials` only (static read of `pyReborn/pyreborn3d/session.py` and
`pyReborn/pyreborn3d/scripts/runtime3d.py`). It parses but does not apply `set`, `unset`,
`events`, weapon-addressed text, `rpg` and `addnpc`, and it sends its scripts' flag writes,
triggers and weapon requests over TCP, not as `events` lines. So the flag mirror and the
`events` routing above are tested server side against the codec only; no client, ours or a real
one, has exercised them end to end.

## The client's script host

The 3D client runs the scripts a server sends (`pyReborn/pyreborn3d/scripts/`; off with
`--no-scripts`). It reuses the 2D client's GS1 and GS2 engines on the session's TCP client and
puts a 3D host in front of them before any script loads. This section is guidance for an
implementer: the limits are ours-test unless marked, and each is a choice.

**One execution budget per frame.** Everything scripts do in a frame shares one budget: 500,000
VM instructions and 6 ms of script running time, covering every script VM that runs (network
events that arrived between two frames, a weapon loading, the timer pass). A call from one
script into another runs on the caller's budget. Each event, and each resume of a coroutine,
gets a slice of it (200,000 instructions, 2 ms) and starts only while a whole slice of
instructions and a quarter of the time slice are left. Events that find no room wait, in
arrival order, for a later pass; the order in which coroutines resume rotates each pass.

**Slices preempt.** An event that uses up its slice is suspended where it stands and goes on in
a later pass, as a zero-length sleep does for the script's other events; nothing is cut short. A
long legitimate event therefore completes, spread over frames (one hosted script's longest
event runs about 28,000 instructions, ours-live). On a frame with no timer pass a continuation
pass resumes preempted events within the same budget and advances no timer. Only a synchronous
cross-script call cannot be suspended: it is ended 50,000 instructions or 2 ms past its slice.
A frame's script cost is thus at most the 6 ms plus one grace.

**Strikes.** An event kept preempted for 40 slices or 100,000 instructions, or a call ended
after its grace, is a strike against its weapon: the weapon is throttled (it waits 2 to the power
of its strikes regular passes, at most 32) and after six strikes it is suspended, its timers,
coroutines and queued events dropped, with one log line. An event that ran within one slice
takes one strike back. The VM's own per-event limits (500,000 operations, 50 errors, array and
register caps) still apply under the budget.

**Pace.** A regular pass runs once per frame that has frame time and advances every timer by the
frame's real seconds, capped at 0.25 s so a stall does not burst. We once capped passes at 15 a
second to match how often a real 5.12 fires a timer (7 to 15 Hz, guide). The hosted character
script re-arms a 16 ms timer and moved at 15 steps a second under that cap, so the cap went. A
real client's pace remains the notes' report, not something we measured.

**Every packet a script can cause is rate-limited.** Scripts never see the TCP client itself.
They get a metering proxy: the methods in the allowed families (text to the server, triggers,
flag writes, weapon, class, gani and file requests) take a token from one shared bucket, 20 calls
a second (burst 20) and 4096 bytes a second (burst 8192), and at most 32 calls and 8192 bytes in
one pass. An uplink line over 223 bytes is dropped. A session asks the server for at most 128
weapon names. Refusals are counted per family. Every other client method is inert and counted:
the proxy is default-deny, so a method added to the client later stays inert until someone
classifies it.

**Inert in 3D.** The families below do nothing in the 3D host. The ground is the notes' lab run
of the 4.20r6 client (`torque/3d-client-events-420r6-2026-11-25.md`): its script hook queues only
triggers, flag writes and weapon, class and gani requests, `sendpm` and `setplayerprop` sent
nothing on either link, and no script marker went over TCP. Families outside that hook's keyword
list are inert by inference.

| Family | Basis |
|---|---|
| chat and private messages (`say`, `sendpm`, level chat) | lab: nothing sent; script chat rides the object update |
| player attributes and stats (animation, gattribs, hearts, colours, appearance, position) | lab: `setplayerprop` dropped |
| server warp | not in the hook's keyword list (inferred) |
| hit, hurt, attack, explosions, put-NPC, put-baddy, items, bombs, board edits, weapon or NPC deletion | no 2D level, players or baddies in 3D (inferred) |
| network pumping, connect, login and raw packet sends | would re-enter the frame loop (ours) |

The 3D host also answers a few 2D builtins differently: the 3D-mode predicates are true,
`keydown2` is held-state (see the scripts page), and a blocking `sleep` returns at once.
Script-local files (`savevars` and its siblings) are scoped to the session's host and port.

**Values are validated before they reach the renderer or the link.** A script write to the
scene is stored as data, checked and bounded, and the renderer checks it again. Numbers must be
finite and are clamped (positions to 1e6 metres, scales to 1000); a rotation is reduced modulo a
full turn; colours are clamped to 0 to 1; a sun direction is normalised and a zero one refused;
names must be usable asset names (bare, no path); strings are cleaned and capped. Bounds: 4096
objects overridden, 4096 accepted writes per frame, 64 free properties per object and 8192 in all
(a string up to 1024 characters, an array up to 64 elements), one shader source up to 32 KiB per
stage and 1 MiB held in all, and about 4 MiB of estimated storage overall. A rejected write is
counted, not raised. An override belongs to the world object it was written for; a ghost index
reused for a new object drops it. The `MissionGroup` list is built once and patched by the
world's create and delete notices, and each read is charged to the frame's budget. The text
channel's own inputs are sanitized the same way: a script up to 256 KiB, at most 64 weapons, a
text-channel weapon whose bytes equal the loaded copy ignored.

**Events delivered.** Only `onCreated`, `onTimeout` and script timers. The key, mouse,
login-step and receive-text events the guide lists are not delivered by our host (static read of
`pyReborn/pyreborn3d/scripts/`). Script GUI controls and image layers draw into one offscreen
overlay above the scene, redrawn only when something changed and at most 30 times a second; a
focused chat or GUI text field takes the keyboard.

## Server shaders

Opt-in: `--server-shaders` on the client, off by default. Reason: a server's `vertexshader` and
`pixelshader` text is code that the real 5.12 hands straight to the graphics driver. We do not.
Behind the flag the text goes through our own pipeline first (ours-test,
`pyReborn/pyreborn3d/render/server_shaders.py`):

1. **Translate.** The text is GLSL for the old compatibility profile (`gl_Vertex`, `ftransform()`,
   `varying`, `texture2D`, `gl_FragColor`). It is tokenised, parsed, checked and rewritten to
   `#version 330 core`: built-ins map to our attributes and uniforms, every user name gets a
   prefix, and nothing is `#define`d.
2. **Validate.** The accepted subset is small. Preprocessor: only one leading `#version`
   (100 to 150); `#define`, `#extension`, `#pragma` and every other `#` line are refused. No
   `attribute` of the script's own, no `struct`, no `layout`, no interface blocks. `uniform`
   samplers only as `tex` and `tex2`, `camPos` only as a `vec3`. Loops only as `for` with
   literal bounds and at most 64 iterations; no `while`, `do`, `switch`, recursion, bitwise or
   modulo operators. No `gl_` name outside the mapped set (lights, material, fog and texture
   matrices are refused by name). Texture lookups only on `tex` and `tex2`. Sizes are capped
   (32 KiB per stage, 8192 tokens, 16 functions, 512 statements).
3. **Cost model.** Each expression node is charged by kind and operand size (a texture lookup
   and a transcendental weigh far more than an add), times the loops around it, with calls
   inlined. Two static bounds follow: runtime work per invocation (8000 units in a pixel stage,
   64,000 in a vertex stage) and compile size (1500 unrolled nodes, 1024 nodes a stage). We set
   them from timings on an RTX 4080 Laptop GPU and an Iris Xe iGPU on 2026-11-29: every accepted
   pair compiled in under 50 ms and the worst accepted pixel stage drew a 720p quad in under 2 ms
   (NVIDIA) and 8 ms (Intel). The six pairs of the hosted server needed a small fraction of the
   bounds and compiled in 3 to 8 ms (ours-live).
4. **Compile under budget.** At most one compile a frame and eight a second, a pair that takes
   over 0.1 s is released and remembered as refused, and three slow pairs (or one second of
   driver time in ten) turn server shading off for the session, with a HUD line.
5. **Keep drawing.** A script that rewrites a shader every tick with new numbers baked in is
   keyed by the text's shape (numbers masked), so an object keeps its last program while a newer
   text of the same shape waits, with a recompile at most every half second per object.

**Single-stage assignments.** A script may set only one stage. Our client pairs it with a
default for the other, which matches the old fixed-function pipeline: a lone vertex shader runs
with fixed-function texturing (unit 0 times the colour), a lone pixel shader after the fixed
transform. There is no default fog; the scripts bake their own. What the real client does with a
single stage is not recorded by the notes (inferred from the scripts' behaviour).

**Fallback.** An object whose shader was refused, is still compiling or is off, draws with the
client's own shading. A script that smuggles a pose index through `scale.x` is drawn with that
component forced to 1 in that case, so the model is not stretched. When the shader runs, the
model matrix includes the object's scale, because that is how the real client passes it
(`gl_ModelViewMatrix`), and the view matrix must stay rigid.

**Why it stays opt-in.** The pipeline is a validator in front of the driver, not a sandbox: a
driver bug reachable from validated text is not ours to rule out. The look the shaders give
has not been compared with a real 5.12 screenshot. The default client
therefore ignores shader text and applies the scripts' Sky and Sun writes natively.

## Controller input

`pyReborn/pyreborn3d/gamepad.py` uses glfw's gamepad layout, so any controller glfw has a
mapping for works; a DualSense is the target. Nothing was run on real hardware: the mapper is
built from the layout and tested with synthetic states (ours-test). Bindings:

| Input | Without scripts driving | While scripts drive the control object |
|---|---|---|
| Left stick | move relative to the camera, analog; full tilt runs | arrow keys from the stick's direction; a partial tilt also holds Shift |
| Right stick | orbit the camera, or look | a right-button drag |
| Cross | jump | |
| Triangle | cycle the camera mode | F8, once per press |
| Circle | close chat, release the mouse | |
| L1, R1 | zoom in, out | |
| R2 held | run; fly up in the free camera | Page Up |
| L2 held | fly down in the free camera | Page Down |
| Options, Create | show or hide the HUD, open chat | |

The dead zone is 0.15. `--no-gamepad` ignores controllers and `--gamepad-invert-y` flips the
look axis. While scripts drive, W, A, S and D also count as the arrow keys, because the scripts
poll the arrows; a chat entry or a focused GUI text field takes all input.

## World tools and generated assets

`python -m pygserver.world3d.tools <command>` (ours-test, `pygserver/pygserver/world3d/tools.py`):

| Command | Does |
|---|---|
| `gen-assets DIR` | writes the generated textures and shapes |
| `heightmap-from-image IMAGE --out FILE` | a greyscale or RGB PNG to a 256 x 256 `heightmap`; `--merge WORLD.json` replaces the heights of an existing world |
| `validate WORLD.json` | loads the world as the server would; prints what it holds and which named files the served folders lack |
| `convert-world THIRDPARTY.txt --out WORLD.json` | the line-based third-party world file to our format; lists what could not be carried over |

Inputs are operator-supplied but still checked: image and text sizes are capped, a PNG is read
with bounded memory, and a command writes only the file it was given or the fixed generated names
directly inside the folder it was given. The assets are made from code and a seed, so nothing
third-party is shipped and the same seed gives the same bytes: textures for terrain and buildings (the five terrain
ones at 256 pixels square, because the client falls back to its default texture for any other
terrain size), six sky faces, and a small set of `.3ds` shapes (crate, figure, house, lantern,
signpost, tower, tree, wall) whose base sits at z = 0 and whose figure faces +Y. The repository's
`pygserver/assets3d/` holds a generated village world and a 3D weapon example
(`pygserver/weapons/weaponDayNight3D.txt`).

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
| **The same server, scripted run** (ours-live, from 2026-11-29; screenshots and logs are in the workspace scratchpad, no automated test depends on it) | The server's four weapon scripts, delivered over TCP and again over the link, load and run on our script host without a decode or VM error; the avatar walks and turns from keys fed through our script input path, with the chase camera and the free camera; the scripts find the Sky, the Sun and the other scene objects by name and write their properties and shader text; the world is lit and fogged from the scripts' writes, natively and, with `--server-shaders`, through our translated shaders; the character's facing is right after the object rotation fix | The same server and the same author's scripts, so a shared misreading of a convention would pass; nothing about a real client, its timer pace or its shader compile; the server's reading of the scripts' `sendtext` was not seen |
| **A recorded real-client readback** (the notes' conformance case C030, a real 5.12, lab) | The sense of an object's `eulerrotation`, which our host now follows (`pyReborn/pyreborn3d/scripts/scene_overrides.py`) | Only the cases that were read back; the camera's sense rests on the guide and the decoded scripts |
| **Our compiler against the third-party compiler** (static comparison of containers, 2026-11-29) | The container differences listed on the scripts page; our output has no cached-variable opcodes | That a 5.12 runs our output over the text channel |
| **Our tests of the script host** (`pyReborn/tests/unit/test_pyreborn3d_scripts*.py`, `test_pyreborn3d_server_shaders.py`, `test_pyreborn3d_gamepad.py`, `pygserver/tests/test_world3d_text.py`, `pygserver/tests/test_world3d_weapons_account.py`, `reborn-protocol/tests/test_link3d_textproto.py`) | The budget, strikes, metering, validation, translation, routing and push rules behave as written; the text codec reproduces the one recorded client vector | Nothing about a real client or real hardware |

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
5. Whether a real client writes a trailing ghost-section flag in its own packets (our server
   does not read one). What it sends with a `Camera` as control object is answered by the notes'
   lab run (see the scripts page); that our server's reading of it matches a real client is not
   confirmed.
6. What a real guest puts in the connect request's password field, and whether it equals the
   TCP one (our pairing assumes it does).
7. Movement: what a real client sends while a script moves it, and the movetype and movement
   sections, which our server never sends.
8. The `events` text lines in both directions as a real client writes and reads them: only
   one client line is byte-checked, the server's `events` and `set` layouts rest on the notes'
   prose, and the `o` and `g` lines are undocumented. That a real 5.12 runs a `weaponscript`
   from our compiler, and takes our `addweapon` stamp.
9. That a freshly downloaded extension-less texture is applied by a 5.12 in the same
   session, and the `.3ds` texture request behaviour of 5.12 itself (the notes' lab was a
   4.20r6).
10. The `GhostAlwaysObjectEvent` flag, and a real 5.12's own `ConnectionMessageEvent` answers.
11. Whether a real 5.12 takes a shader assigned to only one stage, how often it fires script
    timers, and whether `sendtext` from a 3D script goes over TCP or the link.
12. Our gamepad mapping on real hardware, and the camera's rotation sense beyond the readbacks
    we have (the object sense is read back from a real client; the camera's is not).
