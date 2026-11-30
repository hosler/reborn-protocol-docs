# 3D Client: Text Channel and Scripts

Reported, not verified against the reference: this page covers the part of the 3D link that
carries flags, weapons and scripts, and what a 3D server's scripts may touch in the client.
GServer-v2 has no 3D support, so none of it can be checked against a reference server. It
continues [3D Client: Torque Session](3d-client-session.md) (the BigData events that carry the
text) and is read with [3D Implementation Notes](3d-implementation-notes.md) (what our client and
server do with it, and the limits we chose).

**Sources and labels.** The labels are the ones of the connection page (static, lab, capture,
inferred, ours-test, ours-live). One more is used here:

| Label | Meaning |
|---|---|
| guide | a statement of the community guide, one author's account, not checked by us |

The notes are squirelworks' client-analysis notes (CC-BY-4.0), mainly
`torque-engine-4x.md`, `torque/3d-client-events-420r6-2026-11-25.md`,
`torque/3d-render-chain-and-script-surface-161-163-512-2026-11-26.md` and
`torque/gs2-3d-typed-surface-512-2026-11-26.md`. Their lab runs for this chapter used a 4.20r6
Linux client (3D-equal to the Windows 4.20r8, protocol 24) and, for the script surface, a 5.12.
Our code is cited as workspace paths. The script surface section also draws on one live
third-party server (SharpServer 0.0.40); only the surface and conventions it establishes are
described here, not its scripts.

## The text channel

Text travels as `BigDataStartEvent` and `BigDataChunkEvent` (see the session page). The start
event has three strings, `s1`, `s2` and `s3`, a total length and a compression mode; the chunks
carry at most 191 bytes each. The codec for both directions is
`reborn-protocol/reborn_protocol/link3d/textproto.py` (ours-test). Text is latin-1.

### Server to client

When `s1` is not empty, the data goes to the weapon named `s1` as `onReceiveText(s2, s3, data)`
(static, lab for the framing). Otherwise `s2` selects the action:

| `s2` | `s3` | Data | Evidence |
|---|---|---|---|
| `set` | | one flag, `name` or `name=value` | The kind is static. A 5.12 blanks reads of `server.*`, so a server sends such flags as `serverr.` (lab, `torque/udp-session.md`). The `name=value` layout is inferred. |
| `unset` | | the flag name | static; layout inferred |
| `events` | | lines, see below | static (the line grammar is prose in the notes) |
| `addweapon` | weapon name | five bytes, read by the notes as a time stamp | The size is static, the time stamp is inferred. |
| `weaponscript` | weapon name | the weapon's script as GS2 bytecode | lab, with the compiler of a third-party rebuild; see Bytecode below |
| `deleteweapon` | weapon name | none | static |
| `addnpc` | object name | script for a client-side object | static; the third-party Rust client stores it and does not run it |
| `npcscript`, `classscript`, `ganiscript` | name | script | named in the 4.20r6 handler list (static); layouts unknown |
| `setmaterials` | | the terrain material list, comma separated | static; used by our client |
| `rpg` | | text for `onRPGMessage(data)` | static |

The data of the five `addweapon` bytes: our server writes the usual five-byte integer of the
2D protocol (4, 7, 7, 7 and 7 bits, each byte plus 32) holding the script's modification time
(inferred; no capture of our own writer exists). The third-party server's `addweapon`
messages carried five bytes that do not decode as plausible time stamps, and none of its scripts
read them, so they may be a version token or a hash (ours-live). A client of your own should
not depend on their value.

An `events` message holds lines separated by a newline, with none after the last (the same rule
as the client's side, below). Two line types, from the notes (static):

```
s <flag>                                     set a flag; <flag> is name or name=value
t <target>,<kind>,<action>,<params>          run action<action> on the target
```

`kind` `weapon` or `gui` runs the action on the weapon or GUI named `target`, `npc` on a client
object, `rc` is RC chat (`onRCChat`) and `torque` is ignored. The parameters may hold commas. The
field order is the notes' prose and has no vector. It is **not** the order of the client's own
`t` line (kind first, below), so do not share a parser between the two directions.

### Client to server

The client collects the lines its script host queued during a frame, joins them with a newline
and sends one message with `s1`, `s3` empty and `s2` equal to `events` (static; the 4.20r6 note's
hook list). The notes' lab run (4.20r6, loopback) found these lines:

```
w <weapon>                           a weapon request
s <name>=<value>                     a flag write
t <kind>,<name>,<params...>          a trigger; kind weapon or gui
```

| Script call | What reached the server (lab, 4.20r6) |
|---|---|
| `triggerserver("weapon", ...)` | the line `t weapon,<name>,<params>`; the lab server took it as a weapon trigger |
| `triggerserver("gui", ...)` | the line `t gui,<name>,<params>`; the lab server ignored it |
| a write to a `client.` flag | the line `s client.<name>=<value>` |
| a weapon delivered by `weaponscript` | a `w <weapon>` line soon after it arrived |
| `player.chat` after the world is up | not a line: the chat field of the control object's update (section 9) |
| `sendpm`, `player.sendpm`, `setplayerprop` | nothing on either link |
| a typed chat line | the 2D chat property over TCP, not the text channel |

A GS1 script sent as a weapon was delivered but never ran; a 3D weapon must be GS2 bytecode
(lab). Over a whole session no script marker went over TCP (lab).

**Two more line types.** The 4.20r6 static read lists two more codes the client's hook turns
into lines: `o` (an object request) and `g` (a class or gani request). Their layouts are not
documented anywhere we found. Our codec refuses both (reason `unknown_code`), and our server
counts them separately (`object_lines`, `getclass_lines`, `pygserver/pygserver/world3d/textchannel.py`)
to learn whether real clients send them. A server of your own should expect them, drop them and
not treat them as an error.

### Which formats are checked and which rest on prose

| Format | Status |
|---|---|
| The line `t gui,ConfProbe,cf,ready,1` is 26 bytes and the message has no trailing newline | The only byte-checked client vector: the rebuild's source (`link.cpp`) gives the 26 bytes for a 5.12, and our test pins it (`reborn-protocol/tests/test_link3d_textproto.py`). |
| The client's `w`, `s`, `t` grammar, newline as the separator | The notes' lab run and the rebuild's source. No capture of a real client's raw bytes for `w` or `s` lines is in the repository. |
| The server's `events` grammar and the field order of its `t` line | The notes' prose only. |
| The `addweapon` data | Size static; contents inferred. |
| `set` and `unset` data layout | Inferred. |
| `weaponscript` container | Lab with one third-party compiler; see Bytecode. |

Nothing in any source describes escaping. A comma separates the `t` fields and a newline
separates lines, so a value holding either cannot be written. Our codec (ours-test, a choice and
not a fact about the client) refuses a newline and every control character everywhere, refuses a
comma inside a client `t` field, and lets an `s` value hold commas and `=`. Names (weapon, flag,
trigger target, action) are 1 to 64 printable latin-1 bytes with no comma, no `=` and no edge
space; a `kind` is 1 to 16 characters of lower-case ASCII, digits and `_`. Parsers never raise:
they return a typed value or a counted refusal (empty line, too long, bad character, bad name,
bad kind, malformed, unknown code, too many lines).

Limits of the codec: a client line at most 223 bytes, one packed `events` message at most 4096
bytes, 1024 lines in one parsed message, each of `s1`, `s2`, `s3` at most 255 bytes, a pushed
script at most 256 KiB, a whole transfer at most 1 MiB. Compression is the sender's claim; see
the reader guidance on the session page for the inflate rules.

## How weapons reach a 3D client

Two routes exist, and a 3D client can get the same weapon by both.

1. **The normal login path.** A weapon the account owns arrives over TCP as for any client: the
   weapon packet and the script as bytecode. The guide says that a weapon the player received in
   2D also runs in 3D (guide). The hosted third-party server did this: four script weapons came
   over TCP as bytecode (ours-live). Our client runs them through the same entry it uses for 2D
   weapons.
2. **Again over the link.** The text channel carries `addweapon` then `weaponscript` for the
   weapon. The notes read this as the 3D server's own delivery of the client's weapons and flags
   (static). The hosted server sent exactly four such pairs, byte-identical to its TCP copies
   (ours-live), so a client that only has the 3D link still gets the scripts. A client must
   accept the same weapon twice, by name: ours drops a second copy whose bytes equal the loaded
   one and loads a copy whose bytes differ (ours-test).

After a `weaponscript` arrives, the real client sends `w <weapon>` (lab, 4.20r6). Why it does so
was not traced. Our server answers a `w` for a weapon its world lists, once per link, and ignores
the rest (see the notes page).

Whether a real 5.12 checks its on-disk `.code` cache before it uses a `weaponscript`, so that a
stale cache could mask a bad container, is not known (guide).

## The bytecode container

A `weaponscript` carries a **bare container**: four segments and nothing else, no header, no
cipher, no checksum. All integers are big-endian (static, from the third-party Rust client's
reader; lab for a 1544-byte weapon sent with mode 0).

```
u32 1, u32 length, ...    event flags
u32 2, u32 length, ...    function table: { u32 op index, name NUL } repeated
u32 3, u32 length, ...    string table: strings NUL-terminated
u32 4, u32 length, ...    instructions
```

The 2D disk cache of the client (`.code`) has a magic, a flag and a checksum; that is the cache
format, not the wire form (guide).

**What our comparison found** (2026-11-29, ours-test and static; no real 5.12 was involved).
Our compiler is not a separate writer: `reborn-protocol/reborn_protocol/gs2/compiler.py` runs
`gs2test`, built from the same gs2-parser that GServer-v2 uses, pinned in
`reborn-protocol/tests/tools/build_gs2test.sh`. The one lab pairing the notes record for 5.12 is
that compiler's output delivered as a 2D weapon, which ran (guide, notes). The 3D text channel
has only been tried with the third-party Rust compiler's output. Against that writer:

| Difference | Ours (gs2-parser) | The Rust compiler | What a 5.12 does (notes' claim) |
|---|---|---|---|
| Bytes after segment 4 | one extra newline byte | none | The loader stops at a segment type outside 1 to 4 or a short read, so a single stray byte cannot parse as a segment. Unverified on the 3D channel. |
| Last instruction | an extra `return` after the final statement | none | An unreachable instruction; harmless (inferred). |
| Forward jumps | always a 16-bit operand | the smallest operand | All three widths decode as signed integers. |
| Function table order | string-table order | the official order | Lookup is by name. |
| First instruction | a jump past all function bodies | none when there is no top-level code | Same shape runs in 2D. |
| Cached-variable opcodes (45, 46, 47) | never emitted | emitted by default for names used five or more times or inside a loop | Claimed to misrun calls through a cached name on 4.x and 5.x, which would explain the guide's report that a variable passed to `.pos()`, `.charat()` or an array index is misread. Ours never emits them, so it avoids the problem without proving the cause. |
| Operand of the in-range opcode | none written | an integer 0 | The official bodies carry one; a 5.12's reaction to its absence is unread. |

**The one construct to avoid** in a 3D script compiled with our compiler is the range test,
`in |a,b|` and `in <a,b>`: it is the only emitted opcode whose operand differs from the official
shape. Everything else our compiler emits lies inside the handler set of the 5.00r7 and 5.12
dispatchers (notes, static). Number literals with a decimal point are written as text; the notes
report the client reads them as such.

The opcode numbering of our tables matches the Rust compiler's for every opcode both name; no
renumbering between 3.153 and 5.12 is recorded (ours-test, static).

## The script surface

What follows is what the notes and one live run establish. The surface is the client's own GS2
engine plus 3D objects. An unlisted member reads as unset in our host; the notes give typed
member lists for the real classes (static, lab sweeps), of which we implement only the members
below.

| Name | What it is | Evidence |
|---|---|---|
| `ServerConnection` | an object that exists once the client has connected; `ServerConnection.camera` is the control Camera | static; ours-live (a script waits on `isobject("ServerConnection")` and then reads `.camera`) |
| `MissionGroup` | the scene list: iterating it (`foreach`) yields the scene objects, each with `.name` | ours-live (the hosted scripts walk it and compare names); static for its existence |
| `findweapon(name)` | the object of another weapon script; its plain fields can be read and written across scripts | static; lab (an earlier lab run in the notes) |
| `player`, `playero` | the player's own object: `position`, `eulerrotation`, `chat`, `.camera` | guide; lab for `chat` (above) |

**Finding scene objects.** A script loops over `MissionGroup` and compares `.name` to find the
objects it wants: the Sky, the Sun, the shapes of the world, the avatar it will drive, and every
other player's object, named `G3DPlayer_<account>` on the third-party server (guide, ours-live).
`makevar("G3DPlayer_pc:<n>")` is reported to resolve another player by number (guide).

**Scene object properties** (typed as strings, writable; static, lab sweeps in the typed-surface
note):

| Property | Value text | Notes |
|---|---|---|
| `name` | string | read-only in our host |
| `position` | `"x y z"` | metres, Z up |
| `eulerrotation` | `"x y z"` radians | the sense differs for a Camera; see Conventions |
| `scale` | `"x y z"` | one hosted script passes a pose index in `scale.x`; see the notes page |
| `shape` | file name | the client fetches the file over TCP |
| `movetype` | string | the hosted avatar script writes it empty before it moves the object itself |
| `shadow` | boolean | |
| `vertexshader`, `pixelshader` | GLSL source text | see below |
| any other name | stored on the object | scripts keep their own state there |

**Shader source properties.** The 5.12 client takes the text of `vertexshader` and `pixelshader`
as GLSL for the old compatibility profile (`gl_Vertex`, `gl_ModelViewMatrix`, `ftransform`,
`varying`, `gl_FragColor`) and compiles it directly (static; the notes' formats and renderer
chapter). The client sets three uniforms on every draw: `camPos`, `tex` and `tex2` (static). A
scene object may get one stage only; what then runs in the other stage is not recorded by the
notes. Our client's handling is on the notes page.

**Sky and Sun** (static; typed-surface note). Sky: `fogColor`, `fogVolumeColor1` to `3`,
`fogVolume1` to `3` (three numbers each), `skysolidcolor` (four numbers) and `useskytextures`
(boolean). Sun: `direction` (three numbers), `color` and `ambient` (red, green, blue, alpha as
text). A script that changes these every few seconds from a clock drives the lighting of a
hosted scene (ours-live).

**The camera object.** The Camera ghost that the server names as the control object is
reachable as `ServerConnection.camera`. Members (guide; the hosted scripts use all of them,
ours-live):

| Member | Meaning |
|---|---|
| `cameramode` | `"free"` lets the script place the camera; the notes also name `lookat` (static) |
| `position` | `"x y z"` text |
| `eulerrotation` | `"pitch roll yaw"` text, radians, see Conventions |
| `forwardVector` | read-only, the unit forward vector as text |
| `updatePosition()` | applies the written position and rotation; writes alone do nothing visible |

**Held-key polling.** `keydown2(code, true)` returns whether the key is held, not whether it
was pressed this frame (guide; every hosted script that moves polls it on a timer). The 2D
engine reads the second argument as "pressed this frame", so a host cannot reuse the 2D function
unchanged. The codes are Windows virtual keys (arrows 37 to 40, Page Up and Down 33 and 34,
Shift 16, Escape 27, F8 119). A script also reads the right mouse button, `mousescreenx` and
`mousescreeny` (pixels from the window origin); the hosted scripts use only the deltas.

**Events and timers.** The hosted scripts use `onCreated`, `onTimeout` and `setTimer` only. The
guide lists more: a player-enters event, the login-step event (steps 4, 5 and 6), mouse down
and up, a repeating key-pressed event, and never a key-down or key-up event. A real 5.12 fires
timers at about 7 to 15 Hz (guide); scripts that re-arm a short timer must therefore tolerate a
coarse pace. `timevar2` is the UNIX wall clock; `timevar3` is the server-synced time (lab, 4.20r6).

**The text uplink.** `sendtext(type, option, data)` sends text to the server; the engine puts
the calling weapon's name in front, so the server sees weapon, type, option and data (the 2D
shape). `triggerserver` and writes to `client.` flags go out as the `t` and `s` lines above. The
notes do not say whether `sendtext` of a 3D script rides TCP or the link, and the hosted server's
scripts do not tell. Our client sends it over TCP (ours-test). We did not see the server side of the hosted scripts' `sendtext`.

## Conventions: axes and rotation

- **Z is up.** Positions are `x y z` in metres on the terrain's scale (static, lab).
- **Camera yaw.** `eulerrotation` of a Camera is `pitch roll yaw` in radians. Yaw 0 faces +Y and
  a positive yaw turns toward +X (clockwise seen from above). A positive pitch looks **down**.
  The forward vector is `(sin yaw cos pitch, cos yaw cos pitch, -sin pitch)`. Evidence: the guide,
  and the decoded math of the hosted scripts, which build the text as `pitch 0 yaw` from a
  forward vector exactly so (static read, ours-test). Our client's view of the chase camera of those
  scripts looked right with this sense (ours-live).
- **Object rotation is the other way round.** For a scene object that is not the Camera, a
  positive `z` in `eulerrotation` turns the object **counter-clockwise** seen from above, and its
  rest-pose +Y goes to `(-sin z, cos z)`. The order is the right-handed `Rz(z) Rx(x) Ry(y)`.
  Evidence: a recorded readback from a real 5.12 client (lab, case C030 in
  `torque/conformance/results.tsv`, 2026-11-26): writing `"0 0 90"` read back the forward vector
  `(-0.894, -0.448, 0)` and a transform axis `(0, 0, -1)` at 116.62 degrees (90 radians
  reduced modulo a full turn, 2.0354 rad), and a forward of `(1, 0, 0)` read back `"0 0 -1.5708"`.
  We first applied the camera's sense to objects; the hosted character then faced backwards.
  Reading the readback fixed it, and the live run of 2026-11-29 confirmed the fix (ours-live;
  `pyReborn/pyreborn3d/scripts/scene_overrides.py`, `object_euler_matrix`). A hosted script
  relies on it by writing an angle of pi minus its heading for a model whose face looks along
  -Y at rest.
- The two senses differ only in the sign of every component, so one matrix routine serves both
  if the object path negates its three numbers (ours-test).

## A server may drive the character and the camera from script

The third-party server shows a design the client allows (capture, ours-live): the server names a
`Camera` as the **control object** and ghosts the avatar as an ordinary scene object that it
never moves. The scripts then do the rest on the client:

1. A script finds the avatar object by name, sets its `shape`, `position` and `eulerrotation`
   every timer tick and moves it from the polled keys.
2. The script puts the camera in `free` mode and places it with `position`, `eulerrotation`
   and `updatePosition()`; that is what the player sees.
3. The server learns where the player is from the control object's update (the camera pose)
   and from whatever the scripts `sendtext`; it never receives Torque moves from a protocol-24
   client (see the session page).

Other players are ordinary ghosts; their position and pose come from the server's updates.

**What the client sends back with a Camera as control object.** This was open on the session
page; the notes answer it (lab, a 5.12, `torque/3d-formats-renderer-camera-by-build.md` and
`torque/live-512-own-server-textures-2026-11-25.md`, board row T3D-023):

- The packet carries the client's position and a control-object update in the **GameObject
  layout**, whatever the class of the control object. With a Camera the first update carries the
  transform only; after that the client sends an empty update about once a second.
- After the update the client writes **two extra bits**, the Camera's mode flag and its follow
  flag. When the packet also carries events, exactly two extra bits make every packet parse (0, 1
  or 3 do not).
- The per-packet field of view works: 30 zooms in, 120 widens, 90 equals sending none.
- The client draws through whichever `Camera` the packet names. Mode 1 turns the view to look at
  the player's own control object; mode 0 and the follow index changed nothing.

Our writer and reader follow this (ours-test, `reborn-protocol/reborn_protocol/link3d/gamesection.py`).
When a script moves the camera, the pose goes out in the transform section. Whether a real
client sends the trailing ghost-section flag in its packets is still not recorded.

## What is not established

- Whether a real 5.12 runs a `weaponscript` compiled by our compiler (container differences
  above); the first real-client test is a one-function weapon that sets a `client.` flag, and the
  line `s client.<name>=<value>` reaching the server is the pass signal.
- The byte layout of `o` and `g` lines, of the server's `events` lines on a real wire, and of the
  `addweapon` data.
- Whether `sendtext` of a 3D script travels over TCP or the link in the real client.
- Whether any scene object the scripts look up is a mission-file object rather than a ghost; the
  hosted scripts find theirs by name and our run found them among the ghosts.
- The in-range opcode on a real 5.12, and whether a stale weapon cache masks a bad container.
- The single flag the hosted server sent was named with a doubled `serverr.` prefix; whether that
  server mangles the name or the client does was not settled from one sample.
