# Version-Gated Server Behavior

The server does not implement one protocol. It implements several protocols. The server
uses `Player::getVersion()` to select a protocol for each connection. This value is the
resolved `CLVER_*` for that client. This page lists each GServer-v2 branch for a client
version. The live source confirms each branch. The text identifies each version split that
exists only as **commented-out/dead code**. Do not implement a comment that the server does
not run.

**Sources**: `GServer-v2/server/src/object/NPC.cpp`, `Weapon.cpp`, `Server.cpp`,
`player/packets/PlayerClientPackets.cpp`, `player/PlayerClient.cpp`, `player/Player.cpp`,
`level/LevelBoardChange.cpp`, `level/Level.cpp`, `utilities/PropertySerializers.cpp`. Enum
values come from `build/dependencies/fc/gs2lib-src/include/IUtil.h` (`CLVER_*`), and the
full version table lives at [Client Versions & Encryption](versions-encryption.md).

## NPC Movement: PLO_MOVE vs PLO_MOVE2

`server/src/object/NPC.cpp:604-607` (per-player send, `sendMoveQueueToPlayer`) and `:619-626` (level broadcast, `sendMoveQueueToLevel`):

```cpp
if (player->getVersion() < CLVER_2_3)
    player->sendPacket(CString() >> (char)PLO_MOVE >> (int)id << move1);
else
    player->sendPacket(CString() >> (char)PLO_MOVE2 >> (int)id << move2);
```

```cpp
m_server->sendPacketToNearby(CString() >> (char)PLO_MOVE2 >> (int)id << queue.second,
    ..., [](const Player* player) { return player->getVersion() >= CLVER_2_3; });
m_server->sendPacketToNearby(CString() >> (char)PLO_MOVE >> (int)id << queue.first,
    ..., [](const Player* player) { return player->getVersion() < CLVER_2_3; });
```

- Below `CLVER_2_3` (< 2.3): `PLO_MOVE (165)`.
- At/above `CLVER_2_3` (>= 2.3): `PLO_MOVE2 (189)`.

Both packet forms are built whenever an NPC move queue is sent
(`NPC.cpp:595-632`, `getMoveQueuePacketData`), not on a per-tick basis, and each
recipient is selected by the predicate in `sendPacketToNearby`, so a client gets exactly one
form. The server maintains two parallel move-command queues (`queue.first`/`queue.second`)
rather than picking one packet form per NPC.

`IEnums.h` carries a maintainer comment on `PLO_MOVE` (165): `// Unhandled by 6.037. -Codr`.
Know this if you target 6.037 specifically: the server still *sends* PLO_MOVE to
pre-2.3 clients, but the comment suggests 6.037 clients (which are always >= 2.3 and thus
never receive it) do not process it if it somehow arrived.

## Projectiles: PLO_SHOOT vs PLO_SHOOT2

The player-shot form is built in the inbound handlers `server/src/player/packets/PlayerClientPackets.cpp:1384-1389`
(`msgPLI_SHOOT`) and `:1433-1438` (`msgPLI_SHOOT2`), at origin/beta4:

```cpp
const CString oldPacketBuf = CString() >> (char)PLO_SHOOT  >> (short)m_id << newPacket.constructShootV1();
const CString newPacketBuf = CString() >> (char)PLO_SHOOT2 >> (short)m_id << newPacket.constructShootV2();
m_server->sendPacketToNearby(oldPacketBuf, ..., {m_id}, [](const auto pl) { return pl->getVersion() < CLVER_5_07; });
m_server->sendPacketToNearby(newPacketBuf, ..., {m_id}, [](const auto pl) { return pl->getVersion() >= CLVER_5_07; });
```

The shooter (`{m_id}`) is excluded. An NPC-server shot (`Server::sendShootToOneLevel` in `server/src/Server.cpp`, lines 2532-2567 at origin/beta4) uses the
same pair with `(short)0` as the id and excludes `{0}`.

- Below `CLVER_5_07` (< 5.07): `PLO_SHOOT (175)`.
- At/above `CLVER_5_07` (>= 5.07): `PLO_SHOOT2 (191)`.

`IEnums.h` comments: `PLO_SHOOT`: `// Unhandled by 6.037. -Codr`. `PLO_SHOOT2`:
`// Valid message in 5.07 and 6.037. The code it uses is unique. -Codr`. Same pattern as
PLO_MOVE: the server builds both forms for every shot and filters recipients by version, so
each client gets exactly one of them.

## Board Changes: Two Different Code Paths, Only One Is Live

There are **two separate places** where board-change version logic exists, and they disagree.
This is a real trap for anyone reading only one of them.

### Live Broadcast Path: LevelBoardChange sendToPlayersOnLevel (Version Check Is Dead)

Function reference: `LevelBoardChange::sendToPlayersOnLevel()`.

`server/src/level/LevelBoardChange.cpp:52-72`. The `CLVER_4_0211` classic/newmain split is present only as a
**commented-out block**:

```cpp
void LevelBoardChange::sendToPlayersOnLevel() const
{
    // ...
    else
    {
        m_server->sendPacketToOneLevelPart(CString() >> (char)PLO_BOARDMODIFY2 << getPropsForMapClassic(),
            level->convertToMapPosition(m_mapPosition.value(), area.position), level, {});

        /*
        // Classic mode clients don't support board updates in adjacent levels, but still need the map position.
        server->sendPacketToOneLevel(CString() >> (char)PLO_BOARDMODIFY2 << getPropsForMapClassic(),
            level, {}, [](const Player* player) { return player->getVersion() < CLVER_4_0211; });

        // Newmain and up can see nearby level board changes.
        server->sendPacketToNearby(CString() >> (char)PLO_BOARDMODIFY2 << getPropsForMapNewMain(),
            toPixelPosition(this->area.position), level, {}, [](const Player* player) { return player->getVersion() >= CLVER_4_0211; });
        */
    }
}
```

The `// ...` above elides the **non-gmap branch, which sends a different
packet**. The full function is:

```cpp
if (!level->isGmap())
    m_server->sendPacketToOneLevelPart(
        CString() >> (char)PLO_BOARDMODIFY << getPropsForSingleLevel(), {0, 0}, level);
else
{
    // the PLO_BOARDMODIFY2 branch quoted above
}
```

**Current live behavior, by level kind:**

| Level kind | Packet | Payload builder | Delivery |
|---|---|---|---|
| non-gmap | `PLO_BOARDMODIFY` | `getPropsForSingleLevel()` | `sendPacketToOneLevelPart` |
| gmap | `PLO_BOARDMODIFY2` | `getPropsForMapClassic()` | `sendPacketToOneLevelPart`, the cell of the change (`:61`); the 3x3 `sendPacketToNearby` form is in the comment |

Client version does not enter into either branch
(`server/src/level/LevelBoardChange.cpp:56-57`). A client that
implements only `PLO_BOARDMODIFY2` silently drops every timed tile swap —
bridges, switches — on ordinary levels. This matches the `msgPLI_BOARDMODIFY`
split documented in [GServer Behavior](gserver-behavior.md).

`getPropsForMapNewMain()` is also commented out elsewhere in the file
(`LevelBoardChange.cpp:99-106`) and does not exist as compiled code right now. Do not
implement a client-version split here. It is not running in this server.

### Level-Entry Replay Path: SubLevel sendBoardChangesToPlayer (Version Check Is Live)

Function reference: `SubLevel::sendBoardChangesToPlayer()`.

A **different** function, `server/src/level/Level.cpp:483-530`, replays a level's accumulated board-change
history to a player who (re)enters it. This one's version branching is live:

```cpp
int style = 1;
if (player->getVersion() < CLVER_2_1)
    style = 3;
else if (player->getVersion() < CLVER_4_0211)
    style = mapPosition.has_value() ? 1 : 3; // 2;

for (const auto& change : boardChanges)
{
    if (style == 1)
        player->sendPacket(CString() >> (char)PLO_BOARDMODIFY2 << change.getPropsForMapClassic());
    else if (style == 3)
        player->sendPacket(CString() >> (char)PLO_BOARDMODIFY << change.getPropsForSingleLevel());
}
```

- `< CLVER_2_1`: style 3, `PLO_BOARDMODIFY (7)` per change (`getPropsForSingleLevel()`).
- `CLVER_2_1` to `< CLVER_4_0211`: style 1 if the level has a map position (is part of a
  gmap), else style 3.
- `>= CLVER_4_0211` (default `style = 1`): `PLO_BOARDMODIFY2 (186)` per change
  (`getPropsForMapClassic()`).
- Style `2` (a batched, single `PLO_LEVELBOARD (0)` packet carrying all changes) exists in
  the source, but the server never assigns it. See the dead-code note in
  [GServer Behavior Reference](gserver-behavior.md#plo_levelboard-0-is-effectively-dead-code).

`Level::sendBoardChangesToPlayer` (`Level.cpp:1395-1398`) just forwards to the current
sub-level unconditionally. This replay runs for **both gmap and non-gmap levels**, invoked
from `PlayerClient::sendDynamicLevelData` (`server/src/player/PlayerClient.cpp:1581-1586`), where the
`isGmap()` check gates only the *following* horse/baddy sends, not the board-change replay
itself.

## File Transfer

`server/src/player/Player.cpp:622-665`. Three separate version gates:

```cpp
if (fileData.size() > 32000)
    isBigFile = true;

// Clients before 2.14 didn't support large files.
if (isClient() && m_versionId < CLVER_2_14)
{
    if (fileData.size() > 64000)
        return sendFailure("File too large for client version");
    isBigFile = false;
}
```

- **Big-file threshold**: files **> 32000 bytes** use the `PLO_LARGEFILESTART` /
  `PLO_LARGEFILESIZE` / `PLO_FILE`-chunks / `PLO_LARGEFILEEND` sequence (see
  [Packet Structures](packet-structures.md#plo_largefilestart-68---large-file-start)).
- **`< CLVER_2_14`**: no large-file support at all. The server forces `isBigFile` false and
  **rejects files > 64000 bytes outright** (`sendFailure`).
- **`< CLVER_2_1`**: `PLO_FILE (102)` omits the 5-byte `modtime` field: shorter form,
  `[GCHAR name_len][name][data][0x0A]`, vs. the `>= 2.1` form
  `[GINT5 modtime][GCHAR name_len][name][data][0x0A]` (confirmed at
  `Player.cpp:650-657`: the pre-2.1 branch sends `PLO_FILE >> (char)filename.length() << filename`
  with no `(long long)fileModTime`, the >=2.1 branch includes it). The `0x0A` is not
  version-specific. It is the framing newline that gs2lib `CFileQueue.cpp` adds to every raw
  packet when the output generation is 5 or lower (`CFileQueue.cpp:97-99`, `:104-106`),
  so both forms end in it and it is counted inside the `PLO_RAWDATA` length. The only
  difference between the two forms is the 5-byte `modtime`.

> ⚠️ **The pre-2.1 branch does not match what was observed of the 2.05 client.** The server
> side is confirmed: below `CLVER_2_1` the server sends `PLO_FILE` as
> `[id][namelen][name][data]` without the modification time (`server/src/player/Player.cpp:650-653`
> at `origin/beta4`), and it counts the trailing newline inside the `PLO_RAWDATA` length
> (gs2lib `CFileQueue.cpp:98-106`). The client side below is reported in squirelworks'
> client-analysis notes (`protocol/file-205r2-prefix-lf.md`); it was not verified against the
> reference. A static read of the original Windows 2.05 rev 2 client reports that its
> `PLO_FILE` handler behind `PLO_RAWDATA` **always** consumes five metadata bytes, then a
> GCHAR name length, the name, and the content. With N raw bytes, the content is
> N − 7 − name_length. The handler does not drop a final `0x0A` inside the raw count. So a
> newline that the server adds inside the count becomes the last byte of the saved file.
> 2.05 sends the token `GNW03081`. The pinned gs2lib lists that token as `CLVER_2_052`
> (`IUtil.cpp:92`), directly below `CLVER_2_1` in the enum, so it does not resolve to
> `CLVER_UNKNOWN` (only older gs2lib tables lack it). `CLVER_2_052` is still below
> `CLVER_2_1`, so 2.05 gets the shorter form and, as reported, reads the wrong bytes.
> In a local lab, the server was changed to send the prefix and to keep the newline out of
> the count. The unmodified 2.05r2 client then saved three of five test files byte for byte
> (no newline, one newline, binary with a newline). The empty and two-newline cases are
> still open. Clients older than 2.05 were not checked.

### Unknown tokens get the pre-2.1 file layout

Every gate above compares `m_versionId`, and `m_versionId` comes only from the login token's
position in gs2lib's `clientVersions[]` (`getVersionID`, gs2lib `IUtil.cpp:290-300`). A token that the server allows but that is not in
the table resolves to `CLVER_UNKNOWN` (0). That is below `CLVER_2_1`, so the client gets
every pre-2.1 path: no modtime, no large-file packets, and a failure for files over 64000
bytes (`Player.cpp:633-640`, `:650-664` at origin/beta4). The token table and the
allowed-versions rejection are in
[Versions and Encryption](versions-encryption.md#tokens-from-real-clients-205-and-the-tokens-the-table-does-not-list).

In squirelworks' lab (reported, not verified against the reference) the 5.24 and 6.00 beta
builds showed the effect. Their tokens (`G3D15010`, `G3D03048`) are not in the table. These
clients are reported to always read `PLO_FILE` as `[GINT5 modtime][GCHAR name_len][name]`
(not verified against the reference, which holds no such client). The 2.05 case above is the
same misread. Given the short form, it takes the name length and the first four name characters as the
modtime, and the fifth character as the name length. For `sword1.png` it reads `d` (68) as
the length, so the "name" is `1.png` plus 63 bytes of PNG data. The client then reports that
it cannot open that file for writing. When the token is added to the table, the same server
sends the modtime form and the client saves the files normally.

So a server for 5.x and 6.x clients must have every allowed token in its version table. All
5.x and 6.x entries rank above `CLVER_2_14`. The array and the `CLVER_*` enum must stay in
step: an entry added to one and not the other shifts every later version id.

### What 5.x and 6.x clients request at login

The following is reported in squirelworks' client-analysis notes. The packet ids and
layouts are the reference's (`IEnums.h:55,66,78`); the order and the builds are not
verified against the reference.

- 5.00r7 to 6.03r7 open with `basepackage.gupd`. The client sends it as
  `PLI_VERIFYWANTSEND (47)` (`GINT5 crc32` + name) when it has a cached copy for that
  server, and as `PLI_WANTFILE (23)` when it does not. The cache is per server name: a
  5.00r7 client sent 47 on the `Login` server and 23 on the next server after the warp.
  A server that wants to serve the update package must answer 47 for a `.gupd` name by
  sending the file. beta4 skips the checksum comparison for `.gupd`
  (`PlayerClientPackets.cpp:1518-1520`), so it never sends `PLO_FILEUPTODATE` for it.
- Then `PLI_UPDATEFILE (34)` for cached images and animations, for example `idle.gani`,
  `sprites.png`, `body.png`, `head0.png` and `shield1.png`.
- Then `PLI_WANTFILE (23)` for the fonts (`arial.ttf`, `arialbd.ttf`) and for
  `tiledefs<server>.txt`.

A 5.00r7 client, with its token added to the server's table (reported; the stock table has
no 5.00 token, the lowest 5.x entry is `G3D22067`, `IUtil.cpp:119`), is reported to have
saved a 541,248-byte file byte for byte. The server sends it as `PLO_LARGEFILESTART (68)`,
`PLO_LARGEFILESIZE (84)`, `PLO_FILE (102)` chunks of up to 32000 bytes (each with modtime
and name) and `PLO_LARGEFILEEND (69)` (`Player.cpp:636-663`).

Source: squirelworks' client-analysis notes, `protocol/file-transfer.md` (lab captures for
5.00r7, 5.24r4, 5.30r3 and 6.03r7); reported, not verified against the reference.

## PLPROP_COLORS Width: Two Independent Switches

There are **two separate mechanisms** here, easy to conflate into one:

1. **Wire byte count**: `PropertyColors::getColorCount()`
   (`server/include/utilities/PropertySerializers.h:795-798`):
   ```cpp
   static int getColorCount() noexcept
   {
       return isNewWorldMode() ? 8 : 5;
   }
   ```
   This drives the actual `serialize()`/`deserialize()` loop count: **5 bytes classic, 8
   bytes new-world**. `Server::isNewWorldMode()` (`server/include/Server.h:581-584`, true when the server mode is
   `NEWWORLD`) gates it, **a server-wide mode
   flag**, not a per-connection client-version check. Every player on a given server
   instance sees the same width. The server does not negotiate it per client.

2. **Value range clamp**: `PropertyColors::getMaxColorValue()` (`PropertySerializers.h:
   798-804`), a *different* setting:
   ```cpp
   size_t colorCount = CLASSICCOLORS_COUNT;
   if (isModernGeneration() && exBodyColorsEnabled())
       colorCount += HTMLCOLORS_COUNT;
   ```
   `enableexbodycolors` (`server/include/Server.h:171`, default `false`, `SettingCache<bool> enableExBodyColors`) controls
   how many distinct color *values* are legal, not how many *bytes* are on the wire.

Do not gate wire-format parsing on `enableexbodycolors`. Gate it on the server's new-world
mode instead. This mode is server-wide and is not encoded in the client
handshake, so a client cannot derive the five-versus-eight-byte width from its
own version. It needs server configuration, an out-of-band session profile, or
a cautious parser policy. See [Packet Structures](packet-structures.md) for the
property stream rather than treating the handshake as a width discriminator.

**One reported client-side exception: the NewWorld beta.** The reference table lists the
NewWorld token `G2N15041` as `CLVER_NW_2_02` ([Versions and Encryption](versions-encryption.md)).
The build notes in squirelworks' client-reproduction repository (the NewWorld beta 2 folder's
README, a real exe run in a Wine lab on 2026-11-04; class: token and props seen on the wire,
not verified against the reference) say that this client itself sends **eight** colour bytes
(prop 13), not five. Its login then carries props 0, 11, 13, 18, 31 and 33, followed by prop 10
as a gani name instead of the bow form, and it reads its own props 0 to 45. The author notes
that the older version notes said seven colour bytes and that the capture shows eight. The
client has no built-in sword, bow or bombs, and it uses the list type `newworld` on port
14922. This does not change the rule above for the reference: the width the reference
writes still follows the server's mode. It does show that an eight-byte client exists, so a
server that admits `G2N15041` has to run in the new-world mode for the widths to agree.

## Sword and Shield Bias Forms Are Server-Generation Gates

Sword and shield properties have a compact preset form and a biased custom-image
form. Sword custom form stores `power + 30`. Shield custom form stores
`power + 10`, followed by a GUCHAR image length and image bytes
(`server/src/utilities/PropertySerializers.cpp:96-204`).

For the compact preset form, the server synthesizes default filenames according
to its generation (`Limits::defaultImageExtension()`, `PropertySerializers.cpp:677-681`):
only the `CLASSIC` generation uses `swordN.gif`/`shieldN.gif`. The `NEWMAIN` and `MODERN`
generations both use `swordN.png`/`shieldN.png`. A custom image with no extension also
gets `.gif` appended on `CLASSIC` servers only (`:135-139`, `:199-203`). A 1.41 client may omit
the shield image after the biased power byte, and the server tolerates that (`:192-193`). Like `COLORS`, this is server behavior,
not a value derivable solely from the connecting client's version. The property id 10
(`GANI`, `BOWIMAGE` in pre-2.x) is gated the same way: a `CLASSIC` server reads it as a bow image
(preset byte `< 10`, otherwise a custom image of length `preset - 10` with `.gif` appended
when it has no extension), and every other generation reads a GCHAR-length gani name
(`PropertySerializers.cpp:243-266`). Detailed
property layouts belong in [Packet Structures](packet-structures.md).

## Login-Time Gates in `sendLogin`

`PlayerClient::sendLogin()`, `server/src/player/PlayerClient.cpp:452-554`.

**(a) Proactive bigmap push** for `CLVER_2_31` or `CLVER_1_411` (`:485-492`):
```cpp
if (m_versionId == CLVER_2_31 || m_versionId == CLVER_1_411)
{
    for (const auto& map : m_server->getMapList())
    {
        if (map->isBigMap())
            msgPLI_WANTFILE(CString() << map->getMapName());
```
These two versions get every bigmap file pushed at login time, rather than requesting them
lazily like other clients.

**(b) Removed.** Earlier GServer-v2 versions granted a synthetic `-gr_zlib_fix` weapon to
`CLVER_2_21` through `CLVER_2_31` clients. Upstream removed it (commit 240e60ac), and
`origin/beta4` has no such grant.

**(c) `>= CLVER_2_1` gates** four separate feature packets (`:495`, `:505`, `:515`, `:530`):
```cpp
if (m_versionId >= CLVER_2_1) { /* ... PLO_BIGMAP ... */ }
if (m_versionId >= CLVER_2_1) { /* ... PLO_MINIMAP ... */ }
if (m_versionId >= CLVER_2_1) sendPacket(CString() >> (char)PLO_RPGWINDOW ...);
if (m_versionId >= CLVER_2_1) { /* ... PLO_STATUSLIST ... */ }
```
Clients below 2.1 never receive `PLO_BIGMAP`, `PLO_MINIMAP`, `PLO_RPGWINDOW`, or
`PLO_STATUSLIST` at login.

**(d) Dead: `PLO_LISTPROCESSES` for `< CLVER_6_015`** (`:540-544`). Genuinely commented out:
```cpp
// Ask for processes. This causes windows v6 clients to crash
/*
if (m_versionId < CLVER_6_015)
    sendPacket(CString() >> (char)PLO_LISTPROCESSES);
*/
```
No client, of any version, currently receives `PLO_LISTPROCESSES` from `sendLogin`. The
comment explains *why* the server no longer sends it (a crash in Windows v6 clients), which is useful
context if you are ever tempted to re-enable process-list polling.

### The real Windows 6.03r7 client at login (reported)

**Reported, not verified against the reference.** Squirelworks' lab notes
(`live-runs/real-win10-2026-11-18/README.md`) ran real, unchanged Windows clients on a
Windows 10 VM against a lab server (real client, real Windows; the server was not the
reference). For the packed 6.03r7 exe they report two behaviours that bear on the login burst:

- **`PLO_LISTPROCESSES (182)` at the end of the burst crashes it.** The client exited with an
  access violation in a system library about 13 seconds after login, before it opened its
  window, on every run and on any port. Without 182 it played normally. Earlier runs of a
  dumped copy of the same exe under Wine did not crash, so only real Windows shows it. This is
  the behaviour the reference's commented-out block above guards against
  (`server/src/player/PlayerClient.cpp:547-551` at origin/beta4, "This causes windows v6 clients
  to crash"). The comment there names `CLVER_6_015` as the bound; the notes tested 6.03r7 only.
  A server must not send 182 to a 6.x Windows client.
- **A "Connecting to <server>..." box stays over the level until both `PLO_ONLINEMODE (168)` and
  `PLO_SERVERLISTCONNECTED (190)` have arrived.** With both in the burst the box closes as soon
  as the level is in. On the login-server port the text reads "Connecting to the login server...".
  The reference sends 168 at the end of its login work (`Player.cpp:775` at origin/beta4), but
  sends 190 only when the server is connected to the list server
  (`PlayerClient.cpp:496-498` at origin/beta4, `getServerList().getConnected()`). Taken
  together, a reference server that is not connected to a list server would, by the notes,
  leave a 6.03r7 client on the box until the link comes up (`ServerList.cpp:480-492` then sends
  190 to the logged-in players). That consequence is an inference from the two sources, not
  something either run observed.

The same notes also report, for 5.x and 6.x clients: after `WANTFILE` for `basepackage.gupd`
on the login server, the client checks it on the game port with `PLI_VERIFYWANTSEND (47)`
(a GINT5 CRC-32, then the name), and it asks the login server for its first files (the
tileset, icons and player art) within about 0.4 seconds of the burst. Both are lab
observations against a non-reference server.

### Login order for the player-list status

A game client of version 2.1 or later receives, in this order and before its own login props,
`PLO_STAFFGUILDS`, then `PLO_STATUSLIST` (`PlayerClient.cpp:536-546`). Its own `PLO_PLAYERPROPS`
follow in stage 1 (`:556-559`), and the exchange with the other players follows in stage 4
(`:627`, `Player.cpp:797-844`). A client below 2.1 never gets `PLO_STATUSLIST`. Player prop 53
is not in the client's own login props. The props of the other players that stage 4 sends do
carry it (`PlayerProps.h:144`, `:163`).

An RC gets `PLO_STAFFGUILDS`, `PLO_STATUSLIST`, `PLO_RC_MAXUPLOADFILESIZE`, and then the
exchange. There is no version gate (`PlayerRC.cpp:257-274`). See
[RC & NC Protocols](rc-nc-protocols.md#rc-login-sequence-server--client-in-order).

## GS2 Bytecode Delivery Rule

`server/src/object/Weapon.cpp:173-224`, split across two functions, plus the class equivalent
in `server/src/scripting/ScriptClass.cpp:72-98`. The rule changed upstream in commit
410102ec: the old single "bytecode empty or not" test is gone, and the branches now depend on
the client version as well as the server generation. Two later changes touch it: the
regression fix `4182ea83` (classic servers deliver weapon scripts again) and `ef42ebc7`
(v4 classes, below).

**`registerWeaponWithPlayer()`** (`:165-202`) builds `PLO_NPCWEAPONADD` with the `IMAGE` prop
and then takes one of three paths (a default weapon sends only `PLO_DEFAULTWEAPON`, `:167-171`):

```cpp
// Classic weapons.
if (m_script.getClientSideByteCode().empty() && player->getVersion() <= CLVER_5_07)
{
    const std::string script = getClientSideScript();
    weaponPacket >> (char)NPCProp::SCRIPT >> (short)script.length() << script;
    player->sendPacket(weaponPacket);
}
// If we have bytecode, send the weapon headers.
else if (m_server->Generation == ServerGeneration::MODERN)
{
    if (const auto classes = getJoinedClassesList(); !classes.empty())
        weaponPacket >> (char)NPCProp::CLASS >> (short)classes.length() << classes;

    // Send the weapon.
    player->sendPacket(weaponPacket);

    // Tell the client the load the script.
    if (!m_headerWithCRC.empty())
    {
        if (player->getVersion() >= CLVER_5_07)
            player->sendPacket(CString() >> (char)PLO_LOADSCRIPT << m_headerWithCRC);
        else if (player->getVersion() >= CLVER_4_042)
            player->sendPacket(CString() >> (char)PLO_WEAPONHASH >> (long long)m_plainChecksum << name);
        else sendByteCodeToPlayer(player);
    }
}
```

- **No client bytecode and client `<= CLVER_5_07`** (`:177-182`): `PLO_NPCWEAPONADD` carries the
  `SCRIPT` prop with the GS1 source inline. This holds on any server generation, and it is
  how a classic or newmain server delivers a weapon's clientside script. The text is
  `getClientSideScript()`: the weapon's own clientside source, then the clientside source of
  each joined class after a `0xA7` byte (`:319-334`).
- **Otherwise, on a `MODERN` server** (`:184`): `PLO_NPCWEAPONADD` carries a `CLASS` prop
  (the joined class list) only when that list is non-empty (`:186-187`), and is sent without a
  `SCRIPT` prop. Then, if `m_headerWithCRC` is non-empty (`:193`), the client is told to load
  the script: clients `>= CLVER_5_07` get `PLO_LOADSCRIPT (197)` carrying `m_headerWithCRC`
  (`:195-196`), clients from `CLVER_4_042` up to 5.07 get `PLO_WEAPONHASH (193)` as
  `[GINT5 checksum][weapon name]` (`:197-198`), and older ones get the bytecode directly
  (`:199`). For the 193 path the bytecode arrives later, when the client asks for it (below).
- **Everything else sends nothing**: a non-`MODERN` server with a client above 5.07, or a
  non-`MODERN` server with a bytecode-backed weapon, matches neither branch, so no
  `PLO_NPCWEAPONADD` is sent at all.

**`sendByteCodeToPlayer()`** (`:204-216`) is a **separate function**. Besides the `:199` call
above, its caller is the `PLI_UPDATEWEAPON` handler
(`server/src/player/packets/PlayerClientPackets.cpp:1576-1584`), so a 4.042 to 5.07 client has
to ask for the payload after the announcement. It sends the compiled payload in a raw packet,
again by client version:

```cpp
if (player->getVersion() >= CLVER_5_07)
    player->sendRawPacket(CString() >> (char)PLO_HEADEREDBYTECODE >> (short)m_header.length() << m_header << bytecodeView);
else player->sendRawPacket(CString() >> (char)PLO_WEAPONBYTECODE >> (char)name.length() << name << bytecodeView);
```

- **`>= CLVER_5_07`**: `PLO_HEADEREDBYTECODE (140)`, `[GSHORT header_len][header CSV][bytecode]`.
  gs2lib named this id `PLO_WEAPONBYTECODE2` before the 2026-11 enum update.
- **`< CLVER_5_07`**: `PLO_WEAPONBYTECODE (132)`, `[GCHAR name_len][weapon name][bytecode]`.

So the sequence for a `MODERN` server with bytecode is `PLO_NPCWEAPONADD` (`CLASS` prop) →
`PLO_LOADSCRIPT` (>= 5.07), or `PLO_WEAPONHASH` (4.042 to 5.07) → client `PLI_UPDATEWEAPON` →
`PLO_WEAPONBYTECODE`, or the bytecode directly below 4.042. The GS1 `SCRIPT` prop is never sent
for a bytecode-backed weapon. (The old name of the request is `PLI_UPDATESCRIPT`; id 158 and
layout are unchanged.)

**Classes** use the same version split, but the `PLO_WEAPONHASH` step is gone. Upstream
`ef42ebc7` changed `ScriptClass::registerWithPlayer` (`ScriptClass.cpp:72-84`): a client from
5.07 gets `PLO_LOADSCRIPT` with the header (`:80-81`), and every older client gets the
bytecode directly (`:82`); before, 4.042 to 5.07 clients got `PLO_WEAPONHASH` with the class
name. The bytecode goes through `ScriptClass::sendByteCodeToPlayer` (`:86-98`):
`>= CLVER_5_07` gets `PLO_HEADEREDBYTECODE (140)` as `[GSHORT header_len][header][bytecode]`
(`:94-95`), older clients get `PLO_CLASSBYTECODE (133)` as `[GCHAR name_len][class name][bytecode]`
(`:96`, the "v4" form). So a v4 or v5.0x client receives class bytecode without asking. The
`PLI_UPDATECLASS` answer for a class the server does not have is described under the request
packets below.

### Bytecode packet family

The first five packets below are covered by our own pyReborn parsers and fixtures
(`game_tester --tier5`), which is a cross-check and not the reference. The version-dependent
variants (`PLO_WEAPONBYTECODE`, `PLO_CLASSBYTECODE`, `PLO_WEAPONHASH`) are listed after the
table. Full byte layouts live in
[Packet Structures](packet-structures.md#plo_npcbytecode-131---npc-bytecode). Summary:

| Packet | ID | Direction | Payload |
|---|---|---|---|
| `PLO_NPCBYTECODE` | 131 | Server → Client | `[GINT3 npc_id][bytecode]`, streamed inside `PLO_RAWDATA`, sent right after `PLO_NPCPROPS` only when the server `Generation == MODERN` and the NPC has client bytecode, with no client-version test (`server/src/level/Level.cpp:1492-1497`; changed by upstream commit 410102ec) |
| `PLO_GANIBYTECODE` | 134 | Server → Client | `[GCHAR name_len][gani_name][bytecode]`, name has no `.gani` suffix (`server/src/animation/GameAni.cpp:161-175` `GameAni::sendByteCodeToPlayer`), wrapped in `PLO_RAWDATA`. gs2lib named it `PLO_GANISCRIPT` before the 2026-11 enum update. |
| `PLO_HEADEREDBYTECODE` | 140 | Server → Client | `[GSHORT header_len][header CSV][bytecode]`, sent raw, for weapons (`Weapon.cpp:212-224` `sendByteCodeToPlayer`) and for classes (`ScriptClass.cpp:86-98`), clients `>= CLVER_5_07` only; also a header-only form for an unknown class (`PlayerClientPackets.cpp:1608-1618`). Named `PLO_WEAPONBYTECODE2` before the 2026-11 enum update. |
| `PLO_LOADGANI` | 195 | Server → Client | `[GCHAR name_len][gani_name][stringlist]`, stringlist e.g. `"SETBACKTO idle"` (`PlayerClientPackets.cpp:1572`); for a default or unknown gani the packet is sent with the name only, no stringlist (`:1551-1564`) |
| `PLO_LOADSCRIPT` | 197 | Server → Client | The header CSV only, no bytecode, as the weapon announcement (`Weapon.cpp:203-204`) and as the class announcement (`ScriptClass.cpp:80-81`); see the packet-structures entry |

Three more packets exist for clients below 5.07 (ids from the pinned gs2lib `IEnums.h`):
`PLO_WEAPONBYTECODE (132)` = `[GCHAR name_len][weapon name][bytecode]` (`Weapon.cpp:222`),
`PLO_CLASSBYTECODE (133)` = `[GCHAR name_len][class name][bytecode]` (`ScriptClass.cpp:96`,
`PlayerClientPackets.cpp:1622`), and `PLO_WEAPONHASH (193)` = `[GINT5 checksum][weapon name]`
(`Weapon.cpp:206`), which prompts the client to send `PLI_UPDATEWEAPON` if its copy differs.

The client-side **request** packets: `PLI_UPDATEWEAPON (158)` = `{weapon_name}` (raw, to
end). `PLI_UPDATEGANI (157)` = `{GINT5 crc32}{gani_name}`. `PLI_UPDATECLASS (161)` =
`{GINT5 crc32}{class_name}`. Handlers are at `PlayerClientPackets.cpp:1543-1627`
(`msgPLI_UPDATEGANI/UPDATEWEAPON/UPDATECLASS`). The reply rules, by request:

- `UPDATEGANI` lower-cases the name and adds `.gani` (`:1537-1538`). A default gani
  (`DefaultGanis`, `PlayerClient.h:44`) and a gani the server does not have both get a bare
  `PLO_LOADGANI [GCHAR len][gani]` with no list (`:1541-1554`); an unknown gani used to get no
  reply. A gani the server has gets `PLO_GANIBYTECODE` when the client's CRC32 differs
  (`:1556-1559`), then `PLO_LOADGANI` with the `"SETBACKTO <x>"` list (`:1561-1562`), even
  when the CRC matches. As read, the bytecode step cannot fire: `GameAni::setScript` stores
  its compile result in `m_client_script`, while `GameAni::sendByteCodeToPlayer` and
  `hasChecksum` use `m_script` and two checksums that nothing sets
  (`server/src/animation/GameAni.cpp:154-175`, `server/include/animation/GameAni.h:78-92`).
  Not run.
- `UPDATEWEAPON` sends the weapon's bytecode through `Weapon::sendByteCodeToPlayer`, or
  nothing for an unknown weapon or one with no bytecode (`:1566-1574`).
- `UPDATECLASS` does nothing when there is no NPC server (`:1574-1575`). For a class the server
  has: a matching CRC calls `registerWithPlayer`, which sends the 5.07 header
  (`PLO_LOADSCRIPT`) or, for older clients, the bytecode (`:1588-1592`); a differing CRC sends
  the bytecode (`:1594`). For a class the server does not have, clients `>= CLVER_5_07` get an
  empty `PLO_HEADEREDBYTECODE` carrying only a class header whose save-to-disk field is `0`
  (`:1598-1607`; an older code comment said it should technically be `PLO_LOADSCRIPT`), and older clients get `PLO_CLASSBYTECODE` with just
  the class name (`:1612`).

The Python client parses, stores, and executes this bytecode. See
[GS2 bytecode and client runtime](../implementation/gs2-engine.md) for the
container, VM semantics, host integration, and coverage reporting.
