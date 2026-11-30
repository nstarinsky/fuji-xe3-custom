# V2 UPDATE (FujiMod v48 for Fujifilm X-E3 1.32)

Second major build for **Fujifilm X-E3 (firmware 1.32)**, replacing V1 Standart (FujiMod v19). It has **35 mods** (V1: 21), 12 recipes, a recipe library file (`RECIPES.DAT`) and the same base camera setup (`SETUP.JSN`).

> [!IMPORTANT]
> Like V1, this build contains **no SPI NOR writing code**. It runs from the SD card and is read-only with respect to internal flash.

> [!CAUTION]
> **Disclaimer — Use at Your Own Risk:** This is an unofficial firmware modification provided "as is", with no warranty of any kind. Features marked **experimental** are not yet confirmed on a camera.

---

## What's New Compared to V1

### New mods (12)
- **`controls`** — remap dials and buttons. **Rear command dial adjusts exposure compensation** when the EV dial is on **C** (as the front dial does). The firmware's front/rear dial assignment, which was swapped, is fixed.
- **`tone-curve`** — X100VI-style TONE CURVE screen (curve on a grid, H/S columns).
- **`d-range-priority`** — D-Range Priority (AUTO / WEAK / STRONG) for bright scenes.
- **`highlight-meter`** — **HIGHLIGHT** metering mode in PHOTOMETRY (protects highlights). *Experimental.*
- **`es-ext-iso`** — extended ISO **L100–L160** (and optionally H) on the electronic shutter. Plus **AUTO1 MIN ISO** (L100/L125/L160). *AUTO1 MIN ISO is experimental and not effective yet.*
- **`monochromatic-color`** — Mono Warm/Cool and Magenta/Green tint.
- **`light-leaks`** — film light-leak effect.
- **`aspect-ratio`** — extra aspect ratios (5:4, 65:24, …) with matching JPEG, Exif and preview crops.
- **`framing-guideline`** — more framing guides (golden ratio, etc.).
- **`surround-view`** — semi-transparent surround view outside the frame.
- **`f-log`** — F-Log for video.
- **`settings-backup`** — **SETTINGS BACKUP** (5 slots for all camera + FujiMod settings), **CLEAN SD CARD** (deletes photos/videos, keeps `FUJIMOD` and the boot files), **TOUCH SCREEN SETTING** shortcut, **TOUCH MENU** and diagnostics export (`FUJIMOD/XE3LOG.JSN`).

### New features and changes in existing mods
- **Recipes:** C1–C7 recipe slots with Grain / Color Chrome / Tone / WB per slot. **WB shift is stored per WB mode**, and the red screen after switching from a B&W to a color recipe is fixed. Auto-update no longer corrupts recipes. Joystick navigation in mod menus.
- **RECIPE LIBRARY** (I.Q. menu) — browse `FUJIMOD/RECIPES.DAT` and save a recipe to any C1–C7 slot. Up/down navigation is fixed.
- **IMPORT CAMERA SETUP** — applies `SETUP.JSN` (C1–C7, Q menu, Fn buttons) through the camera's own menus.
- **tone-steps:** HIGHLIGHT down to **−4** (beyond stock −2: a software extension of the curve).
- **film-grain:** WEAK/STRONG × SMALL/LARGE (LARGE adds a software texture).
- **clarity:** fixed over-strong blotching on X-E3.
- **color-chrome / clarity:** use both CPU cores. *Experimental.*
- **af:** AF RANGE, AF MISS (last good / hyperfocal) and an AF SPEED option. Logs show the X-E3's PDAF already finishes in one pass, so FAST/TURBO has nothing to shorten in normal light.
- **Touch menu:** tap a row to move the cursor, tap again for OK, swipe to scroll, tap the left strip for back. The X-E3 never supported touch in menus. *Experimental, still being calibrated.*

### Added in v47–v48 (video and live view)
- **`movie-film`** — separate film simulation for movies (MOVIE SET-UP → FILM SIMULATION). *Experimental.*
- **`focus-peaking`** — dual-color focus peaking in MF, plus **ZEBRA** (90/95/100%), **FRAME LINES** (2.39 / 1.85 / 16:9 / 9:16 / 4:5 / 1:1) and a red **REC FRAME** while recording (AF/MF → FOCUS & SCENE → PEAKING & ZEBRA). *Experimental.*
- Four new recipes: Eterna 250D, Summer Chrome, Kodachrome 64, Nuve Chrome.
- AUTO1 MIN ISO was removed from the menu (it had no effect).

---

## Mods Carried Over from V1 (21)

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

## Installation

1. Use an **SDHC ≤ 32 GB** card formatted as **`FAT32` + `MBR`** (see [SD Card Requirements](../README.md#sd-card-requirements--preparation)).
2. Copy everything from this folder to the **root** of the SD card: `ffboot.bin`, `ffsys.bin`, `FMPATCH.BIN`, `FUJIMOD/`.
3. Power on: **without NOR autostart** hold `Fn1` + press the rear command dial + flip the power switch to `ON`; **with NOR autostart** just turn the camera `ON`.

> [!TIP]
> **Upgrading from V1 and keeping your settings:** replace only `FMPATCH.BIN` and add `FUJIMOD/RECIPES.DAT`. Leave your existing `FUJIMOD/SETTINGS.JSN` alone.

To restore the base setup: **SET UP → IMPORT CAMERA SETUP** (this overwrites C1–C7, the Q menu and Fn buttons).

To revert to V1 (FujiMod v19), take its `FMPATCH.BIN` from this repository's git history (commit 66aa30a). The boot files are the same.

---

## Creating a Full 128 MiB Internal Memory Backup

1. Make sure the battery is charged and the SD card has at least 200 MB of free space.
2. Go to **`SET UP → BACK UP INTERNAL DATA`** and confirm.
3. Do not power off the camera until **`DONE`** appears on screen (with the image CRC32).
4. Copy **`XE3F_001.IMG`** (`134,217,728` bytes) from the root of the SD card to a safe location.

---

## Checksums (SHA-256)

- `FMPATCH.BIN` (`877716` B): `e1298a7adb53f511c22edbc71b98a7b4162a03566b797665a96b40eb61872b1a`
- `ffboot.bin` (`71,680` B): `da43102689e3c8c5193ff3785cddb6949ccd1d0921a95ddc024ad59dfeb632db`
- `ffsys.bin` (`2,048` B): `7aa79e97c654e533889ecd2570892a05ccd0cd6b5f26aa6d62c214165b90d0c7`
- `FUJIMOD/RECIPES.DAT` (11 recipes): `3a3a1e15afabef2b79753b962a62c3b6041e83d035aed21a2891f9a033c6d805`
