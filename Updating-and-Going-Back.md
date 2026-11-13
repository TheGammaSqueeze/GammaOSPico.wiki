# Updating, and going back to stock

## Your version

**Settings > About** shows the version and build. The
[Releases](https://github.com/TheGammaSqueeze/GammaOSPico/releases) page lists every version, and
each release says what changed.

## Updating to a new version

1. **Card**: unzip the new `-sdcard.zip` and copy its contents over the card's root, replacing the
   files. Your games, saves, states, settings, box art and `folders.txt` stay. (The demo games come
   back if you had removed them; delete them again if you like.)
2. **Bootloader**: hold **SELECT + START + R** while pressing Power to get the bootloader
   (fastboot), connect USB, and run `fastboot/flash_gammaos.bat` (Windows) or
   `fastboot/flash_gammaos.sh` (Linux) from the new `-flash.zip`. SP Flash Tool and mtkclient
   work too, exactly as in [[Installing]].
3. Check **Settings > About** shows the new version.

Update the card and the bootloader together: a version's bootloader and card belong together.

## Going back to the stock bootloader

The flash package has the console's **stock bootloader** too. Flash it the same way, from:

- `spflash/stock/` (SP Flash Tool v5, Windows, from the windows-tools package; Download Only,
  lk_a and lk_b ticked)
- `mtkclient/flash_stock.sh` (Linux)
- `fastboot/flash_stock.bat` or `.sh` (from GammaOS Pico's bootloader)

The console then starts Android as it did from the factory, whatever is on the card, and Android's
OTA updates work as before.

## The full stock firmware

AYANEO publishes the console's complete stock firmware, as an SP Flash Tool package, on its
support page: **[ayaneo.com/support/download](https://ayaneo.com/support/download)** (Konkr is an
AYANEO brand). It restores everything, Android included, and is the last resort if a console no
longer starts. Follow the instructions that come with it. Flashing the full firmware erases
Android's data.
