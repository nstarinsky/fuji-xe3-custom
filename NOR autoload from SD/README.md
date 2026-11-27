# NOR autoload from SD (Autostart Installer for Fujifilm X-E3 1.32)

A **FujiMod v19** package with the **`sd-autostart`** module, which installs a compact boot stub into **Block 0 of the internal SPI NOR** on Fujifilm X-E3 (firmware 1.32).

Once installed, turning the camera on normally (**`ON`** without holding any buttons):
- **with a compatible SD card** (`FAT32 + MBR` with `ffsys.bin` + `ffboot.bin` + `FMPATCH.BIN`) — automatically boots **FujiMod**;
- **with no SD card** or a regular SD card without FujiMod files — immediately boots **stock X-E3 1.32 firmware** without hanging.

> [!CAUTION]
> **Disclaimer — Use at Your Own Risk:** Modifying internal SPI NOR flash is an advanced, potentially destructive operation. Provided "as is" with no warranty — **you bear 100% of the responsibility for any damage, bricked hardware, or data loss.**
>
> **Mandatory safety checklist before installing:**
> 1. **Charge the battery to 100%!** Losing power while rewriting subsector 0 of Block 0 can prevent normal flash boot until recovered via a Recovery SD card.
> 2. **Create a full 128 MiB SPI NOR backup** (`XE3F_001.IMG` using [`V1 Standart`](../V1%20Standart/#creating-a-full-128-mib-internal-memory-backup)) and store it safely off-camera.
> 3. **Keep a separate Recovery SD card** (`FAT32 + MBR` with [`V1 Standart`](../V1%20Standart/) files) and verify that `Fn1 + rear dial + ON` boots from it. In recovery mode (**Boot ROM Mode 0**), Block 0 is never executed.
> 4. Confirm the camera is running official **X-E3 firmware `1.32`**.

---

## Opt-In Safety Mechanism

The `sd-autostart` module only touches flash when explicitly instructed in `FUJIMOD/SETTINGS.JSN`:
- `"sd_autostart": {"enabled": true}` — install (or update) the autostart stub in SPI NOR Block 0 (already pre-enabled in this folder's `FUJIMOD/SETTINGS.JSN`);
- `"sd_autostart": {"enabled": false}` — uninstall autostart and restore the original Block 0 branch instruction (full rollback to stock);
- `sd_autostart` omitted — the module does not write to flash at all.

Before writing, the installer verifies the CRC32 of the entire Block 0 to ensure it never modifies an unknown or corrupted firmware image.

---

## Step-by-Step Installation

1. Prepare an **SDHC ≤ 32 GB** card formatted as **`FAT32` + `MBR`** (see [SD Card Requirements](../README.md#sd-card-requirements--preparation)).
2. Copy all files from `NOR autoload from SD/` directly to the root of the SD card:
   - `ffboot.bin`
   - `ffsys.bin`
   - `FMPATCH.BIN`
   - `FUJIMOD/` folder (verify `FUJIMOD/SETTINGS.JSN` contains `"sd_autostart": { "enabled": true }`).
3. Insert the card into the powered-off camera and launch FujiMod using the button combo:
   **`Fn1` + press rear command dial + `ON`**.
4. About **5 seconds** after boot, the screen will display:
   **`INSTALLING AUTOSTART / DO NOT TURN OFF THE CAMERA`**.
   **DO NOT turn off the camera or remove the battery/card!**
5. After a few seconds, **`AUTOSTART INSTALLED`** will appear and then clear.
6. Power off the camera, inspect the card on your computer, and verify **`FUJIMOD/AUTOSTRT.TXT`** reports:
   - `BEFORE STOCK` (or `BEFORE INSTALLED` when updating)
   - `AFTER INSTALLED`
   - `RESULT 0`
7. Test both boot paths:
   - power on **without an SD card** (normal `ON`) → stock X-E3 1.32 should boot;
   - power on **with the SD card** (normal `ON`) → FujiMod should boot automatically.

### Immediately After Installation
Once autostart is installed and verified, **switch your daily SD card to [`V1 Standart`](../V1%20Standart/)**: replace `FMPATCH.BIN` with `V1 Standart/FMPATCH.BIN` and remove `"sd_autostart"` from `FUJIMOD/SETTINGS.JSN`. Autostart remains active in the camera's Block 0, while your daily card carries zero flash-writing code.

---

## Uninstalling Autostart (Full Rollback to Stock)

1. Copy `NOR autoload from SD/FMPATCH.BIN` to the root of the SD card (alongside `ffboot.bin` and `ffsys.bin`).
2. Edit `FUJIMOD/SETTINGS.JSN` to set:
   ```json
   "sd_autostart": {
     "enabled": false
   }
   ```
3. Turn on the camera (normal `ON` or `Fn1 + rear dial + ON`) and wait for the uninstall message to finish.
4. Check `FUJIMOD/AUTOSTRT.TXT` — it should report `BEFORE INSTALLED`, `AFTER REMOVED`, `RESULT 0`.
5. The camera is now completely restored to stock boot behavior.

---

## Emergency Recovery

- Holding **`Fn1` + rear command dial + `ON`** enters hardware **Boot ROM Mode 0**, which **completely bypasses SPI NOR Block 0** and boots directly from `ffsys.bin` + `ffboot.bin` on your Recovery SD card.
- From the Recovery SD card, you can always roll back (`"sd_autostart": {"enabled": false}`) or boot normally.

---

## Checksums (SHA-256)

- `FMPATCH.BIN` (`602,680` B): `1b2329c826a6c936239fb8c8bd9c3f68f2f18239e1840f33dff06452ffbe5f37`
- `ffboot.bin` (`71,680` B): `da43102689e3c8c5193ff3785cddb6949ccd1d0921a95ddc024ad59dfeb632db`
- `ffsys.bin` (`2,048` B): `7aa79e97c654e533889ecd2570892a05ccd0cd6b5f26aa6d62c214165b90d0c7`
