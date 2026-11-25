# Installing

Three steps: **prepare the microSD card**, **flash the bootloader**, **start**. Read
[[Before You Start]] first.

> [!IMPORTANT]
> **You install the bootloader with SP Flash Tool v5 (Windows) or mtkclient (Linux).** Both work on a
> stock, locked console, need no unlock, and do not erase anything. fastboot is only for updates
> after GammaOS Pico is already installed, never for the first install.

Download the latest version's zips **for your console** from the
[Releases](https://github.com/TheGammaSqueeze/GammaOSPico/releases) page:

| | Konkr Pocket Advance | Konkr Pocket Block |
|---|---|---|
| What goes on the card | `gammaos-pico-kpa-<version>-sdcard.zip` | `gammaos-pico-block-<version>-sdcard.zip` |
| The bootloader and the packages to flash it | `gammaos-pico-kpa-<version>-flash.zip` | `gammaos-pico-block-<version>-flash.zip` |
| Windows only: SP Flash Tool v5.1924 and MediaTek's USB driver | `gammaos-pico-kpa-windows-tools.zip` | `gammaos-pico-block-windows-tools.zip` |

The latest version is **1.1.1**. Both consoles' sdcard zips hold the same card, which works in
either console. The flash zips are not interchangeable: use the one for your console.

## 1. Format the microSD card (FAT32 or exFAT)

GammaOS Pico reads cards formatted **FAT32** or **exFAT**, with an MBR or a GPT partition table
(one partition). **exFAT is recommended**, and it is the only choice Windows offers for cards over
32 GB. Formatting erases the card: copy anything you want to keep off it first.

### Windows

1. Put the card in the computer (a USB card reader works).
2. Open **File Explorer**, right-click the card's drive, choose **Format...**
3. **File system**: **exFAT** (or FAT32 when the card is 32 GB or smaller).
4. **Allocation unit size**: Default. Tick **Quick Format**.
5. Click **Start**, then **OK**, and wait for "Format Complete".

### macOS

1. Open **Disk Utility** (Applications > Utilities).
2. Choose **View > Show All Devices**, and in the sidebar select the **card itself** (the top line
   for it, not the volume under it).
3. Click **Erase**. **Name**: anything (for example GAMMAOS). **Format**: **ExFAT** (or
   **MS-DOS (FAT)** for FAT32). **Scheme**: **Master Boot Record**.
4. Click **Erase**, then **Done**.

### Linux

Find the card with `lsblk` (here `/dev/sdX`; check the size: picking the wrong disk erases it),
then make one partition and format it:

```sh
sudo umount /dev/sdX?*                                   # if it was mounted
sudo parted /dev/sdX --script mklabel msdos mkpart primary 1MiB 100%
sudo mkfs.exfat -n GAMMAOS /dev/sdX1                     # exFAT (package exfatprogs)
# or: sudo mkfs.vfat -F 32 -n GAMMAOS /dev/sdX1          # FAT32 (package dosfstools)
```

GNOME Disks (Format Partition, type exFAT or FAT) does the same with a window.

## 2. Copy the card's files

1. Unzip the sdcard zip (`gammaos-pico-kpa-<version>-sdcard.zip` or
   `gammaos-pico-block-<version>-sdcard.zip`).
2. Copy **everything inside** the unzipped folder to the **root** of the card, so the card's top
   level holds `gammaos/`, `cores/`, `bios/`, `roms/`, `licences/` and `README.txt` (not one
   folder that holds them).
3. Optional but recommended: copy your Game Boy Advance BIOS to `bios/gba_bios.bin`, and for
   Famicom Disk System games the Disk System BIOS to `bios/disksys.rom` (see [[BIOS]]).
4. Add your own games: [[Adding Games]]. The demo games in `roms/` can stay or go.
5. Eject the card safely, and put it in the console.

## 3. Flash the bootloader

**Install with SP Flash Tool v5 (Windows) or mtkclient (Linux).** They talk to the console's own
preloader over USB, so they work on a stock, locked console, with no unlock and no data wipe. Use
one of them for the first install. **fastboot does not install on a stock console** (the locked
bootloader refuses it without an unlock, and an unlock erases your data); it is only for updates
once GammaOS Pico is already on the console.

### Windows: SP Flash Tool v5

The flash packages are for **SP Flash Tool v5**; SP Flash Tool V6 does not work with them. The
release has everything Windows needs in your console's windows-tools zip
(**`gammaos-pico-kpa-windows-tools.zip`** or **`gammaos-pico-block-windows-tools.zip`**): SP Flash
Tool v5.1924 and MediaTek's USB driver, both as MediaTek ships them.

Two things differ between the consoles:

| | Konkr Pocket Advance | Konkr Pocket Block |
|---|---|---|
| Scatter file in `spflash/gammaos/` | **`MT6785_Android_scatter.txt`** | **`MT6768_Android_scatter.txt`** |
| Ticked | **only lk_a, lk_b, tee_a and tee_b** | **only lk_a, lk_b, tee_a and tee_b** |

1. Unzip the windows-tools zip and run **`MediaTek USB driver/MTK Driver Setup.exe`** once to
   install the driver (restart if Windows asks).
2. Unzip your console's flash package too. Open **`SP Flash Tool v5.1924/flash_tool.exe`**,
   **Download** tab.
3. **Scatter-loading File**: click **Browse** (not the history list) and pick your console's
   scatter file in `spflash/gammaos/` (the table above).
4. Set the mode to **Download Only**. Check that only the partitions in the table above are
   ticked: **lk_a, lk_b, tee_a and tee_b** on both consoles (packages before 1.2.0 have no tee, and
   only lk_a on the Konkr Pocket Block).

   > [!CAUTION]
   > **Never** use **Format All + Download** or **Firmware Upgrade**: they rewrite the whole
   > flash and erase Android.

5. **Power the console off.** Click **Download**, then connect the console over USB.
6. Wait for the **green tick**, then unplug the console.

The preloader file next to the scatter is there because SP Flash Tool reads its memory setup to
connect; it is not written.

SP Flash Tool v5 has been tested on both consoles (on the Konkr Pocket Block, the first install on
a console with its bootloader still locked).

### Linux: mtkclient

Install [mtkclient](https://github.com/bkerler/mtkclient) once (Debian / Ubuntu):

```sh
sudo apt install git python3-pip libusb-1.0-0
git clone --recursive https://github.com/bkerler/mtkclient
pip3 install --user -r mtkclient/requirements.txt mtkclient/
sudo cp mtkclient/Setup/Linux/*.rules /etc/udev/rules.d/
sudo udevadm control -R && sudo udevadm trigger
sudo usermod -aG dialout,plugdev $USER        # then log out and back in
```

Then power the console off and unplug it, run `mtkclient/flash_gammaos.sh` from the flash
package, and plug the console in when mtkclient waits for it. When it reports **Done**, unplug the
console. If mtkclient never connects, stop ModemManager while flashing
(`sudo systemctl stop ModemManager`).

The script in each console's flash package writes what that console needs (`lk_a`, `lk_b`, `tee_a`
and `tee_b` on both consoles since 1.2.0).

> [!NOTE]
> mtkclient has **not yet been tested** on either console. It writes the same partitions with the
> same files as SP Flash Tool.

### fastboot (updates)

With GammaOS Pico already installed: hold **SELECT + START + R** (**SELECT + START + R1** on the
Konkr Pocket Block) while powering on to get to the bootloader (fastboot), connect USB, and run
`fastboot/flash_gammaos.bat` (Windows) or `fastboot/flash_gammaos.sh` (Linux). The
[GammaOS Pico Tool](https://github.com/TheGammaSqueeze/GammaOSPico-Tool) does the same from its
Console page, with a backup first.

## 4. The first start

With the card in, **hold Power**. The Game Boy Advance boot logo plays (Nintendo's own with the
BIOS on the card, armGBA's without), then the menu opens. On the Konkr Pocket Block the boot logo
is off by default and the menu opens straight away (**Settings > BIOS Boot** turns it on).

![Home](https://raw.githubusercontent.com/wiki/TheGammaSqueeze/GammaOSPico/images/home.png)

The first start after adding many games can take a little longer: archives are looked into and PNG
covers are converted once, then it is quick. Check the version in **Settings > About**.

Without the card, or holding **SELECT + START** at power on, the console starts Android.

> [!NOTE]
> On the Konkr Pocket Block, Android starting from the GammaOS Pico bootloader has been tested on a
> console whose bootloader had been unlocked. The bootloader hands Android the console's real lock
> state, so a locked console is expected to start it the same way.
