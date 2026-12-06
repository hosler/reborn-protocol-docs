# 3D Client: Torque-Side Connection

Reported, not verified against the reference: the 3D clients from 3.04 to 5.12 (five builds
were read: 3.04, 3.153, 4.04r2, the Mac build labelled 4.20r6, 5.12) are built on the Torque
Game Engine (TGE 1.x). When such a client joins a 3D server, it opens a second connection: a
Torque UDP connection next to the normal TCP game login. This page describes that second
connection up to the connect accept, and what the TCP side of a 3D server must do. The
session after the accept (data packets, events, ghosts, mission start) is on
[3D Client: Torque Session](3d-client-session.md). Our own implementation of both sides, and
what was checked against what, is on [3D Implementation Notes](3d-implementation-notes.md). The 5.24r3 and later official clients are
reported to have no 3D side (no listed source covers that build). A community-built 6.03
client that links the 5.12 3D code in is reported in the same notes; it is not an official
build, and the statement about 5.24r3 and later does not cover it.

**GServer-v2 has no 3D support.** A search of the reference server's source finds no Torque
code, no UDP link and no 3D world. What it has is generic: the `hq_level` option that it
sends to the list server (`server/src/ServerList.cpp:401`, `:604`), the packets
`PLO_SERVERLISTCONNECTED` and `PLO_SERVERWARP` (see below), and the 3D clients' version
tokens in its version table (`server/src/versions.txt:56-67`). The only 3D servers the
notes mention are community add-ons and rewrites that are not part of this repository. So
nothing on these two pages can be checked against the reference. A server built from them is
an extension, not a parity fix.

**Sources**: squirelworks' client-analysis notes (published under CC-BY-4.0), `torque/network.md`,
`torque/wire-by-build.md` and `torque/udp-session.md`, with a community guide whose wire
chapter agrees with them (the guide's section 8, "Writing your own server") and a community
rebuild of the 5.12 3D link whose README and test vectors repeat the notes. The notes have
static reads of the 3.04, 3.153, 4.04r2, Mac and 5.12 clients, and lab runs of the real 5.12
client (and, for terrain, 4.20r8) against the author's own test servers. Evidence labels used
on both pages, all the author's:

| Label | Meaning |
|---|---|
| static | read from a client binary, not run |
| lab | a real client run against the author's test server |
| capture | a real client's session with a third-party server, read from a packet capture |
| inferred | the author's own inference, flagged as such |

Two more labels are ours and are used on both pages and on
[3D Implementation Notes](3d-implementation-notes.md):

| Label | Meaning |
|---|---|
| ours-test | what our own code and tests do (cited as workspace paths); proves our reader and writer agree with the recorded vectors, not that a real client agrees |
| ours-live | our client run against a live third-party 3D server on 2026-11-29 (SharpServer 0.0.40, an independently written server, not an original one) |

Nothing here is verified by us against the reference or against a real original server. What
we did check ourselves: the `3 ` prefix (against the list server source), the absence of 3D
code in the reference, the header and game-section layout of the short data-packet vectors on
the session page (they decode as described, with no bits left over), the recorded 71-byte
connect request (our decoder reads every field and re-encodes it bit for bit,
`reborn-protocol/tests/test_link3d_vectors.py`), and the handshake and session of a client of
ours against the third-party server above (ours-live).

## Two connections to one host

The server list marks a 3D server with a `"3 "` prefix on its name
(`graal-serverlist/server/src/ServerConnection.cpp:313-314`). When the user picks
such a server, the client:

1. Removes the two-character prefix.
2. Starts the Torque side. It connects over UDP to **listed port + 1**.
3. Opens the normal TCP game connection to the listed port and logs in as usual. The TCP
   login is the same as for a 2D server.

The same happens when the server list sends `PLO_SERVERWARP` for a name that starts with
`3 `. The 3D decision is made on the name only. No packet flag and no login type says "3D"
(static, lab). The client starts the handshake before or together with the TCP connect, so a
client of your own must not wait for the TCP login to finish first (lab).

So a 3D server is two servers on one host: a GServer on TCP port *P* and a Torque
server on UDP port *P* + 1. The client's own UDP port is random, unless the client's
`$pref::Graal::fixedport` preference is set (the same `fixedport`/`fixedudpport` pair that
[UDP Peer Channel](udp-peer-channel.md) describes for the peer socket; the notes do not say
whether it is one socket setting). Then the client uses `fixedudpport` (default 14899).

The 3D connection lives only as long as the TCP connection. When the TCP side closes, the
client shows "You have been disconnected from the game server." and sends a Torque
disconnect (`0x26`). In the other direction, when the UDP side times out the client reports
that the 3D server connection timed out and drops the TCP side too (static). While in 3D mode
the client ignores TCP level boards, warps and flag packets. The level, flags and weapons for
the 3D session arrive over UDP (static). A third-party server delivered its script weapons over
TCP as well as over the link, and one guide says a weapon received in 2D also runs in 3D; our
client runs both copies (ours-live). Whether a real client ignores TCP weapons in 3D mode is
not established; see [3D Client: Text Channel and Scripts](3d-client-scripts.md).

## What the TCP side of a 3D server must do

All of this is reported (lab, 5.12 against the author's test server), not read from the
reference.

1. **Be listed as 3D.** The list entry's HQ level is 4 (`G3D` in
   `graal-serverlist/server/include/ServerHQ.h:23`), which gives the `3 ` prefix; see
   [List Server Client](listserver-client.md). GServer-v2 forwards its `hq_level` option
   unchanged, so an operator could set 4. Whether the list server grants level 4 to every
   server was not checked.
2. **Log the player in as for 2D.** The 5.12 client (file version 5.1.2.0) logs in with the
   version token `G3D14097` (`server/src/versions.txt:67`); see
   [Versions and Encryption](versions-encryption.md).
3. **Pair the two links.** The server ties a UDP link to a TCP session by the **account
   name** (the first connect argument) and the **source IP address**. A 5.x guest sends the
   literal `guest` there, not the guest name the server assigned. The recorded real 5.12
   request (a guest) carries exactly two arguments, `guest` and an empty nickname, and an
   8-character password string in the join-password field (ours-test; the value is not
   reproduced here). Two consequences for a server. The password crosses UDP in clear, so
   treat the link as no more private than the TCP login (which is only obfuscated, see
   [Encryption](encryption.md)). And for a guest the account argument alone
   cannot pick a TCP session: an implementer pairing by account and IP needs a further
   check. Our server also compares the join password with the password the TCP login
   carried (a keyed digest of it, never the text) and accepts a link only when exactly one
   logged-in game client matches all three (ours-test,
   `pygserver/pygserver/world3d/world3d.py`, `World3D.find_player`). That extra check is our
   choice, not something the notes report the original servers doing. What a real guest
   client puts in the password field, and whether it equals what the same client sent on
   TCP, we have not seen.
4. **Hold the accept.** The author's server does not answer the connect request until that
   account's TCP login has finished. The client repeats the request, so no state is lost. A
   client that gets no accept gives up after about 15 seconds and reports that the 3D
   connection could not be established. The community rebuild resends every 500 ms. Our
   server does the same: a connect request whose account has no matching TCP login gets no
   reply at all, and our own client therefore starts its UDP link only after the TCP login
   has finished (ours-test; this differs from the real client, which starts both together).
5. **Send `PLO_SERVERLISTCONNECTED` (190)** after the login. Without it the client's
   "Connecting..." window stays over the 3D view even at login step 6. The reference sends
   it at login (`server/src/player/PlayerClient.cpp:496-498`); see
   [packet structures](packet-structures.md).
6. **Answer every file request**, with the file or with `PLO_FILESENDFAILED` (30)
   (`server/src/player/Player.cpp:562`). Login step 6 waits for all of them. The 3D world
   causes many: shapes, textures, terrain files (see the session page).

If step 5 or 6 is missed, the UDP side still links and reaches the control object. The view
stays covered or the last step never comes.

## Packet framing

The framing is stock TGE 1.x `NetInterface`. All integers are little-endian. The first bit
of a datagram gives the kind:

- **1**: a data packet for an established connection (Torque's notify protocol: sequence
  numbers, acks, then events, ghost updates and the game section in a `BitStream`; see the
  [session page](3d-client-session.md)).
- **0**: an "info" packet. The first byte is the type:

| Type | Name | Direction | Body |
|---|---|---|---|
| `0x1A` | ConnectChallengeRequest | C→S | U32 connect sequence |
| `0x1C` | ConnectChallengeReject | S→C | the 3D clients do not handle it |
| `0x1E` | ConnectChallengeResponse | S→C | U32 sequence, 4 × U32 address digest |
| `0x20` | ConnectRequest | C→S | U32 sequence, 4 × U32 digest, string class name `GameConnection`, then the connect-request fields below |
| `0x22` | ConnectReject | S→C | U32 sequence, string reason |
| `0x24` | ConnectAccept | S→C | U32 sequence, the class table (3.153 and later), U32 protocol |
| `0x26` | Disconnect | both | U32 sequence, string reason |

Types below `0x17` go to the master-server and LAN query handler.

The **connect sequence** is chosen by the client and repeated in every info packet of the
link. The 5.12 lab run used `0x400`; a third-party server's session with a real 5.12 used 0
(capture), so it is not a constant. Its lowest bit is the "connect sequence bit" in every
data-packet header, which is how both sides drop stray packets of an older link.

Strings in info packets use Torque `writeString`: one flag bit (1 = Huffman coded with
Torque's fixed character-frequency tree, 0 = raw), a U8 length, then the codes or bytes.
After the type byte, an info packet is a bit stream, so the fields after the first string
are not byte-aligned. The notes' own bit-stream tool builds the tree from a frequency table
taken from the MIT-licensed Torque 3D source; the table is the same in every build.
Strings inside data packets carry one more flag; see the session page.

## Connect request

`NetConnection::writeConnectRequest` writes the net class group (U32, 0 = game) and the
class CRC for that group (U32). Then `GameConnection::writeConnectRequest` writes:

| Field | 3.04 | 3.153 | 4.04r2 | Mac "4.20r6" | 5.12 |
|---|---|---|---|---|---|
| game string | `Torque Game Engine Demo` | `Graal3D` | `Graal3D` | `Graal3D` | `Graal3D` |
| U32 current protocol | 9 | 19 | 19 | 21 | 24 |
| U32 minimum protocol | 9 | 19 | 19 | 21 | 24 |
| string join password | server password | not traced | account password | not traced | account password |
| U32 argc (≤ 16), then argc strings | script args | not traced | 2: account, nickname | not traced | 2: account, nickname |

The game string is `Graal3D` (seven ASCII characters; squirelworks' notes, `torque/wire-by-build.md`).

- The join password is the account password **in clear**. Torque adds no encryption.
- The class CRC is not computed. In 4.04r2 and 5.12 the CRC table is static data
  `{0xFFFFFFFF, 0, 0, 0}` that nothing writes to. Group 0 always sends `0xFFFFFFFF`.
- A real 5.12 request is 71 bytes. The nickname may be empty.

The 5.12 server-side reader rejects a request in these cases:

| Condition | Reason code |
|---|---|
| game string is not `Graal3D` | `CHR_GAME` |
| client current protocol < 24 | `CHR_PROTOCOL_LESS` |
| client minimum protocol > 24 | `CHR_PROTOCOL_GREATER` |
| argc > 16 | `CR_INVALID_ARGS` |

### Which build is protocol 21

The sources disagree about what the protocol-21 build is called. The number itself comes
from one static read of a Mac binary dated 2006-09-19.

- squirelworks' notes (`torque/network.md`, `torque/wire-by-build.md`) call it **4.20r6**,
  the Mac build of September 2006.
- The community guide (section 3) lists "4.20r6 (Mac)" as 21, and "4.20 Linux, 4.20r8
  (Windows)" as 24.
- The community rebuild's notes for its Torque layer (`net-torque/README.md`) say that build
  was recorded as 4.20r6 but is really the 4.11 Mac build, so 21 is a 4.11 Mac reading and
  no 4.20 build has a recorded number yet. The rebuild's own link code still maps every 4.20
  build to 21 (`link.cpp:67-71`), and its header comment repeats the 4.11 correction.
- The same notes' conformance expectations (a lab run, Windows 10) have 4.20r8 linking as
  protocol 24.

We do not settle it. Read "21" as "the 2006 Mac build"; do not read it as a statement
about 4.20r6 until a second source agrees. 4.20r8 and 5.00r7 are reported as protocol 24
(lab for 4.20r8; 5.00r7 was not run, its terrain strings match 5.12 by static read).

## Connect accept and the class table

In stock TGE the accept body is one U32, the server's protocol. From 3.153 on, the 3D
clients read a **class-name table** before that U32:

```
repeat while readFlag() == 1:
    U12     class type        (5.12: 0 = net object, 1 = net event)
    U12     server class id   (0..255)
    string  class name        (Huffman string, for example "NetStringEvent")
U32  protocol                 (must match the client's protocol exactly)
```

The client maps each server id to its own class with that name. Ghost and event class ids
on the wire are then the **server's** ids, sent in 12 bits. This replaces Torque's fixed
class numbering, which is why the class CRC no longer matters. A name the client does not
know maps to "unknown", and the payloads of such a class are skipped by their length prefix.

- 3.153 and 4.04r2 use three types: object, datablock and event.
- The Mac build and 5.12 use two types: object and event.
- 3.04 has no table (stock TGE).

An accept with an empty table (one 0 bit) and protocol 24 is enough to get a real 5.12
client to "Connection established". An accept in the stock layout, without the table bit,
is read one bit off. The client reads protocol 12 and silently rejects it.

The client accepts only its own protocol: exactly 24 for 5.12, 21 for the Mac build, 19 for
4.04r2 and 3.153, and 9 for 3.04. Any other value gives `CHR_PROTOCOL`.

### Networked classes in the Mac build and 5.12

| Type | Classes |
|---|---|
| object (0) | `Camera`, `DynamicGrass`, `DynamicGrassReplicator`, `DynamicShapeReplicator`, `GameObject`, `Sky`, `Sun`, `TerrainBlock`, `WaterBlock`, `fxSunLight`. The Mac build also has `SimpleNetObject` and `twSurfaceReference` |
| event (1) | `BigDataChunkEvent`, `BigDataStartEvent`, `ConnectionMessageEvent`, `GhostAlwaysObjectEvent`, `NetStringEvent`, `RemoteCommandEvent`, `RequestReloadEvent` (C→S), `TerrainChunkEvent`, `TerrainRequestUpdatesEvent` (C→S). The Mac build also has `SimpleMessageEvent` |

`BigDataStartEvent` and `BigDataChunkEvent` are additions that stock Torque does not have. They carry game text and
scripts over the Torque connection.

### Vectors from a real 5.12

From the author's lab run (connect sequence `0x400`, test-server digest `00 01 … 0f`).
Reproduced with credit to squirelworks' notes (`torque/udp-session.md`, section 3):

```
C->S 1a 00 04 00 00                           challenge request
S->C 1e 00 04 00 00 00 01 02 03 … 0e 0f       challenge response (sequence, 16-byte digest)
C->S 20 00 04 00 00 00 01 … 0f …              connect request, 71 bytes
S->C 24 00 04 00 00 30 00 00 00 00            accept: empty table, protocol 24
C->S 05 00 00 04 41 b8 00 …                   first data packet, sequence 1
```

The accept reads as: type, the U32 sequence, the table's end flag (0), then the U32
protocol 24 shifted up by one bit (24 × 2 = `0x30`), whose top bit spills into the last
byte. The full connect request (142 hex digits) and the 276-byte accept with all 19 class
names are in the notes; the accept is a good test for a server's string coder.

## Server handling of the handshake

The author's example server (one Python file in the notes' repository, not a real 5.12
server) does this:

- It answers `0x1A` with `0x1E` and a digest it can recompute from the sender's address. It
  ignores a connect request with a wrong digest.
- A repeated `0x20` with the same sequence gets the same accept again, because the first may
  have been lost. A new `0x20` from a linked address replaces the old link.
- It rejects with `CHR_GAME`, `CHR_PROTOCOL` and `CR_INVALID_ARGS` as in the table above, and
  drops data packets from an address with no link.
- The author's conformance cases require the server to survive junk datagrams and a flood of
  2,000 a second on the 3D port. They list no packet-level vector.

## Minimum for a server

To get a real 5.12 client connected and to login step 6:

1. List the server with the `3 ` prefix. Do the TCP login, send `PLO_SERVERLISTCONNECTED`
   and answer every file request.
2. Answer `0x1A` with `0x1E` (echo the sequence, send a digest you can check later). Once the
   TCP login for the same account and source IP is done, accept a `0x20` with group 0, CRC
   `0xFFFFFFFF`, `Graal3D` and protocol 24/24, and check the join password.
3. Reply `0x24` with the sequence, the class table (every class the server will send, by
   name), a 0 bit and protocol 24. For 4.04r2 use protocol 19 and the three-type table.
4. Wait for the client's first data packet, then run the
   [session](3d-client-session.md). Keep the TCP connection alive: if it closes, the client
   drops the 3D link.
