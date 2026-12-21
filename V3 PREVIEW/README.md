# V3 Preview · FujiMod v132 for X-E3 1.32

[**Інструкція з фото та прикладами**](Guide.md) · DEPTH, AF-C та LAN Gallery.

**Experimental SD patch for existing FujiMod users.** The build passed an offline image check. This revision has not been tested on a physical camera. Keep your previous working patch and settings. The older [V2 package](../V2%20UPDATE/) remains available.

## AUTO lever

The lever no longer forces movie mode, including at startup. For the camera's original behavior select **SET UP → FUJIMOD SETTINGS → CONTROLS → AUTO LEVER → FUNCTION → DEFAULT**. Existing custom assignments are preserved. You can still select video using DRIVE.

## Updating

Use this patch only with an existing compatible X-E3 1.32 SD setup. Power off, back up the card, replace only the root `FMPATCH.BIN`, and leave the loader and `FUJIMOD` directory in place. To revert, restore the previous patch and settings with the camera off. No installer is included. Verify the file with [SHA256.txt](SHA256.txt).

## What's changed since V2

The AF menu includes AF PRECISION and experimental FAR FAST. FAR FAST can raise the drive speed on long near-to-far movements. An improvement in speed or accuracy has not been established. PDAF LINK aligns a tracking overlay with active AF-C areas. Use DIAGNOSTICS to export `FUJIMOD/XE3LOG.JSN`. Added film icons use the existing Live View status slot. The seven built-in choices are ETERNA, Classic Neg., ETERNA Bleach Bypass, Nostalgic Neg., REALA ACE, Neutral and Warm Chrome.

Wi-Fi and LAN galleries are experimental. Use a trusted network. CLEAN SD CARD deletes media. Back up files before using it.

## All 39 mods

These are the feature modules in the build. The 92 supporting libraries are excluded from the count. Some features share a menu, and others have no menu row.

| # | Build ID | Function |
|---:|---|---|
| 1 | `film-sims` | Seven extra simulations and their Live View icons |
| 2 | `card-films` | Load film profiles from the card |
| 3 | `hide-films` | Hide unused film choices |
| 4 | `recipes` | C1–C7 recipes, library, import and movie recipe |
| 5 | `tone-steps` | Half steps for highlights and shadows |
| 6 | `tone-curve` | Graphical tone curve editor |
| 7 | `noise-reduction` | Extended noise reduction settings |
| 8 | `color-chrome` | Color Chrome Effect and FX Blue |
| 9 | `monochromatic-color` | Warm/cool and magenta/green monochrome tint |
| 10 | `film-grain-xpp` | Grain strength and size |
| 11 | `clarity` | Local contrast adjustment |
| 12 | `depth-xpp` | Adaptive luminance contrast and optional vignette |
| 13 | `halation-xpp` | Halation and mist diffusion |
| 14 | `film-borders-xpp` | Film-style frames and negative effect |
| 15 | `light-leaks-xpp` | Light leaks and aged film controls |
| 16 | `date-stamp-xpp` | Date imprint with position, color and format |
| 17 | `jpeg-max` | Ultra Fine JPEG quality, including RAW + JPEG |
| 18 | `af-xpp` | AF RANGE, AF MISS, AF PRECISION, FAR FAST, AF-C tracking and focus diagnostics |
| 19 | `snap-focus` | Preset focus distance in manual focus mode |
| 20 | `focus-peaking-xpp` | Peaking, zebra, false color, monochrome view, frame lines and recording border |
| 21 | `highlight-meter` | Highlight-weighted metering |
| 22 | `d-range-priority` | Dynamic range priority |
| 23 | `es-ext-iso-xpp` | Extended ISO choices with the electronic shutter |
| 24 | `aspect-ratio` | Extra image aspect ratios |
| 25 | `framing-guideline` | Additional composition guides |
| 26 | `surround-view` | See outside the selected frame |
| 27 | `f-log` | F-Log movie recording |
| 28 | `movie-film` | Separate movie film simulation |
| 29 | `accel-stab-xpp` | Accelerometer sampling, motion logs and optional OIS gyro probe |
| 30 | `controls` | Button, dial and selector assignments including AUTO LEVER |
| 31 | `menu-order-xpp` | Organize mod entries in camera menus |
| 32 | `menu-theme-xpp` | Menu icons and Q menu opacity |
| 33 | `shutter-sound-xpp` | Selectable shutter sounds |
| 34 | `date-folders-xt20` | Date-based storage folders |
| 35 | `wifi-playback-xpp` | Wireless transfer shortcuts in playback |
| 36 | `wifi-ap-xpp` | Wi-Fi and LAN gallery for JPEG or JPEG + RAF |
| 37 | `settings-backup-xpp` | Five backup slots, touch menu, eye sensor delay, diagnostics and media cleanup |
| 38 | `internal-data-backup-xpp` | Internal flash backup to SD |
| 39 | `boot-source-xpp` | Select FujiMod or stock boot |

Based on [x70view](https://github.com/justjake/x70view).
