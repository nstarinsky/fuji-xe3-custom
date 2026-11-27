# V1 Standart (FujiMod v19 for Fujifilm X-E3 1.32)

Primary daily FujiMod build for **Fujifilm X-E3 (firmware 1.32)**. Includes a full bundle of **21 mods**, a ready-to-use base camera configuration (`SETUP.JSN`), preconfigured `SETTINGS.JSN`, and **8 JPEG recipes**.

> [!IMPORTANT]
> This build contains **no SPI NOR writing code whatsoever**. It is completely read-only with respect to internal flash and safe for testing, daily shooting, and creating full NOR backups.

> [!CAUTION]
> **Disclaimer — Use at Your Own Risk:** This is an unofficial firmware modification provided "as is", with no warranty of any kind. You are solely responsible for any risks, data loss, or issues that may occur on your camera.

---

## Included Mods (21)

### Film Simulations, Color & Recipes
- **`film-sims`** — adds `ETERNA`, `Classic Neg.`, `ETERNA Bleach Bypass`, `Nostalgic Neg.`, `REALA ACE`, `Neutral`, and `Warm Chrome (Leica X)`.
- **`card-films`** — loads additional custom film profiles from the SD card (`FUJIMOD/FILMS`).
- **`hide-films`** — hides unused film simulations from the selection menu.
- **`recipes`** — one-step recipe import from `FUJIMOD/RECIPES/` into custom slots `C1–C7`, including `AUTO UPDATE CUSTOM SETTING` and proper persistence of `I.Q.` settings and `WB SHIFT R/B`.
- **`tone-steps`** — extended `HIGHLIGHT TONE` and `SHADOW TONE` control with half-step increments.
- **`color-chrome`** — `Color Chrome Effect` and `Color Chrome FX Blue`.
- **`film-grain`** — expanded grain size and roughness controls.
- **`clarity`** — `CLARITY` micro-contrast adjustment.
- **`noise-reduction`** — extended noise reduction range (down to `-5` / `-6`).
- **`jpeg-max`** — **`ULTRA FINE`** JPEG quality mode (+ `ULTRA FINE + RAW`).

### Creative Effects
- **`halation`** — `HALATION` (warm highlight glow) and `MIST` diffusion filter effects.
- **`film-borders`** — film border overlays (`INSTANT`, 35mm, etc.; global setting).
- **`date-stamp`** — classic film-camera date imprint (global setting).

### Shooting, AF & Usability
- **`snap-focus`** — quick zone-focus (`SNAP FOCUS`) at a preset distance.
- **`af`** — improved AF miss behavior (configured to `last_good` in `SETTINGS.JSN`).
- **`auto-lever-movie`** — repurposes the `AUTO` lever for instant movie mode switching.
- **`shutter-sound`** — custom shutter sound control.
- **`date-folders`** — automatically organizes photos into date-based folders.
- **`menu-order`** — organizes FujiMod entries cleanly inside the native menu.

### Service & Diagnostics
- **`internal-data-backup`** — full 128 MiB SPI NOR backup (`134,217,728` bytes) with a fix for the stock X-E3 `flash_read` (`0xc5d5bc`) boundary bug that previously aborted at block 1023/1024.
- **`boot-source`** — shows the current boot source (SD vs. stock) in the menu.

---

## Preloaded Recipes (`FUJIMOD/RECIPES/`)

1. `TOKYO.JSN` — **Tokyo Summer** (Jamie Chance)
2. `REGGIE.JSN` — **Reggie's Portra** (Reggie Ballesteros)
3. `P800V3.JSN` — **Portra 800 v3** (Ritchie Roesch)
4. `P800HARM.JSN` — **Portra 800 Harm** (Benedicto Hartono)
5. `TRIX400.JSN` — **Kodak Tri-X 400** (Anders Lindborg)
6. `HIGHEND.JSN` — **High End** (Christophe Schmitt)
7. `LASTROLL.JSN` — **Last Summer Roll** (De Luca Emanuele)
8. `YINYANG.JSN` — **YinYang** (FranksRandomSnaps)

---

## Installation & Booting

1. Prepare an **SDHC ≤ 32 GB** card formatted as **`FAT32` + `MBR`** (see [SD Card Requirements](../README.md#sd-card-requirements--preparation)).
2. Copy everything from this folder **directly into the root of the SD card**:
   - `ffboot.bin`
   - `ffsys.bin`
   - `FMPATCH.BIN`
   - `FUJIMOD/` folder
3. Power on the camera:
   - **Without NOR autostart installed:** hold **`Fn1`** + press the **rear command dial** + flip the power switch to **`ON`**.
   - **With NOR autostart already installed:** simply turn the camera **`ON`** normally.

> [!TIP]
> If you already have a working card and only want to update the build while keeping your settings, replace only **`/FMPATCH.BIN`** and leave your existing `FUJIMOD/` folder untouched.

---

## Creating a Full 128 MiB Internal Memory Backup

1. Make sure the battery is charged and the SD card has at least 200 MB of free space.
2. Go to **`SET UP → BACK UP INTERNAL DATA`** and confirm.
3. Do not power off the camera until **`DONE`** appears on screen (with the image CRC32).
4. Copy **`XE3F_001.IMG`** (`134,217,728` bytes) from the root of the SD card to a safe location.

---

## Checksums (SHA-256)

- `FMPATCH.BIN` (`594,444` B): `9d16d3907bf370d81fd4ee6d5ed29f2f634230b281123db27ff99cbe942113a7`
- `ffboot.bin` (`71,680` B): `da43102689e3c8c5193ff3785cddb6949ccd1d0921a95ddc024ad59dfeb632db`
- `ffsys.bin` (`2,048` B): `7aa79e97c654e533889ecd2570892a05ccd0cd6b5f26aa6d62c214165b90d0c7`
