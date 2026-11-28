# NPC Properties

The server serializes NPCs with their **own property enum**, IDs **0 through 77**
(`GServer-v2/server/include/object/NPC.h:52-147`), whose serializers are bound by
`FOR_LIST_OF_NPC_PROPS` (`GServer-v2/server/include/object/NPC.h:644-722`). The
authoritative wire-width table lives in
[Data Types](data-types.md#npc-property-data-types). This enum is **not** the same as the
player property enum. If a parser uses the player property rules, it can corrupt the NPC
data.

## Packet Framing

`PLO_NPCPROPS (3)` (and the client-side `PLI_NPCPROPS (3)`):

```
[GINT3: npc_id]                 // 3 bytes
[GCHAR: prop_id][payload] ...   // repeated property pairs to end of packet
```

## Why You Can't Reuse Player-Prop Semantics

Three IDs that mean completely different things than in the player enum:

| ID | Player enum | NPC enum |
|----|-------------|----------|
| 5 | BOMBSCOUNT (1 byte) | **RUPEES (GINT3, 3 bytes)** |
| 17 | SPRITE (1 byte) | **ID (GINT3, 3 bytes)** |
| 75/76/77 | OSTYPE / TEXTCODEPAGE / ONLINESECS2 | **X2 / Y2 / Z2 (pixel coords)** |

If a parser decodes NPC prop 5 as a direction or sprite byte, all subsequent data loses
synchronization. The same error occurs if the parser decodes prop 17 as a 1-byte sprite.

## Full NPCProp Table
Widths come from `PropertySerializers.cpp`. The table cross-checks them against pyReborn's `parse_npc_props`.
For the canonical wire-width and encoding notes, see
[Data Types](data-types.md#npc-property-data-types).

| ID | Name | Wire encoding |
|----|------|---------------|
| 0 | IMAGE | `[GCHAR len][string]` |
| 1 | SCRIPT | **`[GSHORT len][raw]`** (2-byte length): the NPC's clientside script, `getClientSideScript()`, cut at `0x705F` (28,767) bytes (`PropertySerializers.cpp:559-562`). Every generation sends it; what it holds depends on the server (see the Notes) |
| 2 | X | `[GCHAR]` TileCoord: `tile = (byte-32)/2`. The sign rule (negative above decoded value 223) and the writer's range clamp, including the -11 tile nudge, are described in [Data Types](data-types.md#coordinate-frames-in-gmaps) (`PropertySerializers.cpp:484-509`) |
| 3 | Y | `[GCHAR]` TileCoord (same as X) |
| 4 | POWER | `[GCHAR]` hp in half-hearts (`NPCProp::HALFHEARTS` in the source enum) |
| 5 | RUPEES | **`[GINT3]` (3 bytes)** (*not* a direction; `NPCProp::GRALATS` in the source enum) |
| 6 | ARROWS | `[GCHAR]` |
| 7 | BOMBS | `[GCHAR]` |
| 8 | GLOVEPOWER | `[GCHAR]` |
| 9 | BOMBPOWER | `[GCHAR]` |
| 10 | SWORDIMAGE | `PropertySwordPower`: bare power or `power+30` then length-prefixed image, **not a plain string** |
| 11 | SHIELDIMAGE | `PropertyShieldPower`: bare power or `power+10` then length-prefixed image, **not a plain string** |
| 12 | GANI | `[GCHAR len][string]` (modern), gen-0 BOWGIF preset rule. For an NPC that is not a character the server always sends it empty, `[GCHAR 0]`, in both full and delta packets (`NPC.cpp:1814-1817`, `:1860-1863`) |
| 13 | VISFLAGS | `[GCHAR]` bitfield: VISIBLE=1, DRAWOVER=2, DRAWUNDER=4, TIMERSHOW=8, CREATED=16, UNKNOWN (bit 6, 0x20; named `UNKNOWNBIT6`)=32, MALE=64 (`NPC.h:157-167`) |
| 14 | BLOCKFLAGS | `[GCHAR]` bitfield: NOBLOCK=1, CANBECARRIED=2, CANBEPULLED=4, CANBEPUSHED=8 |
| 15 | MESSAGE | `[GCHAR len][string]` (chat) |
| 16 | HURTDXDY | **2 bytes**: `[GCHAR dx+32][GCHAR dy+32]` (0-64, 32=center) |
| 17 | ID | **`[GINT3]` (3 bytes)** |
| 18 | SPRITE | `[GCHAR]` `(sprite << 2) | direction`, direction = byte & 3 |
| 19 | COLORS | 5 bytes (classic) or 8 bytes (new-world). The serializer picks the width by `isNewWorldMode()` (`PropertySerializers.h:795-798`), but NPC COLORS are always read as 5 bytes (`PropertyColors<true>`, `NPC.h:664`) |
| 20 | NICKNAME | `[GCHAR len][string]` |
| 21 | HORSEIMAGE | `[GCHAR len][string]` |
| 22 | HEADIMAGE | `PropertyHeadGif`, `[GCHAR b]`: b<100 → preset id, b≥100 → read (b-100) string bytes |
| 23-32 | SAVE0-SAVE9 | `[GCHAR]` each |
| 33 | ALIGNMENT | `[GCHAR]` AP |
| 34 | IMAGEPART | **6 bytes**: `[GSHORT x][GSHORT y][GCHAR w][GCHAR h]` |
| 35 | BODYIMAGE | `[GCHAR len][string]` |
| 36-40 | GATTRIB1-5 | `[GCHAR len][string]` |
| 41 | GMAPLEVELX | `[GCHAR]` the NPC's gmap cell column (`PropertyNumeric<GBYTE1>`, `NPC.h:686`). See [Gmap NPC framing](#gmap-npc-framing) |
| 42 | GMAPLEVELY | `[GCHAR]` the cell row (`NPC.h:687`) |
| 43 | Z | `[GCHAR]` `(z_tile + 50)` |
| 44-47 | GATTRIB6-9 | `[GCHAR len][string]` |
| 48 | UNKNOWN48 | `PropertyVoid`, 0 bytes (nothing sets it, so it is not sent) |
| 49 | SCRIPTER | string (*filtered by `canSendProp()`, not sent to game clients*) |
| 50 | NAME | string (*filtered by `canSendProp()`, not sent to game clients*) |
| 51 | TYPE | string (*filtered by `canSendProp()`, not sent to game clients*) |
| 52 | LEVEL | string. **Sent to game clients** on non-classic servers. See below |
| 53-73 | GATTRIB10-30 | `[GCHAR len][string]` |
| 74 | CLASS | **`PropertyLongString`: `[GSHORT len][string]`** (2-byte length) |
| 75 | X2 | `[GSHORT]` PixelCoordinate: `pixel = val>>1`, negative if `val&1`, `tile = pixel/16` |
| 76 | Y2 | `[GSHORT]` PixelCoordinate (same as X2) |
| 77 | Z2 | `[GSHORT]` PixelCoordinate (same as X2) |

### Gmap NPC framing

On a gmap, X/Y (2/3) and X2/Y2 (75/76) stay **segment-local**, and GMAPLEVELX/Y (41/42) carry
the cell. The gmap loader stamps both props for every cell, including (0,0)
(`server/src/loader/LevelLoader.cpp:386-391`), and `addNPC` does the same
(`server/src/Server.cpp:1518-1521`). Only an NPC not stamped by either relies on the reset's
always-sent set, which stamps the cell props only outside (0,0)
(`server/src/object/NPC.cpp:144-150`). pygserver always sends both for a gmap NPC
(`pygserver/pygserver/npc.py:751-756`). A seam crossing sends only the axis that changed
(`NPC.cpp:488-499`). A packet can therefore hold a lone prop 41 or 42. A receiver keeps the other axis
from the NPC it already has. A seam crossing inside one gmap is this props update, not
`PLO_NPCMOVED`. The level names that frame the packets, and the client rules, are in
[GMAP](gmap.md#npc-framing-on-a-gmap).

### Variable-width props to watch

The non-`PropertyString` string-ish props each have their own length scheme.
[Data Types](data-types.md#npc-property-data-types) summarizes the wire formats.
In particular, the NPC macro binds IDs 10 and 11 to the same power serializers as player
gear (`GServer-v2/server/include/object/NPC.h:655-656`). Reading either as a plain string
makes its power byte become a bogus length and corrupts the remainder of the NPC stream.
HEADIMAGE 22 is likewise the 100-offset preset/name form, not a plain string
(`GServer-v2/server/include/object/NPC.h:667`).

NPC property pairs follow the same ascending-ID emission requirement as player
properties. This is especially important for a full appearance record: insertion-order
output can make a strict receiver stop after IMAGE/X/Y and silently discard GANI,
NICKNAME, COLORS, SWORDIMAGE, SHIELDIMAGE, HEADIMAGE, IMAGEPART, and GATTRIBs. Sort the
pairs numerically before writing them.

### Props 48-52

`NPC.h` marks 48-52 "NOT HANDLED BY CLIENT, DO NOT SEND"
(`GServer-v2/server/include/object/NPC.h:108-114`). The send filter does not follow
that comment completely. `canSendProp()` (`GServer-v2/server/src/object/NPC.cpp:64-78`)
removes only `SCRIPTER` (49), `NAME` (50) and `TYPE` (51), plus every prop above
`BODYIMAGE` (35) on a CLASSIC server and `CLASS` (74) on CLASSIC and NEWMAIN servers. Nothing sets `UNKNOWN48`, so it is not sent.
`NPC::warp()` sets `LEVEL` (52) on every level change (`NPC.cpp:213`), so on a newmain or
modern server **prop 52 goes to every game client** in `PLO_NPCPROPS`. No client version
check applies.

This may matter for old clients. Static reads of the 2.22 and 2.31 NPC prop parsers
reported in squirelworks' client-analysis notes (`protocol/player-props.md`, "Highest ids
parsed by later clients"; static read, not lab-tested) say both stop at ids 48-52, so these
clients would lose every prop after 52 in that packet: GATTRIB10-30, CLASS and X2/Y2/Z2.
This is not verified against the reference. The decompiled reference client behaves
differently: `Preagonal/FourPlay/quattroplay/src/TServerNPC.cpp:1372-1376` skips unknown
ids 0 to 0x53 as exactly 2 bytes (id plus one byte), with no case for ids 0x30-0x34. A
length-prefixed string such as prop 52 would therefore desynchronize that parser instead
of ending the stream. Advice, not reference behavior: a server that serves 2.x clients may
prefer to leave out prop 52 or send it last.

The NC sub-protocol also uses these props. `PLO_NC_NPCADD` carries NAME=50, TYPE=51 and
LEVEL=52. See [RC & NC Protocols](rc-nc-protocols.md).

## Worked Example

A char-NPC from `chicken1.nw`, hand-decoded from a raw `PLO_NPCPROPS` capture. The
capture is not in the repository, so this example is **unverified**:

```
id 303, IMAGE="#c#", X=49.5, Y=51.5, SHIELDIMAGE="no-shield.gif", GANI="def[37]"
```

`GANI` really is the literal string `"def[37]"` on the wire. That is the NPC's animation
name with an embedded frame index, not a parse error.

## Notes

- **The SCRIPT prop carries `getClientSideScript()` on every generation.** Since upstream
  `4c28ff29` ("Clientside GS1 is broken on classic servers") and `4182ea83`,
  `PropertyGS1Script::serialize` always writes `[GSHORT len][script]` capped at `0x705F` bytes
  (`PropertySerializers.cpp:559-562`); the earlier rule that a modern server sends length 0 is
  gone. What `getClientSideScript()` holds is fixed when the script is compiled
  (`Script::compileScript`, `server/src/scripting/Script.cpp:586-643`, after `split`,
  `:530-584`). Read from source only, not reproduced live:
  - **No NPC server** (`:596-601`): there is no serverside code, so `split` ignores
    `//#CLIENTSIDE` (`:534-538`, `:557-563`). The whole trimmed source is the clientside
    script, and every `\n` in it becomes the byte `0xA7`, because packets are
    newline-framed.
  - **Newmain with an NPC server** (`:605-616`): the part from `//#CLIENTSIDE` on is the
    clientside script, with `\n` replaced by `0xA7`, sent raw. The serverside part is compiled
    for the NPC server.
  - **Modern with an NPC server** (`:617-642`): the clientside part is compiled
    (`getCompiledClientScript`) and travels as bytecode in `PLO_NPCBYTECODE`. If that compile
    fails and the `default_scriptengine_client` option is GS1 (it falls back to
    `default_scriptengine`, `server/src/npcserver/NPCServer.cpp:60-62`), or the script is a
    sparringzone, the clientside source is sent raw with `0xA7` line ends (`:630-641`).
    Otherwise nothing is sent, so a failed compile is not leaked as text.
  - `Script::minify` (`:426-528`) returns the script whole, with only `\r` removed, when an NPC
    server runs and the default client engine is not GS1 (`:439-462`).
- **Sparringzone NPCs.** An NPC is a sparringzone when its clientside script is exactly
  `sparringzone` or `//#CLIENTSIDE` + `0xA7` + `sparringzone`
  (`server/src/object/NPC.cpp:779-781`). On a modern server `Script.cpp:621` keeps such a
  script away from the compiler, so it goes out raw as above. `Level::sendNPCsToPlayer`
  sends a sparringzone NPC only to players on the same gmap segment
  (`server/src/level/Level.cpp:1474-1477`); the source comment adds that sparringzones on
  gmaps are still mostly non-working on 2.x clients.
- The NPC still appears with image/gani/coords, and clientside GS1 runs locally.
- NPC GANI-attribute prop IDs (for gattrib ordering) are `{36,37,38,39,40, 44,45,46,47, 53..73}`.
