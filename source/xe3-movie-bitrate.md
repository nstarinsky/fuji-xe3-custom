# X-E3 1.32 movie bitrate and recording-time limits

Static reads of the X-E3 1.32 image (`stock_image('xe3-132')`, device selector 2 addresses) and of the owner's
internal-flash backup `XE3F_001.IMG` (2026-11-27). No camera use. Date: 2026-11-30.

## Result

The movie bitrate and the per-clip time limit are **per-mode values in the camera's parameter store**, not code
constants. The store is a RAM block filled at boot from internal flash; stock reads it through small accessors. A mod
can therefore change them without writing flash, by answering those reads for the movie ids. The X-H1 (same
X-Processor Pro, same X-Trans III sensor) records 4K at 200 Mbps, so the encoder can go higher than the X-E3's 100.

## Parameter store

| Item | Address | Notes |
| --- | --- | --- |
| Store pointer | `*(0x10663cc)` | byte array indexed by parameter id (ids below `0x1a0000` map 1:1, `0xce81dc`) |
| Init | `0xce842c` | clears `0x200000` bytes, then applies the 143 defaults at `0xfac02c` ({u16 id, u8 value}, 4-byte entries) |
| Read u8 | `0xce8260` | `store[id]` |
| Read u16 | `0xce8500` | little-endian, `id`, `id + 1` |
| Read u24 | `0xce8528` | u16 at `id`, byte at `id + 2` |
| Read u32 | `0xce854c` | two u16 |
| Flash image | NOR offset `0xc0000` | all 143 defaults match at this base; the movie ids below are set there |

## Movie mode table `0x19fc87c` (25 rows x 40 bytes)

`{u32 code (fps << 16 | fps index << 8 | size), u32 fps, u32 rate x 1000, u32 flag, u32 id_time, u32 id_time2,
u32 id_nominal_bitrate, u32 audio 0x0202bb80 (48 kHz, 2 ch, 16 bit), 0, 0x00100000}`.
Sizes `05` and `04` are the two 4K rows sets, `03` FHD, `02` HD, `00` a 640x480-class set. The only code reference is
the literal `0x175a0a4` (row 1) loaded at `0x1759f38`: `0x1759ed8` walks the rows at boot, reads `id_nominal_bitrate`
with `0xce8528`, x1024 bits/s, /8 bytes/s, and builds a per-mode size table in RAM (`0x1dfa740`, `0xb64` bytes).

## Encoder table `0x1af9510` (25 entries x 0x38 bytes, ends with 0xff)

`0x173e1a0` picks the entry whose bytes 0..2 match the current mode and fills the encoder's settings block
(`*(r5 + 0x37d0)`): `+0xca..+0xce` width, height, rate x 100; `+0xd0` the **u24 at entry +0x0c** (target bitrate);
`+0xd4` the u16 at entry +0x10 or +0x14 (chosen by `[r5 + 0x746]`; the time limit); `+0xd6`/`+0xd7` bytes at ids
`+0x18`/`+0x1c` (30/15 etc.: GOP-like); `+0xd8`/`+0xd9` table bytes.

| Mode | Target bitrate id (u24) | Value in flash | Nominal id (u24, buffers) | Value | Time-limit id (u16) | Value |
| --- | --- | --- | --- | --- | --- | --- |
| 4K 29.97 | `0x8ebb` | 99328 (97.0 Mbps) | `0x8efa` | 102400 (100) | `0x8e6a` / `0x8e78` | 599 s / 1797 s |
| 4K 25 | `0x8ebe` | 99328 | `0x8efd` | 102400 | `0x8e6c` / `0x8e7a` | 600 / 1799 |
| 4K 24, 23.98 | `0x8ec1` | 99328 | `0x8f00` | 102400 | `0x8e6e` / `0x8e7c` | 600 / 1799 |
| FHD 59.94..23.98 | `0x8ec4`..`0x8ed0` | 35758 (34.9 Mbps) | `0x8f03`..`0x8f0f` | 36864 (36) | `0x8e86`..`0x8e8e` | 899 / 900 s |
| HD 59.94..23.98 | `0x8ed3`..`0x8edf` | 17879 (17.5 Mbps) | `0x8f12`..`0x8f1e` | 18432 (18) | `0x8e9e`..`0x8ea6` | 1797 / 1799 |
| 640x480 | `0x8ee8`.. | 2979 | `0x8f21`.. | 3072 | `0x8eae`.. | 7200 |

Units are kbit/s with 1024 bits per kbit. The time limits are the stock 10 min (4K) and 15 min (FHD).

## How a mod could change them

Entry hooks on `0xce8528` (u24) and `0xce8500` (u16) can answer the movie ids with other values; every stock reader
then agrees (encoder setup and the boot-time size table). Caveats, all to be measured on the camera:

- The size table is built at boot from the nominal ids, before SETTINGS.JSN is read. A bitrate above the nominal needs
  the nominal raised from the first read (a fixed choice in the build), or the encoder could outrun its buffers.
- Card speed: 200 Mbps needs a V30/U3 card that sustains it.
- Heat: the time limit is also thermal headroom; the camera still has its own temperature shutdown.
- Lower bitrates (space saving) stay inside the stock buffers and are the safe first step.
