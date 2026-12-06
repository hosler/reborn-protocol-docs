# Reborn Protocol v2 - Packet Structure Reference

## Overview

This document describes the Reborn protocol packet structures. The description comes from
an analysis of the GServer-v2 codebase. Each packet structure includes primitive-level
details for implementations in different languages.

> **Prerequisites**: Before you use the packet structures, understand these subjects:
> - [Data Types](data-types.md) - G-type encoding (the +32 obsession)
> - [String Types](strings.md) - The three different string formats (yes, three)
> - [Encryption](encryption.md) - How packets are bundled and encrypted

## Protocol Architecture

### Packet Bundle Structure

The sender puts all packets in bundles that have this structure:

```
[UINT16: packet_size][PACKET_BUNDLE_DATA]
```

Where:
- `UINT16 packet_size`: Size of the bundle data in bytes, **big-endian** (high byte first).
  For GEN_5 the size includes the compression-type byte.
- `PACKET_BUNDLE_DATA`: Encrypted/compressed packet bundle

### Bundle Processing (GEN_5 Protocol)

For the ENCRYPT_GEN_5 protocol:

1. **Bundle Structure**: `[UINT8: compression_type][ENCRYPTED_COMPRESSED_DATA]`
2. **Compression Types**:
   - `0x02`: COMPRESS_UNCOMPRESSED (no compression)
   - `0x04`: COMPRESS_ZLIB (zlib compression)
   - `0x06`: COMPRESS_BZ2 (bzip2 compression)

3. **Processing Order** (the same in both directions):
   - Sending: Compress data → Encrypt → Send
   - Receiving: Decrypt → Decompress

4. **Encryption**: Partial packet encryption using XOR-based stream cipher
   - Uses iterator-based key generation
   - Encryption limit depends on compression type

### Individual Packet Structure

Newlines (`\n`) separate the packets in each bundle. Raw data packets are the exception:

```
[GCHAR: packet_id][PACKET_DATA]\n
```

The id byte is GCHAR-encoded (id + 32); the reference reads it with `readGUChar()`, which
subtracts 32 (`server/include/network/IPacketHandler.h:343`).

Special case for raw data:
```
[GCHAR: PLO_RAWDATA (100) or PLI_RAWDATA (50)][GINT3: data_length]\n
[RAW_DATA_BYTES]     // exactly data_length bytes, newlines included
```
The length is a GINT3 (3 bytes), not a UINT32. See
[Data Types: GINT3](data-types.md#gint-gint3-three-bytes-same-energy).

## Data Encoding Types

The wire-format details for G-types, coordinate packing, and property widths live in
[Data Types](data-types.md). This page describes packet layouts. If a field width matters,
use the information at the link.

## Client-to-Server Packets (PLI_*)

### PLI_LEVELWARP (0) - Level Warp Request
**Trigger**: Player moves to a different level
```
[GCHAR: x]           // X coordinate (in half-tiles)
[GCHAR: y]           // Y coordinate (in half-tiles)
[STRING: level_name] // Target level name (reads to end of packet)
```

**GServer Implementation Notes** (`PlayerClient::msgPLI_LEVELWARP`,
`server/src/player/packets/PlayerClientPackets.cpp:52-114`):
- Coordinates are read as `pPacket.readGChar() * 8` into a local pixel position
  (`:58`). At 16 pixels per tile that makes each unit a half-tile. The handler has
  no permission check.
- Level name uses `pPacket.readString("")` which reads to end of packet
- **Refused when an NPC server runs.** If the server has an NPC server and the
  `clientsidelinks` option is false, the handler replies `PLO_WARPFAILED (15)` with the
  requested name and does nothing else (`:64-68`; upstream `f98c1d55`). The option's own
  comment says that true also means the server accepts client requests to change level
  (`bin/servers/default/config/serveroptions.txt:327-329`); the stock file sets it false, and
  the setting defaults to false when absent (`server/include/Server.h:154`). Otherwise the
  handler warps as below.
- If the warp fails, the handler warps the player back to its current level at its current
  position (`:99-104`). If that also fails, it warps to the configured unstick level and
  tile (`:105-111`). Besides the refusal above, the calls the handler makes send
  `PLO_WARPFAILED` too: `warp(string)` sends it when the level cannot be loaded
  (`PlayerClient.cpp:1225`, `:1251`), and `enterLevel` sends it, with `level->levelName`,
  when the level data cannot be sent (`PlayerClient.cpp:1338`, `:1350`, `:1365`).
- A client level warp that sends no cache time always gets the board: `sendStaticLevelData`
  no longer substitutes the level's own modification time when the cache time is absent
  (`PlayerClient.cpp:1483-1490`; upstream `f98c1d55`).

**Variant**: PLI_LEVELWARPMOD (30) - includes modification time:
```
[GUINT5: mod_time]   // Level modification timestamp
[GCHAR: x]           // X coordinate (in half-tiles)
[GCHAR: y]           // Y coordinate (in half-tiles)
[STRING: level_name] // Reads to end of packet
```

### PLI_BOARDMODIFY (1) - Tile Modification
**Trigger**: Player destroys/places tiles (e.g., cutting bushes)
```
[GUCHAR: start_x]    // Starting X coordinate (0-63)
[GUCHAR: start_y]    // Starting Y coordinate (0-63)
[GUCHAR: width]      // Width of modification area
[GUCHAR: height]     // Height of modification area
[GSHORT: tile]...    // width*height tiles, one GSHORT each (row-major)
```
**Source**: `PlayerClient::msgPLI_BOARDMODIFY` (`PlayerClientPackets.cpp:116-141`) reads
`x/y/w/h` via `readGUChar()` ×4, then the level applies the tiles (`Level::alterBoard`,
`server/src/level/Level.cpp:1627`, `tileData.readGShort()` per tile at `:1756`). The
data is **not** a raw opaque string. Each tile is a proper GSHORT. The server does **not
echo it to the sender**. See
[GServer Behavior: PLI_BOARDMODIFY Is Not Echoed](gserver-behavior.md#pli_boardmodify-is-not-echoed-to-the-sender).

One exception: when the `clientsidepushpull` option is on (default true, `server/include/Server.h:133`) and the change is a 4x4 push-pull
stone, `Level::alterBoard` rejects it and sends a `PLO_BOARDMODIFY` for the same area
back to the sender (`Level.cpp:1677-1681`).

One 2.05 capture, reported in squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference: when a bomb destroyed bushes, the other player on the level (not the
bomb's owner) sent one `PLI_BOARDMODIFY` per destroyed 2×2 patch, eight in one frame.

### PLI_PLAYERPROPS (2) - Player Property Update
**Trigger**: Player properties change (movement, appearance, stats, etc.)
```
[PROPERTY_DATA...]   // Variable-length property data
```

Property format:
```
[GUCHAR: prop_id][PROP_SPECIFIC_DATA]
```

### PLI_NPCPROPS (3) - NPC Property Update
**Trigger**: Client updates NPC properties (when no NPC-Server)
```
[GINT3: npc_id]      // NPC identifier
[STRING: prop_data]  // NPC property data
```

### PLI_BOMBADD (4) - Place Bomb
**Trigger**: Player places a bomb
```
[GUCHAR: tile_x]           // X position (in half-tiles)
[GUCHAR: tile_y]           // Y position (in half-tiles)
[GUCHAR: player_power]     // Player ID (upper 6 bits) + Power (lower 2 bits); clients send `power | 8` for their own bomb (see below)
[GUCHAR: time_to_explode]  // Timer in 0.05s increments; remaining time = (value + 1) * 50 ms
```
**Source**: `PlayerClient::msgPLI_BOMBADD` (`PlayerClientPackets.cpp:222-249`). The reference
computes `(readGUChar() * 50ms) + 50ms`. Its comment says a bomb takes 3 seconds, but the
client has already counted down to 2.75 s when it sends the packet
(`PlayerClientPackets.cpp:229-232`). So a value of 55 means 2.8 s remaining. The reference
defines no default value.

**What the original clients write in the third byte** (reported in squirelworks' client-analysis notes, `protocol/packet-layouts.md`, board-change-on-the-wire section; not verified against the reference). The 2.05 client does not write a
player id there. It writes `power + 8`, where bit 3 (value 8) marks the bomb as the
sender's own. A receiver takes the power as `v & 7` and bit 3 as "mine". The reference
decodes the same byte as `(player << 2) | power` but ignores the player bits: it relays the
body unchanged and uses the sender's own id, and with an NPC-server it keeps only
`power & 3` (`PlayerClientPackets.cpp:224-244`). A captured 2.05 bomb carried x 78, y 28,
power byte 9 (power 1 plus the owner flag) and fuse 55. The decompiled reference client
agrees on the mechanism (`Preagonal/FourPlay/quattroplay/src/TClient.cpp:1677`, `:3565-3571`).

### PLI_BOMBDEL (5) - Remove Bomb
**Trigger**: Bomb explodes or is removed
```
[GUCHAR: tile_x]     // X position (in half-tiles)
[GUCHAR: tile_y]     // Y position (in half-tiles)
```

### PLI_TOALL (6) - Chat Message
**Trigger**: Player sends public chat
```
[GUCHAR: message_len] // Length of the message
[STRING: message]     // Chat message text
```
**Source**: `Player::msgPLI_TOALL` (`server/src/player/Player.cpp:1817-1843`). The server
ignores the packet when the sender is jailed. **Reference quirk**: the server does not use
`message_len` as a length. `Player.cpp:1823` calls `readString(readGUChar())`; the unsigned
char becomes a `CString` holding its decimal text (gs2lib `CString.cpp:133-138`), and
`readString(const CString&)` (gs2lib `CString.cpp:272-291`) treats that text as a delimiter.
The server therefore reads the rest of the packet and cuts it at the first occurrence of the
length's decimal digits (a 5-character message loses everything from its first `5`; a message
that starts with those digits becomes empty). A client that sends the length byte plus the
text still works for any message that does not contain those digits. It relays
`PLO_TOALL >> short id >> char len << message` to every other player that does not have the
`PLFLAG_NOTOALL` flag set.

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/chat-pm-rc.md`; not verified against the reference): the 2.05 client sends `PLI_TOALL` only when the chat-bar text, lower-cased
and trimmed, starts with `toall:`. It sends the text after that prefix, trimmed, at most 200
bytes. All other chat-bar text goes out as the `CURCHAT` player prop instead. 5.00r7 also
sends `PLI_TOALL (6)` for chat-bar `toall` commands.

### PLI_HORSEADD (7) - Add Horse
**Trigger**: Player places/spawns a horse
```
[GUCHAR: tile_x]     // X position (in half-tiles)
[GUCHAR: tile_y]     // Y position (in half-tiles)
[GUCHAR: dir_bush]   // Direction (2 bits) + Bush count (6 bits)
[STRING: image]      // Horse image filename
```

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): sent from 1.33 on; the New World beta clients do not send it. The third
byte is `dir + 4 × bushes` (direction in the low 2 bits), and the image name runs to the end
of the message with no length prefix.

### PLI_HORSEDEL (8) - Remove Horse
**Trigger**: Horse is removed/destroyed
```
[GUCHAR: tile_x]     // X position (in half-tiles)
[GUCHAR: tile_y]     // Y position (in half-tiles)
```

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): sent from 1.33 on, not by the New World betas. The reference server re-emits it
as `PLO_HORSEDEL (18)` (`PlayerClientPackets.cpp:286`).

### PLI_ARROWADD (9) - Shoot Arrow
**Trigger**: Player fires an arrow
```
[GUCHAR: tile_x]     // X position (in half-tiles)
[GUCHAR: tile_y]     // Y position (in half-tiles)
[GUCHAR: flags]      // Direction (2 bits) + Reflect (1 bit) + From Player (1 bit)
[GUCHAR: sprite]     // Arrow sprite/type
[GCHAR: power]       // Arrow power/damage (read with `readGChar`, `PlayerClientPackets.cpp:300`)
```

**What the original clients write** (1.33 and later; read from 2.05; squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): `flags` is `dir & 3`,
+4 to first remove a matching shot, +8 when the shot is the sender's own. The last byte (the
`power` field above) is, per squirelworks, the projectile type, 0 arrow, 1 fireball, 2
fireblast, 3 nuke (reported). The original client sends it as **`value + 33`**, not the usual
`+ 32` bias; the v6 engine confirms the `- 33` on receipt
(`Preagonal/FourPlay/quattroplay/src/TClient.cpp:5416-5427`). The reference reads it with the
usual bias (`server/src/player/packets/PlayerClientPackets.cpp:300`).

### PLI_FIRESPY (10) - Fire Spy
**Trigger**: Player uses fire spy weapon
```
[GUCHAR: (length << 3) | power]  // length = bits 3-7, power = low 3 bits
```
**Source**: `msgPLI_FIRESPY` (`PlayerClientPackets.cpp:321-337`). The relayed
`PLO_FIRESPY (20)` is `[GSHORT owner_id][GUCHAR: (length << 3) | power]`. It uses the same
byte after the sender player ID.

### PLI_THROWCARRIED (11) - Throw Carried Object
**Trigger**: Player throws carried item/NPC
```
// No additional data
```

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): sent from 1.21; the New World beta clients do not send it.

### PLI_ITEMADD (12) - Drop Item
**Trigger**: Player drops an item
```
[GUCHAR: tile_x]     // X position (in half-tiles)
[GUCHAR: tile_y]     // Y position (in half-tiles)
[GUCHAR: item_id]    // NUMERIC LevelItemType id (0-24) — see PLO_ITEMADD table
```

### PLI_ITEMDEL (13) - Remove Item
**Trigger**: Item is destroyed (not picked up)
```
[GUCHAR: tile_x]     // X position (in half-tiles)
[GUCHAR: tile_y]     // Y position (in half-tiles)
```

### PLI_ITEMTAKE (32) - Pick Up Item
**Trigger**: Player picks up an item
```
[GUCHAR: tile_x]     // X position (in half-tiles)
[GUCHAR: tile_y]     // Y position (in half-tiles)
```

### PLI_CLAIMPKER (14) - Claim Player Kill
**Trigger**: Player dies and killer claims the kill
```
[GUSHORT: killer_id] // Player ID of the killer
```

**Source**: `PlayerClient::msgPLI_CLAIMPKER` (`server/src/player/packets/PlayerClientPackets.cpp:412-509`)
ignores the claim when the killer is not on the server or is the sender
(`PlayerClientPackets.cpp:417-418`); it does not check that the sender is dead. In a
sparring zone it only updates ratings. Otherwise, in this order
(`PlayerClientPackets.cpp:468-505`):
1. It sets the killer's `playerkiller` variable and adds one to the killer's kills.
2. With an NPC-Server, it queues the GS1 `playerkilled` event for the control NPC
   (`PlayerClientPackets.cpp:477-478`). The event is not sent to clients or run inline. Its
   first argument is the placeholder `empty`; `#p(0)` is the victim's account name and
   `#p(1)` the killer's (`server/src/scripting/gs1/GS1MessageCodes.cpp:603`,
   `server/src/scripting/gs1/GS1Flags.cpp:52-71`). Level NPCs and weapons never receive it.
3. With `apsystem` on, the killer's AP drops when the killer's AP is above 0 and the
   victim's is above 19: `diff = ((killerAp / 20) + 1) * (victimAp / 20)`, and
   `killerAp = max(killerAp - diff, 0)` (`PlayerClientPackets.cpp:482-496`). The killer's AP
   timer is then set from `aptime[apidx]`, with `apidx = killerAp / 20` and index 5 when the
   new AP is 99 (`PlayerClientPackets.cpp:500-503`; see `APCOUNTER` for the bands).
   `ALIGNMENT` is sent to the killer.

**Reported client behaviour** (squirelworks' client-analysis notes, `manual/02-protocol/04-pli.md`,
client checks section; not verified against the reference): `PLI_CLAIMPKER (14)` was first sent by the 1.3 test build.

### PLI_BADDYPROPS (15) - Baddy Property Update
**Trigger**: Client updates baddy properties (intended to come from the level leader)
```
[GUCHAR: baddy_id]   // Baddy identifier (0-255)
[STRING: prop_data]  // Baddy property data
```
The server does not check that the sender is the leader. It needs only a level with
players, applies the properties, and relays them to every player in the level part except
the leader, which is the first player in the level's list (`msgPLI_BADDYPROPS`,
`PlayerClientPackets.cpp:512-539`).

### PLI_BADDYHURT (16) - Hurt Baddy
**Trigger**: Baddy takes damage
```
[GUCHAR: baddy_id]   // Baddy identifier
[GCHAR: hurt_dx]     // Knockback X (midpoint 64)
[GCHAR: hurt_dy]     // Knockback Y (midpoint 64)
[GUCHAR: damage]     // Damage amount, in half hearts
```
**Source**: `msgPLI_BADDYHURT` (`PlayerClientPackets.cpp:541-559`). The four fields are
documented only in a comment. The server does not parse them. It forwards the raw bytes as
`PLO_BADDYHURT` to the level leader only, and ignores the packet when there is no leader.

**What the original clients write** (reported, not verified against the reference): the
knockback bytes are `(dx + 4) × 16` and `(dy + 4) × 16`, the same form as `PLI_HURTPLAYER`;
the "midpoint 64" is that encoding for `dx = 0`. The unit of `dx` and `dy` is not stated in
the notes. Sent from 1.21; the New World betas do not send it (squirelworks' client-analysis
notes, `protocol/packet-layouts.md`).

### PLI_BADDYADD (17) - Add Baddy
**Trigger**: Player spawns a baddy
```
[GUCHAR: tile_x]     // X position (in half-tiles)
[GUCHAR: tile_y]     // Y position (in half-tiles)
[GUCHAR: baddy_type] // Baddy type (0-9)
[GUCHAR: power]      // Baddy power/health (capped at 12)
[STRING: image]      // Baddy image filename
```

**Original clients** (reported, not verified against the reference): sent from 1.21, not by
the New World betas. The image runs to the end of the packet. The server answers with
`PLO_BADDYPROPS (2)` (squirelworks' client-analysis notes, `protocol/packet-layouts.md`).

### PLI_FLAGSET (18) - Set Flag/Variable
**Trigger**: Player/script sets a client or server flag
```
[STRING: flag_data]  // Format: "flag_name=value" or "flag_name"
```

The reference server turns `name=` with an empty value into a delete (`PlayerClientPackets.cpp:606-611`).

**Reported client behaviour** (1.21 and later; read from the 2.05 sender; squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference):
- The body is the whole rest of the message, `name` or `name=value`. There is no length prefix.
- A flag whose name starts with `local.` is never sent. Those stay on the client.

### PLI_FLAGDEL (19) - Delete Flag/Variable
**Trigger**: Player/script deletes a flag
```
[STRING: flag_name]  // Flag name to delete
```

**Reported client behaviour** (1.21 and later; squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): the body is the rest of the message, the flag name
only (the reference server also accepts `name=value`; it then deletes only a flag holding a string value, `server/src/player/packets/PlayerClientPackets.cpp:703-737`). `local.` flags are never sent, as with `PLI_FLAGSET`.

### PLI_OPENCHEST (20) - Open Chest
**Trigger**: Player opens a treasure chest
```
[GCHAR: tile_x]      // X coordinate in tiles
[GCHAR: tile_y]      // Y coordinate in tiles
```

**Original clients** (reported, not verified against the reference): sent from 1.21; the New
World beta clients do not send it. The server replies with `PLO_LEVELCHEST` in the 3-byte
opened form (the reference sends this form in reply to `PLI_OPENCHEST`,
`server/src/player/packets/PlayerClientPackets.cpp:747-766`; squirelworks' client-analysis
notes, `protocol/packet-layouts.md`).

### PLI_PUTNPC (21) - Place NPC
**Trigger**: Player places an NPC (when putnpc enabled)
```
[GCHAR: image_len]   // Length of image string
[STRING: image]      // NPC image filename
[GCHAR: code_len]    // Length of code string  
[STRING: code_file]  // NPC script filename
[GUCHAR: tile_x]     // X position (in half-tiles)
[GUCHAR: tile_y]     // Y position (in half-tiles)
```
A `GUCHAR` holds 0 to 223, so the largest position is 111.5 tiles. On a gmap the server
reads the position as a **whole-map** tile position and picks the cell from it
(`PlayerClientPackets.cpp:771-797`, `Server.cpp:1514-1522`). The reference client has no sender for this packet. See
[GMAP](gmap.md#position-frames-sent-by-the-client).

### PLI_NPCDEL (22) - Delete NPC
**Trigger**: Player deletes an NPC
```
[GINT3: npc_id]      // NPC identifier to delete
```

**Reported client behaviour** (1.21 and later; squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): the 2.05 client sends it only for NPCs with id > 0.
When the NPC is one of the player's weapons it sends `PLI_NPCWEAPONDEL (29)` with the weapon
name instead. The reference server ignores the packet when it has an NPC-server (`PlayerClientPackets.cpp:803`).

### PLI_WANTFILE (23) - Request File
**Trigger**: Client needs a file (image, level, etc.)
```
[STRING: filename]   // Requested file path
```

**Reported client behaviour** (1.21 and later; squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): the file name is the rest of the packet, no length
prefix. At login 2.22 sends `PLI_UPDATEFILE (34)` for the default images (sword, shield,
body, bomb) and then 23 for the rest. The reference reads the name the same way and adds
`.gif` for clients below 2.1 when the name has no extension
(`server/src/player/packets/PlayerClientPackets.cpp:818-823`).

### PLI_SHOWIMGPLAYER (24) - Show Image
**Trigger**: Player displays an image to others
```
[IMAGE_DATA...]      // Image display data; the server does not parse it
```
**Source**: `msgPLI_SHOWIMGPLAYER` (`PlayerClientPackets.cpp:831-835`) relays
`PLO_SHOWIMGPLAYER (32) >> short player_id << body` to nearby players, excluding the
sender. The reference enum name is `PLI_SHOWIMGPLAYER` (gs2lib `IEnums.h:56`).

**What the body is.** squirelworks reports that in the original clients (2.05 to 2.31) this is
the list of images the sender's weapon scripts show (`showimg` and the `changeimg*` commands),
sent as changes against the list sent last (squirelworks' client-analysis notes,
`client-internals/decomp-findings-2026-10-25-g/01-id24-image-list.md`; `client-internals/id24-205.md`).
This is not verified against the reference. The record format below matches the reference's
`PLO_SHOWIMGNPC` layout (gs2lib `IEnums.h:287`) and the v6 engine's parser
(`Preagonal/FourPlay/quattroplay/src/TServerPlayer.cpp:769-946`):

- A record starts with `0x2A + index` (index 0 to 199). Tag bytes `0x20 + tag` follow, each
  with its data. A byte of `0x2A` or more starts the next record. An unknown tag skips one
  data byte; a tag with no data ends the text.
- Tags: 0 name (`GCHAR` length + bytes; empty removes the image), 1 x, 2 y, 3 layer − 1,
  4 visible part (`0x20` whole image, or `0x21` + left and top as two 7-bit bytes each, then
  width and height), 5 red, green, blue and alpha (a value over 200 in the 2.x clients,
  reported; the reference server writes the same scale, each channel clamped to 0..1 and
  multiplied by 200, `server/src/object/ShowImg.cpp:238-242`; the v6 engine divides by 255),
  6 zoom (value over 10; the reference server writes zoom times 10, `ShowImg.cpp:245-248`), 7 draw order −
  0x52, 8 mode (squirelworks' client-analysis notes, `client-internals/decomp-findings-2026-10-25-g/image-text-format.tsv`). 2.05 sends tags 0 to 6 only (reported).
- A leading `0x29` (`GCHAR` 9) marks a **full** list: the receiver then removes every image
  of that player the text did not name. With no images the full list is the marker alone,
  which is the single byte every captured client sent (reported).
- A full list goes out when a countdown wraps: every 61st call in 2.05, every 102 ticks in
  2.17.1 to 2.31 (reported). That fits the ~5.1 s period seen on the wire. An empty text is not sent.
- 2.05 sends a UDP copy when it can and the TCP copy only when UDP does not reach every
  player in the level; 2.31 always sends the TCP copy (reported). The reference has no UDP path.

### PLI_HURTPLAYER (26) - Hurt Player
**Trigger**: Player damages another player
```
[GUSHORT: victim_id] // Target player ID
[GCHAR: hurt_dx]     // Knockback X direction
[GCHAR: hurt_dy]     // Knockback Y direction  
[GUCHAR: power]      // Damage amount
[GINT3: npc_id]      // NPC ID (if NPC caused damage)
```

**Reported client behaviour** (1.21 and later; squirelworks' client-analysis notes, `protocol/packet-layouts.md`, combat-and-objects section; not verified against the reference): the knockback bytes are written as `(dx + 4) × 16` and
`(dy + 4) × 16`, so −4 to 4 tiles in 1/16 steps, and the optional `GINT3` is present only when
an NPC dealt the hit. The v6 engine decodes the bytes the same way and reads the NPC id only
when the packet is long enough (`Preagonal/FourPlay/quattroplay/src/TClient.cpp:5298-5318`).

### PLI_EXPLOSION (27) - Create Explosion
**Trigger**: Player creates an explosion effect
```
[GUCHAR: radius]     // Explosion radius
[GUCHAR: tile_x]     // X position (in half-tiles)
[GUCHAR: tile_y]     // Y position (in half-tiles)
[GUCHAR: power]      // Explosion power
```

**Reported client behaviour** (1.31 and later; squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): `power` is written with the same owner bit as
`PLI_BOMBADD`, power + 8 when the explosion is the sender's (the decompiled reference client does the same, `Preagonal/FourPlay/quattroplay/src/TClient.cpp:1409`).

### PLI_PRIVATEMESSAGE (28) - Private Message
**Trigger**: Player sends PM to other players
```
[GUSHORT: player_count]        // Number of recipients
[GUSHORT: player_id]...        // Player IDs (repeated player_count times)
[STRING: message]              // Message text
```

**Reported client behaviour** (1.28 beta 2 and later; squirelworks' client-analysis notes, `protocol/chat-pm-rc.md`; not verified against the reference): the message after the id list is gtokenized
text, to the end of the packet.

The reference server blocks a jailed non-staff player from PMing a non-staff player and answers with a "From jail you can only send PMs to admins (RCs)" message (`server/src/player/Player.cpp:1901-1906`).

### PLI_NPCWEAPONDEL (29) - Delete NPC Weapon
**Trigger**: Player removes weapon from inventory
```
[STRING: weapon_name] // Weapon name to remove
```

**Reported client behaviour** (1.28 beta 2 and later; squirelworks' client-analysis notes, `protocol/packet-layouts.md`, weapons section; not verified against the reference): when a script destroys an NPC that is one of
the player's weapons, the 2.05 client sends this id with the weapon name instead of
`PLI_NPCDEL (22)`.

### PLI_PACKETCOUNT (31) - Packet Count Check
**Trigger**: Client reports how many packets it has sent
```
[GUSHORT: count]     // Packets the client counts as sent
```
**Source**: `Player::msgPLI_PACKETCOUNT` (`server/src/player/Player.cpp:1916-1924`) logs a
warning when `count` differs from the server's own packet counter, or when that counter
is above 10000. It then resets the counter to 0. It sends nothing back.

**Reported client behaviour** (squirelworks' client-analysis notes, `client-internals/version-profiles/v133-v139.toml`; `protocol/packet-ids.md`; not verified against the reference): only 1.33 to 1.39 have a send site for it; 2.05 and later do not send it,
so the reference's check never runs for them.

### PLI_WEAPONADD (33) - Add Weapon
**Trigger**: Player gains a weapon
```
[GUCHAR: weapon_type] // 0 = default weapon, >0 = NPC weapon
// If type == 0:
[GCHAR: item_id]      // Default weapon item ID
// If type > 0:
[GINT3: npc_id]       // Source NPC ID
```

**Reported client behaviour** (1.38 and later; squirelworks' client-analysis notes, `protocol/packet-layouts.md`, weapons section; not verified against the reference): the 2.05 client only ever sends type 0, a built-in
weapon by item index. Any nonzero type (the layout's NPC form; the reference reads a `GINT3` NPC id, `PlayerClientPackets.cpp:919-922`) is not sent
by that build.

### PLI_UPDATEFILE (34) - File Update Check
**Trigger**: Client checks if local file is current
```
[GUINT5: mod_time]   // Local file modification time
[STRING: filename]   // File to check
```

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; `protocol/v5x-clients.md`; not verified against the reference): `PLI_UPDATEFILE (34)` is first sent by 1.42 (NewMain). 5.00r7's update-package downloader also
uses 34 (with a modification time) and `PLI_VERIFYWANTSEND (47)`. The reference also adds `.gif`
to a name with no extension for clients below 2.1
(`server/src/player/packets/PlayerClientPackets.cpp:973-976`).

### PLI_ADJACENTLEVEL (35) - Request Adjacent Level
**Trigger**: Client requests neighboring level data
```
[GUINT5: mod_time]   // Level modification time
[STRING: level_name] // Adjacent level name
```

**Reported client behaviour** (2.01 and later; squirelworks' client-analysis notes, `protocol/packet-layouts.md`, level-navigation section; not verified against the reference): `mod_time` is all zeros when the client has no cached
copy of the level. The server answers by sending that level's static data for preloading: the sub-level if the name is a segment of the player's current gmap, otherwise the cached level data
(`msgPLI_ADJACENTLEVEL`, `PlayerClientPackets.cpp:1011-1041`). It no longer follows the data
with `PLO_SETACTIVELEVEL` (156), for either case (upstream `042b7c8f`), and it records the
level as seen (`cacheStaticLevelAsSeen`, `PlayerClient.cpp:1794`, upstream `3f11bb8c`), so a
later warp into that level with a matching cache time sends no board.

### PLI_HITOBJECTS (36) - Hit Objects
**Trigger**: Player's weapon hits objects/NPCs
```
[GCHAR: power]       // Hit power/damage (in half-increments)
[GCHAR: tile_x]      // X position (in half-tiles)
[GCHAR: tile_y]      // Y position (in half-tiles)
[GINT3: npc_id]      // NPC ID (optional, if hit came from NPC)
```

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): sent from 2.01; no call site was matched in 2.22 or 2.31. The power byte
is the power doubled, as in the server's half-heart units.
The reference reads the power with `readGChar` and subtracts `power * 2` half-hearts from an NPC
(`server/src/player/packets/PlayerClientPackets.cpp:1046`, `:1066`), that is, it treats the
byte as hearts, while the client byte is in half-hearts.

### PLI_LANGUAGE (37) - Set Language
**Trigger**: Player changes language setting
```
[STRING: language]   // Language code (e.g., "English")
```

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-ids.md`; `protocol/v6x-clients.md`; not verified against the reference): first sent by 2.02 rev2. 2.17 to 2.31 send it first after login
(`English` seen, reported), followed by `PLI_TAMPERCHECK (39)`; 6.01r1 and 6.03r7 send it right after
login with no 39.

### PLI_TRIGGERACTION (38) - Trigger Action
**Trigger**: Player activates a trigger/sign action
```
[GINT3: npc_id]      // Associated NPC ID
[GUCHAR: tile_x]     // X position (in half-tiles)
[GUCHAR: tile_y]     // Y position (in half-tiles)
[STRING: action_data] // Comma-separated action parameters
```

Reported (squirelworks' client-analysis notes, `protocol/plo-156-setactivelevel-231.md`; static read
of the 2.31 client, not verified against the reference): a 2.31 client started from a launch link
that carries text after the server name sends one `PLI_TRIGGERACTION` with NPC id 0, x 0, y 0 and
the action `serverstartparams,<text>` after the first `PLO_SETACTIVELEVEL (156)` of the session.
See [PLO_SETACTIVELEVEL](#plo_setactivelevel-156---set-active-level). A reference server hands it
to the same action path as any other trigger action.

**Delivery rule** (read from source, not run). In order:
1. The action name (`actions[0]`) is trimmed and lower-cased (`server/src/player/packets/PlayerClientPackets.cpp:1091-1092`).
2. The built-in `gr.*` hacks run (some return early), then the trigger dispatcher
   (`:1322`). It matches the whole name. `serverside,<weapon>,...` raises the trigger-action
   event on that weapon's server-side script, and `servernpc,<name>,...` on the NPC found by
   name; both return true even when the target is missing, and both return false (not
   handled) when no NPC server runs (`server/src/TriggerCommandHandlers.cpp:30-60`, events at
   `:40` and `:56`).
3. A name the dispatcher did not handle that starts with `server`, with an NPC server running,
   becomes a `TRIGGERACTION` event on the control NPC (`PlayerClientPackets.cpp:1323-1329`).
4. Consume versus relay: with an NPC server every such action is consumed (steps 2 and 3
   never relay). Otherwise, and for every other name, the packet is relayed to the other
   players in the cell when `sendplayertriggers` is on, and with an NPC server it also
   becomes an event on the level NPCs at the position (`:1331-1338`).

A script's own `triggeraction` is a separate path and is never consumed: `clientside` goes to
the nearest player source, anything else is broadcast with `Server::sendTriggerAction` to the
level (`server/src/scripting/gs1/GS1Commands.cpp:3677-3689`, `server/src/Server.cpp:2024-2032`).

### PLI_TAMPERCHECK (39) - Memory Hash Report
**Trigger**: Client reports hashes of parts of its own memory
```
[GINT5: memory_hash1]  // layout from the gs2lib IEnums.h:71 comment
[GINT5: memory_hash2]  // (the real clients send 10 raw bytes, constant per build; see below)
```
**Source**: gs2lib `IEnums.h:71` names it `PLI_TAMPERCHECK` and gives the layout in a
comment. The server handler reads the packet as one string and discards it
(`msgPLI_TAMPERCHECK`, `PlayerClientPackets.cpp:1347-1351`). It is not a map request.

**What the real clients send** (reported by squirelworks from captures, not verified against the reference; squirelworks' client-analysis notes, `version-profiles/tampercheck-values.tsv`). Only 2.17, 2.22 and 2.31 send it; 3.04, 3.153 and 6.x do not.
It is 10 raw bytes, a constant per build, identical across logins, accounts and login keys:

| Client | Bytes |
|---|---|
| 2.17 | `2a 7b ad 19 5e 23 12 43 d8 2c` |
| 2.22 | `25 0e 4d 0f 96 2b 03 ed e6 31` |
| 2.31 | `29 16 55 b7 60 2e 87 c9 eb 82` |

**Field encoding (reported).** The same notes (`client-internals/decomp-findings-2026-10-24-b/01-tamper-check-id39.md`, static read of 2.17.1, 2.22 and 2.31, with six lab captures reproduced offline; not verified against the reference) say the ten bytes are two 32-bit words, each written as five bytes in a form that is **not** the `GINT5` of the `IEnums.h` comment and is not masked: byte 1 = `((v >> 28) & 0x0F) + 32`, bytes 2 to 4 = `((v >> n) + 32) & 0xFF` for `n` = 21, 14 and 7, byte 5 = `(v & 0x7F) + 32`. Bytes 2 to 4 can therefore fall below 0x20 or above 0x7F. The three byte strings in the table above do decode to the words the notes give (2.17: `ab637cbe` and `3e48dc0c`; 2.22: `5dcb77f6` and `bc736311`; 2.31: `9ecd4bc0` and `ecea65e2`) under that rule (checked when this page was written). The notes also say each word is a reflected CRC-32 chained over ranges of the client's own memory image, which is why it is constant per build; that part is their static read only and was not re-derived. The reference server reads the whole body as one string and discards it, so the encoding does not matter to it.

It is sent right after `PLI_LANGUAGE (37)` at login. 2.17 sends it once. 2.22 sends it again on
every gmap edge crossing and after every client-initiated level-link request, but not after
a server-side warp. 2.31 sends it again about every 3.2 s (reported; squirelworks' client-analysis notes, `protocol/packet-ids.md`; `protocol/lab-checks-2026-10-24.md`). Whether a server
could reject a different value is untested, since the reference discards it.

### PLI_SHOOT (40) - Shoot Projectile (v1)
**Trigger**: Player fires a projectile
```
[GINT3: shooter]     // Always 0 from the GS2 `shoot` path; the server ignores it
[GCHAR: x]           // Half-tiles, level-local (server: readGChar() * 8 pixels), signed
[GCHAR: y]           // Half-tiles, level-local, signed
[GCHAR: z]           // Whole tiles + 50 (server: 16 * (readGChar() - 50) pixels), signed
[GUCHAR: angle]      // 0-220 maps to 0-2π (step 2π/220)
[GUCHAR: z_angle]    // 0-220 maps to -π/2..π/2 (step π/220)
[GUCHAR: power]      // 1/44 tile per 0.05 s step; 220 = 5 tiles per step
[GCHAR: gani_len]    // Length of GANI string
[STRING: gani]       // GANI name, optionally ",aniparams"
[GUCHAR: param_len]  // Length of shoot parameters
[STRING: shoot_params] // Shoot parameters
```
**Source**: `PlayerClient::msgPLI_SHOOT`
(`GServer-v2/server/src/player/packets/PlayerClientPackets.cpp:1353-1397` at origin/beta4). The server
comments give the angle as "0 to 2*pi = 0-220" and the power as "44 parts of a tile, up
to 5 whole tiles (220)". An earlier revision of this page gave x/y as pixels/16, the
angle as 0-π, and the power as pixels. Those units are wrong.

`readGChar()` returns a signed `char` (`byte - 32`, gs2lib `CString.cpp:1611-1616`), so a
wire byte below 32 reads as a negative x or y (in units of 8 px) and the z is `16 * (value - 50)`
with no lower bound. Power 0 forces the relayed gravity to 0 (`:1377-1378`).

The z_angle range is conflicting in the server source. The comment at
`PlayerClientPackets.cpp:1372` says "-pi to pi", but `Server.cpp:2543,2551` clamps to ±π/2
with 110 as the centre, and `LevelShoot.h:20` agrees. This page uses ±π/2.

The body carries no gravity field. The server takes the relayed gravity from the script
variable `gravity` (tiles, default 2.0; `PlayerClientPackets.cpp:1374`) and forces it to 0
when `power` is 0 (`:1377-1378`). The `PLO_SHOOT (175)` relay has no gravity field at all;
only the `PLO_SHOOT2 (191)` relay carries it, as the 2-byte value described under
[Shoot gravity units](#shoot-gravity-units).

### PLI_SHOOT2 (48) - Shoot Projectile (v2)
**Trigger**: Player fires a projectile (5.12 and later clients; see the sender note below)

Upstream 85cb534c changed this reader from plain pixels and a one-byte gravity to the
X2-style pixel form and a 2-byte gravity, the same shape the clients use. The layout
GServer-v2 reads (`msgPLI_SHOOT2`, `PlayerClientPackets.cpp:1399-1446` at origin/beta4) is:

```
[GUSHORT: x]         // X2 pixel form: magnitude = value >> 1 pixels, bit 0 = sign; level-local
[GUSHORT: y]         // same form
[GUSHORT: z]         // same form
[GUCHAR: map_x]      // Gmap level column (raw byte - 32)
[GUCHAR: map_y]      // Gmap level row
[GUCHAR: angle]      // 0-220 maps to 0-2π
[GUCHAR: z_angle]    // 0-220 maps to -π/2..π/2 (±π/2; see the z_angle note under PLI_SHOOT)
[GUCHAR: power]      // 1/44 tile per 0.05 s step
[GUSHORT: gravity]   // X2 pixel form; tiles = (signed value) / 256
[GUSHORT: gani_len]  // The reader takes the gani length as a GSHORT (see the note below)
[STRING: gani]       // GANI animation name
[GUCHAR: param_len]  // Read and discarded
[STRING: shoot_params] // Shoot parameters, read to the end of the packet
```

x, y and z use `PropertyPixelCoordinate` (`server/src/utilities/PropertySerializers.cpp:410-426`
at origin/beta4): the wire value is `(abs(pixels) << 1) | (pixels < 0)`, written as a GSHORT
(two bytes of 7 bits each, each plus 32). The reader turns the local position into a global
pixel position from the map column and row plus the local pixels
(`PlayerClientPackets.cpp:1419`) and sets `gravityInTiles = pixelCoordinate / 256.0f`
(`:1429`). Unlike `PLI_SHOOT`, this reader does not zero the gravity when `power` is 0.

**The gani length is read as a GSHORT, but written as a GCHAR.** The relay writes the length
with `writeGChar` (`Player.cpp:277` at origin/beta4), and the clients send a GCHAR length (see
below). The reader at `PlayerClientPackets.cpp:1414` still calls `readGUShort()` for it. For a
client body with a GCHAR length the reader therefore takes the length byte and the first gani
character as one two-byte length. This page records both sides as they are in the source. Nothing
here says the mismatch is intended, and no run of the reader against a real client body has
been done.

**Which clients send it.** Squirelworks' client-analysis notes report that the 5.0.0.7 (5.00r7)
client never sends id 48 (its `shoot` path sends `PLI_SHOOT (40)`), and that 5.12, 5.24r4,
6.00b1 and 6.03r7 do send it (static reads, `protocol/shoot-5007.md` and
`protocol/ids-sent-512-status.md`; not verified against the reference). 5.0.0.7 and 5.12
only *receive* it as `PLO_SHOOT2 (191)`. An earlier revision of this page said "5.07+" for the
sender. The `CLVER_5_07` gate is on the receiving side (see
[Version-Gated Behavior](version-gated-behavior.md#projectiles-plo_shoot-vs-plo_shoot2)).

#### Client-side SHOOT2 layout

Static reads of the clients (5.0.0.7 receiver; 5.12, 5.24r4, 6.00b1 and 6.03r7 senders)
are reported in squirelworks' client-analysis notes; not verified against the reference.
They give this body for both `PLI_SHOOT2 (48)` and the part of `PLO_SHOOT2 (191)` after the
player id:

| # | Field | Bytes | Encoding |
|---|---|---|---|
| 1-3 | x, y, z | 2 each | X2-style GSHORT: `(abs(pixels) << 1) \| sign`, level-local pixels |
| 4-5 | offset x, y | 1 each | GCHAR, signed gmap level offset (adds 64 tiles per step) |
| 6 | angle | 1 | GCHAR, 64 steps over 2π (decompiled client) |
| 7 | zangle | 1 | GCHAR, 64 steps over π, from −π/2 (decompiled client) |
| 8 | power | 1 | GCHAR, 64 steps (decompiled client) |
| 9 | gravity | **2** | X2-style GSHORT, value `/ 256` |
| 10 | gani | 1 + n | **GCHAR** length, then `gani[,aniparams]` |
| 11 | shoot params | 1 + n | GCHAR length, then the string; the decompiled client always sends it (length byte 0x20 when empty) |

Upstream 85cb534c moved the reference to this shape: x, y, z and gravity in the X2 form
and `/ 256`. Only the gani length differs (the reader takes a GSHORT, the relay writes a
GCHAR, see [PLI_SHOOT2 (48)](#pli_shoot2-48---shoot-projectile-v2)). The reference
`PLO_SHOOT2 (191)` writer, `ShootPacketWrapper::constructShootV2`
(`GServer-v2/server/src/player/Player.cpp:258-281` at origin/beta4), emits exactly the table
above after the player id, except that angle, zangle and power use the 220-step scale.

Reported lab result (class: real client, lab proxy; not run by us): the same notes
(`protocol/shoot-5007.md`, lab section dated 2026-11-25) injected `PLO_SHOOT2` bodies into
real 5.00r7 and 5.12 clients under Wine. Bodies in the older server layout (plain-pixel
x/y, one gravity byte `gravity * 16`, GSHORT gani length) landed at half the start position,
flipped the sign of an odd x, and flew with gravity read as 4 times the intended value. Bodies
in the table's layout flew as predicted. A negative start z behaved as 0 (reader or
projectile set-up not traced). These runs predate the reference change and describe the old
layout, not the current one.

Rows 6-8: the notes give 220 steps for angle, zangle and power (`2π/220`, `π/220`, `1/44`)
and used that scale in their 5.00r7 receive runs. The decompiled reference client
(`Preagonal/FourPlay/quattroplay/src/TClient.cpp:1608-1610`) encodes angle as
`64 * angle / 2π`, zangle as `(z + π/2) * 64 / π` and power as `64 * power / <constant>`,
i.e. 64 steps. The two do not agree. This page keeps the decompiled client's 64 steps for
the client table. The server reads and writes 220 steps. This page does not reconcile the two. Row 11 follows
`TClient.cpp:1622-1637`, which always sends the params, with `0x20` for an empty string.

#### Shoot gravity units

At origin/beta4 the server carries gravity in tiles and writes it as the 2-byte
`* 256` value in `PLO_SHOOT2` only:

| Path | Gravity in tiles | Sent in `PLO_SHOOT2` | Source |
|---|---|---|---|
| `PLI_SHOOT (40)` relay | script `gravity` (default 2.0), 0 when `power` is 0 | `round(tiles * 256)`, X2 GSHORT (2.0 → 512, wire value 1024) | `PlayerClientPackets.cpp:1374,1377-1378`; `Player.cpp:265,276` |
| `PLI_SHOOT2 (48)` relay | received value `/ 256` | `round(tiles * 256)` again (round trip) | `PlayerClientPackets.cpp:1429`; `Player.cpp:265,276` |
| NPC-server shot | `LevelShoot.gravity` (default 2.0) | `round(tiles * 256)` | `GServer-v2/server/include/level/LevelShoot.h:54`; `Server::sendShootToOneLevel`, `Server.cpp:2553` |
| `PLO_SHOOT (175)` | not carried | not carried | `Player.cpp:239-256` |

The earlier byte forms (`gravity` cast to a byte, `gravity * 16`, the byte echoed
unchanged) are gone from the reference.

### PLI_SERVERWARP (41) - Server Warp Request
**Trigger**: Player requests to warp to another server
```
[STRING: server_name] // Target server name
```

### PLI_MUTEPLAYER (43) - Mute Player
**Trigger**: Player mutes another player (via playerlist)
```
[GSHORT: player_id]  // Target player ID
[GBYTE: mute_state]  // 1 = mute, 0 = unmute
```
Unverified beyond the gs2lib `IEnums.h:74` comment: the reference server registers no
handler for this id. It falls through to `Player::msgPLI_NULL`, which logs the packet as
unknown and disconnects the player on the third invalid packet before its counter is reset,
which happens once a minute (`server/src/player/Player.cpp:292`, `:1779-1797`;
`server/src/player/PlayerClient.cpp:279-283`).

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/lab-checks-2026-10-24.md`, buddy/ignore/mute section; not verified against the reference): in 2.17 and later, not 6.03r7, the client sends one message per click in
the player list, matching the enum layout: `GSHORT` player id, then 1 to mute or 0 to unmute.
So the reference disconnects a player on the third such packet before the counter reset.

### PLI_PROCESSLIST (44) - Process List
**Trigger**: Client reports its running processes
```
[STRING: process_data] // gtokenized, newline-separated process list
```
**Source**: `msgPLI_PROCESSLIST` (`PlayerClientPackets.cpp:1463-1467`) guntokenizes the
string, splits it on newlines and discards the result. The request in the other
direction is `PLO_HASPROCESSRUNNING (183)`, which the client answers with
`PLI_PROCESSRUNNING (45)` (gs2lib `IEnums.h:76`, `:304`).

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-ids.md`; `protocol/v4x-clients.md`; not verified against the reference): in 2.17 and later, not 3.04, the body is the client's list of open window
titles rather than process names. The reference only splits it at newlines and discards it.
2.17 sends it just before the login props without being asked;
2.22 sends it in answer to `PLO_LISTPROCESSES (182)`, and 4.20r8 lists the titles of all open
windows.

### PLI_PROCESSRUNNING (45) - Process Running Reply
**Trigger**: Client answers `PLO_HASPROCESSRUNNING (183)`
```
[GCHAR: flag]        // 1 if a matching process is running
```
Layout from the gs2lib `IEnums.h:76` comment. The reference server registers no handler
for this id.

**Reported client behaviour** (squirelworks' client-analysis notes, `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): in 2.17 and later the flag is 1 if the string from
`PLO_HASPROCESSRUNNING (183)` occurs anywhere in the client's own list, else 0.

### PLI_ENTERLEVEL (46) - Level Entered
**Trigger**: Client entered a new level
```
[GCHAR: 1]
```
Layout from the gs2lib `IEnums.h:77` comment. The server handler is no longer empty
(`msgPLI_ENTERLEVEL`, `PlayerClientPackets.cpp:1469-1502`; upstream `042b7c8f`). For the
player's current segment it runs `enterSubLevel`, which sends the dynamic data of that
segment (board changes, NPCs and the other props, `PlayerClient.cpp:1372-1412`, with the
sparringzone 100 AP to 99 rule at `:1381-1387`), and marks that segment and its eight
neighbours as seen (`cacheDynamicLevelAsSeen`, `PlayerClientPackets.cpp:1477-1498`). On a gmap this is where the NPCs
of a new segment arrive: the `GMAPLEVELX`/`GMAPLEVELY` setters now only clamp and store the
cell and send nothing (`PlayerProps.cpp:906-937`). A client that does not send `PLI_ENTERLEVEL`
on a segment change gets no NPCs for the new segment (as read from the source, not run).

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-ids.md` and the lab capture `version-profiles/lab-enterlevel-231.tsv`; not verified against the reference): 2.31 sends it; 2.17.1 and 2.22 have no send site, and 3.04 does not send
it. In 2.31 it comes from one send site at the start of the routine that switches the
current level, so it goes out on every level entry: login, gmap edge crossings, doors, edge
links and server warps. It is the message just before the first props of the new level,
in the same frame. At login it is the first message of the client's second frame, before
`PLI_ADJACENTLEVEL (35)` and `PLI_PROCESSLIST (44)`. On a gmap cell crossing, the props after
it carry the new cell in props 43/44 and a local coordinate that starts again at the cell
edge.

### PLI_VERIFYWANTSEND (47) - Verify File Checksum
**Trigger**: Client verifies file integrity before requesting
```
[GUINT5: checksum]   // CRC32 checksum of local file
[STRING: filename]   // File to verify
```

### PLI_RAWDATA (50) - Raw Data Marker
**Trigger**: Indicates next packet contains raw binary data
```
[GINT3: data_size]   // Size of following raw data in bytes
```
The server parses it with `readGUInt()`, which is the 3-byte GINT3 read
(`server/include/network/IPacketHandler.h:372`; gs2lib `CString.cpp:1836`).

### PLI_PROFILEGET (80) - Request Player Profile
**Trigger**: Client asks for a player's profile
```
[STRING: account_name] // Account whose profile is wanted, to end of packet
```
**Source**: `Player::msgPLI_PROFILEGET` (`server/src/player/Player.cpp:1942-1949`) does not
parse the body. It forwards the whole packet, id byte included, to the list server as
`SVO_GETPROF >> short player_id`. The list server skips that id byte and reads the account
name (`graal-serverlist/server/src/ServerConnection.cpp:868-876`). It answers with the
profile fields. It first clears the scripted-profile flag (`Player.cpp:1944`).

### PLI_PROFILESET (81) - Set Own Profile
**Trigger**: Client saves its own profile
```
[GCHAR: account_len][STRING: account]   // Must equal the sender's own account name
[GCHAR: len][STRING: name]
[GCHAR: len][STRING: age]               // decimal text
[GCHAR: len][STRING: gender]
[GCHAR: len][STRING: country]
[GCHAR: len][STRING: messenger]
[GCHAR: len][STRING: email]
[GCHAR: len][STRING: website]
[GCHAR: len][STRING: hangout]
[GCHAR: len][STRING: quote]
```
**Source**: `Player::msgPLI_PROFILESET` (`Player.cpp:1951-1961`) ignores the packet unless the
account name matches. Otherwise it clears the scripted-profile flag (`Player.cpp:1956`) and forwards the whole
packet, id byte included, to the list server as `SVO_SETPROF`. The list server skips the id byte and reads the nine
length-prefixed fields above (`graal-serverlist/server/src/ServerConnection.cpp:904-926`).

**Reported client behaviour** (1.39 and later; not 6.03r7; squirelworks' client-analysis notes, `protocol/chat-pm-rc.md`; not verified against the reference): the 2.05 client fills the fields from the
profile window, each trimmed. Field 3 (gender) is `-`, `male` or `female`; field 5 is an ICQ
number in that build. The quote is the quote box's lines joined with spaces and cut to 220
characters. The Send button also works in **another** online player's profile window, and
then field 0 is that player's account.

That is why the reference's account check matters: the server drops the packet unless field 0 equals the sender's account (`server/src/player/Player.cpp:1953-1954`), so a server must not take field 0 as proof of who is editing.

## Player Properties (PLI_PLAYERPROPS Data)

Player properties use the following format:
```
[GUCHAR: prop_id][PROP_DATA]
```

### Property Encodings by Type:

> **Width discipline:** the single most common parser bug is using the wrong width for a
> numeric prop. This error desynchronizes each property after it.
> [Data Types](data-types.md#player-property-data-types) gives the canonical width table
> and the cross-property exceptions.
> **Do not assume "a count fits in a byte."**

**NICKNAME (0)**: `[GCHAR: length][string]`
**MAXPOWER (1)**: `[GCHAR: full_hearts]` (1 byte, whole hearts, not half-hearts). The
reference list binds `FULLHEARTS` to `account.maxHitpoints`
(`GServer-v2/server/include/object/Player.h:719`). Only CURPOWER (2) uses half-hearts.
**CURPOWER (2)**: `[GCHAR: current_power]` (1 byte, half-hearts)
**RUPEESCOUNT (3)**: `[GINT3: rupee_count]` (**3 bytes**, not 1)
**ARROWSCOUNT (4)**: `[GCHAR: arrow_count]`
**BOMBSCOUNT (5)**: `[GCHAR: bomb_count]`
**GLOVEPOWER (6)**: `[GCHAR: glove_power]` (0-3)
**BOMBPOWER (7)**: `[GCHAR: bomb_power]` (0-3 as the reference uses it; it stores a plain numeric byte, `server/include/object/Player.h:725` at GServer-v2 beta4, and the 2.05 client is reported to send 10, see below)
**SWORDPOWER (8)**: Variable format (see below)
**SHIELDPOWER (9)**: Variable format (see below)

> ⚠️ **VARIABLE SIZE WARNING** - SWORDPOWER and SHIELDPOWER
>
> These properties change format based on their value:
>
> **SWORDPOWER** (`PropertySwordPower`):
> - power `0` → `[GCHAR: 0]`
> - power 1-4 with **no** custom image → `[GCHAR: power]` (1 byte)
> - otherwise → `[GCHAR: power+30][GCHAR: img_len][STRING: image]`. The **power byte comes
>   first** with a **+30** bias. The length-prefixed image name comes next.
>
> **SHIELDPOWER** (`PropertyShieldPower`):
> - power `0` → `[GCHAR: 0]`
> - power 1-3 with **no** custom image → `[GCHAR: power]` (1 byte)
> - otherwise → `[GCHAR: power+10][GCHAR: img_len][STRING: image]`. The bias is **+10**,
>   not +30 as it is for the sword.
>
> Yes, the format changes based on the value. Yes, the power byte precedes the length.
> Yes, sword and shield use different biases.
>
> When you receive the data, branch on the **raw decoded power byte**. A sword raw value
> `< 30` is bare. A raw value `>= 30` means `power = raw - 30`, followed by a
> length-prefixed image. Shield
> uses `< 10` and `>= 10` the same way. In particular, testing `power > 4` for sword
> is wrong. It attempts to read an image string that is absent from the bare form and
> desynchronizes every following property. The serializer/deserializer definitions are
> at `server/src/utilities/PropertySerializers.cpp:98-154` (sword) and `:159-218`
> (shield).
>
> For a bare nonzero power, the receiver synthesizes `sword{N}.png` or
> `shield{N}.png`. Classic generation uses `.gif`. The reference shield implementation
> is intentionally asymmetric: serialization permits the bare form only through power
> 3, while deserialization synthesizes a default through power 4. Its deserializer also
> returns early when no bytes remain after a biased power, an explicit 1.41-client quirk.
> In classic generation only, a custom sword or shield name without an extension gains
> `.gif` (`server/src/utilities/PropertySerializers.cpp:134-139` for the sword, `:198-203`
> for the shield).
> **What real clients send for sword and shield (reported).** Squirelworks' client-analysis notes
> (`protocol/player-props-5x-status.md`, section "Sword and shield power on 4.20r8 to 6.03r7",
> 2026-11-25; static reads of four builds and a lab run of two Linux 6.03r7 clients; not verified
> against the reference) give the receive rule above for 2.05 to 6.03r7 (a raw byte below 10 is a
> bare preset, from 10 up it is power + 30 for the sword and power + 10 for the shield, then a
> length byte and the image). Their send side differs per client:
>
> | Client | Sword send | Shield send |
> |---|---|---|
> | 2.05 rev 2 | byte clamped to 10-50 (power -20 to 20) | not stated |
> | 4.20r8, 5.00r7, 5.12 | byte clamped to 10-50; presets `sword1`-`sword4` go as bytes 1-4 | presets `shield1`-`shield3` go as bytes 1-3; **power capped at 3** (byte 13) |
> | 6.03r7 (Linux x64 and Windows) | as 4.20r8, but never uses the preset bytes (`sword1.png` at power 1 goes as 31 plus the image) | as 4.20r8: capped at power 3 (byte 13) whatever the script sets |
>
> Other reported points: a power of 0 with an image goes out as byte 0, so the image is lost
> (4.x to 6.x); healing swords -20 to -1 go out as bytes 10 to 29; the 6.03r7 client keeps a
> script value such as 25 locally and sends 20 (byte 50); and receivers do not clamp, so a
> server that sends a sword above 20 or a shield above 3 has the value taken as it is. The 6.03r7
> numbers come from the lab, the 4.20r8 and 5.00r7 rows from the static read only (not run). The
> reference's own writer already limits the bare shield form to power 3 (above); the client cap is
> a separate, reported limit on what a client sends.
**GANI (10)**: `[GCHAR: length][string]` - Animation file. In the classic server
generation (0) this prop is BOWGIF instead: a byte below 10 is a bow preset with no
string, and any other byte is `10 + length` followed by the image name, with `.gif`
appended when the name has no dot. The server picks the form by its generation, not by
client version (`server/src/utilities/PropertySerializers.cpp:223-267`).
**HEADIMAGE (11)**: Variable format (see below) — *also called HEADGIF in some older docs*

> ⚠️ **MAGIC NUMBER ALERT** - HEADIMAGE
>
> The first byte has a dual interpretation:
> - If byte < 100: It is a **preset head ID** (no string follows, only the ID byte)
> - If byte ≥ 100: **Subtract 100** to get the actual string length, then read that many bytes
>
> Example: Byte value 105 means "read 5 bytes of string data for the head image filename."
> Byte value 5 means "use preset head #5, no string follows."
>
> This is a 100-offset preset/name union, **not** a normal length-prefixed string.
> Treating a preset byte as a string length consumes bytes belonging to the next
> property (`server/src/utilities/PropertySerializers.cpp:294-345`; serialize
> `:296-307`, deserialize `:309-326`).

**CURCHAT (12)**: `[GCHAR: length][string]` - Current chat bubble. Local chat is carried by
this prop inside `PLI_PLAYERPROPS`; the server parses its chat commands from it
(`server/src/player/PlayerProps.cpp:426-439`, `server/src/player/PlayerClient.cpp:680`).
Public chat is `PLI_TOALL`, below. Reported, not verified against the reference, for the 2.05
client (squirelworks' client-analysis notes, `client-internals/chat-text.md` and
`protocol/chat-pm-rc.md`): chat-bar text that starts with `toall:`
goes out as `PLI_TOALL` instead; a line longer than 256 characters is cut to its first 253
characters plus `...` (the receiver draws whatever arrives); when the player's own line times
out (3 s after the first move) the client sends an **empty** CURCHAT, which is how bubbles are
cleared for everyone else; a typed `showname` stays local. In 2.00 to 2.05 and 3.04, chat
also goes peer to peer as UDP id 22.
**COLORS (13)**: `[8 bytes: color_data]` (server new-world mode) or `[5 bytes]`
(other mode). This is server-wide configurable policy, not a width implied by the
client version or handshake. Each byte is a palette index (+32 encoded). See
[Colors](data-types.md#colors-5-or-8-bytes) for safe width retry.
**ID (14)**: `[GSHORT: player_id]` (2 bytes)
**X (15)**: `[GCHAR: x * 2]` - signed half-tiles; the sign rule is under
[Data Types](data-types.md#coordinate-frames-in-gmaps). *Not* pixels/2.
**Y (16)**: same signed half-tile encoding as X
**SPRITE (17)**: `[GCHAR: (sprite << 2) | direction]` - direction = low 2 bits, sprite/frame = rest
**STATUS (18)**: `[GCHAR: status_flags]` - Player status bits
**CARRYSPRITE (19)**: one unsafe GCHAR byte. The oracle maps it to
`PropertyUnsafeByte`. Its writer adds 32 without the ordinary G-byte clamp. Values
above 223 therefore differ from a clamped-byte writer
(`server/include/object/Player.h:737`,
`server/include/utilities/PropertySerializers.h:231-260`).
**CURLEVEL (20)**: `[GCHAR: length][string]` - Current level name
**HORSEGIF (21)**: `[GCHAR: length][string]` - Horse image
**HORSEBUSHES (22)**: `[GCHAR: bush_count]` - Bushes eaten by horse
**EFFECTCOLORS (23)**: Variable - `[GCHAR: first]`. If `first == 0`, the property is only
that 1 byte. Otherwise, it is 5 bytes (`first` + 4 color bytes). Visual effect colors.
The reference shows only the byte layout, not what the four bytes mean
**CARRYNPC (24)**: `[GINT3: npc_id]` (**3 bytes**) - Carried NPC ID
**APCOUNTER (25)**: `[GSHORT: ap_time]` (**2 bytes** — not 1) - AP recovery counter
  - The server counts it down once a second and, at zero, adds 1 AP (up to 100) and reloads
    it from the `aptime0` to `aptime5` options, in seconds per AP point, chosen by the new
    AP: `aptime0` for 0-19, `aptime1` 20-39, `aptime2` 40-59, `aptime3` 60-79, `aptime4`
    80-98 and `aptime5` 99-100 (`server/src/player/PlayerClient.cpp:246-264`). The counter
    runs only with `apsystem` on and a current level (`PlayerClient.cpp:240`), and not
    while the player is paused or in a sparring zone. `aptime5` is the sixth
    option (`server/include/Server.h:175`); the shipped defaults are 30, 90, 300, 600, 1200
    and 1200 (`bin/servers/default/config/serveroptions.txt:104-111`). Before fd46f2b7 there
    were five and `aptime4` covered 80-100.
**MAGICPOINTS (26)**: `[GCHAR: mp_count]` - Magic points
**KILLSCOUNT (27)**: `[GINT3: kill_count]` (**3 bytes**) - Player kills
**DEATHSCOUNT (28)**: `[GINT3: death_count]` (**3 bytes**) - Player deaths
**ONLINESECS (29)**: `[GINT3: online_time]` (**3 bytes**) - Online time in seconds
**IPADDR (30)**: `[GINT5: ip_address]` (**5 bytes**) - IP as a packed gint5
integer, not one byte or five raw octets. The independent list-server reader calls
`readGInt5()` for this property
(`graal-serverlist/server/src/ServerPlayer.cpp:59-62`).
**UDPPORT (31)**: `[GINT3: udp_port]` (**3 bytes** — not GSHORT) - UDP port
**ALIGNMENT (32)**: `[GCHAR: ap_value]` - Alignment Points
**ADDITFLAGS (33)**: `[GCHAR: flags]` - Additional player flags
**ACCOUNTNAME (34)**: `[GCHAR: length][string]` - Account name
**BODYIMG (35)**: `[GCHAR: length][string]` - Body image
**RATING (36)**: `[GINT3: packed_rating]` (3 bytes) - ELO rating + deviation packed into a single gint3 (`PropertyEloRating`), `(rating & 0xFFF) << 9 | (deviation & 0x1FF)`. Not two floats.

> ⚠️ **PROP NUMBERING IS NOT CONTIGUOUS** - props 37-74
>
> The custom-attribute (GATTRIB) range is **interleaved** with other props. Do **not** assume GATTRIB1-30 fills 37-74. The real layout:

| Prop # | Name | Format |
|--------|------|--------|
| 37-41 | GATTRIB1-5 | `[GCHAR: length][string]` |
| 42 | ATTACHNPC | `[GCHAR: type][GINT3: npc_id]` (**4 bytes** — a type byte then a 3-byte id, *not* a bare gint3) |
| 43 | GMAPLEVELX | `[GCHAR: gmap_x]` - GMAP segment column |
| 44 | GMAPLEVELY | `[GCHAR: gmap_y]` - GMAP segment row |
| 45 | Z | `[GCHAR: (z_tile + 50)]` - Z position in **tiles** + 50, clamped [-50,170] |
| 46-49 | GATTRIB6-9 | `[GCHAR: length][string]` |
| 50 | JOINLEAVELVL | `[GCHAR]` join/leave-level flag |
| 51 | DISCONNECT | **`PropertyVoid` — 0 bytes** (no payload). *Not* a "connected" flag byte. |
| 52 | LANGUAGE | `[GCHAR: length][string]` - client language |
| 53 | PLAYERLISTSTATUS | **`[GCHAR]` — a single status byte, NOT a string.** An index into the `PLO_STATUSLIST` names. The server stores it per player, takes it from the client's own `PLI_PLAYERPROPS`, ignores an unchanged value, and sends a change to every other connection, RC and NC included (`PlayerProps.cpp:952-964`, `:1205-1206`). The status is not part of the account. Classic generations never send props above RATING (36) (`PlayerProps.cpp:76-86`). It is **not** in a player's own login props, and **is** in the props others receive when the player joins (`PlayerProps.h:144`, `:163`). The reference names it `PLAYERLISTSTATUS` (`server/include/player/PlayerProps.h:76`); our constants module calls the same id `PSTATUSMSG` (`reborn_protocol/constants.py:385`) |
| 54-74 | GATTRIB10-30 | `[GCHAR: length][string]` |
| 75 | OSTYPE | `[GCHAR: length][string]` - client OS |
| 76 | TEXTCODEPAGE | `[GINT3]` (3 bytes) |
| 77 | ONLINESECS2 | `[GINT5]` (5 bytes) |
| 78 | X2 | `[GSHORT]` (2 bytes) high-precision X pixel coord — see X2/Y2 encoding below |
| 79 | Y2 | `[GSHORT]` (2 bytes) high-precision Y pixel coord |
| 80 | Z2 | `[GSHORT]` (2 bytes) high-precision Z pixel coord |
| 81 | PLAYERLISTCATEGORY | `[GCHAR]` (1 byte) |
| 82 | COMMUNITYNAME | `[GCHAR: length][string]` |
| 83 | GRALATS2 | `[GBYTE5]` (5 bytes): the gralat count, the wider form of `GRALATS` (3, `GBYTE3`). The enum entry was `UNKNOWN83` until upstream `33696b28` (`server/include/player/PlayerProps.h:112`; gs2lib `6.x+`). The reference handles it: it is in `FOR_LIST_OF_PLAYER_PROPS`, bound to the same `account.character.gralats` field as `GRALATS` (`server/include/object/Player.h:801`). A client set (`PlayerProps.cpp:1118-1130`) is ignored when it equals the stored count, reverted unless the restricted-prop check passes, clamped to 0 to 999,999,999, and marks `GRALATS` changed too. A `GRALATS` set marks `GRALATS2` changed (`:257`) and keeps its own clamp of 9,999,999 (`:255`). The admin gate covers both (`:1180`). The server sends it on item pickup, clamped to 999,999,999 (`server/src/level/LevelItem.cpp:60-72`, `PlayerClient.cpp:2282`), and in the death-drop burst after `GRALATS`, `ARROWS` and `BOMBS` (`PlayerClient.cpp:2026`). Account load and the script `rupees`/`gralats` setters clamp to 0 to 999,999,999 and mark both props (`FlatFileAccountLoader.cpp:262-270`, `Player.cpp:1482-1496`); the profile text reads `GRALATS2` (`ServerList.cpp:776`, `:111`). Not established: whether the reference version-gates prop 83; no gate was found in the prop send path |

If a parser treats 37-74 as one flat GATTRIB block, it misaligns each subsequent
property. Props **51** (void) and **53** (1 byte, not a string) also frequently
desynchronize a simple parser.

### Property-stream ordering and failure handling

The server must send player and NPC property pairs in strictly ascending property-ID
order. The reference full-list and modified-player builders iterate IDs upward
(`server/src/player/PlayerProps.cpp:1298-1324`,
`server/src/player/PlayerProps.cpp:1367-1392`), while its shared change
collector sorts by ID because a client stops processing when it encounters a property it
does not understand (`server/src/utilities/PropertySerializers.cpp:685-751`; the sort
comment is at `:687-689`).

Disordered properties can silently truncate data without a reported protocol error.
A strict parser can stop early and keep only the prefix. An NPC builder that
emits dictionary-insertion order can therefore produce an NPC with only image/X/Y while
silently losing later gani, nickname, colors, gear, head image, image part, and GATTRIB
properties. Sort pairs by numeric ID before serialization. The list-server player-property
subset is an exception. Its switch consumes each property that is present. Thus, that
subset does not require ascending order
(`graal-serverlist/server/src/ServerPlayer.cpp:31-77`).

Stream walkers must also obey these rules:

- An unknown property is not safely skippable without its real declared payload width.
  Blindly skipping one byte after the ID desynchronizes any multi-byte or variable-width
  value. Stop cleanly if the width is unknown.
- A property ID at end-of-packet with zero payload is truncation for every non-void
  property, not successful full consumption.
- Player prop 83 is `GRALATS2`, a `GBYTE5` (see its row above). It was unhandled before upstream
  `33696b28`, so a reader written from an older reading of this page should not treat it as
  an unknown prop to skip: skipping one byte desynchronizes the stream (the width is 5).

### What old clients parse

The ascending-order rule matters most for old clients. Each old client stops at the first
prop id its parser does not know. It keeps the props before it and drops the rest of the
packet. The table below and the notes after it are observations reported in squirelworks'
client-analysis notes (`protocol/player-props.md`; static reads of the 1.35, 1.36, 2.05, 2.22
and 2.31 clients). They are not verified against the reference, which holds no such client:

| Client | `PLO_PLAYERPROPS` (self) | `PLO_OTHERPLPROPS` | `PLO_NPCPROPS` |
|---|---|---|---|
| 2.05 | 0-42 | stops at 1, 3-7, 14, 22, 23, 25-29, 43-49 and 52 up | 0-40 |
| 2.22 | up to 74; stops at 50, 51, 53 | up to 76; stops at 1, 3-7, 14, 22, 25-29 | up to 73; stops at 48-52 |
| 2.31 | up to 80; stops at 50, 51, 53, 75-77 | up to 80; stops at 1, 3-7, 14, 22, 25-29, 77 | up to 77; stops at 48-52 |

The reference server already avoids part of this in its login prop lists:
`loginPropsClientOthers` omits 1-7, 14, 22, 23, 25-29, 42, 50-52, 75-77 and 81, and
`loginPropsClientSelf` omits 50-53, 75-77 and 81, among others
(`GServer-v2/server/include/player/PlayerProps.h:134-170` at `origin/beta4`). That is consistent
with the table. The reference does not filter props by client version
(`getPropsPacketFromList`, `server/src/player/PlayerProps.cpp:1298`), so it still sends
props 43-49 and 52 and above to a 2.05 client.

Consequences, as observed in those notes:

- Do not send another player's MAXPOWER (1), RUPEES (3), ID (14), HORSEBUSHES (22) or
  counters (25-29) to a 2.x client in `PLO_OTHERPLPROPS`, or send them last.
- No client up to 2.31 parses player prop 77 (ONLINESECS2) or 81 (PLAYERLISTCATEGORY).
- 2.05 is reported to skip one byte after prop 51, although the prop has no payload. Do not
  put other props after 51. This is an observation of the 2.05 client, not confirmed.

Two older forms also differ from the table above (both are observations from the same
notes, not confirmed against the reference):

- **`PLO_OTHERPLPROPS` player id in 1.21-1.35.** The original 1.35 client reads a
  **one-byte** GCHAR player id before the prop stream, not a GSHORT. 1.36 and later read two
  bytes. The reference server writes a GSHORT id for every client version
  (`server/src/player/PlayerClientOriginal.cpp:233,243`), so if the observation is right, the
  reference does not match the 1.35 client.
- **Prop 10 before 2.1.** It is BOWGIF, not GANI: `c(10 + len)` + image name, or a single
  `c(bowpower)` byte when there is no image. The form is confirmed
  (`server/src/utilities/PropertySerializers.cpp:223-261`), but the reference selects it by
  server generation, not by client version (`PlayerProps.cpp:340-354`); its comments say
  "1.411 and earlier" and "pre-2.x", which do not cover 2.05. That 2.05 uses this form is
  an observation, not confirmed.

#### How the 2.05 client reads individual props

The reference spells out the forms of props 8, 9, 11, 17 and 36 above; this table lists how the 2.05 client is reported to read them, plus props the reference does not describe from the client side. Reported in squirelworks' client-analysis notes, `protocol/player-props.md` (2.05 coverage section) and `manual/02-protocol/06-props.md`; not verified against the reference:

| Prop | What 2.05 reads |
|---|---|
| 8 SWORDPOWER | same as the reference forms above (`PropertySerializers.cpp:98-218`) |
| 9 SHIELDPOWER | same as the reference forms above (`PropertySerializers.cpp:98-218`) |
| 11 HEADGIF | a value below 100 means `head<n>.gif`; otherwise `len + 100`, then the name (the reference allows up to 123 bytes, `PropertySerializers.h:107`; a 100-byte cap in 2.05 is reported, not verified) |
| 17 SPRITE | same packing as the reference (`PropertySerializers.cpp:626-639`); `0x80` in one special state is reported, not verified |
| 19 CARRYSPRITE | −1 for none, 0, 200, 201, or tile-based values. The decompiled mobile engine writes the same set: none 0x1f (-1), 0x41 -> 0, 0x42 -> 200, 0xef -> 201, else sprite - 4 (`Preagonal/FourPlay/quattroplay/src/TPlayer.cpp:3221-3236`) |
| 30, 31 IPADDR, UDPPORT | feed the UDP peer channel |
| 36 RATING | rating = `b0 × 32 + ((b1 & 0x7F) >> 2)`, deviation = `(b1 & 3) × 128 + b2` (the raw GCHAR bytes after −32), which is the reference's packing read byte by byte (`PropertySerializers.cpp:350-361`) |
| 7, 23 | reported as constants in 2.05: bomb power 10 and effect colours 0 (the mobile engine does the same: `Preagonal/FourPlay/quattroplay/src/TPlayer.cpp:3162-3164`, `:3251-3254`). The reference stores prop 7 as a plain numeric byte (`server/include/object/Player.h:725` at GServer-v2 beta4), and a value of 10 is what these clients send |

Stream-level details of the same client, reported for 2.00 and 2.05 and not verified against the reference:

- The other-player stream checks the remaining length before multi-byte props and clamps
  string lengths. The **self** stream does not length-check the fixed-size props 3, 13, 14 and
  24, so a truncated one reads a few bytes past the end before the loop stops.
- The self stream needs at least 2 bytes left to start a prop; a lone trailing id byte is
  dropped (2.00 and 2.05, squirelworks' client-analysis notes, `version-profiles/plo-playerprops-layouts.tsv`).

### Packet-context policy is intentional

The shared wire descriptor table does not give each packet context the same semantics.
Reborn's `StreamPolicy`, `parse_player_props`, and `parse_other_player` symbols preserve
these differences:

- `PLO_OTHERPLPROPS` has a leading GSHORT player ID; `PLO_PLAYERPROPS` does not.
- An empty other-player `CURCHAT` surfaces as `""` to clear a chat bubble, while an
  empty self-property text may remain absent. Other text fields likewise surface or
  disappear according to the packet handler's contract.
- Account-name precedence is context-specific: some accumulators keep the first
  authoritative name, while rename/update contexts let the last occurrence win.
- `JOINLEAVELVL` is meaningful in other-player roster traffic, including the standalone
  join/leave prefix, but is not ordinary self-state.

These application semantics use one wire codec. A future implementation must not
combine them only because they share payload descriptors.

**X2/Y2/Z2 (78/79/80)** are the high-precision pixel coordinates used on GMAPs and for
sub-tile positions. Each is a GSHORT carrying `value = (abs(pixels) << 1) | (negative ? 1 : 0)`.
Decode with `pixels = value >> 1`. If `value & 1`, use `pixels = -pixels`. Then use
`tiles = pixels / 16`.
See [Data Types: X2/Y2 Encoding](data-types.md#x2y2-encoding-the-weird-one).

## Remote Control Packets (PLI_RC_*)

RC (Remote Control) clients use these packets for server administration.

> **For the complete, byte-validated RC and NC reference**, see
> [RC & NC Protocols](rc-nc-protocols.md).
> It includes the login handshakes, the GEN_2 versus GEN_5 distinction, the full PLI/PLO
> tables, and the `getPropsForRCPacket` blob layout. The entries below are a quick
> subset.

### PLI_RC_SERVEROPTIONSGET (51) - Get Server Options
**Trigger**: RC requests server configuration
```
// No additional data
```

### PLI_RC_SERVEROPTIONSSET (52) - Set Server Options  
**Trigger**: RC updates server configuration
```
[STRING: options_data] // gtokenized (quoted CSV) options text
```
Needs `PLPERM_SETSERVEROPTIONS`. The server guntokenizes the string
(`msgPLI_RC_SERVEROPTIONSSET`, `server/src/player/packets/PlayerRCPackets.cpp:67-87`).
All the RC handlers below log a `[Hack]` line and refuse when the sender is a plain
client (`isClient()`), except where noted.

### PLI_RC_FOLDERCONFIGGET (53) - Get Folder Config
**Trigger**: RC requests folder configuration
```
// No additional data
```

### PLI_RC_FOLDERCONFIGSET (54) - Set Folder Config
**Trigger**: RC updates folder configuration
```
[STRING: folder_config] // gtokenized (quoted CSV) folder list
```
Needs `PLPERM_SETFOLDEROPTIONS`. The server turns the CSV into lines of
`foldersconfig.txt` (`msgPLI_RC_FOLDERCONFIGSET`, `PlayerRCPackets.cpp:157-179`).

### PLI_RC_PLAYERPROPSGET (59) - Get Player Properties
**Trigger**: RC requests player information
```
// Deprecated: the server reads nothing
```
The handler is an empty "Deprecated" stub (`PlayerRCPackets.cpp:206-210`). Player
information is requested with `PLI_RC_PLAYERPROPSGET2 (73)` and `PLI_RC_PLAYERPROPSGET3 (74)`.

### PLI_RC_PLAYERPROPSSET (60) - Set Player Properties
**Trigger**: RC modifies player properties
```
[GUSHORT: player_id]  // Target player
[RC_PROP_BLOB]        // Property modifications
```
Needs `PLPERM_SETATTRIBUTES` for another player, or `PLPERM_SETSELFATTRIBUTES` for the
sender's own account (`msgPLI_RC_PLAYERPROPSSET`, `PlayerRCPackets.cpp:212-237`). The
reference comment calls the handler "Deprecated?". The blob is read by
`Player::setPropsFromRCPacket` (`server/src/player/PlayerProps.cpp:1215-1296`):
```
[GCHAR: world_len][STRING: world]          // skipped
[GCHAR: props_len][STRING: props]          // a normal player-property stream
[GUSHORT: flag_count] then flag_count x [GCHAR: len][STRING: "name=value"]
[GUSHORT: chest_count] then chest_count x [GCHAR: len][GUCHAR: x][GUCHAR: y][STRING: level (len - 2 bytes)]
[GUCHAR: weapon_count] then weapon_count x [GCHAR: len][STRING: weapon]
```

### PLI_RC_DISCONNECTPLAYER (61) - Disconnect Player
**Trigger**: RC kicks a player
```
[GUSHORT: player_id]  // Player to disconnect
[STRING: reason]      // Optional, to end of packet
```
Needs `PLPERM_DISCONNECT` (`msgPLI_RC_DISCONNECTPLAYER`, `PlayerRCPackets.cpp:239-268`). A
non-empty reason is added to the disconnect message the player sees.

### PLI_RC_ADMINMESSAGE (63) - Admin Message
**Trigger**: RC sends server-wide message
```
[STRING: message] // Admin message text
```

### PLI_RC_PRIVADMINMESSAGE (64) - Private Admin Message
**Trigger**: RC sends private message to player
```
[GUSHORT: player_id]  // Target player
[STRING: message]     // Private message
```
Needs `PLPERM_ADMINMSG` (`msgPLI_RC_PRIVADMINMESSAGE`, `PlayerRCPackets.cpp:302-316`).

### PLI_RC_SERVERFLAGSGET (68) - Get Server Flags
**Trigger**: RC requests server flags
```
// No additional data
```

### PLI_RC_SERVERFLAGSSET (69) - Set Server Flags
**Trigger**: RC updates server flags
```
[GUSHORT: flag_count]
// flag_count times:
[GUCHAR: len][STRING: flag]   // "name=value"
```
Needs `PLPERM_SETSERVERFLAGS`. The server rewrites `serverflags.txt` from these entries
(`msgPLI_RC_SERVERFLAGSSET`, `PlayerRCPackets.cpp:361-408`).

### PLI_RC_ACCOUNTADD (70) - Add Account
**Trigger**: RC creates new player account
```
[GUCHAR: len][STRING: account]
[GUCHAR: len][STRING: password]      // read, not used
[GUCHAR: len][STRING: email]
[GUCHAR: banned]
[GUCHAR: only_load]
[GUCHAR: admin_level]                // read, not used
[GUCHAR: len][STRING: admin_worlds]  // read, not used
[GUCHAR: len][STRING: ban_reason]
```
Needs `PLPERM_MODIFYSTAFFACCOUNT`. The `banned` and `ban_reason` fields apply only if the
sender also has `PLPERM_BAN` (`msgPLI_RC_ACCOUNTADD`, `PlayerRCPackets.cpp:410-442`).

### PLI_RC_ACCOUNTDEL (71) - Delete Account
**Trigger**: RC deletes player account
```
[STRING: account_name] // Account to delete
```

### PLI_RC_FILEBROWSER_* - File Browser Operations
Various file management operations for RC file browser functionality.

## NPC Control Packets (PLI_NC_*)

NC (NPC Control) clients use these packets for NPC and content management.

### PLI_NC_NPCGET (103) - Get NPC
**Trigger**: NC requests NPC data
```
[GINT: npc_id] // NPC identifier
```

### PLI_NC_NPCDELETE (104) - Delete NPC
**Trigger**: NC deletes an NPC
```
[GINT: npc_id] // NPC identifier
```

### PLI_NC_NPCSCRIPTGET (106) - Get NPC Script
**Trigger**: NC requests NPC script
```
[GINT: npc_id] // NPC identifier
```

### PLI_NC_NPCSCRIPTSET (109) - Set NPC Script
**Trigger**: NC updates NPC script
```
[GINT: npc_id]        // NPC identifier
[GSTRING: script]     // New script code
```

### PLI_NC_NPCADD (111) - Add NPC
**Trigger**: NC creates new NPC
```
[GSTRING: npc_info] // NPC data: name,id,type,scripter,level,x,y
```

### PLI_NC_WEAPONLISTGET (115) - Get Weapon List
**Trigger**: NC requests weapon list
```
// No additional data
```

### PLI_NC_WEAPONGET (116) - Get Weapon
**Trigger**: NC requests weapon data
```
[STRING: weapon_name] // Weapon name
```

### PLI_NC_WEAPONADD (117) - Add Weapon
**Trigger**: NC creates/updates weapon
```
[GCHAR: name_len]     // Weapon name length
[STRING: weapon_name] // Weapon name
[GCHAR: image_len]    // Image name length
[STRING: image_name]  // Image filename
[STRING: script_code] // Weapon script
```

## Special Packets

### PLI_REQUESTUPDATEBOARD (130) - Request Level Update
**Trigger**: Client requests level board update
```
[GCHAR: level_len]   // Level name length
[STRING: level_name] // Level name
[GUINT5: mod_time]   // Modification time
[GSHORT: x]          // X coordinate
[GSHORT: y]          // Y coordinate  
[GSHORT: width]      // Width
[GSHORT: height]     // Height
```

### PLI_REQUESTTEXT (152) - Request Server Text
**Trigger**: Client requests text from the server or the list server
```
[STRING: request] // gtokenized (quoted CSV) string
```
The request is a quoted-CSV line of `weapon`, `type`, `option` and optional further
parameters, for example `<weapon>,lister,serverinfo`. The reference splits it with
`string::fromCSV` and ignores an empty packet or one with fewer than three fields
(`server/src/player/PlayerRequestText.cpp:21-27`). The server answers
from the type and option, for example by forwarding to the list server or with
`PLO_SERVERTEXT`. There is no key/value store on this path
(`Player::msgPLI_REQUESTTEXT`, `server/src/player/PlayerRequestText.cpp:18-160`).

### PLI_SENDTEXT (154) - Send Server Text
**Trigger**: Client sends text to the server or the list server
```
[STRING: text] // gtokenized (quoted CSV) string, same shape as PLI_REQUESTTEXT
```
Handled by `Player::msgPLI_SENDTEXT` (`PlayerRequestText.cpp:162-320`). The reference
splits the line with `string::fromCSV`, ignores one with fewer than two fields
(`PlayerRequestText.cpp:165-167`), and reads `weapon`, `type`, `option` and the remaining
parameters. It dispatches on `type`: `irc` and `lister` (`serverinfo`, `getprofile`,
`setprofile`, the buddy options, and `getban` for RC). `PLI_REQUESTTEXT` dispatches on
`type` too, but on `lister` (`simplelist`, `subscriptions` and others), `pmservers`,
`pmguilds`, `pmserverplayers`, `pmunmapserver` and `packageinfo`; it has no `irc` branch
(removed in this range) and no `getprofile` or `setprofile`.

**Scripted profiles.** A script reads or writes a profile with `type` `lister` and
`option` `getprofile` or `setprofile` (`PlayerRequestText.cpp:255-296`). The first field,
`weapon`, is the name of the calling weapon and is echoed back in the reply.
```
<weapon>,lister,getprofile,<account>
<weapon>,lister,setprofile,<account>,<name>,<age>,<sex>,<country>,<messenger>,<email>,<url>,<hangout>,<quote>
```
- `getprofile` needs at least four fields. It works for any online account, with no rights
  check. The server sets the player's scripted-profile flag, stores the caller name, and
  sends `SVO_GETPROF` to the list server with the player id and the account name
  (`PlayerRequestText.cpp:255-262`).
- `setprofile` needs at least thirteen fields. The account must equal the sender's own
  account, compared case-insensitively; otherwise the packet is ignored. The server sends
  `SVO_SETPROF` with the account and the nine fields, each as a `GCHAR` length plus text
  (`PlayerRequestText.cpp:263-296`). The length byte is not clamped, so a field longer than
  223 bytes overflows it. The `PLI_PROFILESET` id byte stays in front for older list
  servers (`PlayerRequestText.cpp:281-282`). The account is forwarded as the script
  wrote it (`split[3]`), not as the player's stored name, so the list server must normalise
  case.
- The flag is one boolean per player. A legacy `PLI_PROFILEGET` or `PLI_PROFILESET` clears
  it (`Player.cpp:1944`, `:1956`), which selects how the pending reply is rendered (see
  `PLO_PROFILE` and `PLO_SERVERTEXT`).

### PLI_UPDATEGANI (157) - Update GANI Animation
**Trigger**: Client requests GANI bytecode update
```
[GUINT5: checksum]   // CRC32 of client's cached gani bytecode (0 forces a resend)
[STRING: gani_name]  // GANI name (without .gani extension), to end of packet
```
The server lower-cases the name and appends `.gani` (`msgPLI_UPDATEGANI`,
`PlayerClientPackets.cpp:1543-1574`, name at `:1547-1548`). It then answers by case:

| The gani is | Reply | Source |
|---|---|---|
| one of the 39 default ganis (`DefaultGanis`, `PlayerClient.h:44`) | `PLO_LOADGANI (195)` `[GCHAR len][gani]` with no override list | `:1541-1545` |
| not known to the server (not in memory or on disk) | the same bare `PLO_LOADGANI`; before upstream `bf16e98e` the server sent nothing | `:1548-1554` |
| known | `PLO_GANIBYTECODE (134)` if the client's CRC does not match, then `PLO_LOADGANI` with `"SETBACKTO <x>"` (quoted, CSV) | `:1556-1562` |

The bare reply tells a client that has the file to load it as it is. As read from the
source, the bytecode step of the third row cannot fire: `GameAni::setScript` keeps its
compile result in `m_client_script`, while `sendByteCodeToPlayer` and `hasChecksum` use
`m_script` and two checksum fields that nothing sets
(`server/src/animation/GameAni.cpp:154-175`, `server/include/animation/GameAni.h:78-92`). A
reader should not rely on seeing `PLO_GANIBYTECODE`. Not run.

### PLI_UPDATEWEAPON (158) - Update Weapon Script
**Trigger**: Client requests weapon bytecode. Named `PLI_UPDATESCRIPT` in gs2lib before the
2026-11 enum update (gs2lib `IEnums.h:157-158`); the id and layout did not change.
```
[STRING: weapon_name] // Weapon name, to end of packet (no checksum field)
```
For a known weapon with non-empty bytecode, the server replies with
`PLO_HEADEREDBYTECODE (140)` to clients 5.07 and later, and with `PLO_WEAPONBYTECODE (132)`
`[GCHAR len][name][bytecode]` to older ones. Otherwise it sends nothing
(`msgPLI_UPDATEWEAPON`, `PlayerClientPackets.cpp:1576-1584`; `Weapon::sendByteCodeToPlayer`,
`server/src/object/Weapon.cpp:212-224`).

### PLI_UPDATECLASS (161) - Update NPC Class
**Trigger**: Client requests class bytecode
```
[GINT5: checksum]    // CRC32 of client's cached class bytecode (0 forces a resend)
[STRING: class_name] // Class name, to end of packet
```
The gs2lib comment now calls the first field a CRC32; it used to say "modtime". The handler
needs an NPC server (`hasNPCServer()`); otherwise it ignores the packet (`:1582-1583`). For
a class the server has:

- **CRC matches**: the server calls `registerWithPlayer`, which on a modern server sends the
  announcement again, `PLO_LOADSCRIPT (197)` with the header only for clients 5.07 and later,
  and the bytecode directly for older ones (`ScriptClass.cpp:72-84`, `PlayerClientPackets.cpp:1598-1602`).
  An earlier revision of this page said the server sends nothing here.
- **CRC differs**: the server sends the bytecode raw, `PLO_HEADEREDBYTECODE (140)` to clients
  5.07 and later, `PLO_CLASSBYTECODE (133)` `[GCHAR len][name][bytecode]` to older ones
  (`ScriptClass::sendByteCodeToPlayer`, `server/src/scripting/ScriptClass.cpp:86-98`).

For an unknown class, clients 5.07 and later get a header-only `PLO_HEADEREDBYTECODE (140)`,
and older clients get a name-only `PLO_CLASSBYTECODE` (`msgPLI_UPDATECLASS`,
`PlayerClientPackets.cpp:1586-1627`).

### PLI_UPDATEPACKAGEREQUESTFILE (159) - Update Package Request
**Trigger**: Client requests update package files
```
[GCHAR: name_len]      // Package name length
[STRING: package_name] // Update package name
[GUCHAR: install_type] // 1=install, 2=reinstall
[STRING: checksums]    // File checksums (GUINT5 per file)
```

## Encryption Details (ENCRYPT_GEN_5)

[Encryption](encryption.md) is the reference for GEN_5. In summary:

- The login packet sets the one-byte key (`server/src/player/PlayerClient.cpp:339-343`).
- The iterator starts at `0x4A80B38`. Each 4-byte group advances it once:
  `iterator = iterator * 0x8088405 + key`. The data is XORed with the little-endian
  bytes of the iterator.
- The compression-type byte sets the limit in **4-byte groups**: 12 groups (48 bytes) for
  `0x02`, 4 groups (16 bytes) for `0x04` and `0x06`.

An earlier revision of this section gave `key = (key + iterator++) & 0xFF` and limits of
40, 4096 and 65536 bytes. Those values do not match gs2lib `CEncryption.cpp:171-175` and are
wrong.

## Data Type Reference

See [Data Types](data-types.md) for the canonical encoding table, coordinate rules, and
property-width notes.

## Implementation Notes

1. **Byte Order**: [Data Types](data-types.md) summarizes multi-byte primitive encoding
2. **String Termination**: [String Types](strings.md) documents the string formats
3. **Coordinate System**: Coordinate frames and GMAP packing live in [Data Types](data-types.md)
4. **Error Handling**: The receiver should ignore invalid packets and stay connected
5. **Version Compatibility**: Some packets vary by client version (check version ID)

## Server-to-Client Packets (PLO_*)

### PLO_LEVELBOARD (0) - Level Board Data
**Trigger**: Player enters a level
```
// No additional data
```
The reference sends this packet **empty**. It is a "no (more) board data follows" marker.
The client stays on "Loading" until it gets board data, so `sendStaticLevelData` sends an
empty `PLO_LEVELBOARD` in three places (`server/src/player/PlayerClient.cpp:1483-1580`):

- first, when the player has not finished loading (a client bug workaround: the tiledef
  routine must run before the tiles arrive; `:1512-1513`);
- when it sent no board this time because the client's cache was current (`:1542-1543`);
- at the very end for a segment of a gmap, right after `PLO_LEVELNAME` with the **gmap's**
  name, to point the client back at the gmap (`:1568-1572`).

A fourth case sends nothing at all: when the player is loaded and the client's cache time
equals the level's modification time, the function returns before any packet
(`:1499-1501`; upstream `042b7c8f`). On a **newmain** server the cache time is dropped, so the
board is always sent, for a level the player has not entered this session; the animated
tiles on a cached level do not animate on those clients otherwise (`:1490-1497`; upstream
`01072bbc`). The one-client original path has its own, shorter rule
(`server/src/player/PlayerClientOriginal.cpp:140-145`, `:175`). The tiles arrive as
**PLO_BOARDPACKET (101)**, announced by a **PLO_RAWDATA (100)** length packet.
A batched-changes form (style 2 in `server/src/level/Level.cpp:503-514`) would put board
changes inside this packet, but its use is commented out (the style stays 1 or 3,
`Level.cpp:495-499`). The server never sends that form.

### PLO_LEVELLINK (1) - Level Link/Warp

> ⚠️ **THE TRAP** ⚠️
>
> This packet does NOT use a length-prefixed GSTRING. Multiple client implementations
> have made this mistake. The string runs to the end of the packet; the only newline is the
> packet terminator (`server/src/level/Level.cpp:165`).
> If you read the first byte as a length, you will read 'l' from "level.nw".
> You will compute length = 108 - 32 = 76 and consume half the next packet. Do not do this.
>
> See [String Types: The PLO_LEVELLINK Trap](strings.md#the-plo_levellink-trap-) for details.

**Trigger**: Level entry, one packet per link. The modern-generation server sends links
only when it has no NPC-server, or the `clientsidelinks` option is set, or the level is a
sub-level of a big map (`server/src/player/PlayerClient.cpp:1550-1554`). In both generations
the links go out only inside the branch that sends the board: not when the client's cache is
current or the level was already entered this session (`PlayerClient.cpp:1501-1520`;
`PlayerClientOriginal.cpp:142-157`). The original-generation path sends them without the
NPC-server condition, but only in that branch.
```
[STRING: link_data] // Read-to-end string (NOT a GSTRING!)
```
**String Type**: Read to end of packet (NOT length-prefixed).

**Link Data Format**: "destlevel x y width height destx desty"
- destlevel: Target level name
- x, y: Link area position (tiles, 0-63)
- width, height: Link area size (tiles)
- destx, desty: Destination position (can be "playerx"/"playery" or numeric)

The server builds the string as `"{dest} {x} {y} {w} {h} {destx} {desty}"`
(`server/src/level/LevelLink.cpp:71-74`). `x`, `y`, `w` and `h` are numbers;
`destx` and `desty` are kept as strings. The reference server parses the last six space-separated
tokens as the numeric fields (`x y w h destx desty`); everything before them is the level
name, which may contain spaces (`server/src/level/LevelLink.cpp:82-98`).

**Important Server Behavior**:
- The client handles the warp when it walks into the link area.
- Special values: "playerx"/"playery" mean "keep player's current position" (a stored `-1` is sent as `playerx`/`playery`)

**How the original clients parse it** (2.00, 2.04, 2.05 rev2, 2.17.1, 2.22 and 2.31, static
reads in squirelworks' client-analysis notes, `version-profiles/plo-levellink-layouts.tsv`). Reported, not verified against the reference:
- The text is split on spaces and needs at least 5 fields; with fewer the client raises
  "Wrong link data!". `x y w h` are whole tiles read as floats. `destx` and `desty` are fields
  5 and 6, or empty, and a literal `-1` becomes `playerx` / `playery`.
- The destination level is **field 0** (reported). These clients do not take the last six
  tokens as the numbers, so a level name with a space cannot be linked to them, even though
  the reference parser accepts one (`server/src/level/LevelLink.cpp:82-98`).

### PLO_BADDYPROPS (2) - Baddy Properties
**Trigger**: Baddy properties change or player enters level
```
[GCHAR: baddy_id]    // Baddy identifier (leading byte)
[GCHAR: prop_id][value...] ...   // sequence of prop pairs
```

Baddy props use their **own** `BaddyProp` enum (GServer `LevelBaddy`), distinct from
player/NPC props. `getProps()` emits props 1..10 in order (prop 0 = ID is the leading byte):

| ID | Name | Payload |
|----|------|---------|
| 0 | ID | *(the leading byte; not repeated)* |
| 1 | X | `[GCHAR]` position.x()/8 (half-tile units) |
| 2 | Y | `[GCHAR]` position.y()/8 |
| 3 | TYPE | `[GCHAR]` baddy type id |
| 4 | POWERIMAGE | `[GCHAR: power][GCHAR: img_len][image]` — power byte **then** length-prefixed image |
| 5 | MODE | `[GCHAR]` BaddyMode |
| 6 | ANI | `[GCHAR]` animation index |
| 7 | DIR | `[GCHAR]` `(headDirection << 2) | direction` |
| 8 | VERSESIGHT | `[GCHAR: len][string]` |
| 9 | VERSEHURT | `[GCHAR: len][string]` |
| 10 | VERSEATTACK | `[GCHAR: len][string]` |

> Prop **4 (POWERIMAGE)** is a power byte followed by a length-prefixed image string.
> A parser can lose synchronization if it reads power as a bare byte. pyReborn reliably
> reads ID/X/Y/TYPE. Clients that only need the type can stop after prop 3.

**Original clients** (reported, not verified against the reference): an unknown baddy id
creates the baddy (2.05). What the 2.22 client does with the props (squirelworks'
client-analysis notes, `protocol/player-props.md` and `client-internals/baddies-222.md`):
- X and Y (1, 2) are clamped to 0 to 63.5 tiles (`server/src/level/LevelBaddy.cpp:207,211`)
  and also taken as the start position.
- POWERIMAGE (4): an empty image means the default image for the type.
- MODE (5): 0 walk, 1 look, 2 hunt, 3 hurt, 4 bumped, 5 die, 6 swamp shot, 7 hare jump,
  8 octopus shot, 9 dead (`server/include/level/LevelBaddy.h:72-86`). On mode 5 the server
  switches to 9 after 2 s (`server/src/level/LevelBaddy.cpp:289-298`), and 9 removes the
  baddy on the client.
- ANI (6) is, in 2.22, the AI step counter, not an animation frame: 44 when looking about
  starts, 16 when the hunt starts, then 0, 3, 2, 1 while chasing (the reference only stores
  the value, `server/src/level/LevelBaddy.cpp:307-309`).
- DIR (7) holds two directions: `v >> 2` the head, `v & 3` the body (the reference's
  `(headDirection << 2) | direction`, `server/src/level/LevelBaddy.cpp:167-168`). The notes
  give them the other way round and need a recheck against 2.22.
- Prop ids above 10 end the message (reported: a static read of the 6.03r7 handler, which has cases
  for ids 0 to 10 only, plus a lab kill test on 6.03r7 using mode 9; the same effect on 4.20r8 and
  2.22 in a later fuzz round; squirelworks' client-analysis notes,
  `protocol/lab-baddyprops-ganiscript-156-2026-11-19.md`). The reader returns at the first
  unknown id, so every prop after it in the same message is dropped. This differs from an unknown
  player prop id on 4.x to 6.x, which the notes report the client skips. A server must never write
  a baddy prop id above 10, and must put any prop that matters before it. The reference writes
  1 to 10 only, so the reference itself does not trigger it.

### PLO_NPCPROPS (3) - NPC Properties  
**Trigger**: NPC properties change or player enters level
```
[GINT3: npc_id]      // NPC identifier (3 bytes)
[GCHAR: prop_id][payload]...   // NPC property pairs (their OWN enum, not player props)
```

> NPCs use a **distinct `NPCProp` enum**. Prop 5 is RUPEES (not a direction), 17 is ID,
> 75/76/77 are X2/Y2/Z2. See the full table in [NPC Properties](npc-properties.md).

**Original clients** (2.05; reported, not verified against the reference): ids below 1000 are
level NPCs, created in the object level; 1000 and up are server-wide. A new NPC gets the
`playerenters` event if the player is in that level. In 2.05r2 the script prop (NPCPROP 1) is
applied only when the NPC has no script yet, though its bytes are still consumed. So the
SCRIPT prop cannot replace a script; the 1.31 to 2.03 clients had `PLO_NPCSETSCRIPT (26)` for
that (gs2lib `IEnums.h:195`; see [PLO_NPCSETSCRIPT (26)](#plo_npcsetscript-26---npc-set-script);
squirelworks' client-analysis notes, `protocol/packet-layouts.md` and
`protocol/payload-and-trigger-205r2.md`).

### PLO_LEVELCHEST (4) - Level Chest
**Trigger**: Player opens chest or enters level with chests
```
[GCHAR: opened]      // 1 = already opened by this account, 0 = unopened
[GCHAR: tile_x]      // Chest X coordinate (WHOLE tiles, 0-63)
[GCHAR: tile_y]      // Chest Y coordinate (WHOLE tiles, 0-63)
// present ONLY when opened == 0 (unopened chest announced on level entry):
[GCHAR: item_id]     // LevelItemType numeric id (see PLO_ITEMADD table)
[GCHAR: sign_index]  // associated sign index
```
**Two forms**:
- **3-byte form** (`opened == 1`): an already-opened chest, or the response to the player
  opening a chest. No trailing item/sign.
- **5-byte form** (`opened == 0`): an unopened chest announced on level entry, carrying the
  reward `item_id` and `sign_index`.

> Coordinates are **whole tiles**, not half-tiles. `PLI_OPENCHEST` must echo the same
> whole-tile coordinates. Otherwise, the server will not match the chest.

**Original clients** (2.05; reported, not verified against the reference): a closed chest
(`opened == 0`) with fewer than 5 bytes is dropped.
An opened chest draws nothing by itself; the chest graphic comes from the board tiles, so on
a board with no chest tiles the 3-byte form leaves no trace. That is why a level can show
no chests even though the server sent them (squirelworks' client-analysis notes,
`protocol/packet-layouts.md` and `client-internals/decomp-findings-2026-10-25-l/04-public-server-run.md`).

### PLO_LEVELSIGN (5) - Level Sign
**Trigger**: Player enters level with signs
```
[GCHAR: tile_x]      // Sign X coordinate (WHOLE tiles, 0-63)
[GCHAR: tile_y]      // Sign Y coordinate (WHOLE tiles, 0-63)
[ENCODED_TEXT...]    // Reborn sign-encoded text, to end of packet (NOT plain ASCII!)
```

> ⚠️ **The sign text is NOT plain ASCII.** The server encodes it with a custom alphabet and a
> button-symbol escape table (`encodeSign`/`decodeSign` in GServer `LevelSign.cpp`). Each
> encoded byte is `alphabet_index + 32` (a GCHAR). Reading it as a raw string gives
> garbage.

**Decoding**: For each byte, use `code = byte - 32`. If `code` is in the symbol code-table
(`ctab`), emit `#` followed by the mapped button symbol. Otherwise, emit
`signAlphabet[code]`. The decoder removes literal `#K` (code 13) sequences.

**Sign alphabet** (`signText`, verbatim — index 0 = 'A'):
```
ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!?-.,#>()#####"####':/~&### <####;\n
```

**Button-symbol escape tables**:
```
signSymbols = "ABXYudlrhxyz#4."
ctablen     = {1,1,1,1,1,1,1,1,2,1,1,1,2,2,1}
ctabindex   = {0,1,2,3,4,5,6,7,8,10,11,12,13,15,17}
ctab        = {91,92,93,94,77,78,79,80,74,75,71,72,73,86,86,87,88,67}
```
`signSymbols` are controller/keyboard glyphs (A/B/X/Y buttons, u/d/l/r dpad, etc.).

**Original clients** (2.05; reported, not verified against the reference): the packet needs
at least 2 bytes (the position); the text may be empty (squirelworks' client-analysis notes,
`protocol/packet-layouts.md`).

### PLO_LEVELNAME (6) - Level Name
**Trigger**: Player enters level
```
[STRING: level_name] // Current level name
```
The reference client reads this packet as the **level-data target**: chests, signs, links,
board, board changes, items, explosions, baddies and horses land in the level it names. A
`.gmap` name resolves to the player's own level. It does not set the NPC owner, which only
`PLO_SETACTIVELEVEL` sets. See [GMAP](gmap.md#client-level-targets).

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`, level-data section; not verified against the reference): the 2.05 client sets the named level, and also makes it the object
level (the level NPC and object packets apply to) when the server has no NPC server. See the note above for what the later reference client does with the name; the 2.05 behaviour here is reported for that build only.

### PLO_BOARDMODIFY (7) - Board Modification
**Trigger**: Another player modifies tiles, or a script/server-initiated board change is
sent to a player on a non-gmap level, or replayed to a player entering a level whose style
is `PLO_BOARDMODIFY` (clients before 2.1, or non-gmap clients before 4.0211; see
[Version-Gated Behavior](version-gated-behavior.md#level-entry-replay-path-sublevel-sendboardchangestoplayer-version-check-is-live)).
```
[GCHAR: start_x]     // Starting X coordinate (0-63)
[GCHAR: start_y]     // Starting Y coordinate (0-63)
[GCHAR: width]       // Modification width
[GCHAR: height]      // Modification height
[GSHORT: tile]...    // width*height tiles, one GSHORT each (row-major)
```
**Layer-prefixed variant**: script/server board changes (not plain client tile edits) may
prefix the packet with a 5th leading byte: if the first byte read is **>= 64**, it encodes
`layer + 64` and everything above shifts one field later. `LevelBoardChange::
getPropsForSingleLevel` (`server/src/level/LevelBoardChange.cpp:74-82`) builds the layered
and unlayered forms for server, script and respawn changes (`LevelBoardChange.cpp:57`) and
for the level-entry replay (`server/src/level/Level.cpp:525-528`). The relay of a player's
own edit is different: `msgPLI_BOARDMODIFY` forwards the client's raw bytes
(`<< (pPacket.text() + 1)`) to the other players
(`server/src/player/packets/PlayerClientPackets.cpp:134-135`). On a gmap that relay is not
`PLO_BOARDMODIFY`: it is `PLO_BOARDMODIFY2` with the sender's `mapX` and `mapY` prefixed,
sent to the nearby segments (`PlayerClientPackets.cpp:136-140`). A plain player edit never
sets the layer prefix.

**Source**: `server/src/level/LevelBoardChange.cpp:74-82` (build), `Level::alterBoard`
(`server/src/level/Level.cpp:1627`, tiles read via `readGShort()`).

**Original clients** (2.05; reported, not verified against the reference): the packet is
applied only when its length is at least `w × h × 2 + 4`. In a two-client capture with the
reference server (squirelworks' client-analysis notes, `protocol/packet-layouts.md`,
board-change-on-the-wire section), the capture showed the reporter receiving the first
`PLO_BOARDMODIFY` too. That is not what beta4's source does and may come from a different
server build: the reference relays the reported change to the other players only
(`server/src/player/packets/PlayerClientPackets.cpp:134-135`), so the reporter does not get it
back. 15.0 s later (`respawntime`, default 15; a 2x2 change only,
`server/src/level/Level.cpp:1687-1689`) it sends the original tiles to every client in the
level (`server/src/level/LevelBoardChange.cpp:52-57`).

### PLO_BOARDMODIFY2 (186) - Board Modification (GMAP / Map-Position Form)
**Trigger**: Board change on a gmap (the timed restore goes to the players in the cell of the
change, `server/src/level/LevelBoardChange.cpp:61`; the 3x3 `sendPacketToNearby` form is
commented out at `:63-69`), or replayed to a player entering a level. It is
the default replay form for clients 2.1 and later on a gmap, and for non-gmap clients from
4.0211 (`server/src/level/Level.cpp:490-499`; clients before 2.1, or non-gmap clients
before 4.0211, get `PLO_BOARDMODIFY` instead). See
[Version-Gated Behavior](version-gated-behavior.md#board-changes-two-different-code-paths-only-one-is-live)).
```
[GCHAR: mapX]        // GMAP segment column (0,0 for non-gmap levels)
[GCHAR: mapY]        // GMAP segment row
[GCHAR: start_x]     // Starting X coordinate (0-63)
[GCHAR: start_y]     // Starting Y coordinate (0-63)
[GCHAR: width]       // Modification width
[GCHAR: height]      // Modification height
[GSHORT: tile]...    // width*height tiles, one GSHORT each (row-major)
```
**Layer-prefixed variant**: when the change's layer is not 0, `{mapX}{mapY}{layer+64}{x}{y}{w}{h}{tiles}`
is built, with the `layer + 64` byte after `mapY` (`server/src/level/LevelBoardChange.cpp:86-96`).

**Source**: `LevelBoardChange::getPropsForMapClassic` (`server/src/level/LevelBoardChange.cpp:84-97`).
`mapX`/`mapY` are always present, even for non-gmap levels (where they resolve to `0,0`),
because `LevelBoardChange` objects always carry an explicit `MapPosition` (the function
returns an empty string without one, `LevelBoardChange.cpp:89-90`). A commented-out
`getPropsForMapNewMain()` sibling (`LevelBoardChange.cpp:99-106`) exists in source but is
**dead code**. The server never calls it or compiles it into the live send path. Do not implement
against it.

### PLO_OTHERPLPROPS (8) - Other Player Properties
**Trigger**: Other player's properties change
```
[GUSHORT: player_id] // Player identifier
[PROPERTY_DATA...]   // Player property updates
```

### PLO_PLAYERPROPS (9) - Own Player Properties  
**Trigger**: Own player's properties change
```
[PROPERTY_DATA...]   // Player property updates
```

### PLO_ISLEADER (10) - Level Leader Status
**Trigger**: Player becomes level leader
```
// No additional data
```
The reference never sends it for a level that is part of a gmap. `checkAndInformIfLevelLeader`
sends it to a player on a non-gmap level who is the leader or alone in it
(`server/src/player/PlayerClient.cpp:1665-1676`; upstream `042b7c8f`, before which a gmap
level always got one), and `leaveLevel` tells the next leader only when the level is not on a
gmap (`PlayerClient.cpp:1429-1437`). The one-client original path still sends it to the
leader or a single player (`PlayerClientOriginal.cpp:202-204`).

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): the leader client runs the level's baddies and timeouts. The 2.05 client
ignores the packet unless the player's level is the active level.

### PLO_BOMBADD (11) - Bomb Added
**Trigger**: Player places bomb
```
[GSHORT: player_id]  // Player who placed bomb (0 when the server placed it)
[GCHAR: x]           // X position, half-tiles (pixel / 8; tile * 2)
[GCHAR: y]           // Y position, half-tiles
[GCHAR: power]       // Bomb power
[GCHAR: timer]       // Time to explosion
```
The server-built form is `server/src/level/Level.cpp:2116`. The relay of a client's bomb
prepends the sender id to the client body (`server/src/player/packets/PlayerClientPackets.cpp:244`).

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): power is `v & 7`; bit 3 (value 8) marks the bomb as belonging to the
player whose id leads the packet (the decompiled reference client reads it so, `Preagonal/FourPlay/quattroplay/src/TClient.cpp:3565-3571`).

### PLO_BOMBDEL (12) - Bomb Removed
**Trigger**: Bomb explodes or is removed
```
[GCHAR: x]           // X position, half-tiles
[GCHAR: y]           // Y position, half-tiles
```
There is **no** player id. The server builds `>> x >> y` (`server/src/level/Level.cpp:2155`),
relays the client's `PLI_BOMBDEL` body unchanged (`PlayerClientPackets.cpp:255`), and uses the
same two bytes to roll back a refused bomb (`PlayerClientPackets.cpp:240`).

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): the client removes the bomb at exactly that point; there is no
tolerance.

### PLO_TOALL (13) - Chat Message
**Trigger**: Player sends public chat
```
[GSHORT: player_id]  // Sender player ID
[GCHAR: msg_len]     // Message length
[message]            // msg_len bytes
```
The server writes `>> (short)m_id >> (char)message.length() << message`
(`server/src/player/Player.cpp:1840`). Unlike the inbound packet, this form is truly
length-prefixed, but the length is that of the message after the inbound truncation quirk
described under PLI_TOALL.

### PLO_PLAYERWARP (14) - Player Warp
**Trigger**: Player warps to new location
```
[GCHAR: x]           // New X position, half-tiles (pixel / 8; tile * 2)
[GCHAR: y]           // New Y position, half-tiles
[STRING: level_name] // New level name
```
`x` and `y` are `PropertyTileCoordinate` values: the server writes `pixel / 8` as one
GCHAR, clamped to -16 to 111.5 tiles, and nudges -11 tiles to -10.5. The sign rule is under
[Data Types](data-types.md#coordinate-frames-in-gmaps)
(`server/src/utilities/PropertySerializers.cpp:484-509`, sent at
`server/src/player/PlayerClient.cpp:1311`).

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`, player-state section; not verified against the reference): the warp stays pending until the level data arrives; the client does
not move the player on this packet alone. The reference server sends `PLO_PLAYERWARP` and the level data back to back (`server/src/player/PlayerClientOriginal.cpp:53-56`).

### PLO_WARPFAILED (15) - Warp Failed
**Trigger**: Player warp attempt fails
```
[STRING: level_name] // The level that could not be loaded
```
The server writes `<< levelName` (`server/src/player/PlayerClient.cpp:1225`, `:1251`;
`PlayerClientOriginal.cpp:83`, `:95`), and `<< level->levelName` from `enterLevel`
(`server/src/player/PlayerClient.cpp:1338`, `:1350`, `:1365`). A client level warp is also
refused with it, without trying to warp, when an NPC server runs and `clientsidelinks` is off
(`server/src/player/packets/PlayerClientPackets.cpp:64-68`; see
[PLI_LEVELWARP](#pli_levelwarp-0---level-warp-request)).

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): the 2.05 client ignores the text and shows a short failed-warp state.

### PLO_DISCMESSAGE (16) - Disconnect Message
**Trigger**: The server disconnects the player
```
[STRING: reason]     // Disconnect reason
```

The reference sends it and then deletes the player (`server/src/player/Player.cpp:499-510`).

`PLO_UPGRADEURL (169)`: when sent along with a disconnect, the reconnect button becomes
"Upgrade" and opens the URL (gs2lib `IEnums.h:290`). The reference never sends it.

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; `protocol/packet-ids.md`; not verified against the reference): the text is stored as the disconnect reason; the server is expected to
close the connection after it. Clients from 2.17 on also handle `PLO_UPGRADEURL (169)`:
its text is a URL that is stored, and with a disconnect the reconnect button becomes
"Upgrade" and opens it.

### PLO_HORSEADD (17) - Horse Added
**Trigger**: The server spawns a horse
```
[GCHAR: x]           // X position, half-tiles
[GCHAR: y]           // Y position, half-tiles
[GCHAR: dir_bush]    // (bushes << 2) | direction
[STRING: image]      // Horse image
```
There is no player id. The server-built form is `LevelHorse::getPacket`
(`server/include/level/LevelHorse.h:30-35`, sent at `server/src/level/Level.cpp:2384`).
The relay forwards the client's `PLI_HORSEADD` body unchanged
(`PlayerClientPackets.cpp:268`).

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`, level-data section; not verified against the reference): the 2.05 client caps the bush count at 6 and adds `.gif` when the image
name has no extension. The reference server applies no bush cap (`server/src/player/packets/PlayerClientPackets.cpp:273`).

### PLO_HORSEDEL (18) - Horse Removed
**Trigger**: The server destroys a horse
```
[GCHAR: x]           // X position, half-tiles
[GCHAR: y]           // Y position, half-tiles
```
There is no player id (`server/src/level/Level.cpp:2407`;
`server/src/player/packets/PlayerClientPackets.cpp:286`).

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): the 2.05 client removes any horse within 2 tiles of that point, not only
one at the exact position. The reference server removes only a horse at exactly that position (`server/src/level/Level.cpp:2421-2429` at GServer-v2 beta4).

### PLO_ARROWADD (19) - Arrow Added
**Trigger**: Player fires arrow
```
[GUSHORT: player_id] // Player who fired
[GCHAR: x]           // Starting X position, half-tiles
[GCHAR: y]           // Starting Y position, half-tiles
[GCHAR: flags]       // Direction and flags
[GCHAR: sprite]      // Arrow sprite
[GCHAR: power]       // Arrow power
```

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): the receiver needs at least 5 bytes after the player id and decodes
the last byte as `b − 33`. The v6 engine does the same
(`Preagonal/FourPlay/quattroplay/src/TClient.cpp:5416-5427`).

### PLO_FIRESPY (20) - Fire Spy
**Trigger**: Player uses fire spy
```
[GUSHORT: player_id] // Player who used fire spy
[GCHAR: length_power] // Length and power data
```

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): the receiver uses only the length part (`byte >> 3`); the low 3 bits
are ignored. This is reported for the 2.05 client; the v6 engine
(`Preagonal/FourPlay/quattroplay/src/TClient.cpp:3753-3774`) and the reference
(`server/src/player/packets/PlayerClientPackets.cpp:321-337`) also use the low 3 bits as the power.

### PLO_THROWCARRIED (21) - Throw Carried Object
**Trigger**: Player throws carried object
```
[GUSHORT: player_id] // Player who threw object
```

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): the packet is dropped when the player id is unknown to the client. The v6 engine does the same
(`Preagonal/FourPlay/quattroplay/src/TClient.cpp:3739-3743`).

### PLO_ITEMADD (22) - Item Added
**Trigger**: A player drops an item or the server spawns one
```
[GCHAR: x * 2]       // X position (half-tiles; tile = value/2)
[GCHAR: y * 2]       // Y position (half-tiles)
[GCHAR: item_id]     // NUMERIC LevelItemType id (0-24), NOT a length-prefixed string
```

> `item_id` is a single numeric byte. The `LevelItemType` table below maps it. It is
> **not** a string. (`PLI_ITEMADD (12)` uses the same `[x*2][y*2][item_id]` layout.)

**LevelItemType table** (`LevelItem.h`, index = id):

| id | name | id | name | id | name |
|----|------|----|------|----|------|
| 0 | greenrupee | 9 | shield | 18 | lizardsword |
| 1 | bluerupee | 10 | sword | 19 | goldrupee |
| 2 | redrupee | 11 | fullheart | 20 | fireball |
| 3 | bombs | 12 | superbomb | 21 | fireblast |
| 4 | darts | 13 | battleaxe | 22 | nukeshot |
| 5 | heart | 14 | goldensword | 23 | joltbomb |
| 6 | glove1 | 15 | mirrorshield | 24 | spinattack |
| 7 | bow | 16 | glove2 | | |
| 8 | bomb | 17 | lizardshield | | |

### PLO_ITEMDEL (23) - Item Removed
**Trigger**: A player picks up an item or the server destroys one
```
[GCHAR: x]           // X position, half-tiles
[GCHAR: y]           // Y position, half-tiles
```
The server writes `pixel / 8` (`server/src/level/Level.cpp:2497`) and `tile * 2` for the
rollback of a refused drop (`server/src/player/packets/PlayerClientPackets.cpp:361`).

### PLO_NPCMOVED (24) - NPC Moved (Level Change)
**Trigger**: An NPC warps to a different level. The server sends it to **all** players
(`PLTYPE_ANYPLAYER`), not only to those in the old level. A gmap is one level, so an NPC
that crosses a seam inside a gmap does not trigger it. That crossing is a props update
(X2/Y2 and the changed `GMAPLEVELX`/`GMAPLEVELY`); see [GMAP](gmap.md#npc-framing-on-a-gmap).
```
[GINT3: npc_id]      // NPC identifier (3 bytes)
[GCHAR: x / 8]        // NPC's OLD position in the level it's leaving, in half-tiles
[GCHAR: y / 8]        // (captured BEFORE removal from the old level)
[STRING: new_level]   // The NEW level name being warped to, to end of packet
```
> The previous version of this document incorrectly specified only a bare NPC id.
> The packet carries the NPC's old position and the destination level name.

**Source**: the level-change routine in `server/src/object/NPC.cpp:205-210`:
```cpp
>> (int)id >> (char)(localPosition.x() / 8) >> (char)(localPosition.y() / 8) << destinationLevel->levelName
```
Here, `localPosition` is the position in the level that the NPC leaves. The server captures
it after removing the NPC from the old level and before it sets the new one.

### PLO_SIGNATURE (25) - Player Signature
**Trigger**: The server sends it once during login, before the server-mode packets
(`server/src/player/Player.cpp:758`)
```
[GCHAR: signature]   // Always 73 (0x49): "more than eight players will be playing"
```

**What the original clients do with the byte** (reported by squirelworks' client-analysis notes, `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): in 2.17 to 2.31, `1` makes the client quit; `0`
makes it quit unless it is connected to the loopback address; every other value, the
reference's 73 included, is ignored. So a server should not send 0 or 1 here; the
reference sends 73 (`server/src/player/Player.cpp:758`).

### PLO_NPCSETSCRIPT (26) - NPC Set Script
**Trigger**: Not sent by the reference server. The enum comment gives the layout and
says the packet existed in clients 1.31 to 2.03, where it hot-swapped an NPC's script
(gs2lib `IEnums.h:195`). The server notes the same range
(`server/src/object/NPC.cpp:992`).
```
[GINT3: npc_id]      // NPC identifier (3 bytes)
[STRING: script]     // New NPC script
```

### PLO_BADDYHURT (27) - Baddy Hurt
**Trigger**: A client reports hitting a baddy. The server relays it to the level leader
only, not to the whole level (`server/src/player/packets/PlayerClientPackets.cpp:547-557`).
```
[GCHAR: baddy_id]    // Baddy identifier
[GCHAR: hurt_dx]     // Knockback X (midpoint 64)
[GCHAR: hurt_dy]     // Knockback Y (midpoint 64)
[GCHAR: damage]      // Damage in half-hearts
```
The server forwards the client's `PLI_BADDYHURT` body (`pPacket.text() + 1`) without
reading it. The field names come from the commented-out reads at
`PlayerClientPackets.cpp:552-555`.

### PLO_FLAGSET (28) - Flag Set
**Trigger**: Server or player sets a flag
```
[STRING: flag_data]  // "flag_name=value", or "flag_name" alone for a flag with no value
```

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`, player-state section; not verified against the reference): the body may be `name` alone or `name=value` (the reference server sends `name` alone for a flag with no value, `server/src/player/Player.cpp:1014`). The 2.05 client adds the
flag **only if it is not already set**, so a `PLO_FLAGSET` for an existing name does not
change its value on that client. To change a value, delete the flag first with
`PLO_FLAGDEL (31)`. The reference server does not send `PLO_FLAGDEL` before a changing `PLO_FLAGSET` (`server/src/player/Player.cpp:1020`, `:1060`).

### PLO_NPCDEL (29) - NPC Deleted
**Trigger**: The server removes an NPC from the level
```
[GINT3: npc_id]      // NPC identifier (3 bytes)
```
The server writes `>> (int)` (`server/src/Server.cpp:1656`).

### PLO_FILESENDFAILED (30) - File Send Failed
**Trigger**: Requested file could not be sent. The 3D client depends on it, see
[3D Client Connection](3d-client-torque-connection.md).
```
[STRING: filename]   // Failed file name
```

### PLO_FLAGDEL (31) - Flag Deleted
**Trigger**: The server removes a flag
```
[STRING: flag_name]  // Flag name to delete
```

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): the body is the rest of the message, the flag name only; the client
removes the flag.

### PLO_SHOWIMGPLAYER (32) - Show Image
**Trigger**: Player displays image. The server relays the client's `PLI_SHOWIMGPLAYER` body to the
nearby players (`server/src/player/packets/PlayerClientPackets.cpp:833`).
```
[GSHORT: player_id]  // Player showing image
[IMAGE_DATA...]      // The client's showimg body, unchanged
```
The NPC form of this packet is `PLO_SHOWIMGNPC (166)`.

**Reported client behaviour** (squirelworks' client-analysis notes, `client-internals/decomp-findings-2026-10-25-g/01-id24-image-list.md`; not verified against the reference): the receiver applies the record format described under
`PLI_SHOWIMGPLAYER (24)` to that player's images. A new image starts with layer 1, colours 200
each, zoom 10 and mode 0, and fields other than the name apply only to an image that already
exists. The v6 engine confirms the last rule
(`Preagonal/FourPlay/quattroplay/src/TServerPlayer.cpp:837-882`).

### PLO_NPCWEAPONADD (33) - NPC Weapon Added
**Trigger**: Player gains a weapon (login, or a script gives it)
```
[GCHAR: name_len]    // Weapon name length
[STRING: name]       // Weapon name
[GCHAR: 0]           // NPCProp::IMAGE, the prop id
[GCHAR: image_len]   // Image name length
[STRING: image]      // Weapon image
// then, one of:
[GCHAR: 1][GSHORT: script_len][script]       // NPCProp::SCRIPT: a classic weapon, no bytecode
[GCHAR: 74][GSHORT: classes_len][classes]    // NPCProp::CLASS: bytecode weapons; omitted with no classes
```
The packet is a weapon name followed by an NPC-prop stream. There is no weapon-type or
script-type byte. A weapon without bytecode sends its script when the client is 5.07 or
older. A weapon with bytecode on a modern-generation server sends the joined class list
(`server/src/object/Weapon.cpp:192-195`). A second packet then tells the client how to
load the code: `PLO_LOADSCRIPT (197)` for clients 5.07 and later, `PLO_WEAPONHASH (193)`
for clients from 4.042 up to 5.07, and the bytecode itself below 4.042 (`Weapon.cpp:201-207`). The client fetches the code with
`PLI_UPDATEWEAPON (158)`; the answer is `PLO_HEADEREDBYTECODE (140)` or `PLO_WEAPONBYTECODE (132)`.
A default weapon (`PLO_DEFAULTWEAPON (43)`) skips all of this.

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; public-server run in `client-internals/decomp-findings-2026-10-25-l/04-public-server-run.md`; not verified against the reference): a weapon name the player already holds is ignored, so re-sending a
weapon does not replace its script. A new weapon gets the `playerenters` event. In the
classic script, line breaks are `§`. That is byte `A7` from a Latin-1 server and the two bytes
`C2 A7` from a UTF-8 server. GServer-v2 sends `PLO_NPCWEAPONDEL` before re-registering a changed weapon (`server/src/Server.cpp:2507-2509`) and joins class client-side scripts to a weapon's script with the single byte `A7` (`server/src/object/Weapon.cpp:336`).

### PLO_NPCWEAPONDEL (34) - NPC Weapon Deleted
**Trigger**: The server removes a weapon from the player
```
[STRING: weapon_name] // Weapon to remove
```

### PLO_RC_ADMINMESSAGE (35) - Admin Message
**Trigger**: Server sends admin message
```
[STRING: message]    // Admin message text
```

**Text format**: `<title>:` + byte `0xA7` (the line break) + text. For an admin message the
title is `Admin <account>` (`server/src/player/packets/PlayerRCPackets.cpp:298,308`); the
same id also carries `Server message:` and `Word Filter:` notices
(`server/src/player/Player.cpp:1860,1870`). Already listed in the RC table. Reported: the 2.05
client shows it as an admin message (squirelworks' client-analysis notes,
`protocol/chat-pm-rc.md`, admin-and-staff section).

### PLO_EXPLOSION (36) - Explosion
**Trigger**: Explosion occurs
```
[GSHORT: player_id]  // Player who caused explosion (0 when the server caused it)
[GCHAR: radius]      // Explosion radius
[GCHAR: x]           // X position, half-tiles
[GCHAR: y]           // Y position, half-tiles
[GCHAR: power]       // Explosion power
```
(`server/src/level/Level.cpp:2241`; the relay of a client's explosion is
`server/src/player/packets/PlayerClientPackets.cpp:872`.)

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): the 2.05 client takes `power & 7`, clamped to 1 to 3, and bit 3 (value
8) as "owned by that player" (the decompiled reference client does the same, `Preagonal/FourPlay/quattroplay/src/TClient.cpp:3599-3605`).

### PLO_PRIVATEMESSAGE (37) - Private Message
**Trigger**: Player receives PM
```
[GSHORT: from_id]    // Sender player ID (reborn short — ((b1-32)<<7)|(b2-32), NOT raw big-endian)
[CSV body...]        // toCSV: "","Private message:",<msg>   (or "Mass message:")
```

> There are two important details. First, `from_id` is a **GSHORT** (reborn-encoded), not
> a raw 16-bit big-endian value. If you decode it as `(b0<<8)|b1`, you get incorrect IDs.
> Second, the body is a quoted-CSV structure (`"","Private message:",<msg>`, with a blank
> first item, `server/src/player/Player.cpp:1282-1283`), not a bare message string.

**What the original clients parse** (reported in squirelworks' client-analysis notes, `protocol/chat-pm-rc.md`; not verified against the reference). The 2.05 client reads the body after `from_id` as a
quoted, comma-separated list and shows the type before the message (for a message containing a line break the reference server sends more than two items after a blank first one, `server/src/player/Player.cpp:1267-1286`, so which items the 2.05 client takes is not settled). The type is
a label shown before the text: `"Private message:"`, `"Mass message:"`, `"Server Message:"`,
`"Guild message:"`, or empty. Mass and guild PMs are the same packet with a different label.

### PLO_PUSHAWAY (38) - Push Away
**Trigger**: A force pushes the player. The reference server never sends it
(it appears only in the packet-name list, `server/src/player/Player.cpp:112`).
```
[GCHAR: dx]          // dx * 0.0625 - 4.0 tiles, so -2.0 to 2.0 in 1/16-tile steps
[GCHAR: dy]          // same encoding
```
The layout is from the enum comment (gs2lib `IEnums.h:207`).

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): the 2.05 client decodes each byte as `v / 16 - 4`, where `v` is the value after the usual `- 32`, and ignores the
packet unless the player's level is the active level. The v6 engine decodes the bytes differently, as `(byte - 32) * 0.5 - 1.5`
(`Preagonal/FourPlay/quattroplay/src/TClient.cpp:5353-5359`), so the formula depends on the build.

### PLO_LEVELMODTIME (39) - Level Modification Time
**Trigger**: The server sends it unsolicited on every level entry, after the board and
chests, so the client can cache the level (`server/src/player/PlayerClient.cpp:1566`;
`PlayerClientOriginal.cpp:163`, only when it sent the board)
```
[GINT5: mod_time]    // Level modification timestamp
```

**Reported client behaviour**, which differs by build (squirelworks' client-analysis notes, `protocol/packet-layouts.md` and `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference). 2.05 needs exactly 5 bytes (`GINT5`) and
writes the level to its web-level cache with that time. 2.17 to 2.31 do not parse the body;
they hand the rest of the packet to the active gmap or level object, if one exists.
In 2.05 captures against the reference server, an empty `PLO_LEVELBOARD`
appeared around the board and `PLO_LEVELMODTIME` on level entry. GServer-v2 beta4 sends the blank board before the board data (`PlayerClient.cpp:1514-1515`) or instead of it (`:1544-1545`); the server build behind those captures is not known.

### PLO_HURTPLAYER (40) - Hurt Player
**Trigger**: Player takes damage
```
[GSHORT: attacker_id] // Attacking player ID (0 for environment/self)
[GCHAR: hurt_dx]      // Knockback X direction
[GCHAR: hurt_dy]      // Knockback Y direction
[GCHAR: power]        // Damage in HALF-HEARTS
[GINT3: npc_id]       // NPC ID (3 bytes — NOT 4) if NPC caused the damage
```

> **The server is a pure relay for PvP.** It forwards `PLO_HURTPLAYER` to the victim. The
> victim's client decrements its own `CURPOWER` and rebroadcasts. `power` is in half-hearts.
> `PLI_HURTPLAYER (26)` has the identical field layout (with `victim_id` instead of
> `attacker_id`), `npc_id` also a **GINT3 (3 bytes)**.

**Knockback bytes, both sides.** The reference server writes the knockback around a midpoint
of 64. When it builds a hit itself, for a script `hitplayer`, it takes the direction from
the hit point to the player, normalises it, pushes it out 4 tiles, and writes
`(int16)(dx * 16) + 64` and `(int16)(dy * 16) + 64` through the GCHAR writer, so the bytes
on the wire are the value plus 32 (`Server::hitPlayer`, `server/src/Server.cpp:1977-2012`;
the encoding at `:2002-2003`, the packet at `:2011` with attacker id 0, the power as given,
and the NPC id as a GINT3). The decompiled official client reads the two bytes back by
subtracting `0x60` (96, the server's 64 plus the 32 of the G-encoding) and scaling by
`0.0625`: `(byte - 0x60) * 0.0625`, a range of -4 to 4 tiles in 1/16 steps
(`Preagonal/FourPlay/quattroplay/src/TClient.cpp:5298-5317`, the two reads at `:5305-5306`;
the factor is `DOUBLE_00402550 = 0.0625`, `Preagonal/FourPlay/quattroplay/src/TInitStatics.cpp:1245`).
So a byte of 96 is no knockback. The power byte is read as `byte - 0x20` times
`DOUBLE_00402410` (`:5307`), and an NPC id follows only when the packet is longer than 7 bytes
(`:5308-5313`). The same 64 midpoint is the `(dx + 4) × 16` form that the clients write in
`PLI_HURTPLAYER`.

Reported by squirelworks for the 2.05 client, not verified against the reference (squirelworks' client-analysis notes, `protocol/packet-layouts.md`, hits section):
- `dx` and `dy` decode as `(byte − 0x60) / 16`, knockback −4 to 4; `power` decodes as
  `(byte − 32) / 2` hearts, capped at 1.0 per hit.
- With 6 or more bytes after the player id, the hit came from an NPC, and distance is
  measured from that NPC instead of the attacking player.
- The hit applies only when the attacker (player or NPC) is within 10 tiles and the local
  player can be hurt at that moment. The v6 engine we hold applies no distance gate to this
  packet.
- 40 and `PLO_HITOBJECTS (46)` share one handler with a flag that picks the layout; the same
  handler takes UDP id 21 (the GS1 `hitplayer` peer message, squirelworks' client-analysis notes, `protocol/udp-p2p.md`).

### PLO_STARTMESSAGE (41) - Start Message
**Trigger**: Sent once at login with the server's start message
(`server/src/player/PlayerClient.cpp:528`). The enum comment says 6.037 does not handle it.
```
[STRING: message]    // Server start message, to end of packet
```

The text is HTML in the reference (`server/src/Server.cpp:879`).

**Reported client behaviour** (squirelworks' client-analysis notes, `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): in 2.17 to 2.31 the text may also be RTF. The client trims it and stores it
as `servermessage.rtf` or `servermessage.html`. Only when it differs from the stored copy is
the file rewritten and shown in the start-message viewer, so an unchanged message is not
shown again on the next login.

### PLO_NEWWORLDTIME (42) - New World Time
**Trigger**: The server broadcasts the world time to all players every 5 seconds
(`server/src/Server.Init.cpp:183`)
```
[GINT4: time]        // New-world time, 4 bytes (CString::writeGInt4)
```

### PLO_DEFAULTWEAPON (43) - Default Weapon
**Trigger**: Player gains default weapon
```
[GCHAR: weapon_type] // LevelItemType id of the default weapon (0-24, see the PLO_ITEMADD table)
```
(`server/src/object/Weapon.cpp:177`.)

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): the byte is the item index 0 to 24 (bow, bomb, sword and so on), and the
client adds that built-in weapon.

### PLO_HASNPCSERVER (44) - Has NPC Server
**Trigger**: Server indicates NPC-Server presence
```
// No additional data - informs client not to update NPC props
```

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-ids.md` and `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): after this packet the client stops applying NPC props itself; it also changes which level `PLO_LEVELNAME (6)` makes the object level (reported for the 2.05 client, see that section).

### PLO_FILEUPTODATE (45) - File Up To Date
**Trigger**: Requested file is current
```
[STRING: filename]   // Current file name
```

### PLO_HITOBJECTS (46) - Hit Objects
**Trigger**: Weapon hits objects/NPCs
```
[GSHORT: player_id]  // Player who hit (0 for an NPC source)
[GCHAR: power]       // Hit power
[GCHAR: x]           // X position, half-tiles (tile * 2)
[GCHAR: y]           // Y position, half-tiles
[GINT3: npc_id]      // NPC ID, only when an NPC caused the hit (3 bytes)
```
(`server/src/Server.cpp:1968` for the player form, `:1974` for the NPC form.)

Reported by squirelworks for the 2.05 client, not verified against the reference (squirelworks' client-analysis notes, `protocol/packet-layouts.md`, hits section): `power` is `(byte − 32) / 2`, capped at 1.0. It hurts the
local player only when the player's centre is within 2 tiles of `(x, y)` on each axis.
The v6 engine also gates this packet on the distance per axis
(`Preagonal/FourPlay/quattroplay/src/TClient.cpp:5324-5334`).

### PLO_STAFFGUILDS (47) - Staff Guilds
**Trigger**: Server sends staff guild information at login
```
[STRING: guild_data] // the names joined with commas; a name is quoted only if it holds a comma, quote, backslash or non-printable byte; no trailing comma
```
The layout is what the reference builds with `string::toCSV`
(`server/src/player/PlayerClient.cpp:535`, `server/include/utilities/StringUtils.h:975-1013`).

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/chat-pm-rc.md`, admin-and-staff section; `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): the 2.05 and 2.17 to 2.31 clients store the list as the staff-guild
list. The v6 engine does the same
(`Preagonal/FourPlay/quattroplay/src/TClient.cpp:2758-2761`).

### PLO_TRIGGERACTION (48) - Trigger Action
**Trigger**: The server runs a trigger action for a level, or a player sends one
```
[GSHORT: player_id]  // Sending player (0 when the server or an NPC sent it)
[GINT3: npc_id]      // Source NPC
[GCHAR: x]           // X position, pixel / 8
[GCHAR: y]           // Y position, pixel / 8
[STRINGLIST: action,params...]   // CSV: the action name, a comma, then the parameters
```
The enum comment gives the same layout (gs2lib `IEnums.h:217`). The server and NPC form is
built in `server/src/Server.cpp:2020` and `:2030`. When a **player** triggers an action,
the server relays it to the other players in the level with `>> (short)m_id` followed by the
client's `PLI_TRIGGERACTION` body unchanged (`PlayerClientPackets.cpp:1335`). That body
starts with the same GINT3 npc, GCHAR x and GCHAR y (`PlayerClientPackets.cpp:1080-1081`), so
every form carries all five fields. It does that
only when the `sendplayertriggers` option is on (the default).

Reported by squirelworks for the 2.05 client, not verified against the reference (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; `protocol/payload-and-trigger-205r2.md`): it needs more than 5 bytes. The `action` event fires on
the local player's scripts only when the source (the NPC if `npc_id > 0`, else the sending
player) is within 10 tiles (the v6 engine applies that gate to a player source only,
`Preagonal/FourPlay/quattroplay/src/TClient.cpp:4937-4948`); the text is split at the first comma. For the player's own
weapon scripts, 2.05r2 adds a second gate: the target must be strictly within 2 tiles of the
player's (1.5, 2) anchor on each axis, and the source must not be the local player. Accepted
events are queued, and a duplicate of a pending action name is dropped.

### PLO_PLAYERWARP2 (49) - Player Warp v2
**Trigger**: Player warps with GMAP coordinates
```
[GCHAR: x]           // X position (half-tiles, x*2)
[GCHAR: y]           // Y position (half-tiles)
[GCHAR: z]           // Z position (serialized)
[GCHAR: gmap_x]      // GMAP segment column (mapPosition.x())
[GCHAR: gmap_y]      // GMAP segment row (mapPosition.y())
[STRING: level_name] // Target level/gmap name, to end of packet — DON'T forget this field
```

> The trailing level name (e.g. `"chicken.gmap"`) is easy to miss. The server appends
> `<< level->levelName` after `gmap_y`. Several parsers stopped at `gmap_y` and dropped it.

**Reported client behaviour** (2.17 to 2.31; squirelworks' client-analysis notes, `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): `z` is read and not used. `gmap_x` and `gmap_y` apply only
when the level name ends in `.gmap`. They are clamped to the map's grid, and the name is
replaced by the level in that cell.

### PLO_ADDPLAYER (55) - Add Player (Legacy)
**Trigger**: Player joins server (pre-v5.07)
```
[PLAYER_DATA...]     // Player information
```
The RC form is different. One layout serves every RC version; the builders have no version
branch (`server/src/player/Player.cpp:801`, `:836-841`, `PlayerClient.cpp:1404-1408`):
```
[GSHORT: player_id]
[GCHAR: len][STRING: account]
[GCHAR: 20][GCHAR len][STRING: level]      // LEVEL; the gmap name for a player on a gmap
[GCHAR: 53][GCHAR: status]                 // PLAYERLISTSTATUS, 0 until the player sets one
[GCHAR: 0][GCHAR len][STRING: nickname]    // NICKNAME
[GCHAR: 82][GCHAR len][STRING: community]  // COMMUNITYNAME, the account name by default
```
For the level, `getLevelName()` returns the gmap name on a gmap and the saved account level
while the player has no level yet (`PlayerClient.cpp:1169-1176`). See
[RC & NC Protocols](rc-nc-protocols.md#rc-addplayer-fields-and-when-it-is-sent).

### PLO_DELPLAYER (56) - Delete Player (Legacy)
**Trigger**: Player leaves server (pre-v5.07)
```
[GUSHORT: player_id] // Player who left
```

### PLO_LARGEFILESTART (68) - Large File Start
**Trigger**: The server starts a large file transfer (file > 32000 bytes)
```
[STRING: filename]   // File being transferred (raw, to end of packet)
```

> The total size is **not** in this packet. It arrives separately as `PLO_LARGEFILESIZE (84)`.
> Full chunked sequence for a large file:
> ```
> PLO_LARGEFILESTART (68): [filename]
> PLO_LARGEFILESIZE  (84): [GINT5 total_size]
>   ...then per 32000-byte chunk:
>   PLO_RAWDATA (100): [GINT3 chunk_packet_len]
>   PLO_FILE    (102): [GINT5 modtime][GCHAR name_len][name][chunk_data][0x0A]
> PLO_LARGEFILEEND   (69): [filename]
> ```

**Reported client behaviour** (squirelworks' client-analysis notes, `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): in 2.17 to 2.31 the client stores the name; 2.31 also clears the stored
size.

### PLO_LARGEFILEEND (69) - Large File End
**Trigger**: Large file transfer completes
```
[STRING: filename]   // Completed file name (raw, to end of packet)
```

**Reported client behaviour** (squirelworks' client-analysis notes, `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): in 2.17 to 2.31 the client processes the accumulated stream as one received file only if the name equals the one stored from 68. A mismatched name drops it.

### PLO_RC_CHAT (74) - RC Chat
**Trigger**: RC client chat message
```
[STRING: message]    // RC chat message
```

**Game clients** (reported, not verified against the reference): 3.153, 4.x, 5.00r7 and 6.x
also handle this id, and raise it to script as an RC-chat event (squirelworks' client-analysis
notes, `protocol/v3x-clients.md`).

### PLO_PROFILE (75) - Player Profile
**Trigger**: Profile information response. The game server builds it from the list server's answer (`SVI_PROFILE`), `server/src/ServerList.cpp:690-806` at GServer-v2 beta4 (fd46f2b7).
```
[GCHAR: len][STRING: account]   // field 0, the profile's owner
[GCHAR: len][STRING: ...]       // fields 1-9, the list server's nine fields, PLI_PROFILESET order
[GCHAR: len][STRING: online]    // "<h> hrs <m> mins <s> secs", always appended
[GCHAR: len][STRING: ...]       // then more lines: for clients below 2.1 the fixed stat list
                                // (kills, deaths, max power, rating, AP, rupees, sword power, spin);
                                // for later clients the configured profile variables, "caption=value"
```

The server drops the answer when the requester or the profile's owner is no longer on the server (`server/src/ServerList.cpp:695-701`). It no longer skips an owner who is a 6.015 or later client; that check is gone from the fd46f2b7 code, so the packet is sent whatever the owner's version. A request made by a script (see `PLI_SENDTEXT`) is answered with `PLO_SERVERTEXT` instead (`server/src/ServerList.cpp:703-741`). The enum comment says 6.037 does not handle the packet (gs2lib `IEnums.h:244`).

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/chat-pm-rc.md`, profiles section, and `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): the body is a run of `GCHAR length + text` fields read to the end of
the packet, in the same order as `PLI_PROFILESET`. The 2.05 client needs at least 10 fields (the reference server always sends 11 or more);
with fewer it ignores the packet. It drops field 0 and saves fields 1 to 9 to a local
per-account profile file. The 2.17 to 2.31 clients deliver it to the open profile window
of that account, or to the best match in the player list. The profile window's in-game stats come from the appended lines above.

### PLO_NPCSERVERADDR (79) - NPC-Server Address
**Trigger**: Sent to an RC login that holds the NPC-control right, when the server has an
NPC-server (`NPCServer::sendNCLoginToPlayer`, `server/src/npcserver/NPCServer.cpp:133`).
```
[GSHORT: npcserver_id] // Player id of the NPC-server account
[STRING: address]      // "<ip>,<port>", to end of packet
```
The address is the NPC-server host, or the player's own IP when the player connects from the
NPC-server's machine. The enum comment says 5.07 and later clients do not handle it
(gs2lib `IEnums.h:248`).

### PLO_SERVERTEXT (82) - Server Text Response
**Trigger**: Response to PLI_REQUESTTEXT/PLI_SENDTEXT
```
[STRING: response]   // Server text response
```

**What the original clients do with it** (reported, not verified against the reference): 3.153
raises it to script as the `receivetext` event; 5.00r7 also feeds its buddy list from it
(squirelworks' client-analysis notes, `protocol/v3x-clients.md` and `protocol/v5x-clients.md`).

**Scripted profile reply.** The game server reads the list server's `SVI_PROFILE` answer as for a classic profile
(requester id, owner account, nine length-prefixed fields) and turns it into one
`PLO_SERVERTEXT` line for the requester (`server/src/ServerList.cpp:703-741`). The line is
quoted CSV and starts with the calling weapon's name:
```
<weapon>,lister,profile,<account>,<name>,<age>,<sex>,<country>,<messenger>,<email>,<url>,<hangout>,<quote>,"<H> hrs <M> mins <S> secs"[,<var>,...]
```
`<account>` is the profile owner. The online time is appended pre-quoted, with `H` hours,
`M` minutes and `S` seconds from the owner's online seconds. Each `<var>` is one
`profilevars` entry as `caption=value`, CSV-quoted where needed
(`server/src/ServerList.cpp:41-161`). An entry written `caption=variable` keeps its caption,
and an empty caption becomes a space (`ServerList.cpp:62-71`). A bare default name (for
example `playerkills`) gets its lowercase converted caption, `kills=5`. A bare name that is
not a default gives `name=value`. The stock rows read `Kills:=5` only because the stock
`profilevars` entries are `Kills:=playerkills` and so on (`server/include/Server.h:176`).
With no variables there is no trailing comma. This
differs from the classic `PLO_PROFILE` in four ways: it is a text line, not
length-prefixed fields; the online time is quoted; the account comes after the `profile`
word, not as field 0; and the variable list has no 26-entry cap (the classic packet stops
at 26, `server/src/ServerList.cpp:795-796`). The weapon name comes from the client and is
echoed back unvalidated.

**Buddy lists and list-server tabs.** These ride on 152/154/82 as gtokenized text, as reported
in squirelworks' client-analysis notes, `client-internals/feature-specs/14-friends-ignore.md`
(server-source reads, not a capture):
- Buddy requests go in `PLI_SENDTEXT` as the engine weapon field `GraalEngine`, `lister`, then
  `verifybuddies`, `addbuddy` or `deletebuddy`, then the account list
  (`server/src/player/PlayerRequestText.cpp:297-298`). The server forwards those three options
  to the list server, never for guest accounts, and stores nothing itself.
- The list server answers with `PLO_SERVERTEXT` carrying `weapon`, `lister`, `buddylist`, then
  a comma list of accounts (the reference list server answers only when the client's
  load-from-server preference is 1,
  `graal-serverlist/server/src/ServerConnection.cpp:1507-1519`).
- `PLI_REQUESTTEXT` types `pmservers` and `pmguilds` are forwarded to the list server as sent
  (`server/src/player/PlayerRequestText.cpp:134-136`). `pmserverplayers <server>` adds that
  server to the player's PM list and, the first time, asks the list server for its players
  (`server/src/player/PlayerRequestText.cpp:138-139`,
  `server/src/player/PlayerExternalPlayers.cpp:25-46`); `pmunmapserver <server>` only removes
  it locally (`server/src/player/PlayerRequestText.cpp:140-141`,
  `server/src/player/PlayerExternalPlayers.cpp:49-75`).
- A real 2.22 client sent no buddy request on add or delete in a lab run; it only wrote
  `buddyaccounts.txt` locally.

### PLO_LARGEFILESIZE (84) - Large File Size
**Trigger**: Large file size notification
```
[GUINT5: file_size]  // File size in bytes
```

**Reported client behaviour** (squirelworks' client-analysis notes, `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): in 2.17 to 2.31 the `GINT5` size is stored; nothing else happens on this
packet.

### PLO_RAWDATA (100) - Raw Data
**Trigger**: Raw binary data transfer. The file queue emits it only for clients on the
GEN_5 and older encryption generations. For GEN_6 the raw packet goes out with no
announcement and no trailing newline (gs2lib `CFileQueue.cpp:97-99`, `:105-106`).
```
[GINT3: data_length] // Length of the raw packet, including its trailing \n
[RAW_DATA...]        // Raw binary data
```
The length is `packet.length() + 1`: the raw packet (type byte included) plus the newline the
queue appends to every packet for GEN_5 and older (gs2lib `CFileQueue.cpp:99`, `:105`).

### PLO_BOARDPACKET (101) - Full Board (8192 bytes)
**Trigger**: Player enters a level — the full tile board is sent here.
```
[8192 bytes tile_data]   // 64×64 tiles, 2 bytes per tile (little-endian)
```
The server sends this **raw 8192-byte board dump** as raw data. It sends the dump
immediately after a **PLO_RAWDATA (100)** packet that announces the byte count. A client
usually receives a level's tiles this way, not through PLO_LEVELBOARD. The queue a raw packet
joins is chosen by the caller: `Player::sendRawPacket` defaults to the normal queue and
`Player::sendFile` to the file queue (`server/include/object/Player.h:341-342`), and gs2lib's
`addRawPacket` files the packet by that argument (`CFileQueue.cpp:39-47`). The board and
layer packets use the default raw channel (`server/src/level/Level.cpp:114-117`, `:132-137`). Earlier
gs2lib revisions chose by packet id instead, board packet to the normal buffer and every
other raw packet to the file buffer. The tiles are written in the server's byte
order, which is little-endian on x86 (`server/include/level/LevelTiles.h:134-145`).

### PLO_FILE (102) - File Data
**Trigger**: File content transfer (small files, ≤ 32000 bytes)

The server sends a file as **two packets**. A `PLO_RAWDATA (100)` announces the byte count
of the *following* packet. The `PLO_FILE (102)` packet follows it.

```
[GINT5: modtime]     // 5 bytes — file modification time (operator>>(long long))
[GCHAR: name_len]    // 1 byte
[name]               // name_len raw bytes
[file_data]          // raw file bytes
[0x0A]               // single trailing newline
```

> The document previously specified `[GCHAR file_type][GUINT5 file_size][data]`. That
> specification is incorrect. There is no "file type" byte and no inline size. The
> preceding `PLO_RAWDATA` supplies the size. A `GINT5 modtime` precedes a
> GCHAR-length-prefixed name.
>
> The announced `PLO_RAWDATA` length = `1 (file id byte) + 5 (modtime) + 1 + name_len +
> data_len + 1 (trailing \n)`.
>
> **Double-strip trap** (pyReborn's parser experience; not checked against the reference
> client): if the framing layer already strips the trailing `\n`, do **not** strip it a second
> time when parsing the file body, or files ending in `0x0A` come out truncated.
>
> **Pre-2.1 client variant:** This variant has no `modtime` field. It uses
> `[GCHAR name_len][name][data]` (`server/src/player/Player.cpp:650-653`). The queue still
> appends the trailing newline, so the RAWDATA length is only smaller by the 5 modtime bytes.
>
> **Pre-2.14 clients** do not get the large-file sequence. The server sends the whole file in
> one `PLO_FILE`, and it refuses with a failure message any file over 64000 bytes
> (`server/src/player/Player.cpp:626-633`, `:647`).

> **Historical parser trap** (found and fixed during this audit): the `modtime` field is a
> **7-bit-per-byte GINT5** (`CString::writeGInt5`), not five 8-bit bytes. An earlier
> pyReborn `parse_file` decoded it with an 8-bit shift (`mod_time = (mod_time << 8) | b`),
> producing garbage timestamps while leaving filename/data offsets intact. Byte
> consumption is 5 bytes either way, so the bug was invisible except in the decoded value.
> Fixed in the current `parse_file` (`pyReborn/pyreborn/packet_codec/files.py:11`, which now
> carries its own warning comment). GINT5 is always 7-bit-per-byte. The C++ code is the
> ground truth.

### PLO_UPDATEPACKAGESIZE (105) - Update Package Size
**Trigger**: Update package download size
```
[GCHAR: name_len]    // Package name length
[STRING: package]    // Package name
[GUINT5: total_size] // Total download size
```

### PLO_UPDATEPACKAGEDONE (106) - Update Package Done
**Trigger**: Update package download complete
```
[STRING: package]    // Completed package name
```

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/v4x-clients.md`; `protocol/v5x-clients.md`; not verified against the reference): the client fires the script event `onUpdatePackageDownloaded`, and
`onPackagesDownloadComplete` after the last one. 4.20r8 restarts itself when its own
executable was in the package. The v6 engine does both
(`Preagonal/FourPlay/quattroplay/src/TClient.cpp:2115-2150`).

### PLO_BOARDLAYER (107) - Board Layer
**Trigger**: Additional level layer data, sent after the board on level entry. Sent as a raw
packet (`PLO_RAWDATA` framing, see above).
```
[BYTE: layer]        // Layer index, a raw byte (not +32)
[BYTE: 0]            // x, raw
[BYTE: 0]            // y, raw
[BYTE: 64]           // width, raw
[BYTE: 64]           // height, raw
[4096 x 2 bytes]     // tiles, 2 bytes each, same layout as PLO_BOARDPACKET
```
The four header fields after the layer are raw bytes written with `<<`, not GCHARs
(`server/src/level/Level.cpp:132-137`).

### PLO_NPCBYTECODE (131) - NPC Bytecode
**Trigger**: Sent automatically alongside `PLO_NPCPROPS` when the NPC has compiled GS2
bytecode. The gate is the **server generation** (`Server.Generation == MODERN`), not a
client version. It goes out as a single raw packet, so the file queue adds the
`PLO_RAWDATA (100)` announcement for GEN_5 and older clients (see PLO_RAWDATA).
```
[GINT3: npc_id]      // NPC identifier (3 bytes)
[BYTECODE...]        // Raw compiled GS2 bytecode, to end of packet
```
**Source**: `Level::sendNPCToPlayer` (`server/src/level/Level.cpp:1492-1498`):
```cpp
if (m_server->Generation == ServerGeneration::MODERN && !npc->getScript().getClientSideByteCode().empty())
{
    CString byteCodePacket = CString() >> (char)PLO_NPCBYTECODE >> (int)npc->id;
    byteCodePacket.write(/* raw bytecode */);
    player->sendRawPacket(byteCodePacket);
}
```
(`>> (int)` is `writeGInt`, a **3-byte** GINT3.) These implementations
validate the bytes: pyReborn `parse_npc_bytecode` (`packets.py`) and
`game_tester/tier5_tests.py:test_npc_bytecode_synthetic`.

### PLO_WEAPONBYTECODE (132) - Weapon Bytecode (before 5.07)
**Trigger**: Response to `PLI_UPDATEWEAPON (158)` for a client older than 5.07. Clients 5.07
and later get `PLO_HEADEREDBYTECODE (140)` instead. Sent as a raw packet.
```
[GCHAR: name_len]    // Weapon name length
[name]               // Weapon name
[BYTECODE...]        // Compiled GS2 bytecode, to end of packet
```
**Source**: `Weapon::sendByteCodeToPlayer` (`server/src/object/Weapon.cpp:220-222`). The enum
comment says to send the weapon first (gs2lib `IEnums.h:268`).

### PLO_CLASSBYTECODE (133) - Class Bytecode (before 5.07)
**Trigger**: Class delivery to a client older than 5.07 (the source tests only `>= CLVER_5_07`, so this is every client below it): the answer to `PLI_UPDATECLASS (161)`,
and the announcement itself (`ScriptClass::registerWithPlayer`), which since upstream
`ef42ebc7` sends the bytecode directly to every client below 5.07 (`ScriptClass.cpp:80-82`)
instead of a `PLO_WEAPONHASH` for 4.042 to 5.07. Clients 5.07 and later get `PLO_LOADSCRIPT (197)` for the announcement and
`PLO_HEADEREDBYTECODE (140)` for the bytecode. Sent as a raw packet.
```
[GCHAR: name_len]    // Class name length
[name]               // Class name
[BYTECODE...]        // Compiled GS2 bytecode, to end of packet (empty for an unknown class)
```
**Source**: `ScriptClass::sendByteCodeToPlayer` (`server/src/scripting/ScriptClass.cpp:94-96`). For a
class the server does not have, it sends the name with no bytecode
(`server/src/player/packets/PlayerClientPackets.cpp:1619-1622`).

`PLO_WEAPONHASH (193)`, the pre-5.07 counterpart of the `PLO_LOADSCRIPT` weapon form, is in
the table at the end of this page.

### PLO_GANIBYTECODE (134) - GANI Bytecode
**Trigger**: Response to `PLI_UPDATEGANI (157)` when the client's CRC32 differs from the
server's current gani bytecode. Sent raw, so the file queue adds the `PLO_RAWDATA` framing
for GEN_5 and older clients. gs2lib named the id `PLO_GANISCRIPT` before the 2026-11 enum
update (`IEnums.h:270`: `{134}{GSTRING ganiName}{bytecode}`, v4 and later).
```
[GCHAR: name_len]    // Gani name length
[gani_name]          // WITHOUT the .gani suffix
[BYTECODE...]        // Compiled gani-script bytecode, to end of packet
```
**Source**: `GameAni::sendByteCodeToPlayer` (`server/src/animation/GameAni.cpp:161-175`). The
server strips a trailing `.gani` from the stored name before sending, and sends the bytecode
with `sendRawPacket` (`:173`); the handler calls it at
`server/src/player/packets/PlayerClientPackets.cpp:1569`. It is followed by a
`PLO_LOADGANI (195)` load command, sent regardless of whether the bytecode itself was sent
again (`PlayerClientPackets.cpp:1543-1574`). As read, the reference never has bytecode to
send here (see [PLI_UPDATEGANI](#pli_updategani-157---update-gani-animation)).

### PLO_HEADEREDBYTECODE (140) - Headered Bytecode (weapon or class)
**Trigger**: The bytecode answer for clients **5.07 and later**, for a weapon (the answer to
`PLI_UPDATEWEAPON (158)`) and for a class (`ScriptClass::sendByteCodeToPlayer`, the answer
to `PLI_UPDATECLASS (161)` when the CRC differs). Older clients get `PLO_WEAPONBYTECODE (132)`
or `PLO_CLASSBYTECODE (133)`. It is also the server's fallback answer to a `PLI_UPDATECLASS`
for a **nonexistent** class from a 5.07 or later client; that fallback has only a header and
empty bytecode, a deliberate workaround. gs2lib named this id `PLO_WEAPONBYTECODE2` until the
2026-11 enum update, which also dropped "weapon" from the meaning: the same packet carries
class bytecode. The id and layout did not change. The two bytecode forms are sent raw.
```
[GSHORT: header_len] // Length of the header CSV
[header CSV]         // "weapon,<name>,1,<desKey>" or "class,<name>,1,<desKey>"
                     // (quoted-CSV; no CRC in THIS header)
[BYTECODE...]        // Compiled GS2 bytecode, to end of packet (MAY be empty)
```
**Source**: `Weapon::sendByteCodeToPlayer` (`server/src/object/Weapon.cpp:220-221`) and
`ScriptClass::sendByteCodeToPlayer` (`server/src/scripting/ScriptClass.cpp:94-95`), both with
`sendRawPacket`. gs2lib's enum comment is `{140}{GSHORT info_length}{info}{bytecode}`
(`IEnums.h:271`). The header is `m_header`, built by `Weapon::generateScriptHeader`
(`Weapon.cpp:344-367`) or `ScriptClass::generateScriptHeader` (`ScriptClass.cpp:46-70`). It is
Reborn quoted-CSV (`toCSV`) with `<desKey>` as a 64-bit script hash packed as two GINT5s
(`server/src/scripting/Script.cpp:278-281`), **without** the CRC32. The server sends the
CRC-bearing variant (`m_headerWithCRC`, `Weapon.cpp:364-367`, `ScriptClass.cpp:66-69`) in
`PLO_LOADSCRIPT (197)` instead. The unknown-class fallback
(`msgPLI_UPDATECLASS`, `server/src/player/packets/PlayerClientPackets.cpp:1608-1617`) sends a
`class,<name>,0,<10 spaces>,<5 spaces>` header with **empty bytecode**, as a plain packet; the
`0` is the save-to-disk field, so the client does not cache the empty class
(`:1614-1615`). The code comment now says only that the header disables client caching of
the empty class. An older revision's comment added that the packet "should technically be
`PLO_LOADSCRIPT`" but the client breaks `player.join()` scripts if a missing class arrives
that way; the choice of 140 has not changed. Parsers must accept an empty bytecode tail. A client older than 5.07 gets `PLO_CLASSBYTECODE (133)` with the name only.

### PLO_NPCDEL2 (150) - NPC Delete v2
**Trigger**: NPC removed from specific level
```
[GCHAR: level_len]   // Level name length
[STRING: level_name] // Level name
[GINT3: npc_id]      // NPC identifier
```
The server sends it to a recipient whose own level name differs from the NPC's, and plain
`PLO_NPCDEL` to a recipient with the same name (`server/src/Server.cpp:1649-1656`). A gmap NPC's
level name is the gmap name.

**Reported client behaviour** (2.17 to 2.31; squirelworks' client-analysis notes, `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): the NPC is removed from that named level only.

### PLO_HIDENPCS (151) - Hide NPCs
**Trigger**: NPCs should be hidden. The reference server never sends it. The enum comment
says it "might delete all npcs with an id under 1000" (gs2lib `IEnums.h:273`).
```
// No additional data
```

**Reported client behaviour** (squirelworks' client-analysis notes, `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): 2.17 to 2.31 remove the NPCs with ids 1 to 999 from the
active level. Id 0 is excluded, and server-wide NPCs (1000 and up) are not touched. For
those builds this answers the enum comment's "might delete"; other builds are not covered.

### PLO_SAY2 (153) - Say/Sign Text
**Trigger**: Display text/sign content
```
[STRING: text]       // Text to display
```

### PLO_FREEZEPLAYER2 (154) - Freeze Player
**Trigger**: Player movement is frozen
```
// No additional data
```

The reference sends 154 and 155 from script commands
(`server/src/player/PlayerClient.cpp:1824-1832`).

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): the local player is frozen for 600 ticks (30 s if a tick is 50 ms) unless
`PLO_UNFREEZEPLAYER (155)` comes first. The freeze is skipped while some dialogs are open.
The v6 engine also freezes for 600 ticks but counts ticks at 60 a second
(`Preagonal/FourPlay/quattroplay/src/TClient.cpp:3200-3206`, `TInitStatics.cpp:3380`).

### PLO_UNFREEZEPLAYER (155) - Unfreeze Player
**Trigger**: Player movement is restored
```
// No additional data
```

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/packet-layouts.md`; not verified against the reference): 155 ends a freeze from 154 at once. The v6 engine does the same
(`Preagonal/FourPlay/quattroplay/src/TClient.cpp:3211-3216`).

### PLO_SETACTIVELEVEL (156) - Set Active Level
**Trigger**: Set level for receiving objects
```
[STRING: level_name] // Active level name
```
The reference client reads it as the **NPC owner**. It resolves a `.gmap` name as a map and
any other name as a level (`Preagonal/FourPlay/quattroplay/src/TClient.cpp:3777-3784`). New NPC
props packets belong to that level until the next `PLO_SETACTIVELEVEL`. On a gmap the name is
the gmap name. The server sends it before the first NPC of a block and again whenever the
NPC's owner changes (`server/src/level/Level.cpp:1468-1473`). It no longer sends it after
the NPC block or after an adjacent-level reply; `sendDynamicLevelData` sends it only when it
moves a carried NPC into the level (`server/src/player/PlayerClient.cpp:1613-1615`; upstream
`042b7c8f`). A live send wraps a packet in it only for a
recipient on another level (`server/src/Server.cpp:2426-2438`). See
[GMAP](gmap.md#npc-framing-on-a-gmap).

**Reported client behaviour** (squirelworks' client-analysis notes, `protocol/plo-156-setactivelevel-231.md`, static read of the Windows 2.31 client compared with 2.17.1 and 2.22, 2026-11-19, with a later lab round; not verified against the reference): the body is the same in 2.17.1, 2.22 and 2.31. 2.31 adds one step
after it. When the client was started from a launch link that carries text after the server name (the
first client here that understands such a link; `-connect` never does), the first 156 of the session makes it
send that text once as `PLI_TRIGGERACTION (38)`: NPC id 0, x 0, y 0 and the action name
`serverstartparams` followed by a comma and the text, then it forgets the text. The text is trimmed, not
URL-decoded, and nothing is sent if it is empty. The step changes no client state and shows nothing on
screen, so the only effect is one extra client-to-server message. A server needs no change to talk to
2.31, but an NPC-server or `onAction` script sees `serverstartparams` as an ordinary trigger action.

### PLO_MOVE (165) - NPC Move Command (v1, < CLVER_2_3)
**Trigger**: Server-driven NPC movement for clients below `CLVER_2_3`. See
[Version-Gated Behavior](version-gated-behavior.md#npc-movement-plo_move-vs-plo_move2) and
its `PLO_MOVE2 (189)` counterpart below. Built by `getMoveQueuePacketData` as `move1`
(`server/src/object/NPC.cpp:580-588`), sent at `NPC.cpp:604-605` and `:628-631`. The enum
has a maintainer comment: `// Unhandled by 6.037.` (gs2lib `IEnums.h:286`).
```
[GINT3: npc_id]      // NPC identifier (3 bytes)
// then the whole move queue, one record per queued move:
[GCHAR: x]           // pixel / 8, level-local half-tiles
[GCHAR: y]
[GCHAR: dx]          // delta / 8 + 100
[GCHAR: dy]          // delta / 8 + 100
[GSHORT: time]       // remaining duration in 0.05 s ticks
[GCHAR: options]     // Movement option flags
```

### PLO_SHOWIMGNPC (166) - NPC Show Image
**Trigger**: A script changes an NPC's showimg state, or a player enters a level
(`NPCServer.cpp`, `server/src/npcserver/NPCServer.cpp:691-751`; the level-entry form is
`NPC::getShowImagesPacket`, `server/src/object/NPC.cpp:268-281`).
```
[GINT3: npc_id]      // NPC identifier (3 bytes)
[GCHAR: index + 10]  // Showimg slot; the server accepts indexes 0-199
[PROP_DATA...]       // showimg property pairs: [GCHAR: prop_id][value] ...
```
A GCHAR value of 9 (byte 0x29) is special: it makes the client erase all of the NPC's showimgs, and the
level-entry form starts with it (`NPC.cpp:274`). The property ids are listed in the enum
comment (gs2lib `IEnums.h:287`; its guesses for 5 to 8 are particle and angle). The reference
server's names are 0 IMAGE, 1 X, 2 Y, 3 LAYER, 4 IMAGEPART, 5 COLORS, 6 ZOOM, 7 Z, 8 DRAWMODE
(`server/include/object/ShowImg.h:73-85`); the tag list under `PLI_SHOWIMGPLAYER (24)` uses
those meanings. The server serializes them in
`ShowImg::getAllPropsPacket`. The record format is described under `PLI_SHOWIMGPLAYER (24)`.

### PLO_GHOSTMODE (170) - Ghost Mode
**Trigger**: Player enters/exits ghost mode. The reference server never sends it and the
enum gives no layout (gs2lib `IEnums.h:291`). The body below is as reported by squirelworks for
the 2.17 to 2.31 clients and has not been verified against the reference.
```
[GCHAR: ghost_state] // reported: > 0 = ghost mode on, 0 = off (2.17 to 2.31)
```

**Reported client behaviour** (squirelworks' client-analysis notes, `version-profiles/plo-layouts-217-231.tsv`; `protocol/v5x-clients.md`; not verified against the reference): 2.17 to 2.31 turn ghost mode on when the byte is above 0. 5.00r7 reads the
same byte differently: it stores it as the connection mode, and a change resets a player
field. The v6 engine in the C# client's reference tree stores it as a plain ghost value
(`Preagonal/FourPlay/quattroplay/src/TClient.cpp:5159-5163`).

### PLO_BIGMAP (171) - Big Map Data
**Trigger**: Sent at login to clients 2.1 and later when the `bigmap` option is set to
four comma-separated tokens (`server/src/player/PlayerClient.cpp:503-509`), and by the
GS1 `setmap` command (`server/src/scripting/gs1/GS1Commands.cpp:2637`). Same layout as
`PLO_MINIMAP`. The enum comment says 6.037 does not handle it.
```
[STRING: map_text]   // "imgfile,levelsfile,x,y" per the GS1 command, decimal text, to end of packet
```
The server does not reorder the tokens: the login path relays the option's four trimmed tokens
in the order written, and the GS1 command sends `imgfile,levelsfile,x,y` in that order. See
the token-order note under PLO_MINIMAP.

### PLO_MINIMAP (172) - Minimap Data
**Trigger**: Sent at login to clients 2.1 and later when the `minimap` option is set to four
comma-separated tokens (`server/src/player/PlayerClient.cpp:511-519`), and by the GS1
`setminimap` command (`server/src/scripting/gs1/GS1Commands.cpp:2657`).
```
[STRING: map_text]   // "imgfile,levelsfile,x,y": four trimmed tokens joined by commas
```
The x and y tokens are decimal text, not GCHARs. The enum comment's example is
`zodiacminimap.txt,zodiacworldminimap3.png,10,10` (gs2lib `IEnums.h:293`). That example puts the
`.txt` file first, which conflicts with the `imgfile,levelsfile` order of the GS1
`setminimap` command (`server/src/scripting/gs1/GS1Commands.cpp:2657`). The server relays the
option text in the order written (`PlayerClient.cpp:511-519`), so the order a client sees is
whatever the operator configured; the reference does not settle which one is right.

### PLO_GHOSTTEXT (173) - Ghost Text
**Trigger**: Text display in ghost mode
```
[STRING: text]       // Ghost mode text
```

**Reported client behaviour** (squirelworks' client-analysis notes, `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): in 2.17 to 2.31 the rest of the packet is stored as the ghost-mode
text.

### PLO_GHOSTICON (174) - Ghost Icon
**Trigger**: Ghost mode icon state
```
[GCHAR: icon_state]  // 1=show icon, 0=hide icon
```

The reference sends this packet with 0 on every level entry
(`server/src/player/PlayerClient.cpp:1604`).

**Reported client behaviour** (squirelworks' client-analysis notes, `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): in 2.17 to 2.31 the icon shows when the byte is above 0, so any value
1 or more turns it on.

### PLO_SHOOT (175) - Shoot Projectile (v1, < CLVER_5_07)
**Trigger**: Projectile broadcast to clients below `CLVER_5_07`. See
[Version-Gated Behavior](version-gated-behavior.md#projectiles-plo_shoot-vs-plo_shoot2).
`IEnums.h` has this comment: `// Unhandled by 6.037.`

`ShootPacketWrapper::constructShootV1()`
(`GServer-v2/server/src/player/Player.cpp:239-256`) builds the body:
```
[GSHORT: owner_id]
[GINT3: source]      // NPC id, or 0 for a player shot
[GCHAR: x]           // level-local pixel_x / 8 (half-tiles); clamped, see below
[GCHAR: y]           // level-local pixel_y / 8
[GCHAR: z]           // pixel_z / 16 + 50
[GCHAR: angle]
[GCHAR: z_angle]
[GCHAR: power]
[GCHAR: gani_len][gani]
[GCHAR: param_len][shoot_params]
```
`writeGChar` takes an `unsigned char` and clamps it to 223 (`CString.cpp:1519-1524`), so a
negative level-local position (converted to unsigned first) and any value over 223 cannot
survive this relay; the legacy form carries only non-negative positions.

### PLO_KINGDOMSMODE (176) - Server Mode: Kingdoms
**Trigger**: The server option `servermode = kingdoms`. `Player::sendLogin`
sends it right after `PLO_SIGNATURE` (`Player.cpp:756-762`, origin/beta4), to
every login type (client, RC and NC) with no client-version test. It comes
before `PLO_HASNPCSERVER`, `PLO_ONLINEMODE` and the first `PLO_PLAYERPROPS`.
```
// No additional data
```
Wire bytes: `D0 0A`.

Older sources call packet 176 `PLO_DISABLECLASSICMODE` or `PLO_FULLSTOP`.
Neither name describes what the reference sends. Nothing sends a
classic-mode-disable or full-stop packet. A client must not freeze input on 176.

### PLO_NEWWORLDMODE (177) - Server Mode: New World
**Trigger**: The server option `servermode = newworld`, sent at the same place
as 176 (`Player.cpp:760-764`). The two are exclusive: an `if` / `else if`
chooses at most one, and `servermode = normal` (the default) sends neither.
`servermode` is read once at startup (`Server.cpp:199-203`).
```
// No additional data
```
Wire bytes: `D1 0A`.

New-world mode also widens `PLPROP_COLORS` from 5 to 8 bytes
(`PropertySerializers.h:795-798`). Older sources call packet 177
`PLO_FULLSTOP2` (stop input and hide the HUD); the reference does not do that.

### PLO_SERVERWARP (178) - Server Warp
**Trigger**: Warp to different server. The 3D client depends on it, see
[3D Client Connection](3d-client-torque-connection.md).
```
[STRING: server_info] // gtokenized text, read to end: name,name,host,port[,...]
```
The reference server does not build this packet. It relays the list server's
`SVO_SERVERINFO` text verbatim, and only to a client whose version is 2.1 or later
(`ServerList.cpp:1017-1026` at GServer-v2 beta4). The open list server builds that text as
`name`, `name`, `ip`, `port` joined with `gtokenize()`
(`graal-serverlist/server/src/ServerConnection.cpp:1345-1346`). So the fields are
gtokenized (a field with a space, comma, slash or non-ASCII byte is quoted; pinned gs2lib
`CString.cpp:1220-1227`), and field 0 repeats the server name.
The decompiled reference client needs more than three fields and uses field 1 as the
name, field 2 as the host and field 3 as the port (`TServerList.cpp:131-170`).

The following is reported in squirelworks' client-analysis notes (`protocol/packet-ids.md`,
`protocol/v5v6-lab-play.md`) and is not verified against the reference. The 2.31 client
also needs at least four comma fields and does not use field 0. A lab test with a real 2.31
client showed that it closes the connection and logs in again to the new host with a fresh
login, with no list-server step. While a 4.x-6.x client is connected to a server whose name starts with
"login", it draws no characters and no HUD. A `PLO_SERVERWARP` to a server with another
name ends that mode.

**How the 2.17.1 to 2.31 clients split the text** (also reported, squirelworks' client-analysis notes, `client-internals/decomp-findings-2026-10-25-g/03-id178-comma-text.md`; not verified against the reference). The client's comma-text reader skips
whitespace (bytes 1 to 0x20) before an item. A quoted item ends at its closing quote, two
quotes in a row are one quote, and an unclosed quote runs to the end. An unquoted item ends
at a comma or at any byte of 0x20 or less. A comma at the very end adds no item; an empty
item between commas is kept. A NUL ends the text. So a server name with a space must be
quoted: `x,Main Server,h,1` reads as five items and connects to the host `Server`.

Also reported (squirelworks' client-analysis notes, `version-profiles/lab-serverwarp178.tsv`; not verified against the reference): item 1 becomes the current server's name, without a two-character type prefix when its
second character is a space. 2.31 also puts it in the window caption: alone if it already contains the client's own brand word (any case), else after that word and a colon and space. Lab runs of 2.31 showed that item 1 is not needed
to connect (a bogus name still works) and that a decoy host in item 0 is never contacted.
With host and port in other positions the client closes the old connection, makes no new
one, and shows "The connection couldn't be established!". With only three items it does
nothing (the four-field rule is stated above). The old connection closes 2 to 3 ms before the new connection's SYN.

### PLO_RPGWINDOW (179) - RPG Window
**Trigger**: Sent once at login to clients 2.1 and later
(`server/src/player/PlayerClient.cpp:523-525`). `sendRPGMessage` sends it again later with the
text as a quoted CSV, split at `#b` (`server/src/player/PlayerClient.cpp:1834-1839`)
```
[CSV: text...]       // Two quoted strings: "Welcome to <server name>.","<vendor> <app> programmed by <credits>."
```

**Reported client behaviour** (squirelworks' client-analysis notes, `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): in 2.17 to 2.31 the client creates the RPG window on first use and gives
it the text.

### PLO_STATUSLIST (180) - Status List
**Trigger**: Sent at login to clients 2.1 and later with the server's status-list options
(`server/src/player/PlayerClient.cpp:539-545`) and at RC login (`server/src/player/PlayerRC.cpp:264`)
```
[STRING: statuses]   // The status names joined with "," and NOT quoted, to end of packet
```
The names come from the `playerlisticons` option; the default is
`Online,Away,DND,Eating,Hiding,No PMs,RPing,Sparring,PKing`
(`server/include/Server.h:177`, `bin/servers/default/config/serveroptions.txt:85`). Player
property 53 (`PLAYERLISTSTATUS`) is a zero-based index into this list. Login order is in
[Version-Gated Behavior](version-gated-behavior.md#login-order-for-the-player-list-status).

**Reported client behaviour** (squirelworks' client-analysis notes, `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): in 2.17 to 2.31 the text is passed to the status-list window only if that
window already exists.

### PLO_LISTPROCESSES (182) - List Processes
**Trigger**: Request client process list. The reference server does not send it: the send
is commented out because it crashes Windows v6 clients (`server/src/player/PlayerClient.cpp:547-551`).
```
// No additional data
```

**Reported client behaviour** (squirelworks' client-analysis notes, `version-profiles/plo-layouts-217-231.tsv`; `protocol/v5x-clients.md`; not verified against the reference): 2.17 to 2.31 answer with `PLI_PROCESSLIST (44)`. In 5.00r7, 182 and 183 are
a process scan used as an anti-cheat check.

### PLO_HASPROCESSRUNNING (183) - Process Running Query
**Trigger**: Ask the client whether a process matches a list. The reference never sends it
(name list only, `server/src/player/Player.cpp:207-208`).
```
[GSTRINGLIST: names]  // The names to look for, rest of the packet (gs2lib IEnums.h:304)
```
The client answers with `PLI_PROCESSRUNNING (45)`.

### PLO_TAKESCREENSHOT (184) - Take Screenshot
**Trigger**: Ask the client to save a screenshot. The reference never sends it
(name list only, `server/src/player/Player.cpp:207-208`).
```
[STRING: filename]   // gs2lib IEnums.h:305
```
**Reported client behaviour** (squirelworks' client-analysis notes, `version-profiles/plo-layouts-217-231.tsv`; not verified against the reference): 2.17 to 2.31 accept the name only with a
`.png` extension, save a screenshot under the screenshots folder and send nothing back.

### PLO_BOARDHEIGHTS (185) - Board Height Layer
**Trigger**: The server sends this packet when it delivers a gmap segment with height
overrides to a player. It sends nothing for a non-gmap level, or for a segment without
overrides (`server/src/level/Level.cpp:437-441`, called at
`server/src/player/PlayerClient.cpp:1509`).
```
[GCHAR: mapX]         // GMAP segment column
[GCHAR: mapY]         // GMAP segment row
[GCHAR: blockX]       // Height-block origin X (server always sends 0)
[GCHAR: blockY]       // Height-block origin Y (server always sends 0)
[GCHAR: blockW]       // Height-block width (server always sends 8)
[GCHAR: blockH]       // Height-block height (server always sends 8)
[(blockW+1)*(blockH+1) entries, row-major (index = y*9+x for the default 8x8 block):]
  [GCHAR: whole + 50]  // Integer height part, biased by +50
  [GCHAR: frac * 128]  // Fractional height part, scaled by 128
```
**Source**: `SubLevel::sendBoardHeightsToPlayer` (`server/src/level/Level.cpp:437-481`). The block
size is currently always the fixed `0,0` origin / `8,8` extent (a 9×9 grid of height
samples), giving `(8+1)*(8+1) = 81` height-value pairs after the 6-byte header.

### PLO_UPDATEPACKAGEISUPDATED (187) - Package Updated
**Trigger**: Notify client of package update
```
[STRING: filename]   // Updated file name
```

### PLO_MOVE2 (189) - NPC Move Command (v2, >= CLVER_2_3)
**Trigger**: Server-driven NPC movement (`move`/`movexy` GS scripting) for clients at or
above `CLVER_2_3`. See
[Version-Gated Behavior](version-gated-behavior.md#npc-movement-plo_move-vs-plo_move2)
for the `PLO_MOVE`/`PLO_MOVE2` version split.
```
[GINT3: npc_id]      // NPC identifier (3 bytes)
// then the whole move queue, one record per queued move:
[GSHORT: pos_x]       // Current X, X2/Y2-style pixel-coord encoding (see below)
[GSHORT: pos_y]       // Current Y, same encoding
[GSHORT: dx]           // X delta to the destination, same encoding
[GSHORT: dy]           // Y delta to the destination, same encoding
[GSHORT: time_50ms]   // REMAINING duration (duration - elapsed), in 0.05s ticks
[GCHAR: options]      // Movement option flags
```
Each `GSHORT` coordinate/delta field uses the same encoding as player `X2`/`Y2` properties
(`PropertyPixelCoordinate::serialize`, `server/src/utilities/PropertySerializers.cpp:410-416`):
`value = (abs(pixels) << 1) | (negative ? 1 : 0)`. See
[Data Types: X2/Y2 Encoding](data-types.md#x2y2-encoding-the-weird-one) for the decode.

**Source**: `NPC::getMoveQueuePacketData` (`server/src/object/NPC.cpp:545-593`, the
`result.second` form, lines 528-538), sent via `NPC::sendMoveQueueToLevel` to the nearby
players of version 2.3 or later (`NPC.cpp:618-627`), and to a single player on level entry
(`NPC::sendMoveQueueToPlayer`, `NPC.cpp:595-607`).

### PLO_SERVERLISTCONNECTED (190) - Server Connected to the List Server
**Trigger**: The 3D client depends on this packet (see
[3D Client Connection](3d-client-torque-connection.md)). Sent at login when the server is connected to the list server, before
`PLO_RESETCLIENT` (`server/src/player/PlayerClient.cpp:496-498`). It is also sent to
connected players when the list-server link comes up, except NC and NPC-server accounts
(`server/src/ServerList.cpp:480-492`, the skip at `:487`). RC login sends it too
(`server/src/player/PlayerRC.cpp:252`).
```
// No additional data
```
The enum comment says the client then logs in to IRC and requests ban types, PM guilds,
PM servers, global PMs and buddy tracking (gs2lib `IEnums.h:311`).

### PLO_SHOOT2 (191) - Shoot Projectile (v2, >= CLVER_5_07)
**Trigger**: Projectile broadcast to clients at or above `CLVER_5_07`. See
[Version-Gated Behavior](version-gated-behavior.md#projectiles-plo_shoot-vs-plo_shoot2).
`IEnums.h` has this comment: "Valid message in 5.07 and 6.037. The code it uses is unique."

`ShootPacketWrapper::constructShootV2()`
(`GServer-v2/server/src/player/Player.cpp:258-281` at origin/beta4) builds the body. The
relay puts a GSHORT player id (0 for an NPC-server shot) in front of it:
```
[GSHORT: owner_id]
[GSHORT: x]          // X2 pixel form: (abs(pixels) << 1) | sign, level-local pixels
[GSHORT: y]
[GSHORT: z]
[BYTE: map_x + 32]   // Gmap level column
[BYTE: map_y + 32]   // Gmap level row
[GCHAR: angle]       // 0-220 over 2π
[GCHAR: z_angle]     // 0-220 over -π/2..π/2
[GCHAR: power]       // 1/44 tile per 0.05 s step
[GSHORT: gravity]    // X2 form of round(tiles * 256); see the gravity units table under PLI_SHOOT2
[GCHAR: gani_len][gani]
[GCHAR: param_len][shoot_params]
```

Before upstream 85cb534c the position was plain GSHORT pixels, the gravity one GCHAR and
the gani length a GSHORT. Squirelworks' client-analysis notes report that real 5.00r7 and
5.12 clients read the layout above and misread the old one (see the lab result under
[Client-side SHOOT2 layout](#client-side-shoot2-layout); reported, not run by us).

### PLO_RESETCLIENT (194) - Reset Client
**Trigger**: Sent at login before the weapon list, to reset the client's state
```
// No additional data - resets client state, see below
```

The reference enum comment says it deletes non-login weapons and classes and all NPCs, that v5 clients also clear every loaded level and cache, and that v6 clients reset the main game object (gs2lib `IEnums.h:315`). Reported for two builds: 4.20r8 clears its weapon and class script lists; 5.00r7 clears every loaded level and the level caches (squirelworks' client-analysis notes, `protocol/v4x-clients.md`, `protocol/v5x-clients.md`; not verified against the reference). The server sends it at login before the weapon list (`server/src/player/PlayerClient.cpp:501`, weapons at `:588-612`).

### PLO_LOADGANI (195) - Load GANI
**Trigger**: Always sent in response to `PLI_UPDATEGANI (157)` (after the optional
`PLO_GANIBYTECODE` bytecode refresh), telling the client to activate the gani.
```
[GCHAR: name_len]    // GANI name length
[gani_name]          // GANI name (no .gani suffix)
[stringlist]         // Reborn quoted-CSV, e.g. "SETBACKTO idle" — to end of packet; the stringlist MAY be absent, the packet is still sent
```
> The packet ID is **195**, not 253 as an earlier revision of this page specified
> (gs2lib `IEnums.h:316`). The enum comment now reads
> `{195}{GSTRING gani}{STRINGLIST overrides}`: the list is appended to the gani file when the
> client loads it. The server currently puts only the `SETBACKTO` directive in it.

The list is **absent** when the server has nothing to override. For a default gani and for a
gani the server does not have, the reply is `[GCHAR name_len][gani_name]` and nothing more
(`msgPLI_UPDATEGANI`, `server/src/player/packets/PlayerClientPackets.cpp:1553`, `:1562`); a
reader must accept a packet that ends after the name.

**Source**: `msgPLI_UPDATEGANI` (`PlayerClientPackets.cpp:1572`):
```cpp
sendPacket(CString() >> (char)PLO_LOADGANI >> (char)gani.length() << gani << string::toCSV(std::format("SETBACKTO {}", findAni->getSetBackTo()), "\n"sv, true));
```

### PLO_LOADSCRIPT (197) - Load Script (header only)
**Trigger**: The announcement of a script the client may cache, for clients 5.07 and later
on a modern-generation server: (a) weapon registration, and (b) a class, when the client
asks with `PLI_UPDATECLASS (161)` and its CRC matches (`ScriptClass::registerWithPlayer`).
Older clients get `PLO_WEAPONHASH (193)` for (a) from 4.042, and the bytecode directly
below that and for (b) (see [GS2 Bytecode Delivery Rule](version-gated-behavior.md#gs2-bytecode-delivery-rule)).

```
[header CSV]         // RAW text, no length prefix, no bytecode — to end of packet
                     // "weapon,<name>,1,<desKey>,<crc32>" or "class,<name>,1,<desKey>,<crc32>"
                     // (m_headerWithCRC)
```
**Source**: `Weapon::registerWeaponWithPlayer`,
`server/src/object/Weapon.cpp:203-204`; the class case is `ScriptClass::registerWithPlayer`,
`server/src/scripting/ScriptClass.cpp:80-81`. The client then asks for what it lacks with
`PLI_UPDATEWEAPON (158)` or `PLI_UPDATECLASS (161)`, and the answer is
`PLO_HEADEREDBYTECODE (140)`.

**A second form that is gone.** Until upstream `0f12d7c9` (2026-11-13) the server also sent
class bytecode in this packet, as `[GCHAR header_len][header CSV][bytecode]`
(`ScriptClass::getClassPacket`). Class bytecode now goes in `PLO_HEADEREDBYTECODE (140)`. Our own
pyReborn `parse_loadscript` still accepts both forms, which is harmless; a parser written from
this page needs only the header form.

**Header fields**: `type,name,saveToDisk[0/1],desKey` (two GINT5s = 64-bit hash), then
`crc32` (GINT5) when it is the `m_headerWithCRC` variant, per the gs2lib `IEnums.h:317` comment
and `Weapon.cpp:352-367` / `ScriptClass.cpp:54-69` header construction. A parser that
sees a leading known type name (`weapon,`/`npc,`/`class,`/`gani,`) has the header form.

Ids 104, 108, 109, 168, 181, 193 and 198 are in the table in the next section.

## Ids Whose Layout Comes from the Reference Enum Comments and Client Observation

The pinned gs2lib (`include/IEnums.h`) names each id below and gives its layout in the
enum comment. The reference server sends few of them and handles none of the client ids
in game sessions. The "Layout" column follows the enum comment. Detail beyond the comment,
the "Clients" column and the "What the client does" column are observations: static reads
of the original clients, reported in squirelworks' client-analysis notes
(`protocol/unknown-ids-2026-11-06.md`, `client-internals/serveroptions-198.md`); not
verified against the reference unless a citation is given. `c` = GCHAR, `s` = GSHORT,
`i5` = GINT5, `str` = GCHAR length + bytes. The decompiled reference client is under
`Preagonal/FourPlay/quattroplay/src/`.

| Id | Reference name (`IEnums.h`) | Layout | Clients (observed) | What the client does |
|---|---|---|---|---|
| PLI 25 | `PLI_TOWEAPON` (`:57`) | `str name`, `str image`, `s scriptLength`, script (`{GSTRING name}{GSTRING image}{GSHORT scriptLength}{STRING script}`). Unlike `PLO_NPCWEAPONADD` it has no prop-id bytes between the fields (compare `Weapon.cpp:182-187`) | 1.21 to 1.37 (also in the enum comment) | Uploads each weapon the player holds. 1.38 replaced it with `PLI_WEAPONADD (33)`. GServer-v2 beta4 has no handler: it logs "Unknown Player Packet" and disconnects after the third invalid packet within a minute (`Player.cpp:1779-1797`, counter reset `PlayerClient.cpp:279-283`). A lab test saw beta4 drop a 1.33 client for it |
| PLO 104 | `PLO_FILEDECRYPTKEY` (`:258`) | `str filename`, `c keyPurpose`, `i5 lo`, `i5 hi` | 3.153 to 6.03r7 | Stores an 8-byte DES key (`lo`, `hi` little-endian) for the package or file with that name. The enum comment gives purpose 0 = `.gpake`, 1 = `.enc`. The decompiled client parses the same layout (`TClient.cpp:5100-5125`, little-endian key at `:4852-4861`). The server never sends it |
| PLO 108 | `PLO_PING` (`:262`) | `c sub`, `s value` | 4.20, 6.01, 6.03 (not 5.x) | `sub` 0: the client answers `PLI 162` with `!` + `s min(value, 0x6FFF)`. `sub` 1: the client stores `value`. Handled before the main dispatch, like 100. The decompiled client does the same (`TClient.cpp:1994-2021`, `:935-957`). The server never sends it |
| PLI 162 | `PLI_PONG` (`:162`) | `c type`, `s value`. Game clients send type 1 (`!`) on a reply to 108. RC3: empty | as above | The answer to PLO 108. RC3 and the 2010 Linux RC send it empty every 60 s. The server handles it only for RC, as a stub (`PlayerRC.cpp:86`, `packets/PlayerRCPackets.cpp:1634-1638`) |
| PLO 109 | `PLO_HTTPDOWNLOAD` (`:263`) | `i5 modtime`, `str localname`, `str url` | 5.24r4 to 6.03r7 | Downloads the URL over HTTP and stores it under the local name. The decompiled client parses the same layout (`TClient.cpp:5075-5098`). The server never sends it |
| PLO 168 | `PLO_ONLINEMODE` (`:289`) | empty | 2.05 to 6.03r7 | Sets a one-time flag on the local player. The server sends it after the login burst (`Player.cpp:774-775`) |
| PLO 181 | `PLO_PLAYERNOUDP` (`:302`) | `s player_id`, `c toggle` | 2.17 to 5.24r4 | Sets a boolean on that player to `toggle > 0`. The enum comment says the toggle removes the player from the "nearby" list that UDP peer-to-peer uses. The server never sends it |
| PLO 193 | `PLO_WEAPONHASH` (`:314`) | `i5 crc32`, rest = weapon name | 4.04r2 to 5.12 | Loads the cached `weblevels/weapons/<name>.code` if its zlib CRC32 matches. If not, the client asks for the script with `PLI_UPDATEWEAPON (158)`. The server sends it to clients from 4.042 up to 5.07 on a modern server (`Weapon.cpp:205-206`), and the value is the zlib CRC32 of the bytecode (`server/src/scripting/Script.cpp:283-284`) |
| PLO 198 | `PLO_SERVEROPTIONS` (`:318`) | `i5 value` | 5.24 / 6.00 beta and later | Stored, and not read anywhere up to 6.03. The server never sends it |

The reference names PLO 60, 81, 83 and 110 `PLO_UNHANDLED60`, `PLO_UNHANDLED81`,
`PLO_UNHANDLED83` and `PLO_UNHANDLED110` (`IEnums.h:229`, `:250`, `:252`, `:264`). The same
notes report that no client of any age handles them, and that includes the staff clients.

## Encryption Implementation Details

The GEN_5 cipher, the iterator and limit tables, and the bundle processing order are in
[Encryption](encryption.md). [Encryption Details (ENCRYPT_GEN_5)](#encryption-details-encrypt_gen_5)
above is the short summary. The packets in this file are the payload of that framing: the
compression-type byte of a bundle is not encrypted, and the server compresses first, then
encrypts, then prefixes the length and type (gs2lib `CFileQueue.cpp:266-298`).

This document describes the core packet structures that the Reborn protocol uses.
Implementations must use these exact formats for compatibility with existing servers
and clients.
