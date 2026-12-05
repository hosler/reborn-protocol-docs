# 3D Client: Torque Session

Reported, not verified against the reference: this page describes what happens on the
Torque UDP link after the connect accept of [3D Client: Torque-Side Connection](3d-client-torque-connection.md),
for protocol 24 (the 5.00r7 and 5.12 clients). GServer-v2 has no 3D support, so every
statement here is the notes' report, not a check against a reference server.

**Source**: squirelworks' client-analysis notes (published under CC-BY-4.0), mainly
`torque/udp-session.md` (the wire reference, with hex vectors from lab runs),
`torque/terrain-512.md` and `torque/protocol19-server.md`, plus the wire chapter of a
community guide that agrees with them and the README and tests of a community rebuild of
the 5.12 3D link. The evidence labels (static, lab, capture, inferred) are the ones on the
connection page, with two of ours added there: ours-test (our own code and tests) and
ours-live (our client against a live third-party server, 2026-11-29). Our implementation is
described on [3D Implementation Notes](3d-implementation-notes.md). The text channel and the script
surface have a page of their own, [3D Client: Text Channel and Scripts](3d-client-scripts.md). Protocol 24 is the only line the author ran end to end with a real client:
login, mission start, ghosts, control object, camera, sun, sky, login step 6 and a drawn view
(lab). The Mac build (protocol 21) is reported to share the packet shapes (static).
Protocol 19 was never run past the handshake; see the last section. The prose and tables
below are our own wording of the notes' findings. The short hex vectors are reproduced from
the notes with credit.

## Bit stream conventions

Everything on UDP is a Torque bit stream.

- Bits are packed **least significant bit first** inside each byte, bytes in order.
- `intN` is an unsigned N-bit field, low bit first. `u8` and `u32` are 8 and 32 bits; a
  `u32` on a byte boundary is the usual little-endian bytes. `flag` is one bit.
- `f32` is the 32 IEEE-754 bits, written as a `u32`.
- `string` is the handshake form: a Huffman flag, a `u8` length, the codes or bytes.
- `pstring` is the form **inside data packets**: one extra flag first. Flag 1 means "keep
  the first `int8` characters of the previous string in this packet, then a `string` with
  the rest"; flag 0 means a plain `string` follows. The previous-string buffer is empty at
  the start of each packet. A writer may always send flag 0. The real 5.12 client reads the
  flag in every in-packet string and writes it in its own (lab). The notes' first
  version of this rule, that 5.12 used plain strings, was wrong, and they correct it.

## Data packets

A packet whose first bit is 1 is a data-link packet. The header is:

```
flag     1
int1     connect sequence bit   (lowest bit of the connect sequence)
int9     packet sequence        (this packet's number, mod 512)
int9     highest ack            (the highest sequence received from the other side, mod 512)
int2     type                   0 data, 1 ping, 2 ack
int3     ack byte count         0..4
int(8 x count)   ack mask       bit 0 = the "highest ack" packet, bit i = highest ack minus i
```

Data packets (type 0) then carry two rate blocks. Ping and ack packets end after the mask.

```
flag  current rate changed   -> int10 update delay (ms), int10 packet size (bytes)
flag  max rate changed       -> int10 update delay (ms), int10 packet size (bytes)
```

The rate fields are **10 bits** wide. An early note read them as 12 bits (2080 and 368), and
the notes now correct that: the real 5.12 client's first packet asks for a max rate of
32 ms and 450 bytes, and the rest of the packet parses exactly with 10-bit fields (lab).

Numbering and acks, as the real 5.12 and the author's server keep them. The scheme is stock
Torque's notify protocol; the lab runs matched it:

| Rule | Detail |
|---|---|
| Numbering | Each side numbers its **data** packets 1, 2, 3, and so on. Pings and acks reuse the last data number. |
| Widening | The receiver widens the 9-bit field against the last sequence it saw. A packet more than 31 ahead is dropped. A packet that does not advance the sequence is a duplicate: read its acks, then drop it. |
| Ack mask | On receipt, shift the mask left by the sequence gap and set bit 0 if the packet was a data packet. Every outgoing header carries the last received sequence and that mask. The byte count covers what the peer has not yet confirmed, at most 4. |
| Notification | When "highest ack" moves forward, each of our packets in the gap is **delivered** (mask bit set) or **lost**. This is the only delivery signal. Guaranteed events and ghost updates from a lost packet go out again. |
| Window | At most 30 data packets unacknowledged. When it is full, send only acks. |
| Ping | A ping asks for an immediate ack. The 5.12 client pings after about 4.6 s with nothing acknowledged (lab). |
| Idle | With nothing to say, the 5.12 client still sends a data packet every second or two (17 bytes before it has a control object, 21 after). It answers every server data packet at once with a 5-byte ack packet, and sends no pings while the server's packets keep coming. |
| Silence | The author's server times a link out after 30 s of silence. |
| Padding | Bits after the last field are not always zero. Stop at the last field. |

The author's server sends at most one data packet every 50 ms (a keep-alive each second when
idle) and keeps each under 400 bytes. That is the server's own choice, below the client's
asked-for maximum. An event of 16384 bits or more cannot be sent; see Events.

## Events

After the game section, each data packet carries two event lists, then the ghost section.

```
unguaranteed:  { flag 1, int12 class id, int14 bit length, payload } ... flag 0
guaranteed:    { flag 1, flag "next in order" (else int7 sequence), int12 class id,
                 int14 bit length, payload } ... flag 0
```

- The class id is in the server's numbering from the class table, in both directions.
- Every payload has its bit length. A reader skips to the end of the payload, so an
  unknown class costs nothing. The 14-bit field is a change by the 3D clients; stock Torque
  has no such prefix. An event of 16384 bits or more would wrap that field, and the 5.12
  client crashes on what follows (lab).
- Guaranteed events are numbered 0, 1, 2, and so on, per direction. "Next in order" means
  the previous number plus one inside this packet; otherwise the low 7 bits follow. The
  receiver widens the number against the next one it expects and delivers strictly in
  order, holding early ones back. An event is done when its packet is notified delivered;
  a lost packet's events are sent again. At most 126 events past the oldest unacknowledged
  one may be in flight.
- In the lab, the author's server sent only guaranteed events, and the real client sent
  every event of its own as guaranteed too. A reader should accept both lists.

Payloads (strings are `pstring`):

| Event | Payload |
|---|---|
| `NetStringEvent` | `int5` string id, `pstring` text. Defines one of the sender's 32 tag-table entries. |
| `RemoteCommandEvent` | `int5` argc, then per argument an `int2` code: 0 empty; 1 `pstring`; 2 tag (`int5` string id); 3 integer (a sign flag, then flag → `int7`, else flag → `int15`, else `int31`). Argument 0 is the command name. |
| `BigDataStartEvent` | `int16` transfer id, three `pstring`s (s1, s2, s3), `int24` total length, `int3` compression (0 none, 1 zlib, 2 bzip2) |
| `BigDataChunkEvent` | `int16` transfer id, `int8` length (at most 191), the bytes |
| `ConnectionMessageEvent` | `u32` sequence, `int3` message, `int11` ghost count (46 bits; the stock ghost-mode messages, see [Ghost-always delivery and the ready handshake](#ghost-always-delivery-and-the-ready-handshake)) |
| `TerrainChunkEvent`, `TerrainRequestUpdatesEvent` | see Terrain streaming |

The stock way to send a command name is as a tag: a `NetStringEvent` defines the string,
then the `RemoteCommandEvent` carries code 2 and that id. The 5.12 client answers with the
name as a plain string (code 1, lab). A reader should accept both. A server may send plain
names too: the author's lab client needed no tag table of its own to be accepted.

## The game section

Between the rate blocks and the event lists, each data packet has a game section. Protocols
21 and 24 differ here from stock Torque: **there is no move stream**. The client reports
where its control object is, in every packet.

Server to client:

```
flag A      control object section present
  flag B    control object follows (only if A)
    u32     server time in ms
    int12   ghost index of the control object (must already be a GameObject ghost)
    ...     the object's update, a GameObject update (see Ghosts), no length prefix
flag        camera -> int12 ghost index of a Camera ghost, flag -> camera data
flag        field of view -> int8
```

- If A or B is clear, the control object stays as it was.
- The author's server writes A = 1 in every packet and B only once. The update after the
  index may have all thirteen flags 0: the ghost carries the state.
- Name the control object only after its ghost create is acknowledged, and only after the
  client's `MissionStartPhase2Ack` (lab; see Mission start). Earlier, even in the same
  packet as phase 2, the client sticks at login step 4. That rule is for a server that runs
  the phases. A server that delivers its world through ghost-carrying events waits for
  something else first: the client's "ready" answer (see the ghost-always section below).
- The camera index must name an acknowledged `Camera` ghost. An index the real 5.12 client
  cannot resolve logs an error and the rest of the packet is lost (lab). The author's server
  names the camera in every packet once it exists. No camera flag clears the camera.
- **Reader guidance (ours-live, ours-test).** A game section may name a camera ghost that is
  created later in the same packet (by a `GhostAlwaysObjectEvent` or the ghost section, both
  of which follow the game section in the bit stream). A reader that resolves the index
  while it parses the game section sees no such ghost. Keep the index pending, and resolve
  it after the packet's events and ghosts are applied; abort only when the ghost then exists
  and is not a `Camera`. We found this against the third-party server (SharpServer 0.0.40, ours-live), where the
  camera is named before its ghost exists in the packet. Our reader does this in
  `reborn-protocol/reborn_protocol/link3d/link.py` (`_pending_camera`), with a test in
  `reborn-protocol/tests/test_link3d_review_m1b.py`. The same server names a `Camera` as the
  control object, so a reader must accept either class there.

Client to server:

```
flag        first person
f32 x 3     position of the control object (zeros before there is one)
flag        -> int12 ghost index of the control object (or of what it rides on)
flag        the client controls that object -> its update, a GameObject update;
            with a Camera as control object, two more flags follow (camera mode, follow ghost)
flag        field of view -> int8 (1 to 179)
```

Before the control object exists, the real client sends first person = 1, a zero position
and no object (lab). In the first packet after it takes the control object, it sends back
the object's shape, transform and flags, with a zero rotation written as axis (1, 0, 0),
angle 0. After that it sends the position, the ghost index and an empty 13-flag update while
nothing changes (lab).

A client of your own moves by putting a `GameObject` update with only the transform section
in this slot every packet. (One lab note numbers that section 4; the order in the table
below, which matches the vectors, puts it fifth.) The author's server then relayed it, and a real 5.12 drew a
second object that followed a scripted sweep (lab, synthetic client). The server never sees
Torque moves from a protocol-24 client. How a server makes a 5.12 player move by movetype
and movement data, and what the client then sends, is open in the notes.

## Mission start and login steps

The author's server drives the start with commands (`RemoteCommandEvent`, argument 0 is the
name). The 5.12 client answers each in native code and raises the GS2 event
`onGraal3DLoginStep` with a step number (static, lab):

| Server sends | Client answers | Login step |
|---|---|---|
| (link established) | nothing | none ("Connection established" is logged) |
| `MissionStartPhase1` | `MissionStartPhase1Ack` | 2 |
| `MissionStartPhase2`, the client lights the mission | `MissionStartPhase2Ack` | 3, then 4 |
| the first control object (see Game section) | nothing | 5, the 3D view comes up |
| all TCP file requests answered | nothing | 6 |

The acks have no sequence number, and any other command name is ignored. Ghosts sent
through the ghost section may start at once; the client made those without any
`ConnectionMessageEvent` exchange (lab). That holds for ghost-section delivery only: a
server that delivers through ghost-carrying events is a different case, see the ghost-always
section below.
The order the author's server uses, which a real 5.12 accepts (lab):

1. On the client's first data packet, send `MissionStartPhase1` and start ghosting at once:
   terrain block, the player's own `GameObject`, its `Camera`, `Sun`, `Sky`, water, the
   other players, then world objects.
2. The client acks phase 1. When it has a `TerrainBlock`, it sends one
   `TerrainRequestUpdatesEvent`; answer with the chunks it lacks.
3. Send `MissionStartPhase2` when the `TerrainBlock`, `WaterBlock` and `Sun` creates are
   acknowledged and every chunk event is delivered, or after 15 s at the latest. The client
   computes the mission lighting then, from what it has. A terrain that arrives later stays
   unshaded, or is lit from stale cached heights.
4. On `MissionStartPhase2Ack`, send the control object. Name the camera in every packet.
5. The client asks for each sky texture over TCP and loads them only when it unpacks the
   `Sky`. So send the `Sky` again once the downloads are done.
6. After a world switch that brings new terrain, water or sun, run `MissionStartPhase2`
   again with the same wait. The client keeps its link and view.

These phases and the control-object order are **conventions of that server and of the
stock Torque script route, not requirements of the client**. A capture of a real 5.12
joined to a third-party server (a different, independently written one) shows a session
without them: no `MissionStartPhase` commands, no `RemoteCommandEvent` in the class table,
the world delivered as `GhostAlwaysObjectEvent`s, a `Camera` as the control object,
connect sequence 0 and no terrain (capture). The client linked, built the world and drew it.
A `GhostAlwaysObjectEvent` carries an `int12` ghost index, a flag (its meaning is not
given), an `int12` class id, an `int14` bit length and the object's update. How login steps
run without phases is open. What the client sends back while a `Camera` is its control object is
answered by the notes' lab run: the GameObject layout plus two extra `Camera` flags (see
[3D Client: Text Channel and Scripts](3d-client-scripts.md)). A client of your own should tolerate
servers that skip the phases.

Two real servers, then, differ as follows. The author's server (lab) sends the phase
commands and names a `GameObject` as control object once phase 2 is acknowledged. The
third-party server (capture, and ours-live on 2026-11-29) sends no phase commands, has no
`RemoteCommandEvent` in its class table, and names a `Camera` as control object after the
ghost-always handshake below. A client that insists on either sequence fails against the
other.

## Ghost-always delivery and the ready handshake

Evidence: ours-live (2026-11-29, our client against SharpServer 0.0.40), matched by the
behaviour of a third-party Rust client of the notes' author (static,
`seihai/crates/seihai-ato/src/torque/net/tge.rs`, `connection_answer`, which answers "done"
with "ready" carrying the same sequence). The server is independent and not an original one.

A server may deliver its whole world as `GhostAlwaysObjectEvent`s, the stock Torque "ghost
always" route. The stock handshake rides on `ConnectionMessageEvent`: 46 bits, a 32-bit
sequence, a 3-bit message and an 11-bit count. The message values, as the 4.04r2 client
numbers them in the third-party Rust client (static), and as our code uses them
(`reborn-protocol/reborn_protocol/link3d/events.py`, `MSG_*`):

| Value | Name | Sent by |
|---|---|---|
| 0 | ghost-always objects done | server |
| 1 | ready for normal ghosts | client |
| 2 | end ghosting | neither role of ours sends or answers it |
| 3 | ghost-always starting (the count is the number of always-ghosts) | server |
| 4 | send next download | neither role of ours sends or answers it |
| 5, 6 | datablock pair: 5 server done, 6 client loaded (the Rust client's numbering, from a static read of 4.04r2; a later engine renumbers them) | our code comments them "not used by the 5.12 client" (static) |

Values 5 and 6 are as the sources number them. Nothing here was run on a 4.04r2 client.

What a server of this kind does, and what our live run showed:

1. It sends "starting" (3) and then "done" (0), with the ghost-always events between them.
   Each message carries a sequence number.
2. It then **waits** for the client's "ready" (1) carrying the **same sequence** as the
   "done" before it names a control object or a camera. Our client, which answers it, was
   given a control object and a camera by the third-party server only after that answer
   (ours-live).
3. The client's answer is one guaranteed `ConnectionMessageEvent`, written with the class id
   from the connect accept's table. Our client sends it only when the table lists that event
   (our rule: without a class id there is nothing to write).

Our client's rule (`Link3D._answer_connection_message`, ours-test): answer a "done" with a
"ready" of the same sequence, once per sequence, and resend it on loss like any guaranteed
event (`reborn-protocol/tests/test_link3d_review_m6s2.py`, the `ready` tests). It is on by
default and can be turned off. It is the only way our client completed its handshake with
the third-party server. Our own server does not send these messages and does not wait for
the answer: it uses the phase route and the ghost section (ours-test).

The `GhostAlwaysObjectEvent` payload is `int12` ghost index, then a flag, then, when the
flag is 1, an `int12` class id, an `int14` bit length and the object's update. The notes do
not say what the flag means. Our reader (a port of a community reproduction's reader, ours-test)
reads it as "an object follows": with 0 the event carries the index and nothing else. The
live server's events all carried an object. A payload whose class the reader does not know
is skipped by its bit length; an event for an index that exists is a fresh create.

## Ghosts

The ghost section ends each data packet:

```
flag     ghost data follows (else nothing more)
int4     index width W: the bit length of the highest index in this packet (at least 1)
repeat:  flag 1, intW ghost index, flag deleted
           if not deleted: int12 class id, int14 bit length, update
flag 0
```

- The class id comes with every update, not only the create. The first update of an index
  is the create and must carry the whole state. The client puts new objects into its
  mission group. The table has 4096 entries (a 12-bit index).
- **Scope.** The client has no say in what it is sent. The server decides per client which
  objects are ghosted and when they are deleted. The author's server ghosts every world
  object to every client, with each other player's `GameObject`, and sends a delete when a
  player leaves. The notes do not describe distance-based scoping. Our server does scope by distance for
other players; see [3D Implementation Notes](3d-implementation-notes.md). The
  `GhostAlwaysObjectEvent` above is the other way to create an object.
- **Reliability.** Use the notification rule from Data packets. A lost create is sent
  whole again, a lost update resends its sections, a lost delete repeats. Free an index only
  after its delete is acknowledged. Order each packet as deletes, creates, updates.
- A client need not decode ghosts to be accepted. Every update has its length, so a reader
  can skip a class it does not know. A synthetic client of about 400 lines that skipped
  every ghost reached the control object and was drawn by a real 5.12 (lab).

### GameObject update

Thirteen sections, each one flag plus its payload when set. **All thirteen flags are
always written**, including section 7's.

| # | Section | Payload |
|---|---|---|
| 1 | name | `pstring` |
| 2 | scale | 3 x `f32`; (2,2,2) doubles the shape and (0,0,0) means unset. A live 5.12 showed this is a scale and not a velocity (lab; the static read guessed velocity). |
| 3 | shape | `pstring` file name (`.dts`, `.dif`, `.3ds`, `.ft`). The client fetches a missing file over TCP, and then asks for the textures named inside a `.3ds` (see Shape textures below). |
| 4 | skin | `pstring`. The client never requests a skin for a `.3ds` shape (lab, notes' `torque/live-512-gameobject-fields-2026-11-25.md`). |
| 5 | transform | position 3 x `f32`, rotation axis 3 x `f32`, angle `f32` (radians) |
| 6 | movetype | `pstring`: `interpolate`, `list` or `rigid` creates a movement object |
| 7 | movement data | read only while a movement object exists: `list` = repeated { flag 1, 8 x 32 bits }, then flag 0; `interpolate` and `rigid` = 3 x 32 + 4 x 8 + 6 x 9 + 1 bits |
| 8 | shape data | `int14` bit length, then the shape's own data (animation threads) |
| 9 | chat | `pstring` |
| 10 | script classes | `pstring` (the 5.x client never sends it) |
| 11 | attributes | 8 x { flag -> `pstring` } |
| 12 | nickname | `pstring`, then 4 x `int8` colour R, G, B, A |
| 13 | flags | `int16`: 0x04 editor object, 0x08 solid, 0x10 shadow, 0x20 show terrain, 0x40 collision (0x01 is also used) |

The section order here is the lab-tested one. An older note had sections 3, 6, 7 and 8
shifted, and the notes now supersede it. Section 7's flag is always on the wire; the
payload follows only if it is 1 and a movetype made a movement object. A server that never
sends a movetype always writes 0 there. An update with all thirteen flags 0 (13 bits) is
valid.

### Other classes

- **Camera**: a `GameObject` update, then flag → `int1` camera mode, then flag → flag →
  `int12` followed-object ghost. The author's server sends both flags 0 and lets client
  scripts set the mode.
- **Sun**: a flag `init`. If 1: `pstring` name, direction 3 x `f32`, colour 4 x `f32`,
  ambient 4 x `f32`. With 0, nothing more. The author's server always sends it whole.
- **Sky**: every part after the name is guarded. The reader's shape (static, lab for the
  whole-Sky case):

```
flag init           -> pstring name
flag material list  -> f32 visible distance, pstring comma-separated textures
                       (front, right, back, left, top, bottom)
if init:  f32 x 3 fog colour, u32 N fog volumes, int8, int8 (two bools),
          f32 x 3 solid colour, int8 (bool), flag (ignored),
          N x { f32 x 6, int8 }, 3 x { pstring cloud texture, f32 height, f32 speed },
          f32 x 3 wind, u32 (unnamed), flag storm -> 5 x u32
flag -> int8   flag -> int8   flag
flag -> 2 x u32   flag -> 3 x u32   flag -> 4 x u32   flag -> 3 x u32
```

  The author's server sends a whole Sky: init 1, material list 1, N = 0, no storm, and the
  trailing flags 0, 0, 1, 0, 0, 0, 0. The community guide says the protocol-21 build wants
  the Sky padded to 7 texture names; that is one line in one source.
- **TerrainBlock** and the terrain events: next section.
- **WaterBlock**, **fxSunLight**, **DynamicShapeReplicator**, **DynamicGrass** and
  **DynamicGrassReplicator** have field layouts in the notes (`torque/terrain-512.md`,
  `torque/fxsunlight-512.md`, `torque/replicators-512.md`). They come from a static read
  of the 5.12 library with partial lab checks, and no hex vector backs them, so we do not
  copy them here. All five use a quaternion rotation (x, y, z as `f32` and a sign flag for
  w), not the axis-angle of the `GameObject` transform.
  What the client does with the replicator fields (the cell grid, the box test on a cell's
  corner, the dead spot in the origin cell) and how our code follows it is on the
  [implementation notes](3d-implementation-notes.md#ground-cover-replicator-ghosts-and-grass).

## Shape textures

A `.3ds` names its textures inside the file, in its materials. Evidence: lab for a 4.20r6
client (the notes' `torque/3d-shape-textures-420r6-2026-11-25.md`) and capture for a 5.12
(`torque/live-512-third-party-session-2026-11-24.md`), both source notes; ours-live for the
count below.

- The client reads the texture names from the loaded `.3ds`, strips any directory, strips an
  image extension and lower-cases the name, and asks for that **bare stem** with a normal TCP
  file request. The 4.20r6 lab run asked once per name and did not ask again after a
  `PLO_FILESENDFAILED`. A server must therefore answer a request that has no extension by
  looking the stem up among its images (our server tries `.png`, `.jpg`, `.jpeg`, `.gif`,
  `.bmp`, `.tga`, `.dds`, case-insensitively, `pygserver/pygserver/filesystem.py`,
  `find_3d_asset`).
- A mesh's textures are requested only after the mesh itself has arrived (capture), so the
  requests come in waves: shapes, then their textures.
- A skin field is never requested for a `.3ds` shape. Our client does the same and asks for
  the skin only for other shape types (`pyReborn/pyreborn3d/session.py`).
- Our live run (ours-live): our client, which reads the names out of each downloaded `.3ds`
  by the rule above, requested 52 texture names from the third-party server and was served
  all 52. The run log is not kept in the repository; the figures are from the run report.
- Reader guidance: the names come from inside a file the server chose. Treat each as hostile
  (printable ASCII, no path separator, no `..`, a length cap), cap the names one shape may
  add, and cap the names per session. Ours: 128 per shape, 512 per session, four requests on
  the wire at once, a 20 s timeout (`pyReborn/pyreborn3d/sanitize.py`, `session.py`).
- The 4.20r6 lab also found that a freshly downloaded, extension-less texture is not applied
  that session (the loader looks for `<name>.png`); a texture draws only when a file of that
  name is already on disk (lab). Whether 5.12 behaves the same was not tested.

## Terrain streaming

The server ghosts a `TerrainBlock` that holds only settings, then streams the shape as 256
chunks of 16 x 16 squares in events. The client caches them. Layouts come from a static read
and lab runs with a real 5.12; the author's server drew 256 chunks of rolling hills with them.

`TerrainBlock` update (the author's server sends: init 1, name `Terrain`, 0, two empty
strings, 1.0, 0.01, 8, square size 8, repeat 0):

```
flag init -> pstring name, raw32 (stored then reset to 1), pstring, pstring,
             raw32 x 3 (dropped; stock values 1.0, 0.01, 8), raw32 square size (integer, metres),
             raw8 repeat
```

With init 0 the block is still added and still streams. The 256 x 256 grid is centred on
the origin: chunk (0, 0) is the (-x, -y) corner. A chunk event before the block exists is
logged and dropped.

`TerrainChunkEvent` (S to C) is `int4` x, `int4` y, `u32` stamp (the receiver ignores it),
`int10` n (compressed length, 0 to 1023), then n bytes of zlib. An event with n = 0 is
ignored. The client sends one `TerrainRequestUpdatesEvent` when the block is added: 256
`u32` stamps, index y x 16 + x, 0 meaning "none held". The server answers with every chunk
whose stamp differs.

The inflated chunk:

```
int8    mode: 2 = hole flags follow; 1 = clear holes; 0 = leave holes
int16   h0, height of square (0,0); 8 wire units = 1 world unit
256 x int8   signed deltas, row by row
int6    N materials used (ids 0..31 make sense), then N x int5 ids
if N > 1: per square: flag blend, intW primary index, [blend: intW secondary, int4 a]
if mode 2: 256 hole flags
```

`W` is the bit count for N choices (2 gives 1, 3 or 4 gives 2, 5 to 8 gives 3). The heights
decode as `h[0][x] = h[0][x-1] + d`, `h[y][0] = h[y-1][0] + d`, and for the rest
`d' = d + (d_up + d_left) / 2` then `h = (h_up + h_left) / 2 + d'`, with truncating
halves. The encoder does the inverse with a second pass and clamps to -127..127, so steep
steps are lossy.

The **stamp** is `crc32(inflated chunk) XOR 0xFFFFFFFF`, computed over **the client's own
re-encoding** of the chunk: mode always 2, only the materials actually used, sorted, a blend
stored with the larger alpha first. A server that stamps its own bytes never matches, and
every chunk is resent on every visit. The author's server therefore encodes, decodes the
client's way and encodes again until the bytes stop changing.

The client keeps chunks as `heights<x>-<y>.dat` and the material list as `heights.info`
(one texture name per line) in a per-server folder under `levels3d/heights/`, where a
space in the server name becomes `%032`. It requests `heights.info` and each texture by
its bare name over TCP. The `setmaterials` text message below uses commas, not lines.
Material textures must be 256 x 256, 24-bit. On a first visit the client fetches only
`heights.info`, so ground is untextured until the second visit unless the server pushes
the terrain files over TCP at login (lab).

## Text channel

Flags, weapons and scripts travel as text over `BigDataStartEvent` and `BigDataChunkEvent`
(a start event, then chunks of at most 191 bytes; uncompressed is fine). The third string
s2 is the type:

| s2 | Meaning |
|---|---|
| `set`, `unset` | one flag |
| `events` | server to client: lines `s <flag>` and `t <target>,<kind>,<action>,<params>`; client to server below |
| `addweapon`, `weaponscript`, `deleteweapon` | s3 is the weapon name; scripts are sent as GS2 bytecode |
| `addnpc`, `setmaterials`, `rpg` | other actions |

A non-empty s1 sends the text to that weapon's `onReceiveText`. The client sends one
`events` message (s1, s3 empty) with lines `w <weapon>`, `s <name>=<value>` and
`t <kind>,<name>,<params>`, kind `weapon` or `gui`; the last is how `triggerserver` arrives. The
lab confirmed the server-to-client `events` message and that the client ran a GS2 weapon sent as
bytecode. The line grammars, which formats are byte-checked, the two further line types real
clients send and the weapon and script surface are on
[3D Client: Text Channel and Scripts](3d-client-scripts.md).

Reader guidance (ours-test): the compression mode and the total length are the sender's
claims. Inflate with a hard output cap, not to the end of the stream (a stream of 81 bytes
can inflate to 50 MB with bzip2, about 600 to 1), allow one inflate per datagram, and charge a
per-link allowance of inflated bytes. Our server accepts modes 0 and 1 only from a client,
refuses bzip2, and caps a client message at 64 KiB on the wire and 256 KiB inflated.

## Vectors

From the notes (`torque/udp-session.md`, section 4 and 8), the author's server's encoder,
accepted by a real 5.12 client (lab). The data-packet header and game section below we
decoded ourselves with no bits left over. Header fields: sequence 3, highest ack 3, one ack
byte `0x07`, both rate flags 0. Game section: A 1, B 1, time 1180 ms, ghost 1, empty update,
camera 0, field of view 0, event lists empty, no ghosts (99 bits, five padding bits).

```
client packet 1 (19 bytes)   05 00 00 04 41 b8 00 00 00 00 00 00 00 00 00 00 00 00 00
                             seq 1, ack 0, max rate 32 ms / 450 B, first person 1, zero position
client packet 2 (17 bytes)   09 00 00 08 00 00 00 00 00 00 00 00 00 00 00 00 00
server: control object       0d 18 40 0e 98 93 00 00 20 00 00 00 00
server: keep-alive           11 20 40 1e 08 00
```

A `GameObject` create (471 bits: name `G3DPlayer_lab`, shape `labcube.3ds`, position (0, 0, 1),
axis (0, 0, 1), angle 0, nickname `lab`, colour (255, 255, 255, 255), flags 0x48) and a
`Sun` (379 bits: direction (0.57735, 0.57735, -0.57735), colour (0.8, 0.8, 0.8, 1),
ambient (0.3, 0.3, 0.35, 1)):

```
GameObject  6d887574de1b5979938ddce9c2c81df6bb2f1d431300000000000000000000f00700000000
            000000000000f00700000000e8c0c8ddffffff7f2400
Sun         1d987ab2699ef8b1699ef8b1699ef86d6666fa696666fa696666fa010000fcd1ccccf4d1ccccf4
            999999f5010000fc01
```

The object name `G3DPlayer_<account>` is the author's server's convention; no source says the
client needs it. The Sky vector (956 bits) and the first two full server packets are in the
notes. These vectors prove that a real client accepts the author's encoder. They are not
an independent server's output.

## Building a headless client

What a protocol-24 client of your own must do, following the lab runs:

1. Detect the `3 ` name. Open TCP to *P* and UDP to *P* + 1 together. Log in on TCP as for
   a 2D server (see [Versions and Encryption](versions-encryption.md)).
2. Send `0x1A` with a fresh sequence, resend until `0x1E`, then send `0x20` with the
   fields from the connection page. Resend until `0x24` or `0x22`. Give up after about 15 s.
3. Read the class table into a server-id to class map. Check the protocol is 24.
4. Send a data packet at once with a real game section (first person 1, zero position, max
   rate 32 ms and 450 B). The author's server rejected all-zero padding. Then send at
   least one packet a second.
5. Ack every server data packet and answer every ping.
6. Read each server packet in order and skip unknown classes by their bit length.
7. Answer `MissionStartPhase1` and `MissionStartPhase2` with a guaranteed
   `RemoteCommandEvent` that has one plain-string argument, `MissionStartPhase1Ack` or
   `MissionStartPhase2Ack`.
8. Once the control object arrives, put its position and any transform change in every packet.
   The control object may be a `Camera`; then write the camera mode and follow flags after the
   update.
9. Answer a `ConnectionMessageEvent` "done" (0) with "ready" (1) and the same sequence, if the
   class table lists the event (see the ghost-always section).
10. Keep TCP alive and answer its file requests. When TCP ends, send `0x26` and close UDP.

## Reader robustness rules

Guidance for implementers, from what our reader and writer had to adopt (ours-test, with the
live run where marked). These are **not** facts about the original client: they are what
kept our code correct against recorded vectors, lossy loopback tests and hostile input, and
each is a choice a reader may make differently. The code is in
`reborn-protocol/reborn_protocol/link3d/`; the limits are in `limits.py`.

1. **What must not be acknowledged.** A data packet whose game section or event lists cannot
   be framed (truncated, or a camera index that names a ghost of the wrong class) must be
   left unacknowledged, so the peer's resend arrives intact. Acknowledging it tells the peer
   the events were delivered and they are lost for good. The guaranteed-event numbers of the
   part already read make the resend harmless. A packet whose ghost section alone fails to
   parse is still acknowledged: its events are already applied. After 16 undecodable data
   packets in a row our client closes the link.
2. **Guaranteed-event numbering.** Number guaranteed events 0, 1, 2, per direction. Write the
   "next in order" flag only when the previous event is in the same packet; the first
   guaranteed event of a packet carries its low 7 bits. Widen a received number against the
   next one expected, deliver strictly in order, and hold early ones (at most 128 held). A
   number 126 or more past the next expected one is outside the sender's window: treat the
   packet as undecodable. A writer sends no event while it lies 126 or more past the oldest
   unacknowledged one. A guaranteed event whose framing is intact but whose payload fails to
   decode still takes its number, or every later event waits behind it.
3. **One datagram per send instant (server role).** However often the owner polls, a server
   should emit at most one datagram per poll instant and pace data packets by a timer (ours:
   one per 50 ms when it has something, one per second idle; at most 30 data packets
   unacknowledged, then acks only, paced the same way). Otherwise the datagram rate is set by
   how often the loop runs or how much arrives, not by the link. Our server link does this
   (`server_link.py`). Our client link does not: like the real client it answers every server
   data packet at once, and paces only its own data packets (`link.py`).
4. **Size limits on what you write.** An event or ghost payload of 16384 bits or more wraps
   the 14-bit length and crashes a real 5.12 (lab, notes). Keep every written payload under
   it, and a server datagram under about 1200 bytes (ours; the real client asked for 450).
5. **Bounded inflate.** See the text channel above. The terrain chunk inflate is bounded the
   same way: at most 32 chunk events per packet, a compressed length under 1024 bytes, an
   inflated chunk under 4096 bytes.
6. **Tables.** Cap the class table (1024 entries), the ghost table (4096), concurrent text
   transfers (8), and the queues of events waiting for the application.
7. **Bits after the last field** are not always zero; stop at the last field (lab, notes).
8. **Nothing in a datagram is trusted until it is framed.** Every length is checked against
   what is left of the packet before it is used, and a datagram that cannot be decoded is
   dropped and counted, never raised.

## Protocol 19 and the Mac build

All of this is static read. The Mac build (protocol 21, label disputed on the connection
page) is reported to share the protocol-24 shapes, with a class set that differs by three
names. Protocol 19 (3.153 and 4.04r2) is stock Torque past the handshake. 3.153 ran its
stock mission phases live and drew nothing; neither build was run further.

- The class table has three types (object, datablock, event), with 12-bit datablock ids.
- The mission start has three phases: datablocks, ghosts, lighting. 3.153 runs them in
  TorqueScript, and its acks carry the phase number as a second argument.
- The client sends **moves**. The server's game section starts with a `u32` last-move ack
  and damage flags. The control object is a Torque `Player` or a `Camera`.

The notes' `torque/protocol19-server.md` has the layouts. We did not copy them.

## What the sources do not back well enough

- Replicator, `fxSunLight` and `WaterBlock` layouts: static read, thin lab checks, no real-client
  vector (for the replicators, the one vector is the third-party engine reproduction's own test).
- Movement data (section 7) and what the client echoes while a script moves it.
- Login steps without phases. (The client's packets with a `Camera` as control object are
  answered by the notes' lab run; our server's reading of them is not confirmed by a real client.)
- Protocol 19 past the handshake and the protocol-21 differences (one line).
- Whether a real, original 3D server behaved as the author's does: none of the sources
  has one. The author's server and a third-party one are the only peers seen.
- What the `GhostAlwaysObjectEvent` flag means beyond "an object follows".
- A real 5.12's own `ConnectionMessageEvent` answers: we have our client's live run
  (ours-live) and a third-party client's static answer, not a capture of a real client.
