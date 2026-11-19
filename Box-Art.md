# Box art

Every game can have a cover, shown in its library and on the Classic themes' cards.

![Box art in a library](https://raw.githubusercontent.com/wiki/TheGammaSqueeze/GammaOSPico/images/library.png)

## Finding covers on the network

New in 1.1. With [[Wi-Fi]] on, **Network > Box art** (Classic themes: System > Network > Box art)
finds a cover for every game that has none, and puts it on the card:

| | |
|---|---|
| ![Box art](https://raw.githubusercontent.com/wiki/TheGammaSqueeze/GammaOSPico/images/boxart-page.png) | ![Found](https://raw.githubusercontent.com/wiki/TheGammaSqueeze/GammaOSPico/images/boxart-done.png) |

- **Find box art for N games**: starts; a bar shows how far it is, and **B** stops it.
- **Source**: **libretro, then ScreenScraper** (the default) or **libretro thumbnails** alone.
  libretro's thumbnails are matched by the game's contents (its No-Intro checksum), so a game is
  found whatever its file is called, zipped games included; ScreenScraper is asked for the games
  libretro does not have.
- **Region first**: the region whose cover you prefer (World, USA, Europe, Japan).

Covers appear in the menu as soon as they arrive. A game no source has a cover for (homebrew, a
test program) is not asked about again for 30 days. Covers from the network are the same `.ART`
files as the ones you add yourself: they stay on the card, and yours are never replaced.

## Adding covers: drop in a PNG

1. Make a folder called **`boxart`** next to your games (for example `roms/gba/boxart/`, or
   `ROMs/snes/boxart/` for an ES-DE layout).
2. Put a **PNG** in it, **named exactly like the game**:
   - `roms/gba/Collie Defense.gba` takes `roms/gba/boxart/Collie Defense.png`
   - `Collie Defense.gba.png` works too
   - a game in an archive: the archive's name for a single game (`Kirby.zip` takes
     `Kirby.png`), or the game's own file name inside for an archive with several games.
3. Start the console. **At power on, each PNG is converted** to the console's own format,
   `<game>.ART`, sized to at most 224 pixels on its longer side, **and the PNG is deleted**.

Any PNG works: any size up to 16 MB, colour or greyscale, palette or full colour, with or without
transparency (transparent parts are laid over black), interlaced or not. A PNG that cannot be read
is left where it is and the game keeps its plain cover.

> [!NOTE]
> Keep your original PNGs on your computer: the console deletes them once converted. To replace a
> cover, put a new PNG in, and it replaces the old `.ART` at the next power on.

## Where covers are looked for

1. `<the game's folder>/boxart/<game>.ART`
2. `roms/<system>/boxart/<game>.ART` (so covers kept in GammaOS Pico's folders work for games in
   another layout too)

A game without a cover shows its system's logo.

## Making .ART files on a computer

The [lk-mt6785](https://github.com/TheGammaSqueeze/lk-mt6785) repository has
`tools/ayaneo/gba/gen_boxart.py`, which turns a folder or zip of PNGs into `.ART` files in one go.
Most people do not need it: dropping in PNGs is enough.
