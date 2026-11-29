# V2 UPDATE (FujiMod v46 for Fujifilm X-E3 1.32)

Second major build for **Fujifilm X-E3 (firmware 1.32)**, following [V1 Standart](../V1%20Standart/) (FujiMod v19). It has **33 mods** (V1: 21), the same 8 recipes, a recipe library file (`RECIPES.DAT`) and the same base camera setup (`SETUP.JSN`).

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

---

## Installation

1. Use an **SDHC ≤ 32 GB** card formatted as **`FAT32` + `MBR`** (see [SD Card Requirements](../README.md#sd-card-requirements--preparation)).
2. Copy everything from this folder to the **root** of the SD card: `ffboot.bin`, `ffsys.bin`, `FMPATCH.BIN`, `FUJIMOD/`.
3. Power on as with V1 (`Fn1` + rear dial press + ON, or normally with NOR autostart).

> [!TIP]
> **Upgrading from V1 and keeping your settings:** replace only `FMPATCH.BIN` and add `FUJIMOD/RECIPES.DAT`. Leave your existing `FUJIMOD/SETTINGS.JSN` alone.

To restore the base setup: **SET UP → IMPORT CAMERA SETUP** (this overwrites C1–C7, the Q menu and Fn buttons).

To revert, put V1's `FMPATCH.BIN` back. The boot files are the same.

---

## Checksums (SHA-256)

- `FMPATCH.BIN` (`853888` B): `5798e17cc76701ebd79d87a228e5804ec6b54e6d11f717270d2949cf4884eaf5`
- `ffboot.bin` (`71,680` B): `da43102689e3c8c5193ff3785cddb6949ccd1d0921a95ddc024ad59dfeb632db`
- `ffsys.bin` (`2,048` B): `7aa79e97c654e533889ecd2570892a05ccd0cd6b5f26aa6d62c214165b90d0c7`
- `FUJIMOD/RECIPES.DAT`: `65497933e3ca201c446b5be93722a5ebbb65d2ed3be4752465ad747ba20bf198`
