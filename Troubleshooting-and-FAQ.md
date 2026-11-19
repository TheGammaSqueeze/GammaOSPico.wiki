# Troubleshooting and FAQ

> [!IMPORTANT]
> GammaOS Pico is released **as it is**. **Feature requests, issues and pull requests are not
> accepted**, and there is no support channel. This page is the help there is.

## The console starts Android instead of GammaOS Pico

- Is the card in, and does it have `gammaos/` at its **root** (not inside another folder)?
- Was **Boot to Android** used? Hold **SELECT** while pressing Power, or set `boot=sd` in
  `gammaos/boot.cfg`.
- Is the card FAT32 or exFAT? See [[Installing]].
- Did an Android OTA update replace the bootloader? Flash GammaOS Pico again. On the Konkr Pocket
  Block this happens after **every** Android update: the update installs into the console's second
  slot and switches to it, which starts that slot's stock bootloader. Install the GammaOS Pico
  bootloader again with SP Flash Tool or mtkclient (see [[Installing]]).

## My games do not show

- Are they in a folder the console knows (see [[Adding Games]]), with the system's extensions?
- Games are listed at power on: switch off and on after adding games.
- Folders of your own go in `gammaos/folders.txt`, one per line with the system first.
- A game with the same name as one already listed (same system) is listed once.

## A note says a game cannot start

The note says why: see the table in [[Adding Games]].

- **"This archive is too large to open"**: on some cards a game in a .zip or .7z could refuse to
  start with this note after a power on. It is **fixed in 1.0.2**: update the card and the
  bootloader (see [[Updating and Going Back]]).
- **"Disk System games need disksys.rom in the bios folder"**: a Famicom Disk System game needs
  the Disk System BIOS on the card as `bios/disksys.rom` (see [[BIOS]]).

## A cover does not show

- The PNG must be in a `boxart` folder next to the game, named exactly like the game (see
  [[Box Art]]). It is converted at the next power on; a PNG left behind could not be read.

## Game Boy Advance games behave oddly

- Put Nintendo's BIOS on the card as `bios/gba_bios.bin` (see [[BIOS]]).
- Try the other emulator: in the in-game menu, Gameplay > GBA Core (gpSP needs the BIOS).

## Tilting or rumble does nothing

- On the **Konkr Pocket Block**, tilt, gyro and rumble are not supported yet. What follows is for
  the Konkr Pocket Advance.

- On a Game Boy Advance game, check armGBA is the emulator (Gameplay > GBA Core) and that Motion
  Controls and Rumble are on (Gameplay > Core options). gpSP has neither.
- Yoshi Topsy-Turvy: do its calibration again, tilting the console each way it asks before
  pressing A (see [[In-Game Menu]]).

## GammaOS Pico Tool: "CERTIFICATE_VERIFY_FAILED"

On macOS (and some Linux systems), the
[GammaOS Pico Tool](https://github.com/TheGammaSqueeze/GammaOSPico-Tool) 1.0.2 could fail with
`[SSL: CERTIFICATE_VERIFY_FAILED] ... unable to get local issuer certificate` when checking for the
latest release or scraping box art. **Update the tool to 1.0.3**: it uses the operating system's
own certificate store, and the error is gone. The tool 1.0.3 also works with both consoles (on the
Konkr Pocket Advance it writes `lk_a` and `lk_b`, on the Konkr Pocket Block only `lk_a`).

## The console does not start at all

- Charge it for a while, then try again with the card out (it should start Android).
- Flash the stock bootloader with SP Flash Tool or mtkclient (see [[Updating and Going Back]]):
  they work below the bootloader, whatever is in it.
- The last resort is AYANEO's full stock firmware for SP Flash Tool, from
  **[ayaneo.com/support/download](https://ayaneo.com/support/download)** (the Konkr Pocket
  Advance's; for the Konkr Pocket Block, look for its firmware on the same page).

## FAQ

**Does it change Android?** No. Only the bootloader is replaced. Android, its apps and data stay.
Android's OTA updates may not work while GammaOS Pico is installed: update Android first.

**Is there Wi-Fi, online play, achievements, a store, or updates over the air?** From 1.1 there is
[[Wi-Fi]], [[RetroAchievements]] (softcore) and box art from the network, and two consoles play
together over Bluetooth ([[Playing Together]]); online play over the internet is not there. There
is no store and no updates over the air: new versions come from the releases page.

**Can I ask for a feature, or report a bug?** No. GammaOS Pico is released as it is, and requests
are not accepted.

**Which consoles?** The Konkr Pocket Advance and, from 1.0.2, the Konkr Pocket Block. The same
card works in both; each has its own bootloader package.

**Which systems?** Game Boy, Game Boy Color, Game Boy Advance, NES / Famicom, Famicom Disk System,
SNES, Mega Drive / Genesis, Master System, Game Gear and SG-1000.

**Are games or BIOS files included?** Only a few freely licensed homebrew demo games. Use your own
games and BIOS files (see [[BIOS]]).

**How do I change the volume on the Konkr Pocket Block?** It has no volume wheel: the volume and
the brightness are in the in-game menu (Sound, Display) and in [[Settings]].

**Do headphones work?** Yes: sound moves to the 3.5 mm jack as soon as headphones are plugged in,
and back to the speakers when they come out.

**Which version do I have?** Settings > About.
