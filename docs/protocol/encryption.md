# Encryption and Packet Processing

This section explains how the Reborn protocol encrypts, compresses, and bundles packets. Here, "encryption" means obfuscation, not cryptographic security.

> **Which generation does a given client use?** The client version string does not directly
> select the generation. The `PLTYPE_*` login-type byte selects it, with some version-string
> downgrades and fallbacks. See
> [Client Versions & Encryption](versions-encryption.md) for the full client/RC/NC version
> table, the PLTYPE → generation selection logic, the login packet field order, and the
> per-generation bundle framing (GEN_1 through the unimplemented GEN_6). This page focuses
> on the GEN_5 cipher internals themselves.

## The Packet Lifecycle

A packet passes through the following stages:

### Sending

The diagram shows the GEN_5 send path. The reference server's queue (gs2lib
`CFileQueue.cpp:266-308`) compresses the bundle, encrypts the compressed bytes with the limit
for the chosen type, and only then puts the unencrypted type byte in front. The length
prefix is `encrypted length + 1`.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        OUTGOING PACKET FLOW                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. BUILD PACKETS                                                       │
│     ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐   │
│     │ [id][data][\n]   │  │ [id][data][\n]   │  │ [id][data][\n]   │   │
│     └──────────────────┘  └──────────────────┘  └──────────────────┘   │
│              │                    │                    │                │
│              └────────────────────┼────────────────────┘                │
│                                   ▼                                     │
│  2. BUNDLE TOGETHER                                                     │
│     ┌───────────────────────────────────────────────────────────────┐  │
│     │ [pkt1][\n][pkt2][\n][pkt3][\n]                                │  │
│     └───────────────────────────────────────────────────────────────┘  │
│                                   │                                     │
│                                   ▼                                     │
│  3. COMPRESS (if enabled; the type is chosen here, not yet sent)        │
│     ┌───────────────────────────────────────────────────────────────┐  │
│     │ [compressed_data...]                                          │  │
│     └───────────────────────────────────────────────────────────────┘  │
│                                   │                                     │
│                                   ▼                                     │
│  4. ENCRYPT (first N bytes of the compressed data only!)                │
│     ┌───────────────────────────────────────────────────────────────┐  │
│     │ [encrypted...][plaintext...]  ← N bytes encrypted, rest plain │  │
│     └───────────────────────────────────────────────────────────────┘  │
│                                   │                                     │
│                                   ▼                                     │
│  5. PREPEND COMPRESSION TYPE (never encrypted)                          │
│     ┌───────────────────────────────────────────────────────────────┐  │
│     │ [type][encrypted...][plaintext...]                            │  │
│     └───────────────────────────────────────────────────────────────┘  │
│                                   │                                     │
│                                   ▼                                     │
│  6. PREPEND LENGTH (2 bytes, big-endian, counts the type byte)          │
│     ┌───────────────────────────────────────────────────────────────┐  │
│     │ [len_hi][len_lo][type][encrypted...][plaintext...]            │  │
│     └───────────────────────────────────────────────────────────────┘  │
│                                   │                                     │
│                                   ▼                                     │
│  7. SEND OVER SOCKET                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Receiving

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        INCOMING PACKET FLOW                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. READ LENGTH PREFIX                                                  │
│     [len_hi][len_lo] → length = (len_hi << 8) | len_lo  (big-endian)   │
│                                                                         │
│  2. READ BUNDLE (length bytes)                                          │
│     ┌───────────────────────────────────────────────────────────────┐  │
│     │ [type][encrypted...][plaintext...]                            │  │
│     └───────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  3. EXTRACT COMPRESSION TYPE (first byte)                               │
│     type = 0x02 (none), 0x04 (zlib), or 0x06 (bz2)                     │
│                                                                         │
│  4. DECRYPT (first N bytes, based on compression type)                  │
│     ┌───────────────────────────────────────────────────────────────┐  │
│     │ [decrypted_data...]                                           │  │
│     └───────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  5. DECOMPRESS (if compressed)                                          │
│     ┌───────────────────────────────────────────────────────────────┐  │
│     │ [pkt1][\n][pkt2][\n][pkt3][\n]                                │  │
│     └───────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  6. SPLIT ON NEWLINES                                                   │
│     (except for PLI_RAWDATA packets, which specify their own length)   │
│                                                                         │
│  7. PARSE EACH PACKET                                                   │
│     First byte (minus 32) = packet ID, rest = packet data              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Encryption Generations

The protocol supports multiple encryption "generations." Each later generation changes the encryption or compression method.

| Generation | Encryption | Compression | Status |
|------------|------------|-------------|--------|
| GEN_1 (0) | None | None | Live: `PLTYPE_WEB` logins, and the first leg of the server's list-server registration |
| GEN_2 (1) | None | Zlib | **Live: NC clients, legacy 1.x game clients, legacy RC, and the list-server bootstrap** |
| GEN_3 (2) | Single-byte insertion | Zlib | Legacy |
| GEN_4 (3) | Partial XOR | BZ2 | Less legacy |
| **GEN_5 (4)** | **Partial XOR** | **Multi** | **Current standard** |

### GEN_3 vs GEN_5: Order of Operations

Implementations must apply these operations in the specified order:

**GEN_5 (Current)**:
```
Send: Compress → Encrypt compressed data → Send
Recv: Decrypt → Decompress decrypted data → Parse
```

**GEN_3 (Legacy)**:
```
Client → server:  Insert one byte into each packet → Bundle → Compress → Send
Server receives:  Decompress → Split into packets → Remove the inserted byte from each → Parse
Server → client:  Compress → Send   (no insertion at all)
```

GEN_5 encrypts the *compressed bundle*. GEN_3 transforms the individual *packets*, before
compression on the sending side and after decompression on the receiving side, and only in
the client-to-server direction. An incorrect order prevents communication.

## ENCRYPT_GEN_2: The NC / Listserver Format

GEN_2 is the **live** encryption for several connection types: **NC (NPC Control)** clients,
legacy `PLTYPE_CLIENT` (1.x) game clients (`server/src/player/PlayerClient.cpp:305-307`),
legacy `PLTYPE_RC` (`server/src/player/PlayerRC.cpp:148-151`), and the **listserver**
bootstrap. The list server starts every connection in GEN_2 and switches both directions to
GEN_5 after the first initialization packet
(`graal-serverlist/server/src/PlayerConnection.cpp:42-43,305-306,321-322`). GEN_1 is also
still reachable: `PLTYPE_WEB` clients get it (`PlayerClient.cpp:315-318`), and the game
server's own `REGISTERV3` to the list server goes out as GEN_1, then GEN_2
(`server/src/ServerList.cpp:386-388`). If you implement an NC client, you implement GEN_2.

GEN_2 is the simplest format:

```
[uint16 big-endian length][zlib-compressed bundle]
```

- **No per-packet/partial encryption.** GEN_2's encrypt/decrypt is a no-op. The "encryption"
  is purely the zlib wrapping.
- **No compression-type byte.** Unlike GEN_5, there is no leading `0x02/0x04/0x06` — the
  payload is *always* zlib. The reference receiver inflates with `zuncompress2I`, which
  retries a bad-checksum body as raw DEFLATE but does not treat the body as raw data
  (see [Zlib tolerance](#zlib-tolerance-and-iterator-rollback)).
- **The NC/RC login packet omits the encryption-key byte.** The NC and RC login handlers read
  the key byte only when `gen > ENCRYPT_GEN_3` (`server/src/player/PlayerNC.cpp:120`,
  `server/src/player/PlayerRC.cpp:159`). Since GEN_2 < GEN_3, GEN_2 NC and RC logins do
  **not** send it. The game-client path uses a different rule: it reads the key whenever the
  version token is still unknown (`PlayerClient.cpp:336-344`). See
  [Login Packet Layout](versions-encryption.md#login-packet-layout).
- The decompressed bundle is the usual `[id+32][body]\n` packet stream.

This is why an NC client cannot share the GEN_5 codec path: it must swap to a GEN_2 codec
(zlib-frame in/out, no key byte, no compression byte) before login. See
[RC & NC Protocols](rc-nc-protocols.md) for the full NC login handshake.

> RC is the other admin protocol. Modern **RC2** clients use GEN_5 (with the key byte and
> compression byte, exactly like a game client). The legacy `PLTYPE_RC`, `PLTYPE_NC` and
> `PLTYPE_CLIENT` paths use GEN_2.

## ENCRYPT_GEN_5: The Details

### The Algorithm

GEN_5 uses a Linear Congruential Generator (LCG) to produce a key stream. It then XORs each byte. This method provides obfuscation, not cryptographic security.

```cpp
class Encryption {
    uint8_t key;           // Current key byte (0-255)
    uint32_t iterator;     // LCG state (starts at 0x4A80B38 for GEN_5)
    int32_t limit;         // At most this many 4-byte groups (-1 = unlimited)
    bool allowPartialIteration = true;  // process a last group shorter than 4 bytes
};

// From gs2lib CEncryption.cpp (decrypt :73-95, encrypt :135-157; the two loops are identical)
void decrypt(uint8_t* data, size_t length) {
    const uint8_t* iter_bytes = reinterpret_cast<const uint8_t*>(&iterator);

    size_t groups = allowPartialIteration ? (length + 3) / 4 : length / 4;
    if (limit >= 0) groups = std::min<size_t>(groups, limit);

    for (size_t g = 0; g < groups; g++) {
        iterator = iterator * 0x8088405 + key;  // LCG step, one per group
        for (size_t j = 0; j < 4 && 4 * g + j < length; j++)
            data[4 * g + j] ^= iter_bytes[j];
    }
}
```

The algorithm advances the iterator with an LCG multiplier of `0x8088405` once per group of
4 bytes. It uses each iterator byte to XOR one data byte. The group count is computed first
and the limit is a cap on it; the loop no longer consumes the limit as it runs, which an
earlier gs2lib revision did. What happens to a last group shorter than 4 bytes depends on
`allowPartialIteration`; see [Partial last group](#partial-last-group-the-reference-rule).

### Encryption Limits

The algorithm encrypts only the first N iterations. Each iteration processes 4 bytes. Data after those iterations remains plaintext.

| Compression Type | Byte Value | Limit (iterations) | Bytes Encrypted |
|------------------|------------|-------------------|-----------------|
| UNCOMPRESSED | 0x02 | 0x0C (12) | 48 bytes |
| ZLIB | 0x04 | 0x04 (4) | 16 bytes |
| BZ2 | 0x06 | 0x04 (4) | 16 bytes |

These values come directly from gs2lib's `CEncryption.cpp:171-175`
(`setIterationLimitFromCompressionType`):
```cpp
{EncryptionCompression::UNCOMPRESSED, 0x0C},
{EncryptionCompression::ZLIB,         0x04},
{EncryptionCompression::BZ2,          0x04},
```

An unknown type leaves the previous limit unchanged. The function returns nothing; the older
`limitFromType` returned an error code for that case. If a packet exceeds the limit, part of
it remains unencrypted.

### Compression Types

```cpp
// gs2lib CEncryption.h:56-61 (older revisions spelled these COMPRESS_UNCOMPRESSED etc.)
enum class EncryptionCompression {
    UNCOMPRESSED = 0x02,  // No compression
    ZLIB         = 0x04,  // Zlib (deflate)
    BZ2          = 0x06,  // Bzip2
};
```

### Outbound Compression Is a Session Contract

GEN_5 does not have one universal size policy. The table below is **Reborn's** outbound
policy (the game-session column mirrors the reference server; the list-server column is
Reborn's own choice), not a reference-wide contract. The reference server and the reference
client use different thresholds, given after the table:

| Uncompressed payload size | Game session | List-server session |
|---|---|---|
| `0..55` bytes | uncompressed, type `0x02` | uncompressed, type `0x02` |
| `56..8192` bytes | zlib, type `0x04` | zlib, type `0x04` |
| `>8192` (`0x2000`) bytes | bzip2, type `0x06` | zlib, type `0x04` |

The policies agree for every size through 8192 bytes. They differ only above
this size. This is a wire contract, not only a compression optimization. The
receiver consumes the type byte and derives the partial-XOR limit from it
(`setIterationLimitFromCompressionType` in the current gs2lib, `limitFromType` in earlier
revisions, `limit_from_type` in Reborn). Reborn records the distinction in
`reborn_protocol.encryption.CompressionPolicy`, `GAME_COMPRESSION`, and
`LIST_SERVER_COMPRESSION`.

The reference client uses different size limits from the reference server. Its send path
(`Preagonal/FourPlay/quattroplay/src/TGraalConnection.cpp:559-580`, with `minzlibbytes = 48`
and `minbzip2bytes = 4096` at `:170-171`) chooses the type for each flush of the send
buffer (`n` bytes before compression):

| `n` | Type |
|---|---|
| below `0x30` (48) | `0x02` |
| `0x30` to `0xFFF` | `0x04` zlib |
| `0x1000` (4096) and above | `0x06` bzip2, only when `allowbzip2compression` and the per-connection flag allow it; otherwise `0x04` |

The reference client has no "zlib if shorter" rule below 48 bytes: it always sends `0x02`
there. The send buffer flushes at `0x1000` bytes (`TGraalConnection.cpp:1309,1320,1338`).

The 55 and 8192 limits above are the reference server's GEN_5 send policy
(gs2lib `CFileQueue.cpp:271-281`: `> 0x2000` bzip2, `> 55` zlib), which Reborn mirrors
for game sessions; only the list-server column is Reborn's own. The open list server's own
sends go through the same `CFileQueue` thresholds, so it sends bzip2 above 8192 bytes. Any
receiver accepts all three types, so either policy works on the wire.

The following are reported in squirelworks' client-analysis notes
(`protocol/client-versions.md` and `protocol/codec-and-framing.md`; static read and lab
captures); they were not verified against the reference. The 2.22 client picks the type by
the same 48 and 4096 thresholds, but sends `0x04` below 48 bytes when the zlib output is
actually shorter. Real 2.22 sessions under Wine sent 580 `0x02` and 17 `0x04` frames. No
`0x06` frame from a client has been captured yet. The Delphi RemoteControl RC socket uses
the same per-flush choice.

The two-tier list-server rule describes how the Reborn client treats the closed production
list server. That production behavior is **unverified** against the reference: the
reference client's own thresholds are the 48 and 4096 above, and the rule is **not** a
demonstrated server-side prohibition. The open reference list server accepts `0x06`, calls
`limitFromType`, decrypts, and bzip2-decompresses it
(`graal-serverlist/server/src/PlayerConnection.cpp:137-153`). A compatible
client nevertheless should emit only uncompressed or zlib bundles for a
production list-server session unless it has separately established bzip2
support.

### Zlib tolerance and iterator rollback

A zlib bundle is inflated with gs2lib `CString::zuncompress2`. If the normal inflate reports
a data error, it strips the 2-byte zlib header and retries the rest as raw DEFLATE. Only the
header is removed from the input (`source + 2`, `length() - 2`); the "4-byte trailer" in the
source comment is not stripped, and `buffSize - 6` is the size of the output buffer. This works around a 2.x client bug that writes a bad Adler-32
checksum in some cases (gs2lib `CString.cpp:936-959`). If both attempts fail the call returns
an empty buffer (`CString.cpp:960-976`). The buffer for the inflated data defaults to 65,536
bytes (gs2lib `CString.h:170-177`).

On GEN_5 a zlib bundle that needed the DEFLATE retry makes the receiver roll the LCG
iterator back one step (`server/include/network/IPacketHandler.h:299-307`, gs2lib
`CEncryption.h:96-97`: "the client falls 1 iteration behind"). A receiver that skips the
rollback desynchronises the keystream for every later bundle.

### Outbound bundle rules (reference server)

These are the gs2lib `CFileQueue.cpp` rules for what goes into one bundle:

- The queue packs normal packets until the bundle holds 0xC000 bytes, and stops adding a
  packet that would take it past `0xF000 - 6` bytes (`:132-182`). The exception is a first
  normal packet that is already larger than that: it is added regardless (`:134-140`), and only
  the post-compression check (over `0xFFFD` bytes, or `0xFFFC` for GEN_5) drops it
  (`:222-227`, `:283-288`).
- A packet that carries raw data is announced by `PLO_RAWDATA` as
  `>> PLO_RAWDATA >> (int)(len + 1) << '\n'`, then the body, then `'\n'`, only when the
  generation is GEN_5 or lower (`:97-99`, `:104-106`). On receive, `PLI_RAWDATA` sets a flag, and
  the next `GUInt` bytes are taken as one packet without newline splitting
  (`server/include/network/IPacketHandler.h:321-334`, `:368-374`).
- After compression the data must fit in `0xFFFC` bytes for GEN_5 (the type byte takes one
  more) or `0xFFFD` bytes for GEN_2 to GEN_4. A larger bundle is dropped with an error and
  not sent (`:222-227`, `:246-250`, `:283-288`).

### Partial last group: the reference rule

The last group of a body can be shorter than 4 bytes. The reference client ciphers it only on
an uncompressed (`0x02`) frame. On a compressed frame it takes `floor(len / 4)` groups, so a
tail of 1 to 3 bytes is left clear and a body under 4 bytes is not ciphered at all
(`Preagonal/FourPlay/quattroplay/src/TGraalConnection.cpp:81-93` for send and `:123-135` for
receive: `ceil(len / 4)` groups, at most 12, for `0x02`; `floor(len / 4)` groups, at most 4,
otherwise). The reference server
now reads what it receives the same way for the client versions that behave like that. This
is reference behaviour, not a reported divergence.

**The cipher.** gs2lib `CEncryption` decides the group count once per call, for both
directions (`CEncryption.cpp:76-78` decrypt, `:138-140` encrypt):

```
groups = allowPartialIteration ? (L + 3) / 4 : L / 4     // ceiling or floor
if (iterationLimit >= 0) groups = min(groups, iterationLimit)
```

For each group it steps the generator once (`m_lastIterator = m_iterator;
m_iterator = m_iterator * 0x8088405 + m_key`, 32-bit wrap) and XORs the group's bytes with the
little-endian bytes of the new state, clipped to the buffer (`:81-95`, `:143-157`). With the
flag false the tail group is **not iterated at all**: its 1 to 3 bytes stay clear and the
state is **not advanced** for it, because the step lives inside the loop. A body shorter than
4 bytes gets no group and no state change. The flag is a field of the codec
(`CEncryption.h:103-107`, default `true`) and `reset()` does not touch it (`CEncryption.cpp:36-41`).
Only GEN_4 and GEN_5 reach this loop (`:70-71`, `:132-133`); GEN_3, GEN_2, GEN_1 and GEN_6
ignore the flag. The limit is a group cap, set per frame from the compression type
(12, 4 and 4 groups).

Worked values, for body length `L`. "Groups" is the number of state steps and "clear" the number
of trailing bytes left unciphered. A compressed frame has a cap of 4 groups. The last two
columns have no cap (limit -1):

| `L` | flag true, cap 4 | flag false, cap 4 | flag true, no cap | flag false, no cap |
|---|---|---|---|---|
| 1 | 1 group, 0 clear | 0 groups, 1 clear | 1 / 0 | 0 / 1 |
| 3 | 1 / 0 | 0 / 3 | 1 / 0 | 0 / 3 |
| 4 | 1 / 0 | 1 / 0 | 1 / 0 | 1 / 0 |
| 5 | 2 / 0 | 1 / 1 | 2 / 0 | 1 / 1 |
| 15 | 4 / 0 | 3 / 3 | 4 / 0 | 3 / 3 |
| 16 | 4 / 0 | 4 / 0 | 4 / 0 | 4 / 0 |
| 17 | 4 / 1 | 4 / 1 | 5 / 0 | 4 / 1 |
| 100 | 4 / 84 | 4 / 84 | 25 / 0 | 25 / 0 |

With a cap of 4 the flag changes nothing once `L >= 16`, because the cap ends the loop
first. It matters only for a compressed body shorter than 16 bytes whose length is not a
multiple of 4. The skipped group does not advance the state, so the next frame starts one
step earlier than a flag-true peer would. Compressed frames are normally longer than 16 bytes
(the sender compresses only above 55 bytes), so a frame that tells the two apart is rare.

**Where it applies.** The version range, direction and the raw-frame override are all in
the server, not in gs2lib's cipher:

- **Versions.** `PlayerClient::handleLogin` clears the flag when the login resolves to
  GEN_5 and the version id lies in `CLVER_4_0211` to `CLVER_5_12`, inclusive
  (`server/src/player/PlayerClient.cpp:350-352`). That is the tokens `G3D28095` (4.0211),
  `G3D09125` (4.034), `G3D17026` (4.042), `G3D26076` (4.110), `G3D20126` (4.208),
  `G3D22067` (5.07) and `G3D14097` (5.12) (gs2lib `IUtil.cpp:113-120`, `IUtil.h:212-219`). A 5.31x, 3.x, 6.x or 2.x token is outside it, and
  a token that resolves to `CLVER_UNKNOWN` is outside it too.
- **Receive only.** The flag is set on the player's input codec, the one `IPacketHandler`
  decrypts with. The outbound codec belongs to the file queue (`m_fileQueue`), which only
  gets `setCodec(generation, key)` and so keeps the default `true`
  (gs2lib `CFileQueue.h:63`, `:75-79`). The server therefore still ciphers the partial tail of
  a compressed frame it **sends**. What a real 4.x or 5.12 client does with such a tail on
  a frame it receives is not established by the reference.
- **Raw frames always round up.** A `0x02` frame is ciphered with the flag forced on, in
  both directions, by the callers and not by `CEncryption`. On receive,
  `processPacketBundle` reads the type byte and wraps the decrypt in a save-and-restore of
  `allowPartialIteration || type == UNCOMPRESSED`
  (`server/include/network/IPacketHandler.h:288-296`, the override at `:291-292`). On send,
  `CFileQueue::sendCompress` forces the flag on for an uncompressed frame around its
  `encrypt` call and restores it afterwards (gs2lib `CFileQueue.cpp:290-293`, `:307`). The
  flag is therefore effective only for zlib and bzip2 frames. GEN_4 receive always uses
  the bzip2 limit and does not apply the override (`IPacketHandler.h:275-283`), which is
  harmless because the flag is only ever cleared for GEN_5.
- **RC and NC.** RC2 (GEN_5) and NC (GEN_2) logins never touch the flag
  (`server/src/player/PlayerRC.cpp:143-165`, `PlayerNC.cpp:108-126`).

**Test vectors** (GEN_5 start state `0x04A80B38`, key 7, limit 4, a fresh codec for each
vector; derived by hand from the loop above and checked with a second implementation, not
captured from a client). The keystream words, as the state after each group and as the
little-endian bytes: g1 = `0xD6D1181F` (`1f 18 d1 d6`), g2 = `0xBB7D74A2` (`a2 74 7d bb`),
g3 = `0x0EA6CF31` (`31 cf a6 0e`), g4 = `0x4D9F4FFC` (`fc 4f 9f 4d`).

| Plaintext | Flag | Ciphertext | Groups | End state |
|---|---|---|---|---|
| `41 42 43` | true | `5e 5a 92` | 1 | `0xD6D1181F` |
| `41 42 43` | false | `41 42 43` | 0 | `0x04A80B38` (unchanged) |
| `41 42 43 44 45` | true | `5e 5a 92 92 e7` | 2 | `0xBB7D74A2` |
| `41 42 43 44 45` | false | `5e 5a 92 92 45` | 1 | `0xD6D1181F` |
| `30`..`3e` (15 bytes) | true | `2f 29 e3 e5 96 41 4b 8c 09 f6 9c 35 c0 72 a1` | 4 | `0x4D9F4FFC` |
| `30`..`3e` (15 bytes) | false | `2f 29 e3 e5 96 41 4b 8c 09 f6 9c 35 3c 3d 3e` | 3 | `0x0EA6CF31` |

State carries over between frames: after the 5-byte flag-false vector (state `0xD6D1181F`),
the next frame `57 58 59 5a` with the flag true uses g2 and gives `f5 2c 24 e1`. After the
5-byte flag-true vector (state `0xBB7D74A2`) the same frame uses g3 and gives
`66 97 ff 54`.

#### What the squirelworks notes add

**Reported, not verified against a client by us.** Squirelworks' client-analysis notes
(`protocol/gen5-cipher-step-5x.md`; static reads and a lab proxy) report that the stock
Windows 5.00r7 and 5.12 clients, and the PowerPC Mac 4.04r2, 4.20r6 and 5.12 builds, follow
the rule of the reference client above. This is the evidence the reference range is built
on, and the reference now matches it for what the server receives:

| Frame type | Steps the client takes (reported) | Partial last group (1-3 bytes) |
|---|---|---|
| `0x02` raw | `min(ceil(L / 4), 12)` | stepped and XORed |
| `0x04` zlib, `0x06` bzip2 | `min(floor(L / 4), 4)` | left unciphered; a body under 4 bytes takes no step |

`L` is the body length after the type byte, after compression on send. The notes say 5.00r7
uses one routine per direction with the same rule (static read), and that 5.12 does the
same on the wire. Per their lab, a proxy that applied the round-down rule to the compressed
frames let a real 5.00r7 run 130 test cases, and let a real 5.12 play, against a stock
server. Without it, a short compressed frame desyncs the iterator: a server that ciphers the
partial group differs from these clients on a compressed body under 16 bytes whose length is
not a multiple of 4. The notes' lab found 64 such frames in a 5.12 session
driven by repetitive chat, all of which inflate under round-down and none under round-up.
They also report that clients choose the frame type by size (4096 bytes or more bzip2, 48 or
more zlib, otherwise raw), so ordinary traffic rarely produces a discriminating frame, and
that 5.24r3 and later round up like gs2lib. The range in the reference matches the builds the
notes name, with one caveat from the token tables: a Mac 5.12 sends `G3D15097`, which gs2lib's
table does not list (see
[More tokens reported in the notes](versions-encryption.md#more-tokens-reported-in-the-notes)),
so it resolves to `CLVER_UNKNOWN` and falls outside the range.

An implementer who targets stock 4.x and 5.x clients should round down on compressed frames
**received from** those versions and keep a switch, as the reference does. Keeping the
older behaviour (ciphering the partial group) on receive would desync on those frames.

## The Magic Constants

### Iterator Starting Values

Each encryption generation has an iterator start value. These arbitrary values have no cryptographic significance.

From gs2lib's `CEncryption.cpp:24`:
```cpp
static constexpr std::array ITERATOR_START = {0U, 0U, 0x04A80B38U, 0x4A80B38U, 0x4A80B38U, 0U};
```

| Generation | Enum Index | Iterator Start | In Hex | Notes |
|------------|------------|---------------|--------|-------|
| GEN_1 | 0 | 0 | 0x0 | No encryption anyway |
| GEN_2 | 1 | 0 | 0x0 | Still no encryption |
| GEN_3 | 2 | 78,121,784 | 0x4A80B38 | Why this number? Lost to time. |
| GEN_4 | 3 | 78,121,784 | 0x4A80B38 | Same as GEN_3 |
| **GEN_5** | 4 | **78,121,784** | **0x4A80B38** | **Same as GEN_3/4** |

GEN_3, GEN_4, and GEN_5 all use the same iterator start value (0x4A80B38). Their algorithms differ. GEN_3 inserts one byte, while GEN_4 and GEN_5 use the LCG-based XOR method.

The reason for these values is unknown. Incorrect values produce invalid packets. Use the specified values.

### The Key

The login handshake usually sets the encryption key. The client and the server must use the same key. The key is one byte (0-255).

## Implementation Examples

### Python (GEN_5)

```python
import struct

class Encryption:
    """GEN_5 encryption matching GServer-v2 CEncryption.cpp"""

    # Iterator starting values by generation index
    ITERATOR_START = [0, 0, 0x4A80B38, 0x4A80B38, 0x4A80B38, 0]
    # Limits by compression type: {type: iterations}
    LIMITS = {0x02: 0x0C, 0x04: 0x04, 0x06: 0x04}

    def __init__(self, generation=4):  # GEN_5 is index 4
        self.key = 0
        self.iterator = self.ITERATOR_START[generation]
        self.limit = -1  # -1 = unlimited
        self.multiplier = 0x8088405
        # False = leave a last group shorter than 4 bytes clear and do not step for it
        self.allow_partial_iteration = True

    def set_limit_from_compression(self, compression_type):
        # The reference leaves the limit unchanged for an unknown type
        # (gs2lib CEncryption.cpp:169-185).
        if compression_type in self.LIMITS:
            self.limit = self.LIMITS[compression_type]

    def decrypt(self, data):
        result = bytearray(data)

        n = len(data)
        groups = (n + 3) // 4 if self.allow_partial_iteration else n // 4
        if self.limit >= 0:
            groups = min(groups, self.limit)

        for g in range(groups):
            self.iterator = (self.iterator * self.multiplier + self.key) & 0xFFFFFFFF
            # XOR with the bytes of the 32-bit iterator (little-endian)
            iterator_bytes = struct.pack('<I', self.iterator)
            for j in range(4):
                if 4 * g + j < n:
                    result[4 * g + j] ^= iterator_bytes[j]

        return bytes(result)

    encrypt = decrypt  # XOR is its own inverse
```

### JavaScript (GEN_5)

```javascript
class Encryption {
    // GEN_5 encryption matching GServer-v2 CEncryption.cpp
    static ITERATOR_START = [0, 0, 0x4A80B38, 0x4A80B38, 0x4A80B38, 0];
    static LIMITS = {0x02: 0x0C, 0x04: 0x04, 0x06: 0x04};
    static MULTIPLIER = 0x8088405;

    constructor(generation = 4) {  // GEN_5 is index 4
        this.key = 0;
        this.iterator = Encryption.ITERATOR_START[generation];
        this.limit = -1;  // -1 = unlimited
        // false = leave a last group shorter than 4 bytes clear and do not step for it
        this.allowPartialIteration = true;
    }

    setLimitFromCompression(compressionType) {
        // The reference leaves the limit unchanged for an unknown type.
        if (compressionType in Encryption.LIMITS) {
            this.limit = Encryption.LIMITS[compressionType];
        }
    }

    decrypt(data) {
        const result = new Uint8Array(data);

        const n = data.length;
        let groups = this.allowPartialIteration ? Math.ceil(n / 4) : Math.floor(n / 4);
        if (this.limit >= 0) groups = Math.min(groups, this.limit);

        for (let g = 0; g < groups; g++) {
            // LCG step (keep as unsigned 32-bit)
            this.iterator = Math.imul(this.iterator, Encryption.MULTIPLIER);
            this.iterator = (this.iterator + this.key) >>> 0;

            // XOR with the bytes of the 32-bit iterator (little-endian)
            for (let j = 0; j < 4 && 4 * g + j < n; j++) {
                result[4 * g + j] ^= (this.iterator >>> (8 * j)) & 0xFF;
            }
        }

        return result;
    }

    encrypt(data) {
        return this.decrypt(data);  // XOR is its own inverse
    }
}
```

### C++ (from gs2lib CEncryption.cpp)

```cpp
// GEN_4 and GEN_5 use the same algorithm (CEncryption.cpp:73-95)
void CEncryption::decrypt(CString& buffer) {
    const auto iterator = reinterpret_cast<const uint8_t*>(&m_iterator);

    auto iterations = allowPartialIteration ? ((3 + buffer.length()) / 4) : buffer.length() / 4;
    if (iterationLimit >= 0)
        iterations = std::min(iterations, iterationLimit);

    for (size_t i = 0; i < iterations; ++i) {
        m_lastIterator = m_iterator;
        m_iterator *= 0x8088405;  // LCG multiplier
        m_iterator += m_key;

        const auto bufferStart = i * 4;
        const auto bufferEnd = buffer.length() - bufferStart;
        for (size_t j = 0; j < 4 && j < bufferEnd; ++j)
            buffer[bufferStart + j] ^= iterator[j];
    }
}
```

## Security Considerations

Let's be clear: this is not secure encryption. It's obfuscation.

**Weaknesses**:
1. **Single-byte key**: Only 256 possible keys
2. **Linear key stream**: The pattern `key + iterator` is trivially predictable
3. **Partial encryption**: Large packets have plaintext tails
4. **No authentication**: Packets can be modified without detection
5. **Known plaintext**: Packet IDs are predictable, enabling key recovery

**Appropriate use**: Discouraging casual packet sniffing in a legacy game protocol. Not for protecting sensitive data.

## Common Implementation Errors

1. **Wrong iterator start**: GEN_3, GEN_4, and GEN_5 all use `0x4A80B38`, not other values.

2. **Using simple increment**: GEN_4/5 use an LCG (`iterator = iterator * 0x8088405 + key`), NOT simple increment.

3. **Wrong limit interpretation**: Limits are iteration counts (each iteration = 4 bytes), not raw byte counts.

4. **Forgetting the limit check**: You must stop after `limit` iterations. Also decide the group count before the loop and keep the partial-tail rule in mind (see [Partial last group](#partial-last-group-the-reference-rule)).

5. **Order of operations**: GEN_5 encrypts *after* compression and prepends the type byte after encrypting. GEN_3 works on individual packets, outside the compressed bundle.

6. **Wrong byte ordering**: The 32-bit iterator is accessed as little-endian bytes for XOR.

## Full Bundle Processing Example

```python
import struct
import zlib
import bz2

class Gen5Encryption:
    """GEN_5 encryption matching GServer-v2"""
    LIMITS = {0x02: 0x0C, 0x04: 0x04, 0x06: 0x04}

    def __init__(self, key=0):
        self.key = key
        self.iterator = 0x4A80B38
        self.limit = -1
        self.allow_partial_iteration = True  # see "Partial last group"

    def set_limit_from_compression(self, compression_type):
        if compression_type in self.LIMITS:
            self.limit = self.LIMITS[compression_type]

    def decrypt(self, data):
        result = bytearray(data)
        n = len(data)
        groups = (n + 3) // 4 if self.allow_partial_iteration else n // 4
        if self.limit >= 0:
            groups = min(groups, self.limit)
        for g in range(groups):
            self.iterator = (self.iterator * 0x8088405 + self.key) & 0xFFFFFFFF
            iterator_bytes = struct.pack('<I', self.iterator)
            for j in range(4):
                if 4 * g + j < n:
                    result[4 * g + j] ^= iterator_bytes[j]
        return bytes(result)


def process_incoming_bundle(raw_data, encryption):
    # Step 1: Extract compression type
    compression_type = raw_data[0]
    encrypted_data = raw_data[1:]

    # Step 2: Set encryption limit based on compression. A raw (0x02) frame always
    # rounds a partial last group up; the flag below only matters for compressed frames.
    encryption.set_limit_from_compression(compression_type)
    saved = encryption.allow_partial_iteration
    encryption.allow_partial_iteration = saved or compression_type == 0x02

    # Step 3: Decrypt
    decrypted = encryption.decrypt(encrypted_data)
    encryption.allow_partial_iteration = saved

    # Step 4: Decompress
    if compression_type == 0x04:  # ZLIB
        decompressed = zlib.decompress(decrypted)
    elif compression_type == 0x06:  # BZ2
        decompressed = bz2.decompress(decrypted)
    else:  # UNCOMPRESSED
        decompressed = decrypted

    # Step 5: Split into packets
    packets = decompressed.split(b'\n')

    # Step 6: Parse each packet
    for packet in packets:
        if len(packet) == 0:
            continue
        packet_id = packet[0] - 32  # GCHAR decode
        packet_data = packet[1:]
        handle_packet(packet_id, packet_data)
```
