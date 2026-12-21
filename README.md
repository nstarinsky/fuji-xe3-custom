# Fuji X-E3 Custom (FujiMod for Fujifilm X-E3 1.32)

## Screenshots and photo examples

These screenshots show simulator sessions from several FujiMod revisions. Menu labels and available options can vary by build.

### DEPTH on the same photo

| DEPTH OFF | DEPTH MEDIUM |
| --- | --- |
| ![DEPTH OFF](V3%20PREVIEW/examples/depth-OFF.jpg) | ![DEPTH MEDIUM](V3%20PREVIEW/examples/depth-MEDIUM.jpg) |

### AF-C tracking demo

![Experimental AF-C tracking on a synthetic scene](V3%20PREVIEW/examples/afc-v122.gif)

The animation shows the experimental visual box in the v122 simulator.

### Camera menus

<details><summary>Shooting and Quick Menu</summary>

<img src="V3%20PREVIEW/examples/menus/stock116-iq.png" width="46%" alt="I.Q." title="I.Q."> <img src="V3%20PREVIEW/examples/menus/stock116-live.png" width="46%" alt="Live View" title="Live View">

<img src="V3%20PREVIEW/examples/menus/stock116-q.png" width="46%" alt="Quick Menu" title="Quick Menu"> <img src="V3%20PREVIEW/examples/menus/stock116-setup.png" width="46%" alt="Setup tabs" title="Setup tabs">

</details>

<details><summary>FujiMod Settings and controls</summary>

<img src="V3%20PREVIEW/examples/menus/f5ui-fm.png" width="46%" alt="FujiMod Settings" title="FujiMod Settings"> <img src="V3%20PREVIEW/examples/menus/f5ui-controls.png" width="46%" alt="Controls" title="Controls">

<img src="V3%20PREVIEW/examples/menus/f5ui-lever.png" width="46%" alt="AUTO lever" title="AUTO lever"> <img src="V3%20PREVIEW/examples/menus/f5ui-icons.png" width="46%" alt="Icon settings" title="Icon settings">

<img src="V3%20PREVIEW/examples/menus/f5ui-opacity.png" width="46%" alt="Quick Menu opacity" title="Quick Menu opacity"> <img src="V3%20PREVIEW/examples/menus/f5ui-backup.png" width="46%" alt="Backup settings" title="Backup settings">

</details>

<details><summary>Recipes and custom slots</summary>

<img src="V3%20PREVIEW/examples/menus/lib105final-library.png" width="46%" alt="Recipe Library" title="Recipe Library"> <img src="V3%20PREVIEW/examples/menus/lib105final-page2.png" width="46%" alt="Recipe details" title="Recipe details">

<img src="V3%20PREVIEW/examples/menus/lib105final-slots.png" width="46%" alt="Custom slots" title="Custom slots"> <img src="V3%20PREVIEW/examples/menus/lib105final-confirm.png" width="46%" alt="Save confirmation" title="Save confirmation">

</details>

<details><summary>DEPTH controls</summary>

<img src="V3%20PREVIEW/examples/menus/depthmenu-depth.png" width="46%" alt="DEPTH in I.Q." title="DEPTH in I.Q."> <img src="V3%20PREVIEW/examples/menus/depthmenu-page.png" width="46%" alt="DEPTH settings" title="DEPTH settings">

<img src="V3%20PREVIEW/examples/menus/depthmenu-choices.png" width="46%" alt="Strength choices" title="Strength choices"> <img src="V3%20PREVIEW/examples/menus/depthmenu-medium.png" width="46%" alt="MEDIUM strength" title="MEDIUM strength">

</details>

<details><summary>Autofocus and playback</summary>

<img src="V3%20PREVIEW/examples/menus/finalmenu-af.png" width="46%" alt="AF/MF menu" title="AF/MF menu"> <img src="V3%20PREVIEW/examples/menus/finalmenu-box.png" width="46%" alt="Experimental AF-C visual box" title="Experimental AF-C visual box">

</details>

<details><summary>RAW conversion</summary>

<img src="V3%20PREVIEW/examples/menus/raw105final-playmenu.png" width="46%" alt="Playback menu" title="Playback menu"> <img src="V3%20PREVIEW/examples/menus/raw105final-conversion.png" width="46%" alt="RAW conversion" title="RAW conversion">

<img src="V3%20PREVIEW/examples/menus/raw105final-preview.png" width="46%" alt="Conversion preview" title="Conversion preview">

</details>

<details><summary>Wi-Fi transfer and LAN Gallery</summary>

<img src="V3%20PREVIEW/examples/menus/wifi105final-playmenu.png" width="46%" alt="Image transfer menu" title="Image transfer menu"> <img src="V3%20PREVIEW/examples/menus/wifi105final-pick.png" width="46%" alt="File format" title="File format">

<img src="V3%20PREVIEW/examples/menus/wifi105final-selected.png" width="46%" alt="Selected images" title="Selected images">

</details>

<details><summary>LAN Gallery settings</summary>

<img src="V3%20PREVIEW/examples/menus/lan115-fm.png" width="46%" alt="FujiMod Settings" title="FujiMod Settings"> <img src="V3%20PREVIEW/examples/menus/lan115-armed.png" width="46%" alt="LAN selection" title="LAN selection">

</details>

[Read the illustrated guide](V3%20PREVIEW/Guide.md)

[**FujiMod v133 source update**](Source/) contains the source patch and its base revision. The downloadable V3 Preview below is v132.

[**V3 Preview · FujiMod v132**](V3%20PREVIEW/) adds the latest [39-mod catalog](V3%20PREVIEW/#all-39-mods) and an experimental SD patch for existing users. The AUTO lever no longer forces movie mode. The [V2 package](V2%20UPDATE/) and optional NOR installer are unchanged.

> [!IMPORTANT]
> All builds are **strictly for Fujifilm X-E3 running official firmware `1.32`**. Verify your camera's firmware version before proceeding (hold **DISP/BACK** while turning the camera on).

> [!CAUTION]
> **Disclaimer — Use at Your Own Risk:** This is an unofficial, experimental firmware modification not affiliated with or endorsed by Fujifilm. Flashing or running custom firmware — especially modifying internal SPI NOR flash (`NOR autoload from SD`) — carries inherent risks, including data loss, unstable behavior, voiding your warranty, or permanently bricking your camera. **You assume full and sole responsibility for any damage or issues resulting from using these files.** Always create a full 128 MiB NOR backup and keep a tested Recovery SD card before making any changes.

---

## Builds in This Repository

| Folder | Purpose | Writes to NOR | When to Use |
| --- | --- | --- | --- |
| [**V3 PREVIEW**](V3%20PREVIEW/) | FujiMod v132 · [All 39 mods](V3%20PREVIEW/#all-39-mods) | No installer included | Testing with an existing compatible SD setup |
| [**`V2 UPDATE/`**](V2%20UPDATE/) | FujiMod v48 (35 mods, 12 recipes): see [V2 mods](#v2-mods) below and its README | **No** (completely read-only) | Daily shooting |
| [**`NOR autoload from SD/`**](NOR%20autoload%20from%20SD/) | One-time installer/uninstaller for SD-card autostart in SPI NOR Block 0 | **Yes** (opt-in via `SETTINGS.JSN`) | Once, so the camera boots into FujiMod on a normal **ON** switch without holding buttons (or to roll back to stock) |

---

## V2 mods

✅ = verified on a camera · ⚠️ = experimental / not yet verified on a camera · 🆕 = added or reworked in V2

### Film simulations, color & recipes
| Mod | What it does |
| --- | --- |
| `film-sims` | Extra films: Classic Neg., ETERNA, ETERNA Bleach Bypass, Nostalgic Neg., REALA ACE, Neutral, Warm Chrome |
| `card-films` | Custom film profiles from the SD card (`FUJIMOD/FILMS`) |
| `hide-films` | Hide unused films from the picker |
| `recipes` 🆕 | C1–C7 recipe slots, IMPORT CAMERA SETUP, auto-update, WB shift per WB mode; **RECIPE LIBRARY** (browse `RECIPES.DAT`, save to any slot) ✅ |
| `tone-steps` | Highlight/Shadow in half steps; Highlight down to −4 |
| `tone-curve` 🆕 | X100VI-style TONE CURVE screen |
| `color-chrome` | Color Chrome Effect and FX Blue (software, both CPU cores) |
| `film-grain` | Grain WEAK/STRONG × SMALL/LARGE |
| `clarity` | Clarity −5…+5 |
| `noise-reduction` | Extended NR range |
| `monochromatic-color` 🆕 | Mono Warm/Cool, Magenta/Green |
| `jpeg-max` | ULTRA FINE JPEG (+RAW) |

### Effects
| Mod | What it does |
| --- | --- |
| `halation` | Halation and Mist filter |
| `light-leaks` 🆕 | Film light leaks |
| `film-borders` | Film borders |
| `date-stamp` | Film-style date stamp |

### Exposure & ISO
| Mod | What it does |
| --- | --- |
| `d-range-priority` 🆕 | D-Range Priority (AUTO/WEAK/STRONG) |
| `highlight-meter` 🆕 | HIGHLIGHT metering mode ⚠️ |
| `es-ext-iso` 🆕 | ISO L100–L160 (and H) on the electronic shutter |

### Focus & live view
| Mod | What it does |
| --- | --- |
| `af` | AF RANGE, AF MISS (last good / hyperfocal), AF SPEED (no measurable gain on X-E3) |
| `snap-focus` | Zone focus at a preset distance |
| `focus-peaking` 🆕 | Dual-color peaking, **ZEBRA** 90/95/100%, **FRAME LINES** (2.39/1.85/16:9/9:16/4:5/1:1), red **REC FRAME** ⚠️ |
| `framing-guideline` 🆕 | Golden ratio, spirals, dynamic symmetry |
| `surround-view` 🆕 | Semi-transparent surround outside the frame |
| `aspect-ratio` 🆕 | Extra aspect ratios (5:4, 65:24, …) with matching JPEG/Exif crops |

### Controls
| Mod | What it does |
| --- | --- |
| `controls` 🆕 | Dial/button remapping; front/rear dial fix ✅; **rear dial sets exposure compensation at EV dial C** ✅ |
| `auto-lever-movie` | AUTO lever as a photo/movie switch |
| `menu-order` | Mod rows placed in the native menus (PEAKING & ZEBRA page) |

### Video
| Mod | What it does |
| --- | --- |
| `f-log` | F-Log recording |
| `movie-film` 🆕 | Separate film simulation for movies ⚠️ |

### Service
| Mod | What it does |
| --- | --- |
| `settings-backup` 🆕 | SETTINGS BACKUP (5 slots); **CLEAN SD CARD** (keeps `FUJIMOD` and boot files) ✅; **TOUCH SCREEN SETTING** shortcut ✅; **TOUCH MENU** (tap/swipe menu navigation) ⚠️; diagnostics export (`FUJIMOD/XE3LOG.JSN`) |
| `internal-data-backup` | Full 128 MiB SPI NOR backup |
| `boot-source` | Shows SD vs. stock boot |
| `date-folders` | Date-named DCIM folders |
| `shutter-sound` | Shutter sound control |

### Research notes (not mods yet)
- **Movie bitrate and 10/15-minute clip limit** — found as per-mode values in the camera's parameter store; a mod is planned.
- **Shutter angle** — v48 logs the movie frame-rate and shutter codes needed to build it.

---

## SD Card Requirements & Preparation

The full setup instructions below cover V2. For the v132 patch, follow the [V3 update steps](V3%20PREVIEW/#updating).

The camera's **X-Processor Pro Boot ROM** is strict about SD card formatting. If a card does not meet the requirements below, the camera will ignore it and boot stock firmware.

### 1. Choosing a Card
- **Recommended:** a reliable **SDHC card up to 32 GB** (e.g., 8 / 16 / 32 GB, UHS-I).
- **File system:** must be **`FAT32`** (or `FAT16`).
- **Partition scheme:** must be **`MBR` (Master Boot Record)**.
- **Not supported:** **`exFAT`** and **`GPT` (GUID Partition Table)** — the X-E3 Boot ROM does not mount `exFAT` or GPT partitions. Out-of-the-box SDXC cards (64+ GB) will not boot unless explicitly reformatted to `FAT32` + `MBR`, so **SDHC ≤ 32 GB** is strongly recommended for reliability.

### 2. Formatting the Card
- **Easiest method (SDHC ≤ 32 GB):** format the card in-camera (`SET UP → USER SETTING → FORMAT`), then copy the FujiMod files to the root of the card on your computer.
- **macOS (Terminal):**
  1. Find your SD card device (`diskutil list` — double-check the disk identifier!).
  2. Run:
     ```sh
     diskutil eraseDisk FAT32 FUJIMOD MBRFormat /dev/diskN
     ```
- **macOS (Disk Utility):** select the physical card device (`View → Show All Devices`) → **Erase** → Format: **`MS-DOS (FAT)`**, Scheme: **`Master Boot Record`**.
- **Windows:** for cards ≤ 32 GB, standard **`FAT32`** format with **MBR**. For cards > 32 GB, use **Rufus** (*Non bootable*, *MBR*, *Large FAT32*) or **GUIFormat**.

> [!WARNING]
> **Do not format the card in-camera after copying FujiMod!** In-camera formatting wipes `ffboot.bin`, `ffsys.bin`, `FMPATCH.BIN`, and the `FUJIMOD/` folder (including your settings and recipes). To free up space, delete photos via Playback (`ERASE → ALL FRAMES`) or clear `DCIM/` on your computer.

### 3. Root File Layout
Copy all contents from your chosen build folder (`V2 UPDATE/` or `NOR autoload from SD/`) **directly into the root of the SD card** (not inside a subfolder):

```text
SD_CARD/
├── ffboot.bin          # SD Boot v2 second-stage loader (71,680 B)
├── ffsys.bin           # Boot ROM header & verification image (2,048 B)
├── FMPATCH.BIN         # FujiMod build for X-E3 1.32
└── FUJIMOD/
    ├── SETTINGS.JSN    # Mod settings, C1–C7 custom slots & film selections
    ├── SETUP.JSN       # Base camera button, Q-menu & profile setup
    └── RECIPES/        # 8 ready-to-import JPEG recipes for C1–C7
        ├── HIGHEND.JSN
        ├── LASTROLL.JSN
        ├── P800HARM.JSN
        ├── P800V3.JSN
        ├── REGGIE.JSN
        ├── TOKYO.JSN
        ├── TRIX400.JSN
        └── YINYANG.JSN
```

### 4. Camera Boot Behavior (After Installing Autostart)
| SD Slot State on Normal Power-On (`ON`) | What Boots |
| --- | --- |
| `FAT32 + MBR` card with `ffsys.bin` + `ffboot.bin` + `FMPATCH.BIN` | **Automatically boots FujiMod** |
| Regular SD card (without `ffsys.bin`/`ffboot.bin`, or `exFAT`) | **Stock X-E3 1.32 firmware** |
| Camera powered on **with no SD card inserted** | **Stock X-E3 1.32 firmware** |

---

## Recommended Step-by-Step Workflow

### Step 1. First Boot with [`V2 UPDATE`](V2%20UPDATE/)
1. Prepare a `FAT32 + MBR` SD card and copy all files from [`V2 UPDATE/`](V2%20UPDATE/) to its root.
2. Insert the card into the powered-off camera.
3. Trigger SD boot: **hold `Fn1`**, **press the rear command dial** (click it in), and while holding both, **flip the power switch to `ON`**.
4. The camera will boot into FujiMod. Verify it is active via **`SET UP → BOOT SOURCE`** (should show SD boot) or by checking for added film simulations (e.g., `CLASSIC Neg.`).

### Step 2. Create a Full 128 MiB Internal Memory Backup
Before making any changes to SPI NOR, always create a full backup:
1. Ensure the SD card has at least **200 MB** of free space and the battery is charged.
2. Open **`SET UP → BACK UP INTERNAL DATA`** and start the backup.
3. Wait until it finishes with **`DONE`** and displays the CRC32. A file named **`XE3F_001.IMG`** of exactly **`134,217,728` bytes (128 MiB)** will be saved in the root of the card.
4. Copy `XE3F_001.IMG` to your computer and a safe cloud/off-device backup.

### Step 3 (Optional). Install Autostart via [`NOR autoload from SD`](NOR%20autoload%20from%20SD/)
If you want FujiMod to launch automatically on normal **ON** without holding buttons:
1. Follow the instructions in [**`NOR autoload from SD/README.md`**](NOR%20autoload%20from%20SD/README.md).
2. Confirm in `FUJIMOD/AUTOSTRT.TXT` that installation finished with `AFTER INSTALLED` and `RESULT 0`.
3. Verify that the camera boots FujiMod with the SD card inserted and boots stock without a card.

### Step 4. Switch Back to [`V2 UPDATE`](V2%20UPDATE/) for Daily Use
Once autostart is installed and verified, **replace `FMPATCH.BIN`** on your SD card with [`V2 UPDATE/FMPATCH.BIN`](V2%20UPDATE/) (and remove the `sd_autostart` section from `FUJIMOD/SETTINGS.JSN`). That way, your daily card contains no NOR-writing code at all.

---

## Checksums (SHA-256)

| File | Size | SHA-256 |
| --- | ---: | --- |
| `V2 UPDATE/FMPATCH.BIN` | `853,888` B | `5798e17cc76701ebd79d87a228e5804ec6b54e6d11f717270d2949cf4884eaf5` |
| `NOR autoload from SD/FMPATCH.BIN` | `602,680` B | `1b2329c826a6c936239fb8c8bd9c3f68f2f18239e1840f33dff06452ffbe5f37` |
| `ffboot.bin` (identical in both) | `71,680` B | `da43102689e3c8c5193ff3785cddb6949ccd1d0921a95ddc024ad59dfeb632db` |
| `ffsys.bin` (identical in both) | `2,048` B | `7aa79e97c654e533889ecd2570892a05ccd0cd6b5f26aa6d62c214165b90d0c7` |
