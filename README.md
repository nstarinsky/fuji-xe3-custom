# Fuji X-E3 Custom (FujiMod for Fujifilm X-E3 1.32)

Ready-to-use, hardware-verified **FujiMod** builds for **Fujifilm X-E3 (firmware 1.32)** for SD-card booting, including a curated set of film recipes and an optional SPI NOR autostart installer.

> [!IMPORTANT]
> Both builds are **strictly for Fujifilm X-E3 running official firmware `1.32`**. Verify your camera's firmware version before proceeding (hold **DISP/BACK** while turning the camera on).

> [!CAUTION]
> **Disclaimer — Use at Your Own Risk:** This is an unofficial, experimental firmware modification not affiliated with or endorsed by Fujifilm. Flashing or running custom firmware — especially modifying internal SPI NOR flash (`NOR autoload from SD`) — carries inherent risks, including data loss, unstable behavior, voiding your warranty, or permanently bricking your camera. **You assume full and sole responsibility for any damage or issues resulting from using these files.** Always create a full 128 MiB NOR backup and keep a tested Recovery SD card before making any changes.

---

## Builds in This Repository

| Folder | Purpose | Writes to NOR | When to Use |
| --- | --- | --- | --- |
| [**`V1 Standart/`**](V1%20Standart/) | Primary daily FujiMod v19 build (21 mods + 8 recipes + fixed 128 MiB NOR backup) | **No** (completely read-only) | First boot, creating the full `XE3F_001.IMG` backup, and **daily shooting** |
| [**`V2 UPDATE/`**](V2%20UPDATE/) | FujiMod v46 update (33 mods, rear-dial EV on C, recipe library, settings backup, SD clean, touch menu). See its README for what changed since V1 | **No** (completely read-only) | Daily shooting with the newer features |
| [**`NOR autoload from SD/`**](NOR%20autoload%20from%20SD/) | One-time installer/uninstaller for SD-card autostart in SPI NOR Block 0 | **Yes** (opt-in via `SETTINGS.JSN`) | Once, so the camera boots into FujiMod on a normal **ON** switch without holding buttons (or to roll back to stock) |

---

## SD Card Requirements & Preparation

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
Copy all contents from your chosen build folder (`V1 Standart/` or `NOR autoload from SD/`) **directly into the root of the SD card** (not inside a subfolder):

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

### Step 1. First Boot with [`V1 Standart`](V1%20Standart/)
1. Prepare a `FAT32 + MBR` SD card and copy all files from [`V1 Standart/`](V1%20Standart/) to its root.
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

### Step 4. Switch Back to [`V1 Standart`](V1%20Standart/) for Daily Use
Once autostart is installed and verified, **replace `FMPATCH.BIN`** on your SD card with [`V1 Standart/FMPATCH.BIN`](V1%20Standart/) (and remove the `sd_autostart` section from `FUJIMOD/SETTINGS.JSN`). That way, your daily card contains no NOR-writing code at all.

---

## Checksums (SHA-256)

| File | Size | SHA-256 |
| --- | ---: | --- |
| `V1 Standart/FMPATCH.BIN` | `594,444` B | `9d16d3907bf370d81fd4ee6d5ed29f2f634230b281123db27ff99cbe942113a7` |
| `NOR autoload from SD/FMPATCH.BIN` | `602,680` B | `1b2329c826a6c936239fb8c8bd9c3f68f2f18239e1840f33dff06452ffbe5f37` |
| `ffboot.bin` (identical in both) | `71,680` B | `da43102689e3c8c5193ff3785cddb6949ccd1d0921a95ddc024ad59dfeb632db` |
| `ffsys.bin` (identical in both) | `2,048` B | `7aa79e97c654e533889ecd2570892a05ccd0cd6b5f26aa6d62c214165b90d0c7` |
