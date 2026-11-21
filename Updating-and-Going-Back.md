# Updating, and going back to stock

## Your version

**Settings > About** shows the version and build. The
[Releases](https://github.com/TheGammaSqueeze/GammaOSPico/releases) page lists every version, and
each release says what changed.

## Updating to a new version

1. **Card**: unzip the new `-sdcard.zip` (either console's: they hold the same card) and copy its contents over the card's root, replacing the
   files. Your games, saves, states, settings, box art and `folders.txt` stay. (The demo games come
   back if you had removed them; delete them again if you like.)
2. **Bootloader**: hold **SELECT + START + R** (**SELECT + START + R1** on the Konkr Pocket Block)
   while pressing Power to get the bootloader (fastboot), connect USB, and run
   `fastboot/flash_gammaos.bat` (Windows) or `fastboot/flash_gammaos.sh` (Linux) from your
   console's new `-flash.zip` (`gammaos-pico-kpa-` or `gammaos-pico-block-`). SP Flash Tool and
   mtkclient work too, exactly as in [[Installing]]. The
   [GammaOS Pico Tool](https://github.com/TheGammaSqueeze/GammaOSPico-Tool) (1.0.3 or later; the latest, 1.1.1, recommended) does
   the same from its Console page, with a backup first.
3. Check **Settings > About** shows the new version.

Update the card and the bootloader together: a version's bootloader and card belong together.

> [!NOTE]
> **Konkr Pocket Block**: an Android update (OTA) installs into the console's second slot and
> switches to it, which starts that slot's stock bootloader. Install the GammaOS Pico bootloader
> again after one, with SP Flash Tool or mtkclient as in [[Installing]].

## Going back to the stock bootloader

The flash package has the console's **stock bootloader** too (BW03 on the Konkr Pocket Advance,
V02 on the Konkr Pocket Block). Flash it the same way, from:

- `spflash/stock/` (SP Flash Tool v5, Windows, from the windows-tools package; Download Only,
  lk_a and lk_b ticked on the Konkr Pocket Advance, lk_a alone on the Konkr Pocket Block)
- `mtkclient/flash_stock.sh` (Linux)
- `fastboot/flash_stock.bat` or `.sh` (from GammaOS Pico's bootloader)

The console then starts Android as it did from the factory, whatever is on the card, and Android's
OTA updates work as before.

## The full stock firmware

AYANEO publishes the Konkr Pocket Advance's complete stock firmware, as an SP Flash Tool package, on its
support page: **[ayaneo.com/support/download](https://ayaneo.com/support/download)** (Konkr is an
AYANEO brand). It restores everything, Android included, and is the last resort if a console no
longer starts. Follow the instructions that come with it. Flashing the full firmware erases
Android's data. For the Konkr Pocket Block, look for its firmware on the same page.
