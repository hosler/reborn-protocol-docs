# Client Versions & Encryption Generation

This page answers two questions: *"what version string does a given client send?"* and
*"which encryption generation does the server select?"* For the second answer, see
[The Critical Rule](#the-critical-rule-pltype-not-version-string) below.

> For the GEN_5 cipher internals (LCG, XOR, iterator start values), see
> [Encryption and Packet Processing](encryption.md). This page covers the version table,
> generation *selection*, and per-generation wire framing. It does not rederive the GEN_5
> algorithm.

**Sources**: gs2lib at the commit that GServer-v2 beta4 pins (`9bc1a0f`,
`server/CMakeLists.txt:270`): `IUtil.h`, `IUtil.cpp`, `CEncryption.h`, `CEncryption.cpp`
and `CFileQueue.cpp`; and GServer-v2 `origin/beta4`: `server/include/network/IPacketHandler.h`,
`server/src/player/PlayerLogin.cpp`, `server/src/player/PlayerClient.cpp`,
`server/src/player/Player.cpp`. **Not** the untracked `GServer-v2/dependencies/gs2lib/` copy
or a local `build/` checkout of gs2lib: both are other revisions (the first sits at `b839106`,
past the pin, with local edits to `IUtil.cpp`).

## Full Client Version Table

The `CLVER_*` enum (gs2lib `IUtil.h:152-231`) is a plain sequential enum. The header does
not assign explicit numeric values. The Id column below is the position in that enum, which
is the index into both arrays. Each entry has two independent strings. gs2lib `IUtil.cpp`
looks up both strings by array index:

- **`clientVersions[]`** (`IUtil.cpp:51-137`) is the compact identifier that the *client*
  sends on the wire as its 8-byte version field (e.g. `"GNW03014"`, `"G3D0311C"`). Wire
  identifiers are 8 characters: the 1.x server tokens are `GSERV...`, not `SERV...`. An
  empty string means the entry has no wire token, so no client can resolve to it.
- **`clientVersionString[]`** (`IUtil.cpp:164-251`) is the human-readable display version
  (e.g. `"2.22"`, `"6.037"`).

The rows follow the reference order, which is not strictly ascending by version:
`CLVER_NW_2_02` (display `NW 2.02`) sits between `CLVER_NPCSERVER` and `CLVER_1_20`.
The reference comments label the `2.05r2` display entry `CLVER_2_05`; the enum symbol is
`CLVER_2_052`.

| Id | CLVER enum | Display version | Wire identifier |
|---|---|---|---|
| 0 | `CLVER_UNKNOWN` | *(none)* | *(none)* |
| 1 | `CLVER_NPCSERVER` | (npcserver) | *(none)* |
| 2 | `CLVER_NW_2_02` | NW 2.02 | `G2N15041` |
| 3 | `CLVER_1_20` | 1.20 | *(none)* |
| 4 | `CLVER_1_21` | 1.21 | `GSERV007` |
| 5 | `CLVER_1_25` | 1.25 | `GSERV009` |
| 6 | `CLVER_1_27` | 1.27 | `GSERV011` |
| 7 | `CLVER_1_28` | 1.28 | `GSERV013` |
| 8 | `CLVER_1_30` | 1.30 | `GSERV014` |
| 9 | `CLVER_1_31` | 1.31 | `GSERV016` |
| 10 | `CLVER_1_32` | 1.32 | `GSERV018` |
| 11 | `CLVER_1_322` | 1.32r2 | *(none)* |
| 12 | `CLVER_1_323` | 1.32r3 | *(none)* |
| 13 | `CLVER_1_324` | 1.32r4 | *(none)* |
| 14 | `CLVER_1_33` | 1.33 | `GNW20020` |
| 15 | `CLVER_1_331` | 1.33r1 | *(none)* |
| 16 | `CLVER_1_34` | 1.34 | `GNW22030` |
| 17 | `CLVER_1_341` | 1.34r1 | *(none)* |
| 18 | `CLVER_1_35` | 1.35 | `GNW13040` |
| 19 | `CLVER_1_36` | 1.36 | `GNW10050` |
| 20 | `CLVER_1_37` | 1.37 | `GNW21050` |
| 21 | `CLVER_1_371` | 1.37r1 | *(none)* |
| 22 | `CLVER_1_38` | 1.38 | `GNW22060` |
| 23 | `CLVER_1_381` | 1.38r1 | `GNW02070` |
| 24 | `CLVER_1_39` | 1.39 | `GNW07080` |
| 25 | `CLVER_1_391` | 1.39r1 | `GNW12080` |
| 26 | `CLVER_1_392` | 1.39r2 | *(none)* |
| 27 | `CLVER_1_4` | 1.40 | *(none)* |
| 28 | `CLVER_1_41` | 1.41 | *(none)* |
| 29 | `CLVER_1_411` | 1.41r1 | `GNW13110` |
| 30 | `CLVER_2_0` | 2.0 | `GNW24011` |
| 31 | `CLVER_2_01` | 2.01 | `GNW23021` |
| 32 | `CLVER_2_02` | 2.02 | `GNW15041` |
| 33 | `CLVER_2_022` | 2.02r2 | `GNW20041` |
| 34 | `CLVER_2_03` | 2.03 | `GNW06051` |
| 35 | `CLVER_2_04` | 2.04 | `GNW24061` |
| 36 | `CLVER_2_052` | 2.05r2 | `GNW03081` |
| 37 | `CLVER_2_1` | 2.1 | `GNW31101` |
| 38 | `CLVER_2_12` | 2.12 | `GNW01012` |
| 39 | `CLVER_2_13` | 2.13 | `GNW23012` |
| 40 | `CLVER_2_14` | 2.14 | `GNW30042` |
| 41 | `CLVER_2_15` | 2.15 | `GNW19052` |
| 42 | `CLVER_2_151` | 2.151 | `GNW20052` |
| 43 | `CLVER_2_16` | 2.16 | `GNW12102` |
| 44 | `CLVER_2_17` | 2.17 | `GNW22122` |
| 45 | `CLVER_2_18` | 2.18 | `GNW21033` |
| 46 | `CLVER_2_19` | 2.19 | `GNW15053` |
| 47 | `CLVER_2_2` | 2.2 | `GNW28063` |
| 48 | `CLVER_2_21` | 2.21 | `GNW01113` |
| 49 | `CLVER_2_22` | 2.22 | `GNW03014` |
| 50 | `CLVER_2_3` | 2.3 | `GNW14015` |
| 51 | `CLVER_2_31` | 2.31 | `GNW28015` |
| 52 | `CLVER_3` | 3.0 | `G3D16053` |
| 53 | `CLVER_3_01` | 3.01 | `G3D27063` |
| 54 | `CLVER_3_041` | 3.041 | `G3D03014` |
| 55 | `CLVER_4_0211` | 4.0211 | `G3D28095` |
| 56 | `CLVER_4_034` | 4.034 | `G3D09125` |
| 57 | `CLVER_4_042` | 4.042 | `G3D17026` |
| 58 | `CLVER_4_110` | 4.110 | `G3D26076` |
| 59 | `CLVER_4_208` | 4.208 | `G3D20126` |
| 60 | `CLVER_5_07` | 5.07 | `G3D22067` |
| 61 | `CLVER_5_12` | 5.12 | `G3D14097` ([3D client](3d-client-torque-connection.md)) |
| 62 | `CLVER_5_31x` | 5.31x | `G3D26090` |
| 63 | `CLVER_6_015` | 6.015 | `G3D3007A` |
| 64 | `CLVER_6_034` | 6.034/6.035 | `G3D2505C` |
| 65 | `CLVER_6_037` | 6.037 | `G3D0311C` |
| 66 | `CLVER_6_037_LINUX` | 6.037 (Linux) | `G3D0511C` |
| 67 | `CLVER_IPHONE_1_1` | iPhone 1.1 | `G3D04048` |
| 68 | `CLVER_IPHONE_1_5` | iPhone 1.5 | `G3D18010` |
| 69 | `CLVER_IPHONE_1_11` | iPhone 1.11 | `G3D29090` |
| 70 | `CLVER_IPHONE_BELOTE_1_5` | iPhone Belote 1.5 | `G3D2504D` |
| 71 | `CLVER_WORLDS` | Worlds | `G3D2204D` |
| 72 | *(no enum symbol: trailing array slot, comment `NSVER_UNKNOWN`)* | [NPC-Server] | *(none)* |
| 73 | *(no enum symbol: trailing array slot, comment `NSVER_GENERIC`)* | [NPC-Server] Generic | `GRNS0000` |
| 74 | *(no enum symbol: trailing array slot, comment `NSVER_LNXMAD`)* | [NPC-Server] lnxmad | `LNX00001` |

> The reference display string of `CLVER_WORLDS` carries the old product name of the v7
> "Worlds" client. This table writes it as "Worlds". The wire token is unchanged.
>
> The three NPC-server rows are appended to the *same* `clientVersions[]`/`clientVersionString[]`
> arrays as extra trailing slots. The headers do not declare an `NSVER_*`-prefixed
> enumerator. Only the array comments (`IUtil.cpp:134-136,247-249`) provide these names.
> Do not add an `NSVER_*` enum to a new implementation. Match the string.

Lookup is a linear string scan: `getVersionID()` (`IUtil.cpp:290-300`) matches the wire
identifier against `clientVersions[]`. `getVersionString()` (`IUtil.cpp:271-288`) resolves
the display string by calling the matching id lookup (`getVersionID`, `getRCVersionID` or
`getNCVersionID`) and indexing the client, RC or NC string array by the `PLTYPE_*` bitmask.
An unknown identifier gives the string `"unknown"`; at the earlier pin `35056f8` the function
scanned the arrays itself and returned `nullptr` for a miss (the server logs the string at
login, `PlayerClient.cpp:380`).

### Tokens from real clients: 2.05 and the tokens the table does not list

Static reads and lab logins of original client builds, reported in squirelworks'
client-analysis notes, show the tokens below. The builds and platforms in the second column
are those observations. They are not verified against the reference. The reference side is
the pinned gs2lib `clientVersions[]` (`src/IUtil.cpp`) and the GServer-v2 beta4 login path
(`server/src/player/PlayerClient.cpp`).

| Token | Client build (observed) | Login type | Reference table | Effect on a stock server |
|---|---|---|---|---|
| `GNW03081` | 2.05 rev 2 (Windows) | 0 | Listed: `CLVER_2_052` (`IUtil.cpp:92`, display `"2.05r2"` at `:205`) | The first 8-byte read misses (the key sits before the token), so the server falls to GEN_3, rewinds and re-reads the token, which then resolves to `CLVER_2_052` (`PlayerClient.cpp:322-347`). That is below `CLVER_2_1`, so the pre-2.1 forms apply. No default generation range includes it, so the default `allowedversions.txt` rejects it |
| `G3D15010` | 5.24r3, 5.24r4, 6.00 beta2 (Windows) | 5 | Not listed | Resolves to `CLVER_UNKNOWN`. Rejected by the default allowed-versions check (below) |
| `G3D03048` | 6.00 beta1 (Windows) | 5 | Not listed | Same |
| `G3D0108A` | 6.01r1 (Linux) | 5 | Not listed | Same |
| `G3D19026` | 4.04r2 (Linux); Windows 4.04r2 sends the listed `G3D17026` (`CLVER_4_042`) | 5 | Not listed | Same |
| `G3D27076` | 4.10r2 and 4.11 (Mac, PowerPC). An earlier revision of this page said 4.20r6 (Mac); see the correction below | 5 | Not listed | Same |
| `G3D22126` | 4.20 (Linux, both builds); Windows 4.20r8 sends the listed `G3D20126` (`CLVER_4_208`) | 5 | Not listed | Same |

The only local corroboration for any of the six unlisted tokens is weak: a third-party
login-server config, `Preagonal/graal-loginserver/config/allowedversions.txt:36`, whitelists
`G3D22126` on its own line directly after the 4.x range that ends at `G3D20126` (4.2.0.8).
It shows the token exists in the wild, not which build or platform sends it.

**Rejection, not just "unknown".** An unlisted token gives `m_versionId = CLVER_UNKNOWN`
(0) (`getVersionID`, `IUtil.cpp:290-300`; dispatched by `Player::getVersionIDByVersion`,
`Player.cpp:1246-1255`). The server then checks the id against `allowedversions.txt`:
a range entry passes only if `first <= id <= last`, a single entry only on an exact match
(`PlayerClient.cpp:392-417`). The stock file's three generation ranges are `GNW13110`
(1.41r1), `GNW03014:GNW28015` (2.22-2.31) and `G3D14097:G3D0511C` (5.12-6.037)
(`bin/servers/default/config/allowedversions.txt:3-5`), and none of them matches id 0. So a
stock server logs `Client version not allowed` and sends `PLO_DISCMESSAGE` "Your client
version is not allowed on this server." (`PlayerClient.cpp:418-423`). The login type still
sets the generation first (type 5 gives GEN_5, `PlayerClient.cpp:311-314`), and the server
logs these logins as `[New Client (2.22+)]` (`:372-374`). The `CLVER_*` gates only see
"unknown" on a server whose allowed list admits them.

The allowed list is read per server generation: `[generation-range]` marks that form, and
`loadAllowedVersions` takes the line named after the server's `generation` option
(`Server.cpp:686-731`; the option defaults to `modern`,
`bin/servers/default/config/serveroptions.txt:268`, and is applied at `Server.cpp:596-601`).
A token that does resolve is not exempt from the check. With the stock file a type-0 token
from 2.0 to 2.18, or a type-4 token from 2.19 to 2.21, passes the parser and is then
refused for lying outside the modern range, with the same message. An operator who wants
those clients must list their tokens or choose another generation.

So a server must list each platform's token, not one token per version number. The
following are observations from the same notes, not verified against the reference
client. The token is a constant in each build. The client does not compute it. Every
build from 3.04 to 6.03 sends login type 5, a key byte, then its token. 2.17 still sends
login type 0 and uses GEN_3, like 2.05. The server side agrees: type 5 reads the key byte,
then the token (`PlayerClient.cpp:336-347`), and the server's own log labels put type 4 at
"2.19 - 2.21, 3 - 3.01" and type 5 at "2.22+" (`:369-374`). The 3.x tokens reuse the 2.x
date stamps: 3.04 sends `G3D03014`, which the reference lists as `CLVER_3_041`
(`IUtil.cpp:111`) and whose stamp matches 2.22's `GNW03014` (`:105`). 3.153 sends
`G3D28015` (2.31's stamp, `GNW28015` at `:107`), which the reference does not list.

Source: squirelworks' client-analysis notes (`protocol/login-tokens-3x-7x.md`,
`protocol/v5v6-lab-play.md` and `protocol/client-versions.md`).

#### Correction: `G3D27076` is not the Mac 4.20r6

An earlier revision of this page labelled `G3D27076` "4.20r6 (Mac)". The sources reported
below say that label was wrong. The archive copy that carries the "4.20r6" name is a Mac
PowerPC binary built on 2006-09-19, three days after the Linux 4.11. It is also the
build offered for download in November 2006, when 4.11 was current, and the Mac 4.10r2
(built 2006-08-22) sends the same token, so a server cannot tell those two Mac builds apart
by token. The token's own date stamp (27 July 2006) fits the 4.1x era. The Mac 4.20r6 is a
different binary (built 2006-12-21, the day of the Linux 4.20r6) and would send `G3D21126`.
Evidence grade: `G3D27076` for the 4.11 Mac was **seen on the wire** in the author's
emulated-lab run and read from the binary; `G3D21126` is **inferred** (listed in the
author's token notes and matching the build-date rule, but neither read from the binary nor
seen on the wire; the author's token map tags it as read from the binary, while the
reproduction repository's README for that build says it was not read). Source: squirelworks'
client-analysis notes (`version-profiles/version-token-map.tsv`) and the README files of the
4.11 Mac and 4.20r6 Mac build folders in squirelworks' client-reproduction repository. Not
verified against the reference.

#### More tokens reported in the notes

The same notes and the build folders of squirelworks' client-reproduction repository list further tokens. Evidence
grades, as the author reports them:

- **seen**: the token was observed on the wire from a real client in the author's lab.
- **read**: read as a string or immediate from the client binary; not run.
- **inferred**: derived from a build-date rule or an archive listing only.
- **table**: found in a server's version table or script, with no client measured.

All of it is the author's report and none of it is verified against the reference.
"Pinned table" is the gs2lib `clientVersions[]` at `9bc1a0fc`, the revision the rest of this
page cites (`IUtil.cpp`, `server/CMakeLists.txt:270`); every token below is **not** in it,
apart from the rows marked "listed". The version arrays hold the same quoted strings at the
previous pin `35056f8`, so no token changed status between the two.

| Token | Build (reported) | Evidence | Pinned table |
|---|---|---|---|
| `G3D27015` | 3.151 (Linux) | read | Not listed |
| `G3D11125` | 4.03r1 (Linux) | read | Not listed |
| `G3D18026` | 4.04r2 (Mac) | seen | Not listed |
| `G3D28076` | 4.10r2 and 4.11 (Linux, one shared token) | read | Not listed |
| `G3D27076` | 4.10r2 and 4.11 (Mac) | seen, read | Not listed |
| `G3D21126` | 4.20r6 (Mac) | inferred | Not listed |
| `G3D15097` | 5.12 (Mac) | seen | Not listed |
| `G3D26090` | 5.30r3, 5.31r4, **6.00r2, 6.00r4** (Windows) | seen, read | Listed as `CLVER_5_31x` only |
| `G3D28090` | 6.00 beta, June 2011 (Linux x86 and x64) | read | Not listed |
| `G3D27090` | 6.004 (Mac, June 2011 beta) | read | Not listed |
| `G3D3107A` | 6.015 (Mac) | read | Not listed |
| `G3D0208A` | an iOS "Classic+" app, 1.13 | read | Not listed |
| `GNW08011` | NewMain 24 and 26 | seen, read | Not listed |
| `GNW23090` | 1.40 (two builds) | read | Not listed |
| `G2N29070` | NewWorld 1.39 | table | Not listed |
| `GNW28020` | "1.33 rev" (platform unestablished) | table | Not listed |
| `GNW27030` | 1.34 rev 1 (platform unestablished) | table | Not listed |
| `GR3DV002` | early 3D client, February 2000 | seen, read | Not listed |
| `GR3DV003` | later beta of the early 3D client | read | Not listed |
| `GR3DV001` | beta 1 label of the early 3D client, refused by an archived server | table | Not listed |
| `GSERV008`, `GSERV012`, `GSERV015` | unidentified GSERV-era clients named in old server tables | table | Not listed |
| `G3D2304D`, `G3D2404D` | constants in a captured connector script's legacy table | table (script constant) | Not listed (`G3D2204D` and `G3D2504D` in the same script are listed) |

Notes on the rows:

- `G3D26090` is also sent by the 6.00r2 and 6.00r4 Windows clients, so the reference's
  `CLVER_5_31x` gates apply to a 6.00r4 login. The table above gave this token as 5.31x only.
- The GSERV-era and GNW rows without a measured client are server-side recognition labels.
  Do not read them as proof that a client with that token exists.
- The same map lists HTTP `User-Agent` product versions (6.76 and 6.77 for the v7 "Worlds"
  clients, 6.111 for a Mac 6.11r1 connector request). They are not game-login tokens (read
  from the binaries; the 6.11r1 value was also captured).

RC and NC login tokens from the same map (all read from the staff-tool binaries except
`G2NRC004`, which is a table entry): `GSERV010` (RemoteControl shipped with 1.25),
`GSERV019` (RemoteControl of 2000-08-19), `GSERV020` (2000-10-25), `GSERV021` (2001-01-27),
`GSERV022` (2001-08-20 and 2002-01-04), `G2NRC006` (NewWorld RemoteControl of 2001-05-21 and
2001-08-20) and `G2NRC004` (a NewWorld RC label). None is in the pinned `rcVersions[]`
(`IUtil.cpp:153-162`), which holds `GSERV023` to `GSERV025` only.

**What a stock server does with a token that is not in its table.** Nothing new beyond the
rule above: `getVersionID` returns `CLVER_UNKNOWN` (0), the default `allowedversions.txt`
rejects id 0, and a server that admits the token anyway applies every pre-2.1 path (no
modtime, no large-file packets, a failure over 64000 bytes). See
[Unknown tokens get the pre-2.1 file layout](version-gated-behavior.md#unknown-tokens-get-the-pre-2-1-file-layout).
Adding the token to the server's table is the fix; the server then knows the real build.

Source: squirelworks' client-analysis notes (`version-profiles/version-token-map.tsv`,
`client-internals/version-token-catalogue.md`) and the build READMEs of the client-reproduction repository
(each grades its own token). Not verified against the reference.

### RC versions

Separate dedicated enum `RCVER_*` (`IUtil.h:247-250`) with its own parallel arrays
(`rcVersions[]`/`rcVersionString[]`, `IUtil.cpp:153-162,261-268`). It is **not** part of the
`CLVER_*` index space:

| RCVER enum | Display version | Wire identifier |
|---|---|---|
| `RCVER_UNKNOWN` | *(none)* | *(none)* |
| `RCVER_1_010` | 1.010 | `GSERV023` |
| `RCVER_1_1` | 1.1 | `GSERV024` |
| `RCVER_2` | 2.0 | `GSERV025` |

### NC versions

Separate dedicated enum `NCVER_*` (`IUtil.h:238-240`), own arrays (`ncVersions[]`/
`ncVersionString[]`, `IUtil.cpp:145-151,253-259`):

| NCVER enum | Display version | Wire identifier |
|---|---|---|
| `NCVER_UNKNOWN` | *(none)* | *(none)* |
| `NCVER_1_1` | 1.1 | `NCL11012` |
| `NCVER_2_1` | 2.1 | `NCL21075` |

See [RC & NC Protocols](rc-nc-protocols.md) for the login-type-byte handshake that gets a
the server uses to classify a connection as an RC, NC, or game client.

## The Critical Rule: PLTYPE, Not Version String

**The PLTYPE login-type byte selects the encryption generation before the server fully
parses the version string. The resulting CLVER does not select it.** New implementations
often incorrectly treat "2.22 = GEN_5, 6.037 = GEN_5" as a version rule. Instead, each
client build sends a login type that causes this result.

### PLTYPE byte values

From `IEnums.h:344-360` (not `IUtil.h`, which has no `PLTYPE_*` symbols):

| Constant | Value | Bit |
|---|---|---|
| `PLTYPE_AWAIT` | `0x80000000` | — |
| `PLTYPE_CLIENT` | 1 | `1<<0` |
| `PLTYPE_RC` | 2 | `1<<1` |
| `PLTYPE_NPCSERVER` | 4 | `1<<2` |
| `PLTYPE_NC` | 8 | `1<<3` |
| `PLTYPE_CLIENT2` | 16 | `1<<4` |
| `PLTYPE_CLIENT3` | 32 | `1<<5` |
| `PLTYPE_RC2` | 64 | `1<<6` |
| `PLTYPE_EXTERNAL` | 128 | `1<<7` (comment: "IRC client?") |
| `PLTYPE_WEB` | 256 | `1<<8` |

The wire byte is **not** the flag value. It is the *shift amount*. Both
`PlayerLogin::msgLoginPacket` (`server/src/player/PlayerLogin.cpp:81`) and
`PlayerClient::handleLogin` (`server/src/player/PlayerClient.cpp:300`) compute:

```cpp
m_type = (1 << pPacket.readGChar());
```

So a login-type byte of `0` (GCHAR-decoded) means `PLTYPE_CLIENT`, `4` means `PLTYPE_CLIENT2`,
`5` means `PLTYPE_CLIENT3`, `8` means `PLTYPE_WEB`, etc.

### Generation selection switch

`PlayerClient::handleLogin`, `server/src/player/PlayerClient.cpp:302-319`:

```cpp
switch (m_type)
{
    case PLTYPE_CLIENT:
        Encryption.setGeneration(EncryptionGeneration::GEN_2);
        break;
    case PLTYPE_CLIENT2:                 // 2.19 - 2.21, 3 - 3.01
        Encryption.setGeneration(EncryptionGeneration::GEN_4);
        break;
    default:
    case PLTYPE_CLIENT3:                 // 2.22+
        Encryption.setGeneration(EncryptionGeneration::GEN_5);
        break;
    case PLTYPE_WEB:
        Encryption.setGeneration(EncryptionGeneration::GEN_1);
        m_fileQueue.setCodec(EncryptionGeneration::GEN_1, 0);
        break;
}
```

The `Encryption.setGen(ENCRYPT_GEN_n)` / `getGen()` spelling of earlier gs2lib revisions is now
`Encryption.setGeneration(EncryptionGeneration::GEN_n)` / `getGeneration()`; the values did
not change. The cipher follows the login type, never the version number: the version only
moves a type-0 login between GEN_2 and GEN_3 (below) and decides whether the
[partial-iteration flag](encryption.md#partial-last-group-the-reference-rule) is cleared.

Two things happen to an unrecognised login-type byte, in this order:

1. **The generation is chosen from the type.** In this switch (`PlayerClient.cpp:303-319`)
   `default:` shares the `PLTYPE_CLIENT3` case, so a type that matches no other case falls
   into the **GEN_5** branch. The RC and NC login handlers have the same shape
   (`PlayerRC.cpp:146-156`: `default` is RC2 and gets GEN_5; `PlayerNC.cpp:111-119`:
   `default` is NC and gets GEN_2).
2. **The login handler rejects it.** Before any of those switches run, the connection's
   first packet goes through `PlayerLogin::msgLoginPacket`
   (`server/src/player/PlayerLogin.cpp:79-119`). It builds a `PlayerClient`
   (a `PlayerClientOriginal` when the type is exactly `PLTYPE_CLIENT`), `PlayerRC`,
   `PlayerNC` or `PlayerNPCServer` only when `1 << byte` falls in `PLTYPE_ANYCLIENT`,
   `PLTYPE_ANYRC`, `PLTYPE_ANYNC` or `PLTYPE_NPCSERVER`. Any other value (including
   `PLTYPE_EXTERNAL`, which is in none of those sets) logs "New login, but unknown player
   type" and returns `Failed` (`PlayerLogin.cpp:98-103`), and the connection is
   disconnected with no reply. The `default:` labels above are therefore unreachable for
   an unknown byte: `PLTYPE_CLIENT3` is the member of `PLTYPE_ANYCLIENT` that shares its `case` label with
   `default:` (every member has a label), and the same holds for RC2 and NC.

So the observable behavior is "disconnect". An implementation should reject unknown
types instead of relying on the GEN_5 fall-through. The older monolithic `TPlayer` login
(`master`, `TPlayer.cpp` lines 2322-2327) also disconnected an unknown type, with the
message "Your client type is unknown."

| Wire byte | PLTYPE | Server input cipher | Key byte in the packet | Output cipher (file queue) | Client range |
|---|---|---|---|---|---|
| 0, token resolves | `PLTYPE_CLIENT` | GEN_2: zlib bundle, nothing else | absent | zlib bundle, no cipher (`CFileQueue.cpp:216-239`) | 1.2x to 2.18 builds with a listed token |
| 0, token does not resolve | `PLTYPE_CLIENT` | GEN_3: zlib bundle, then one inserted byte per packet | present | zlib bundle, no cipher | 1.41 and any unrecognised token (see the downgrade below) |
| 4 | `PLTYPE_CLIENT2` | GEN_4: bzip2 bundle, XOR over the first 4 groups | present | bzip2 + XOR (`CFileQueue.cpp:241-264`) | 2.19 – 2.21, 3.x – 3.01 (the server's own log text) |
| 5, and any value that reaches `default:` | `PLTYPE_CLIENT3` | GEN_5 | present | per-bundle type byte, XOR (`CFileQueue.cpp:266-308`) | 2.22+ (includes 6.037) |
| 8 | `PLTYPE_WEB` | GEN_1: bundle used as it arrives, no decompression, no cipher | present | raw: no length prefix, no compression, no cipher (`CFileQueue.cpp:198-214`) | Web/embed clients; see [the web client type](#the-web-client-type-8) |

All of this is read from `PlayerClient::handleLogin` (`PlayerClient.cpp:290-424`; the switch
at `:303-319`, the key and version reads at `:328-348`). The server's output cipher is set
only for GEN_4 and above and for the web type (`:317`, `:342-343`), so the GEN_2 and GEN_3
rows send plain zlib bundles back whatever the client does.

**Which class handles the connection.** A type-0 login whose token resolves to
`CLVER_1_411` or older, or which resolves to nothing at either probe offset, is served by
`PlayerClientOriginal`. The check is `isOriginalClient` (`PlayerLogin.cpp:28-43`): read the
8 bytes at offset 1, and if the token is unknown assume a key byte and read at offset 2; the
result is `id <= CLVER_1_411`, and `CLVER_UNKNOWN` is 0, so an unrecognised token at both
offsets also lands there (`PlayerLogin.cpp:85-90`). Only type 0 is eligible. The class
overrides exactly four methods: `warp`, `enterLevel`, `sendStaticLevelData` and
`sendDynamicLevelData` (`include/player/PlayerClientOriginal.h:24-44`). Login, the login
burst, packet handlers and properties are all `PlayerClient`'s, so the "original client"
path covers only level entry. Its differences are in
[Server-Side Behavior](serverside-behavior.md).

### The web client type (8)

`PLTYPE_WEB` is `PLTYPE_ANYCLIENT` (`PlayerLogin.cpp:85`), so `PlayerLogin::msgLoginPacket`
hands it to a plain `PlayerClient`. It is a normal game client on the GEN_1 codec, and every
client check applies: the allowed-versions check, the player limit, the localhost and list-server
verification (`PlayerClient.cpp:392-449`) and the bans, staff-only, admin-IP and double-login
checks in `Player::sendLogin` (`Player.cpp:675-754`). `isRC()` and `isNC()` are false for it,
so no RC or NC path is reachable. For the double-login rule it counts as a client
(`Player.cpp:737-738`).

- **Login packet.** The login frame is decoded like every other type's, `[uint16 big-endian
  length][zlib data]` (`IPacketHandler.h:242-251`, `:263-272`, with the connection's initial
  GEN_3 codec). The layout is the key-byte layout: the version id is still `CLVER_UNKNOWN`, so
  the key branch runs (`PlayerClient.cpp:337-348`): `GCHAR 8`, `GCHAR key`, 8-byte version,
  account, password, identity string. `Encryption.reset(key)` has no effect on GEN_1 and the
  output codec is not set again, because GEN_1 is not above GEN_3 (`:342-343`). The version id
  comes from `getVersionID` (`Player.cpp:1246-1249`).
- **Later inbound frames.** Still `[uint16 big-endian length][bundle]`, but the bundle is used
  as it arrives: `processPacketBundle` returns at once for GEN_1, with no decompression and no
  decryption (`IPacketHandler.h:253-259`). The bundle is then split on `\n`
  (`PLI_RAWDATA` rules as for any generation).
- **Outbound.** The `GEN_1` arm of the file queue writes the scratch buffer as it is: no length
  prefix, no compression, no cipher (gs2lib `CFileQueue.cpp:198-214`). Packets keep their
  trailing `\n`, and a raw-data packet keeps its `PLO_RAWDATA` announcement
  (`CFileQueue.cpp:97-106`, GEN_5 or lower). A reader therefore sees plain text packets with no
  framing, starting with `PLO_SIGNATURE (25)`. The WebSocket fix-up at `:207-208` applies only
  to WebSocket sockets.

### The NPC-server type (2)

`PLTYPE_NPCSERVER` dispatches to a `PlayerNPCServer` (`PlayerLogin.cpp:96-97`), which does not
override `handleLogin`. The base `Player::handleLogin` returns `false` (`Player.cpp:670-673`),
so `msgLoginPacket` calls `disconnect()` (`PlayerLogin.cpp:120-121`). With an empty message
that sends no `PLO_DISCMESSAGE` and flushes an empty queue (`Player.cpp:498-509`). No cipher
switch, key, version or account is read, no account is loaded, and no rights or
allowed-versions check runs: the connection closes with no reply bytes. A remote login with
this type is refused that way. The server's own NPC-server connection does not log in through
this path.

### The GEN_2 → GEN_3 downgrade

The switch above always gives `PLTYPE_CLIENT` GEN_2. Immediately after the switch
(`PlayerClient.cpp:321-334`) the server reads an 8-byte version identifier and looks it up
with `getVersionID()`. If that identifier is **not** one of the tokens in `clientVersions[]`
(i.e. it resolves to `CLVER_UNKNOWN`), the server concludes that this is a 1.41-style
client that also sends an encryption key. It resets the generation to GEN_3 and resets
the packet read cursor to offset 1:

```cpp
if (m_type == PLTYPE_CLIENT)
{
    m_version = pPacket.readChars(8);
    m_versionId = getVersionID(m_version);

    // 1.41 registers itself as PLTYPE_CLIENT, but does include an encryption key.
    if (m_versionId == CLVER_UNKNOWN)
    {
        Encryption.setGeneration(EncryptionGeneration::GEN_3);
        pPacket.setRead(1);
    }
}
```

`CString::setRead(1)` sets an absolute read position (gs2lib `CString.h`: the read cursor
becomes `pRead`, clamped to the buffer). It is not a one-byte rewind. Offset 1 is the
byte just after the login-type byte, so the whole 8-byte version that was just read is
un-read. The generic "newer clients" block below (`PlayerClient.cpp:337-348`) then
re-reads from there: first the encryption-key byte, then the 8-byte version.

## Login Packet Layout

Field order as read in `handleLogin` (`PlayerClient.cpp:300-360`):

1. **Login-type byte**. The server reads a `GCHAR` and shifts it into `PLTYPE_*` as described above.
2. **(PLTYPE_CLIENT only)** 8-byte version identifier, looked up via `getVersionID()`. May
   trigger the GEN_3 downgrade and the read-cursor reset to offset 1 described above.
3. **Encryption-key byte**. The server reads it **only when `m_versionId` is still `CLVER_UNKNOWN`** at
   this point (`PlayerClient.cpp:336-344`). This covers `PLTYPE_CLIENT2`/`CLIENT3`/`WEB`
   unconditionally (they skip step 2 entirely, so `m_versionId` is still unknown), plus the
   1.41-style `PLTYPE_CLIENT` case after the reset. In other words, for game-client logins:
   **the key byte is present whenever `m_versionId` is still `CLVER_UNKNOWN`**: GEN_3, GEN_4
   and GEN_5 logins send it, and so does `PLTYPE_WEB` (GEN_1). A `PLTYPE_CLIENT` (GEN_2) login
   whose version token resolves does not send it. Sending the key byte on an unrecognized
   version string is precisely how a 1.41-style client gets *detected* as GEN_3: unknown
   8-char string at the version slot → reset to offset 1 → re-read that position as key + version.
   ```cpp
   m_encryptionKey = (unsigned char)pPacket.readGChar();
   Encryption.reset(m_encryptionKey);
   if (Encryption.getGeneration() > EncryptionGeneration::GEN_3)
       m_fileQueue.setCodec(Encryption.getGeneration(), m_encryptionKey);
   ```
   Don't confuse the two conditions here: the **strictly-greater** `> EncryptionGeneration::GEN_3` check
   (`PlayerClient.cpp:342`) gates only the *outgoing* (server → client) `m_fileQueue`
   codec — a GEN_3 client's key is used for its client → server packets, but the server's
   replies to it are plain zlib, never encrypted (see the GEN_3 row below). The NC/RC
   login paths (`PlayerNC.cpp:120`, `PlayerRC.cpp:159`) *do* use `> EncryptionGeneration::GEN_3` to gate
   reading the key byte itself — which coincides in practice because NC/RC gens are only
   ever GEN_2 (no key) or GEN_5 (key); no GEN_3 NC/RC clients exist.
4. **8-byte version identifier** (again, but via `getVersionIDByVersion()` this time — which
   dispatches to `getVersionID()`/`getNCVersionID()`/`getRCVersionID()` by connection type).
5. **Account name**. A 1-byte unsigned length (`GUCHAR`) precedes that number of raw chars.
6. **Password**. It uses the same length-prefixed pattern.
7. **Identity string**. `readString("")` reads to the end of the packet. The value is comma-delimited:
   `{platform},{mobile 'dc:id2'},{md5:harddisk-id},{md5:network-id},{uname release/version},{android-id}`.
   Only the platform token is actually consumed by the server.

### The login frame itself is not GEN_5

A GEN_4 or GEN_5 client sends the login packet in a frame that is plain zlib:
`[uint16 big-endian length][zlib data]`, with **no compression-type byte and no XOR**. The
key travels inside this frame, so the frame cannot be encrypted with it. The client
switches to the generation's normal framing for every frame after the login. The same
holds for RC2 (type 6). The NC socket (type 3) never leaves this plain zlib mode.

Server side, confirmed against the reference: a new connection's `CEncryption` starts at
GEN_3 (pinned gs2lib `CEncryption.cpp:31-34`), and the GEN_3 branch of
`processPacketBundle` only inflates the bundle (`IPacketHandler.h:269-272`). The first
packet goes to `parseLoginPacket`, which reads it to the newline with no decrypt step
(`IPacketHandler.h:229-238`, `:381-438`). The generation is chosen only while that login is
handled (`PlayerLogin.cpp:79-120`, `PlayerClient.cpp:300-319`). RC2 (type 6) switches to
GEN_5 (`PlayerRC.cpp:146-156`). NC (type 3) always gets GEN_2, which is zlib only and reads
no key (`PlayerNC.cpp:111-127`, `IPacketHandler.h:263-266`).

#### The first server frame of a GEN_5 session is ciphered

The plain-zlib rule above is for the **login frame the client sends**. The first frame the
**server** sends on a GEN_5 session (every 2.22+ client, type 5, and RC2, type 6) is typed and
ciphered like every later frame. `PlayerClient::handleLogin` sets the output codec to GEN_5
with the login key before anything is queued (`PlayerClient.cpp:339-343`; RC2 the same,
`PlayerRC.cpp:158-166`), so the first `sendCompress` already goes through the GEN_5 arm of the
file queue and the output iterator advances from that frame on. The frame is
`[uint16 length][compression type][XOR-ciphered body]` (gs2lib `CFileQueue.cpp:266-308`), with
the length counting the type byte. Only GEN_2 and GEN_3 send plain zlib (`:216-239`); GEN_4
sends bzip2 and XOR from its first frame (`:241-264`). Text that says the first server frame is
plain zlib is wrong for GEN_5.

The server picks the type from the size of the bundle before compression (`:271-281`): up to 55
bytes `0x02`, uncompressed; 56 to `0x2000` bytes `0x04`, zlib; over `0x2000` bytes `0x06`, bzip2.
The XOR then covers at most 12 groups for `0x02` and 4 for the other two
(`setIterationLimitFromCompressionType`, gs2lib `CEncryption.cpp:169-185`). On the way out the
output codec's `allowPartialIteration` keeps its default `true`, and an uncompressed frame sets
it `true` again for that frame (`CFileQueue.cpp:290-293`, `:307`); nothing in the server clears it
on the output codec. The server only clears the flag on the **input** codec, for a client whose
version id is `CLVER_4_0211` to `CLVER_5_12` (`PlayerClient.cpp:350-352`). The group count is
`ceil(len / 4)`, capped by the limit (`CEncryption.cpp:76-78`), so only the first 16 bytes of a
`0x04` or `0x06` frame and the first 48 bytes of a `0x02` frame are ciphered. The partial last
group is ciphered only when the cap does not bind: length 16 or less for `0x04` and `0x06`,
48 or less for `0x02` (a 49 to 55 byte `0x02` frame has only its first 48 bytes ciphered). See
[Partial last group](encryption.md#partial-last-group-the-reference-rule).

Recorded against the reference at `:14900` on 2026-12-04: a 2.22 client (version `GNW03014`,
type 5) and a 6.037 client both received a first server frame whose first body byte was `04`.
A client must therefore read the type byte and decipher the first frame like any other.
The client side comes from static reads of the 2.22 and 2.31 clients and the Delphi
RemoteControl, and lab captures of real 2.22 sessions, reported in squirelworks'
client-analysis notes (`protocol/codec-and-framing.md`, `tools/remotecontrol.md`). This is
not verified against the reference client.

### Client login checks in `Player::sendLogin`

For a client type (`isClient()`: CLIENT, CLIENT2, CLIENT3, WEB), `Player::sendLogin`
(`Player.cpp:675-754`) refuses in this order, each with a `PLO_DISCMESSAGE`:

1. IP ban, then account ban (`:682-695`; both are skipped for an account with
   `PLPERM_MODIFYSTAFFACCOUNT`).
2. `onlystaff` set and the account is not staff: "This server is currently restricted to staff
   only." (`:713-718`).
3. **Admin-IP gate.** The account's IP range (`adminIpRange`) is not empty, its first entry is
   not `0.0.0.0`, and the peer address matches no entry: "Your IP doesn't match one of the
   allowed IPs for this account." (`:721-726`). Each entry is a pattern (`*` and `?` wildcards,
   `string::match`, `StringUtils.h:1619-1622`) tested against the peer address
   (`Player::isAdminIp`, `Player.cpp:848-857`). This gate holds for every
   client type, not only RC and NC (those need `isStaff()` and `isAdminIp()` instead,
   `:698-707`).
4. Double login (`:730-754`). Another session matches when it has the same account name and
   the same class (client, RC/RC2/NC group, or other) and is not this connection
   (`:737-740`). If that session's last data is within 30 seconds, the new login is refused
   with "Account is already in use."; if it has been idle longer, that session is disconnected
   with "Someone else has logged into your account." and the new login proceeds
   (`:742-751`).

**The type the list server sees.** `SVO_VERIACC2` and `SVO_PLYRADD` carry the player's
type as `(char)player->getType()` (`ServerList.cpp:591`, `:462`). That is the `PLTYPE_*` flag
value, not the wire shift amount, cut to its low byte, so a WEB player's 256 goes out as 0.

## Per-Generation Wire Framing

Two layers are involved: an **outer bundle frame** (always present, gen-independent) and a
**per-generation payload transform**.

### Outer framing (all generations)

`IPacketHandler::retrievePacketBundle` (`IPacketHandler.h:242-251`) always reads a `uint16`
bundle-size prefix before any generation-specific operation, so **inbound** framing (client
to server) always has the 2-byte length prefix. It is not GEN_2-specific. The **outbound**
(server to client) side is different: GEN_1 and GEN_6 are sent raw, with no compression and
no length prefix (gs2lib `CFileQueue.cpp:198-214`; the `default:` case shares them). GEN_2
to GEN_5 are sent as `[uint16 length][payload]`.

#### What the original clients do on their side of the frame

The reference describes the server's framing. The original clients add limits of their own,
which a server is reported to need to stay inside. These are from static reads and captures
of the clients, summarized in squirelworks' client-analysis notes,
`manual/02-protocol/01-framing.md` (with per-row sources); they are not verified against
the reference.

| Rule | Builds |
|---|---|
| Outgoing messages collect in one buffer, which is compressed and flushed at `0x1000` bytes or at the end of the tick | 2.00 to 2.05, 2.17; 6.01r1, 6.03r7 |
| 1.39 flushes when the queue would pass 4095 bytes and writes the frame in 256-byte slices | 1.39 |
| The client drops the connection when more than `0x40000` (256 KiB) is queued unsent | 1.39, 2.00 to 2.05, 2.17, 2.22, 2.31 |
| The same limit is `0x800000` bytes for the gen-5 RemoteControl | RemoteControl |
| The sender refuses a payload that already contains `\n`; 6.x reports "Illegal characters in the outgoing data". Binary data must use the raw-data escape. The decompiled mobile engine logs a similar refusal only before its protocol is set (`Preagonal/FourPlay/quattroplay/src/TGraalConnection.cpp:1325-1331`) | 1.39, 2.05, 6.01r1, 6.03r7 |
| An account or password of 224 bytes or more is sent in the login as length byte `0xFF` followed by its first 223 bytes. A stock server reads the length with `readGUChar()` (maximum 223), `PlayerClient.cpp:355-356` | 4.20r6, 4.20r8, 5.00r7, 6.01r1, 6.03r7 |
| A frame of `0xFFFF` bytes or more is sent as length `0xFFFF` followed by a 4-byte big-endian length (the same escape described under [v7 mode 0](#v7-worlds-engine-builds) below; the reference server cannot receive it: `retrievePacketBundle` reads a `uint16` and nothing else, `IPacketHandler.h:242-251` at origin/beta4, so a frame of 65535 bytes or more from these clients would be misframed) | 6.01r1, 6.03r7 |
| Before a payload sent as id 93 (and 163 in 6.x) the client sends `PLI_RAWDATA (50)` with an `i3` length, capped at `0x37FFFF`. The reference names PLI 93 `PLI_RC_FILEBROWSER_UP` (gs2lib `IEnums.h:123`) and has no PLI 163; these two ids are whichever packets the notes call the script-upload pair. The raw-data announcement itself matches `PLI_RAWDATA (50)` (`IEnums.h:80`) and the decompiled client (`Preagonal/FourPlay/quattroplay/src/TGraalConnection.cpp:1283-1292`) | 4.20r8, 5.00r7, 6.01r1, 6.03r7 |
| 2.05 links zlib 1.1.2; 2.02 to 2.02 rev2 import an external `zlib.dll` instead of a compiled-in unit. The wire format is the same | 2.00 to 2.1 test |

**zlib header.** Real clients compress at the best zlib level, so their streams start
`78 DA` (2.05, 2.17.1, 2.22, 2.31 captures). A public list server was seen to accept gen-5
frames that start `78 9C` (the default level); whether a classic frame with that header is
accepted was not measured (reported, not verified against the reference; squirelworks'
client-analysis notes, `protocol/login-frames-by-version-2026-10-25.md`).

**Mac PowerPC receive.** Four Mac receivers (shared v3, 4.04r2, 4.20r6, shared v5) wait for a
complete body after the 2-byte length. v3 and 4.04r2 decompress into a fixed buffer and
accept a frame only if its output fits, with no retry. Shared v5 starts with a 64 KiB or
larger workspace and doubles it on a retry status only while the next request is at most
4 MiB (reported, not verified against the reference; squirelworks' client-analysis notes,
`protocol/macos-ppc-receive-decompression.md`).

### Payload transform — `IPacketHandler::processPacketBundle` (`IPacketHandler.h:253-313`)

| Gen | Framing |
|---|---|
| **GEN_1** | Raw. `processPacketBundle` returns immediately — no decompression, no decrypt. |
| **GEN_2** | `bundle.zuncompress2I(usedDeflate)` only (`IPacketHandler.h:263-266`). No compression-type byte, no encryption. |
| **GEN_3** | `bundle.zuncompress2I(usedDeflate)` at the **bundle** level (`IPacketHandler.h:269-272`). The single-byte-insertion decrypt runs later, **per individual packet** after the bundle is split on newlines (`parsePacketsFromBundle`, `IPacketHandler.h:338-340`): `if (gen == GEN_3) Encryption.decrypt(curPacket);` — i.e. GEN_3 "encryption" is applied once per packet, not once per bundle. |
| **GEN_4** | `Encryption.setIterationLimitFromCompressionType(EncryptionCompression::BZ2)` then `Encryption.decrypt(bundle)` (XOR, limited to 4 four-byte blocks = 16 bytes) applied to the **whole bundle**, *then* `bundle.bzuncompressI()`. Always BZ2 — there is no compression-type byte for GEN_4. |
| **GEN_5** | Read + strip a 1-byte compression-type indicator (`0x02`/`0x04`/`0x06`) from the front of the bundle, `setIterationLimitFromCompressionType(pType)` to pick the XOR block-limit, XOR-decrypt, then decompress per the type byte (zlib/bz2/none). For a login that the server marks as a 4.0211 to 5.12 client, a compressed body is ciphered by whole 4-byte groups only; see [Partial last group](encryption.md#partial-last-group-the-reference-rule). |
| **GEN_6** | Declared (`EncryptionGeneration::GEN_6 = 5`; the header comment now reads "no encryption, configurable compression", `CEncryption.h:49-50`) but **not implemented**. On receive it falls into the same `>= EncryptionGeneration::GEN_5` branch as GEN_5 (no dedicated case), but `CEncryption::decrypt` treats it as a no-op, so the XOR pass is silently skipped. On send the framing is **not** GEN_5-style: the outbound queue sends GEN_6 raw, with no compression, no length prefix and no per-packet newline (gs2lib `CFileQueue.cpp:198-214`, and `:97-106` for the newline and `PLO_RAWDATA` rules). |

The two zlib rows use `zuncompress2I`, not `zuncompressI`. `zuncompress2` retries a body
whose Adler-32 check fails as raw DEFLATE (it strips the 2-byte header; the source comment also mentions a 4-byte trailer, which the code does not remove),
a workaround for a bug in the 2.x client's zlib (gs2lib `CString.cpp:936-959`). If that
retry also fails, the call returns an empty buffer (`CString.cpp:960-976`); there is no
fallback to treating the body as raw data. The decompression buffer defaults to 65,536
bytes (gs2lib `CString.h:170-177`). On a GEN_5 zlib bundle that needed the DEFLATE retry,
the receiver then rolls the LCG iterator back one step (`IPacketHandler.h:303-307`,
gs2lib `CEncryption.h:96-97`), because the 2.x client's iterator falls one step behind.

### GEN_3's "single byte insertion", precisely

The encrypt code in gs2lib `CEncryption.cpp` (`:119-127`) inserts **one filler byte** at a
pseudo-random offset from the LCG iterator. At the earlier pin `35056f8` the filler was a
literal `)` (`0x29`); at the current pin `9bc1a0fc` it is `(m_iterator >> 16) & 0x7F` written
through the GCHAR writer, so the byte on the wire is that value plus 32 (32 to 159), the same
formula the real client uses (below). The decrypt code (`:58-66`) removes one byte at that
same computed offset:

```cpp
// decrypt (CEncryption.cpp:58-66)
m_iterator *= 0x8088405;
m_iterator += m_key;
int pos = ((m_iterator & 0x0FFFF) % pBuf.length());
pBuf.removeI(pos, 1);

// encrypt (CEncryption.cpp:119-127, mirror)
// ... same iterator advance ...
const char byte = (m_iterator >> 16) & 0x7F;   // was ")" before 9bc1a0fc
return CString() << buffer.subString(0, pos) >> byte << buffer.subString(pos);   // ">> byte" is writeGChar: byte + 32
```

**GEN_3 is direction-asymmetric.** The insertion cipher exists only on the **client →
server** direction. The server's *outgoing* GEN_3 path (gs2lib `CFileQueue.cpp:216-239`) shares
its `case` label with GEN_2. It uses zlib compression and a length prefix, and **never calls
`encrypt()`**:

```cpp
case EncryptionGeneration::GEN_2:
case EncryptionGeneration::GEN_3:
{
    m_scratchBuffer.zcompressI();
    // ... length prefix + send; no m_outputCodec.encrypt() anywhere
```

So a GEN_3 *client implementation* must:

- **Sending**: per packet (without its trailing `\n`), advance the LCG once
  (`iterator = iterator*0x8088405 + key`, seed `0x04A80B38`), insert one filler byte at
  `pos = (iterator & 0xFFFF) % (len + 1)` — the modulus is over the **post-insertion**
  length because the server computes the removal offset over the length it *receives*.
  then re-append `\n`, join packets, zlib the bundle, length-prefix. The filler must not
  be `\n` because it would split the server's newline framing. The reference encryptor's
  current filler is `((iterator >> 16) & 0x7F) + 0x20`, which is never `0x0A`; the earlier pin used `)`.
  Either works.
- **Receiving**: plain zlib bundles. No decryption at all.

What a real GEN_3 client does, as reported in squirelworks' client-analysis notes (Windows
2.05 rev 2 and 2.17, static read, checked on the wire in three lab 2.05 sessions with no
mismatches; not verified against the reference):

- The key is a random 7-bit value, sent once in the login line.
- The login line itself goes out clean. Insertion starts with the **second** message,
  which can be in the same first bundle (for example `PLI_LANGUAGE`).
- The inserted byte is `((iterator >> 16) & 0x7F) + 0x20`, not `)`. That is the real
  client's behaviour; the reference encryptor's filler is the same formula at the current
  pin (gs2lib `CEncryption.cpp:126-127`) and was `)` before. The server deletes the byte without looking at it
  (`removeI`, `CEncryption.cpp:58-66`), so any value except `\n` works.
- The insertion position can be 0. In that case the filler byte comes **before the packet
  id**. A decoder must not read the id until it has removed the filler byte.
- GEN_3 uses the same LCG step as GEN_4 and GEN_5, but only once per message.

Source: squirelworks' client-analysis notes, `protocol/codec-and-framing.md` ("Gen 3 (2.05)")
and `protocol/client-versions.md`.

This exact behavior is implemented and live-verified in
`reborn-protocol/reborn_protocol/codec.py` (`Gen3Codec`). Tests probed it against GServer with a
real 1.411 login (`game_tester/version_probe.py`).

### GEN_4, both directions

Symmetric, per gs2lib `CFileQueue.cpp:241-264` (server send) and `IPacketHandler.h:275-283`
(server receive): bundle → **bz2 compress** → partial XOR with the GEN_5 LCG keystream
(iterator seed `0x4A80B38`, the BZ2 limit of 4 iterations = first **16
bytes**, set by `setIterationLimitFromCompressionType` and re-armed per bundle) → `uint16` length prefix. **No compression-type byte**
in either direction. GEN_4 always uses bz2. `Gen4Codec` implements this behavior in
`reborn-protocol/reborn_protocol/codec.py` (probed with real 2.17/2.21 logins).

### XOR limits (GEN_4/GEN_5, shared implementation)

Same LCG-driven 4-byte XOR keystream as GEN_5 (see [Encryption](encryption.md) for the
detailed algorithm). The per-compression-type block limits come from gs2lib `CEncryption.cpp:169-185`
(`setIterationLimitFromCompressionType`, formerly `limitFromType`; the table is `{UNCOMPRESSED, 0x0C}, {ZLIB, 0x04}, {BZ2, 0x04}` at `:171-175`):

| Compression type | Byte value | XOR limit (4-byte blocks) | Bytes encrypted |
|---|---|---|---|
| `EncryptionCompression::UNCOMPRESSED` | `0x02` | 12 | 48 |
| `EncryptionCompression::ZLIB` | `0x04` | 4 | 16 |
| `EncryptionCompression::BZ2` | `0x06` | 4 | 16 |

`ITERATOR_START = {0U, 0U, 0x04A80B38U, 0x4A80B38U, 0x4A80B38U, 0U}` (a `static constexpr std::array`, gs2lib `CEncryption.cpp:24`) —
GEN_3, GEN_4, and GEN_5 all seed the same LCG constant (the leading zero digit on GEN_3's
entry is not numerically significant).

### Production list-server GEN_5 transition

A modern list-server exchange is:

1. Connect with the reference server initially configured for GEN_2
   (`graal-serverlist/server/src/PlayerConnection.cpp:42-43`).
2. Send `PLI_V2ENCRYPTKEYCL` as a GEN_2 frame: plain zlib, no type byte.
3. The server parses the key, eight-byte version string, and client type, then
   switches both directions to GEN_5
   (`graal-serverlist/server/src/PlayerConnection.cpp:312-323`).
4. Send the credential/server-list request as GEN_5. The reference server answers
   in GEN_5 from then on. The recorded production session
   (`pyReborn/tests/fixtures/listserver_session_live.json`, 2026-07-25) shows that the
   closed production list server's first response frames are already GEN_5: each begins
   with type `0x04`. The reference code alone only shows that the open server switches
   after parsing the initialization packet.

The open list server has two sibling initialization packets besides `PLI_V2ENCRYPTKEYCL`
(`graal-serverlist/server/src/PlayerConnection.cpp:23-25`):

| Packet | Layout | Effect |
|---|---|---|
| `PLI_V2VER` (`:286-298`) | `[GUCHAR key][8-byte version]` | GEN_4 both directions, client type `Version2` |
| `PLI_V2SERVERLISTRC` (`:300-310`) | `[GCHAR key][8-byte version]` | GEN_5 both directions, client type `AllServers` |
| `PLI_V2ENCRYPTKEYCL` (`:312-325`) | `[GUCHAR key][8-byte version][client type string to end]` | GEN_5 both directions, `Version3` only for `newmain`, otherwise `AllServers` |

`PLI_V2VER` carries a source comment that nobody knows which client uses it.

Reborn retains a plain-zlib first-response fallback because an implementation
may queue output before processing the initialization packet: at connection
creation the open reference server's output queue and input codec are still
GEN_2. The recorded production session does not use this fallback. Support for
it is interoperability with the open implementation, not evidence that
production sends a GEN_2 first response.

List-server response text uses **cp1252**, whereas game-session text uses
**latin-1**. The distinction is observable for bytes such as `0x92` (a right
single quotation mark in cp1252). This is Reborn's policy, backed only by its own tests.
The reference server treats text as opaque bytes and no list-server decode step was found in
`graal-serverlist` or the reference client, so it is **unverified** against the reference.

The version field is parsed and stored but does not select the returned server
set. The client type selects it. Exactly `newmain` selects `Version3`. Every other value
selects `AllServers` (`graal-serverlist/server/src/PlayerConnection.cpp:315-322`).
`sendServerList` filters by that bucket and suppresses an `offline`-named entry
only outside `AllServers`
(`graal-serverlist/server/src/PlayerConnection.cpp:195-218`);
`AllServers` bypasses the allowed-version mask
(`graal-serverlist/server/src/ServerConnection.cpp:252-257`).

### PLI_SET_ENC_KEY (252) / PLI_BUNDLE (253): declared, unimplemented

Both packet IDs exist in `IEnums.h:163-164` (`PLI_SET_ENC_KEY` — "Set AES / RC4 encryption
key and init vector"; `PLI_BUNDLE` — "Bundled packets contain multiple packets"), suggesting
a planned GEN_6 (AES/RC4) handshake and an explicit multi-packet-bundle wrapper. Neither has
a registered handler in `Player::GeneratePacketHandlers()` or `PlayerClient::
GeneratePacketHandlers()` — both arrays default-fill to `msgPLI_NULL` (or `nullptr`,
bubbling to `Player::msgPLI_NULL`) and never register 252/253. Sending either packet to the
current server logs `"Unknown Player Packet"` and counts against the connection's
`InvalidPackets` disconnect threshold. Treat GEN_6 as unimplemented for interop purposes.

## GEN_6 on the Wire: the 6.11 Client Handshake

The master and beta4 branches do not implement GEN_6. But the Windows 6.113 and Mac 6.111
clients do speak a newer framing, as reported in squirelworks' client-analysis notes
(`protocol/v6-login-token-explained.md`, `protocol/v611-outgoing-cipher.md` and
`protocol/v6113-list-capture.md`: static reads, one capture and offline lab replays). The
per-build facts for those two builds are not verified against the reference. The packet ids
match `PLI_SET_ENC_KEY` (252) and `PLI_BUNDLE` (253), and the same ids exist as
`PLO_SET_ENC_KEY` and `PLO_BUNDLE` (pinned gs2lib `IEnums.h:163-164`, `:319-320`).
The mechanisms below are corroborated by the decompiled reference client
(`Preagonal/FourPlay/quattroplay/src/`, a v6-era mobile engine, not the 6.11 desktop
builds) and the Kotlin headless client (`Preagonal/Preagonal.Client.Headless/`).

### The connector script decides the protocol

The 6.11 desktop builds have no built-in login token (the mobile engine that the decompiled
reference client comes from does embed a compressed connector script,
`TInitStatics.cpp:635`, `TGUIScriptLoader.cpp:31-48`). Before a 6.11 desktop build connects
to a game server, it asks an HTTP connector for `conf.gs`. The reply is a 256-byte RSA-2048
signature over the bare SHA-256 digest of the payload (no `DigestInfo` wrapper), then an
encrypted GS2 script. The client checks the signature and then runs the script as
`StartScript_Connector`. The script opens the game connection and builds the login. In the
reply that was studied (one connector reply, reported in squirelworks' client-analysis
notes), the script does this:

1. `setProtocol("EILLLT")` sets the packet header template.
2. `sendRaw("GNP1905C")` sends the 8-byte token with no header.
3. It sends one framed packet that carries a 16-byte RC4 session key, encrypted with
   `rsa_encrypt` to an RSA-2048 public key in the script.
4. `setEncryptionOut` turns on RC4 for every later byte the client sends.

A different connector reply could choose a different token, template or cipher.

### The `EILLLT` header

Each letter is one header byte:

| Letter | Field |
|---|---|
| `E` | Compression: 0 raw, 1 zlib, 2 bzip2 |
| `I` | Packet counter, one byte, +1 for each packet. Inner and outer packets share it |
| `LLL` | Big-endian length of **header plus body** (6 + body length) |
| `T` | Packet id as a raw byte, **no +32** |

There is no trailing newline.

### The first packets are 252 and 253

A 6.11 stream starts with these bytes:

| Offset | Bytes | Meaning |
|---|---|---|
| 0-7 | `GNP1905C` | Token |
| 8-13 | `01 02 00 01 17 fd` | `E`=1 (zlib), `I`=2, `LLL`=279, `T`=**0xFD (253)** |
| 14-286 | zlib data | Inflates to an inner packet: `E`=0, `I`=1, `LLL`=262, `T`=**0xFC (252)**, 256-byte body |
| 287 on | RC4 ciphertext | Plain RC4, standard key schedule, no IV, headers included |

The 0xFC body is one RSA-2048 block. The best explanation is that it carries the wrapped
session key. That is `PLI_SET_ENC_KEY` ("Set AES / RC4 encryption key and init vector").
Every outer packet the client sends after this is 0xFD, wrapping one or more inner packets.
That is `PLI_BUNDLE` ("Bundled packets contain multiple packets"). So a server for stock
6.11 clients needs the private key that matches the script's public key. Without it, the
server cannot read the client stream.

### What the connector script controls

Because the script builds the login, the 6.11 client's token, header, cipher and **both id
tables** belong to the server's script, not the client. The script gets these methods on the
connection object: `connecttogameserver`, `setprotocol`, `sendraw`, `senddata(id, data)`,
`flush`, `setsslparameters`, `getsslcipher` / `getsslsubject` / `getsslissuer`,
`setencryptionparsekey`, `setencryptionout(type, key, iv)`, `getpassword`, `setloginaccount`,
`requestbasefiles`, `setoutdatahandlers`, `clearindatahandlers`, `setindatahandlers`,
`defaultinhandler(id, data)` and `tclient_setencryptionin(type, key, iv)`. Before `onCreated`
runs, the client sets `scriptip`, `scriptsslcipher`, `scriptsslsubject` and `scriptsslissuer`
so the script can check where it came from; if no connector loads, a built-in
`StartScript_Fail` runs instead. Reported: none of this exists in 6.01 or 6.03: they have no connector,
no RC4 or AES and no script-set id tables. This is from static reads of the Mac 6.11 and
Windows 6.1.1.3 clients in squirelworks' client-analysis notes, `protocol/v6x-clients.md`
and `manual/02-protocol/10-server-defined.md`; reported, not verified against the
reference. The decompiled mobile engine (a v6-era engine, not the 6.11 desktop builds) has
the same script API and tables: `Preagonal/FourPlay/quattroplay/src/TClientProperties.cpp:208-227`,
`:10-21`, `:136-197`, and the event names in `TClient.cpp` (for example `:4199`
`onSendWantWeaponScript`, `:699` `onSendWindowList`).

- **Outgoing table.** `setoutdatahandlers` loads a 256-entry table from the client's internal
  message number to a wire id. A negative entry does not send. `0xFE` raises the matching
  `onSend*` script event instead of sending. Any other value is the packet id.
- **Incoming table.** `setindatahandlers` takes (wire id, handler) pairs. A handler below
  `0x5F` is one of 95 native handlers; `0xFE` passes the packet to the script; `0xFF` ignores
  it; `0xFC` and `0xFD` set the two special ids (the 0xFC key and 0xFD bundle roles described under
  [Server-to-client direction](#server-to-client-direction)). The native
  handlers are also callable from script by name, dozens of `tclient_*` functions (83 in the decompiled mobile engine,
  `Preagonal/FourPlay/quattroplay/src/TClient.cpp:4587-4669`) such as
  `tclient_setplayerprops` and `tclient_setlevelboard`.
- **Slot order is not wire order**, so a server for 6.11 must send the table. Slot 54 and
  the slots above 56 have no event; the notes report that the login and language messages
  are sent by the script itself (not verified against the reference). The named send
  slots, with the event each raises when it holds `0xFE`:

| Slot | Event | Slot | Event | Slot | Event |
| ---: | --- | ---: | --- | ---: | --- |
| 0 | `onSendWantWeaponScript` | 19 | `onSendTakeExtra` | 38 | `onSendLevelWarp` |
| 1 | `onSendWantClassScript` | 20 | `onSendRemoveExtra` | 39 | `onSendLevelWarpModtime` |
| 2 | `onSendWantGaniScript` | 21 | `onSendOpenChest` | 40 | `onSendDownloadFile` |
| 3 | `onSendToAllChat` | 22 | `onSendShot` | 41 | `onSendBoardModify` |
| 4 | `onSendIsPKer` | 23 | `onSendBaddyProperties` | 42 | `onSendBoardModify2` |
| 5 | `onSendCarryThrown` | 24 | `onSendBaddyHurt` | 43 | `onSendPreloadLevel` |
| 6 | `onSendAddHorse` | 25 | `onSendWeaponImage` | 44 | `onSendPlayerProperties` |
| 7 | `onSendDelHorse` | 26 | `onSendRCChat` | 45 | `onSendNPCProperties` |
| 8 | `onSendAddBomb` | 27 | `onSendRequestText` | 46 | `onSendFlag` |
| 9 | `onSendDelBomb` | 28 | `onSendSetText` | 47 | `onSendUnsetFlag` |
| 10 | `onSendServerWarp` | 29 | `onSendFileDeletion` | 48 | `onSendProjectile` |
| 11 | `onSendTriggerAction` | 30 | `onSendFolderDeletion` | 49 | `onSendUpdatePackage` |
| 12 | `onSendFireSpying` | 31 | `onSendFileRename` | 50 | `onSendPrivateMessage` |
| 13 | `onSendExplosion` | 32 | `onSendFilesMove` | 51 | `onSendUploadStart` |
| 14 | `onSendWeaponHit` | 33 | `onSendHaveWindow` | 52 | `onSendSaveFile` |
| 15 | `onSendPlayerHurt` | 34 | `onSendEnterLevel` | 53 | `onSendUploadEnd` |
| 16 | `onSendDeleteNPC` | 35 | `onSendWantImage` | 55 | `onSendPingAnswer` |
| 17 | `onSendDeleteWeapon` | 36 | `onSendImageUpdate` | 56 | `onSendWindowList` |
| 18 | `onSendExtra` | 37 | `onSendImageUpdateCRC` | | |

Slots 6, 7, 23, 24 and 50 (`onSendAddHorse`, `onSendDelHorse`, `onSendBaddyProperties`,
`onSendBaddyHurt`, `onSendPrivateMessage`) are reported only from the 6.11 desktop builds;
the decompiled mobile engine has no event for them. The other 51 named slots match the
mobile engine's event names one for one.

### Server-to-client direction

The capture's first server packet starts `01 02 00 01 21 fd`. The reference clients decode
this direction with the same 6-byte header (`E`, `I`, `LLL` big-endian including the
header, raw `T`), and `E` = 0 raw, 1 zlib, 2 bzip2
(`TGraalConnection.cpp:1121-1141`, bzip2 through `BZ2_bzBuffToBuffDecompress` at
`TCompression.cpp:84`; headless `packet/GPacketHeader.kt:23-32`,
`compress/GCompressionTypeV6.kt:3-6`, `net/GProtocolV6.kt:42-48`):

| `T` | Body |
|---|---|
| 0xFD (`PLO_BUNDLE`) | One or more inner packets back to back, each with its own 6-byte header and its own `E` (`GProtocolV6.kt:68-79`) |
| 0xFC (`PLO_SET_ENC_KEY`) | One RSA block. Decrypted, it is `{GCHAR cipherType}{GCHAR length}{key}{GCHAR length}{iv}`, with type 1 = RC4 and 2 = AES. The cipher applies to every later byte the server sends (`TGraalConnection.cpp:459-514`, `GProtocolV6.kt:81-99`, `:28-40`) |

So the client needs an RSA private key for this direction. The headless client embeds one
(`GProtocolV6.kt:26`). The decompiled client decrypts a private key that the script sets
and RSA-decrypts with it only if one is set (`TGraalConnection.cpp:468-476`). In the
decompiled client the ids 0xFC and 0xFD are not fixed. The script assigns the handler
roles (`TClientProperties.cpp:159-178`). The headless client hard-codes them
(`packet/types/GServerToClientPacketType.kt:7-8`).

### Upstream `feature/newprotocol`

The GServer-v2 branch `feature/newprotocol` (`c3cc0d8`, January 2026) has a partial
implementation. It detects `GNP1905C` as the first 8 bytes
(`Player.cpp` line 582 on `feature/newprotocol`). On a match it switches the
input codec and the file queue to `ENCRYPT_GEN_6`, then sends every weapon as its
`CLVER_4_0211` weapon packets plus a `PLO_NPCWEAPONSCRIPT` with its bytecode
(`Player.cpp:585-596`). It writes packets as `00`, a running counter, a
3-byte length that includes the 6 header bytes, and the raw id
(`Player.cpp:973-997`). It skips the `PLO_RAWDATA` announcements. It does not parse
anything the client sends, and it has no RC4 or RSA step. The same branch answers a
`G3D2204D` (Worlds) login only with
`PLO_SERVERWARP "Offline,Offline,127.0.0.1,14915"` (`Player.cpp` lines 2713-2715 on that branch).

### v7 (Worlds) engine builds

A static read of the v7 native engine plugin (builds 548 to 614 and later) shows the same
two framing modes in one socket object. This is reported in squirelworks' client-analysis
notes (the v7 framing and packet-table note: static read only, no live session). The build
range is not verified against the reference. The decompiled reference client has the same
two modes: the `0xFFFF` length escape (`TGraalConnection.cpp:845-863`) and the script
template with field widths capped at 4 (`:1221-1266`).

- **Mode 0, classic GEN_5**, is the default before a connector script runs. Its receive
  path reads a 2-byte big-endian length. If that length is `0xFFFF`, a further 4-byte
  length follows, so the header is 6 bytes. GEN_5 as documented here has no such escape.
- **Mode 1, script template**, starts when the script calls `setprotocol`. The letters `I`,
  `L`, `T` and `E` set the offset and width (1-4 bytes) of counter, length, id and
  compression fields. The low nibble of `E` selects raw (0), zlib (1) or bzip2 (2). A
  configured "nested" id makes the parser read the body as more framed packets. That is how
  the `PLI_BUNDLE` (253) wrapper above is unpacked.
- **Counter check.** In mode 1 a counter must equal the previous counter + 1, masked to the
  counter width. The check is skipped while the stored previous value is negative. A
  mismatch is an error.
- **Ciphers.** A type byte (`GCHAR`, 1 = RC4, 2 = AES) selects the stream cipher for
  each direction. AES is CBC and pads outbound data with `0xFF` to 16 bytes. RC4 has no IV.
