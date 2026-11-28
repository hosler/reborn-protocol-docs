# Level File Formats

This page describes the level files a server reads from disk: the binary families
`GR-V1.00` to `GR-V1.05` and `Z3-V1.02` to `Z3-V1.04`, the text family `GLEVNW01`, and the
other eight-byte magics that appear next to them. It is the on-disk side of the level
data that [`PLO_BOARDPACKET`](packet-structures.md#plo_boardpacket-101---full-board-8192-bytes) and the other level packets put on
the wire. The first-hand source is the reference loader. The notes from squirelworks
(client reads, lab runs and sample files) come second and are marked as reported.

**Sources**: GServer-v2 `origin/beta4`, `server/src/loader/LevelLoader.cpp` (dispatch
`:249-281`, header comment `:38-119`), `server/include/filesystem/File.h` and
`server/src/filesystem/File.cpp`. Reported material comes from squirelworks' client-analysis
notes: `formats/level-binary.md`, `formats/level-binary-client.md`, `formats/gr-v105-500r7.md`,
`formats/gr-v105-empty-tiles-2026-11-16.md`, `formats/gr-v105-fuzz-2026-11-19.md`,
`formats/gwebl001-cache.md` and `formats/windows-603-weapon-cache.md`. Those notes are static
reads of original clients, lab runs and sample files; none of it is verified against the
reference, and the original clients are not available to the reference. Where a note and the
reference code disagree, both sides are given.

## How the reference picks a loader

`LevelLoader::loadStaticDataInto` (`LevelLoader.cpp:249-281` at origin/beta4) opens the file
and reads the first **8 characters** as the magic. A file shorter than 8 bytes fails. Then:

| Magic | Loader | Section |
|---|---|---|
| `GLEVNW01` | `loadNW` (`:762-952`) | [Text levels](#text-levels-glevnw01) |
| starts with `GR-` | the `GR-` loader (`:431-485`) | [GR-V1 files](#gr-v1-files) |
| starts with `Z3-` | `loadZelda` (`:405-429`) | [Z3-V1 files](#z3-v1-files) |

The three tests are independent `if` statements, and the function returns success once the
file has opened and an 8-byte magic was read. A magic that none of them accepts therefore
gives an **empty level, not an error**. So does a `GR-` or `Z3-` magic with an unknown
version: the `GR-` and `Z3-` loaders return `false` for it, and the caller ignores that
result. The reference dispatches on the magic only; the file extension plays no part. The
notes say the same for the original clients and add that real archives hold both families
under both of the old extensions, so a reader must not trust the extension (reported;
`formats/level-binary.md`, checked against 139 sample files by the author).

The header comment of the loader (`:38-119`) lists the versions and their features. It calls
`GR-V1.00` "Alpha 1 online?", `GR-V1.01` "Alpha 2", `GR-V1.02` "Alpha 5" and `GR-V1.03`
"Alpha 7", and notes `Z3-V1.02` to `Z3-V1.04` as Zelda Online and Alpha 1. Those names are
the maintainers' guesses and are not used below.

## Versions at a glance

"Reference" is what the `Z3-` and `GR-` loaders do. The reference only reads these formats.

| Magic | Tile code width | Layers | Sections after the board (reference) |
|---|---:|---:|---|
| `Z3-V1.02` | 11 bits | 1 | links, baddies without verses, signs |
| `Z3-V1.03` | 12 bits | 1 | links, baddies without verses, signs |
| `Z3-V1.04` | 12 bits | 1 | links, baddies with verses, signs |
| `GR-V1.00` | 12 bits | 1 | links, baddies, NPCs, signs |
| `GR-V1.01` | 12 bits | 1 | links, baddies, NPCs, chests, signs |
| `GR-V1.02` | 13 bits | 1 | links, baddies, NPCs, chests, signs |
| `GR-V1.03` | 13 bits | 1 | links, baddies, NPCs, chests, signs |
| `GR-V1.04` | 13 bits | 1 | as 1.03; a `HEIGHTS` block is **not read** by the code (see [Heights](#heights)) |
| `GR-V1.05` | 13 bits | count byte in the file | as 1.03, then an optional `HEIGHTS` block |

The reference chooses the width with `version > 1 ? 13 : 12` for `GR-` files
(`LevelLoader.cpp:458`) and `version == 2 ? 11 : 12` for `Z3-` files (`:417`). The
GR-V1.05 layer count is one byte (`:451-455`).

## File layout

Every binary version has the same order of sections. Each text section runs to the end of its
last line, lines end at LF and a trailing CR is dropped (`File::readLine`, `File.cpp:309-323`):

```
char[8]      magic
[GR-V1.05]   byte: layer count - 32           (one byte; read by readPackedIntegral<1>)
bit stream   tile board, once per layer       (see below)
text lines   links, up to a line "#" or an empty line
records      baddies: 3 raw bytes each, until the three bytes FF FF FF, then one line
text lines   NPCs   (GR- only), up to "#", an empty line or a line shorter than 2 bytes
text lines   chests (GR-V1.01 and later), up to "#", an empty line or a line shorter than 4 bytes
text lines   signs, up to an empty line, a line shorter than 2 bytes, or the end of the file
text block   HEIGHTS ... HEIGHTSEND   (GR-V1.05 in the reference)
```

(`GR-` loader `:431-485`, `Z3-` loader `:405-429`.) A `Z3-` file has no NPC and no chest
section.

## Tile board

Each layer is a 64 by 64 board of 4096 tile codes, stored row by row (`index = x + 64 * y`).
The loader reads one layer after the other and stops early if the file ends
(`loadBinaryTiles`, `LevelLoader.cpp:487-600`).

**Bit packing.** Codes are `bits` wide (11, 12 or 13). The reader appends file bytes to a
little-endian bit buffer, one byte at a time, until it holds at least `bits` bits, then takes
the low `bits` bits as the next code (`:515-523`). The last byte read may hold unused high bits.
The next section starts at the byte after it.

**Control codes.** The top bit of the code (`0x400` at 11 bits, `0x800` at 12, `0x1000` at 13)
marks a control code (`:511,528`). Otherwise the code is a tile id, so a 13-bit stream can
address ids 0 to 4095 and a 12-bit stream ids 0 to 2047. A control code sets two things:

- the repeat count, `code & 0xFF` (`:535`);
- the **double** flag, when `code & 0x100` is set (`:532`).

The next tile code is then used as follows (`:540-597`):

- count 1 (the default): write the tile once;
- single run: write the tile `count` times, then reset the count to 1;
- double run: read two tile codes `A` and `B`, write `A B` `count` times, then reset the count
  and the flag. `{double 4} 5 6` gives `5 6 5 6 5 6 5 6`.

Worked example for a 13-bit board: the codes `0x1004` (control, count 4) and `5` pack, low
bits first, into the bytes `04 B0 00 00`. The reader takes `04 B0` as 16 bits, extracts
`0x1004`, keeps the 3 spare bits, reads two more bytes and extracts `5`, and writes four
tiles of value 5.

**Empty cells on upper layers.** On a layer above 0, a decoded tile id of `0xFFF` (4095) is
stored in memory as `0xFFFF` (`:542-544`, `:566-571`, `:590-592`), the value the reference uses
for "no tile on this layer". Layer 0 keeps 4095 as an ordinary tile. A server that sends
a layer to a client should send `0xFFFF` for an empty upper cell. Squirelworks' lab notes
(`formats/gr-v105-fuzz-2026-11-19.md`; injected [`PLO_BOARDLAYER (107)`](packet-structures.md)
packets on real 4.20r8, 5.12, 5.24r4 and 6.03r7 clients; not verified by us) report that the
clients draw a wire value of 4095 as tileset cell 4095 and `0xFFFF` as empty, which is why that
conversion matters. The notes also report that the stock 5.00r7 writer saves
empty upper cells as 4095 (masked to 12 bits) and that a fresh in-memory upper layer
starts at all ones (static read; `formats/gr-v105-empty-tiles-2026-11-16.md`).

## GR-V1 files

- `GR-V1.00` and `GR-V1.01` use 12-bit codes. `GR-V1.02` to `GR-V1.05` use 13-bit codes
  (`:458`). The reported notes say the same and add that 12-bit files cannot address tiles
  from 2048 up, which is why the width grew (the second half is the author's inference).
- `GR-V1.01` adds the chest section (`:470-473`).
- `GR-V1.05` starts with one byte holding the layer count plus 32, then one 13-bit board per
  layer with **no padding** between them (`:451-458`). Squirelworks' notes report this
  from static reads of the 5.00r7 engine (the first build with the magic; absent from 4.20r8)
  and a lab run of its web-level cache writer; they also report the rule the 5.00r7
  writer uses to pick a magic: more than 1 live layer gives `GR-V1.05` with the count clamped
  to 223, else a height map gives `GR-V1.04`, else `GR-V1.03`
  (`formats/gr-v105-500r7.md`, `formats/gr-v105-500r7-cache-lab.md`; static read and lab, not
  verified against the reference). The reference reader does not clamp the count.

## Z3-V1 files

`Z3-V1.02`, `Z3-V1.03` and `Z3-V1.04` have a board, links, baddies and signs, and no NPC or
chest section (`:405-429`). The loader reads verses for baddies only in `Z3-V1.04` (`:423`).

The notes report two further points about these files (`formats/level-binary.md`; from the
original clients and 139 sample files):

- In `Z3-V1.02` and `Z3-V1.03` each baddy is a 4-byte record whose last byte is always LF. The
  reference reads 3 bytes per baddy and, for these two versions, does not consume that LF
  (`loadBinaryBaddies(..., loadVerses = version > 3)`, `:637-666`). It would then take the
  LF as the next record's `x`. By the notes' description a `Z3-V1.02` or `Z3-V1.03` file with
  baddies would therefore decode wrongly in the reference. This page has not tested it.
- A `Z3-V1.03` link line is reported to write its numbers with decimals
  (`31.0 42.0 2.0 1.0 43.5 41.0`), and a negative arrival coordinate is reported to mean "keep the
  player's own coordinate". What the reference's link reader makes of the decimals was not
  tested.

## Records

**Links** (`loadBinaryLinks`, `:602-635`). One text line per link: `level x y w h newx newy`.
The reader splits on single spaces, treats the last 6 tokens as `x y w h destX destY`, and joins
every earlier token with spaces as the destination level name (so a name with spaces works, a
name with two spaces in a row does not; a code comment marks this as a known bug). A line with
fewer than 7 tokens is skipped. A link to a level that is not in the server's level folder is
**dropped**. `destX` and `destY` stay as text, so the arrival forms `playerx` and `playery`
(optionally followed by a signed number) pass through. See
[Level Link Implementation](level-link-implementation.md).

**Baddies** (`loadBinaryBaddies`, `:637-666`). Each record is 3 raw bytes `x y type`, read as
signed bytes, in **whole tiles** (the loader converts with half-tile precision, so the value is
doubled and then scaled to pixels). A record with all three bytes `0xFF` ends the list, and the
rest of that line is discarded. Where verses are read, the rest of each record's line is split
on a backslash, and up to 3 parts are kept as the sight, hurt and attack verses. The reference
numbers baddies from 1 in file order. For a level that is not a gmap it keeps at most 50 of
them when it attaches them to the level (`:318`).

**NPCs** (`loadBinaryNPCs`, `:668-692`). One line each: `x`, `y` (each a byte with 32 added, in
whole tiles), then the image name, a `#`, then the script with the byte `0xA7` standing for
a newline. An empty image gives a script-only NPC. A line of `#`, an empty line or a line
shorter than 2 bytes ends the section.

**Chests** (`loadBinaryChests`, `:694-709`). One line each of at least 4 bytes: `x`, `y`, item
and sign index, each with 32 added. A line shorter than 4 bytes, `#` or an empty line ends the
section.

**Signs** (`loadBinarySigns`, `:711-725`). One line each: `x`, `y` (32 added) and the text, which
is marked as encoded (sign alphabet). The section runs to an empty line, a line under 2 bytes,
or the end of the file.

### Heights

The `HEIGHTS` block holds 81 comma-separated decimals (the notes say 9 lines of 9) between a
`HEIGHTS` line and a `HEIGHTSEND` line. The reader keeps them only if it finds exactly 81, and
otherwise logs a warning (when `warnoninvalidlevelsections` is on) and clears them
(`loadBinaryHeights`, `:727-758`).

**The reference reads this block for `GR-V1.05` only**, because the call is guarded by
`version > 4` and `GR-V1.04` has `version` 4 (`:478-482`). The comment at `:88-95` lists
`GR-V1.04` as the version that adds heights, so the comment and the code disagree. For a
`GR-V1.04` file that carries a `HEIGHTS` block, the sign reader runs to an empty line,
so by the code the block's lines would be consumed as sign lines. Not tested here.

Squirelworks' notes (`formats/level-binary-client.md`, static read of the 2.31 client) say
`GR-V1.04` is `GR-V1.03` plus an optional height block after the signs, written after an
empty line and read whatever the magic says. This matches the loader's header comment and
not its code.

## Text levels (`GLEVNW01`)

The text family has one record per line (`loadNW`, `:762-952`). The sections it reads are
`BOARD x y width layer <data>` (two base-64 characters per tile, 6 bits each, high part
first), `CHEST`, `LINK`, `SIGN ... SIGNEND`,
`BADDY ... BADDYEND`, `NPC ... NPCEND` and `HEIGHTS ... HEIGHTSEND`. Any other section name
is logged as unhandled when `warnoninvalidlevelsections` is on. The heights block, link
parsing and 81-value check match the binary reader. Details of this form are not part of this
page.

## `GSERVL01`

The loader header comment (`:106-118`) names `GSERVL01` and `GWEBL001` and describes
`GSERVL01` as a **server-side save format** for modified NPCs: it would be written to
`levelnpcs/<level file>.save`, with one line per NPC holding the 1-based index of the NPC
in the level (or -1 for an NPC that did not originally belong to it, i.e. one created by
`putnpc`) and a prop string, between `REPLACENPCS` and `REPLACENPCSEND`. **No code at
origin/beta4 reads or writes that format**; a repository search for the strings finds only
this comment. The loader dispatch above does not recognise the magic either.

The notes add that the literal `GSERVL01` is present in the Linux 4.20r8 client and that a
selected client level reader accepts either `GSERVL01` or `GLEVNW01` as its header line (static
string and reader read, parser not traced in full; `client-internals/linux-420r8-string-floor.md`).
Nothing in the sources says what a `GSERVL01` file in the client holds beyond the shared
`BOARD` form.

## Client cache containers (reported)

Two other eight-byte magics belong to files a **client** keeps in its own cache folder. A
server never reads or writes them. They are noted here so that a tool that scans a folder
for level magics does not mistake them for server levels. All of this is reported, not
verified against the reference.

**`GWEBL001`, the cached level.** Squirelworks' notes (`formats/gwebl001-cache.md`; read from the
2.05 rev 2 cache reader and writer, and confirmed by decoding 144 files from a 2.22 install,
which all passed the checksum and re-encrypted to the same bytes) describe a local copy of a
server level, named by the level and the server port and keyed by the level's modification time:

```
int32 N              padded plaintext length + 8   (2.05: little-endian)
N - 8 bytes          DES-ECB ciphertext, one key per 8-byte block
8 bytes              checksum: per-byte-position sum of all plaintext blocks
```

Plaintext: the magic `GWEBL001`, the connect host, a two-byte server signature, the 5-byte
level modification time, the level name, then an ordinary `GR-V1.03` body in which only the
board, links and signs are filled (baddies, NPCs and chests are empty; 2.31 adds heights, and
5.00r7 writes `GR-V1.05` for more than one layer). The per-block keys come from a pseudo-random
generator seeded from the level name, so the encryption protects nothing a reader with the
name cannot undo. A Mac PowerPC build uses a different byte order for `N` and a different
key byte. A file whose header does not match the current server is deleted by the client.

**`GRESCR01`, the cached script.** Reported by the same notes
(`formats/gwebl001-cache.md`, `formats/windows-603-weapon-cache.md`, a static read of
unpacked 5.24r4 to 6.03r7 clients, and a capture from a later build; the reproduction
repository's cache module restates it). From 5.x the client keeps downloaded weapon and class
scripts as `.code` files under its `weblevels` folder:

- the file is the 8 bytes `GRESCR01` followed by the stored body;
- the body is the compiled script, DES-ECB encrypted in whole 8-byte blocks with each key byte
  bit-reversed, and the last `length mod 8` bytes are stored in clear;
- the key is the two `GINT5` words in the header of the script packet, `PLO_HEADEREDBYTECODE
  (140)` or `PLO_LOADSCRIPT (197)`, read as little-endian 32-bit words. This is the `desKey` in
  the header CSV described under [`PLO_LOADSCRIPT`](packet-structures.md); it is never
  stored on disk;
- the CRC32 in the `PLO_LOADSCRIPT` header covers the stored, still encrypted body, and the client
  checks it before decrypting. An expected CRC of 0 skips the comparison and leaves the
  cache result at "not accepted", so the client asks again with `PLI_UPDATEWEAPON (158)`. A
  file that holds only the magic is never accepted.

Older notes in the same folder describe the CRC as covering the plaintext; the notes correct that
for the 6.03 weapon path. Only that path and the 6.113 capture support the version given here.
