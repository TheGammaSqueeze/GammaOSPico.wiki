# Troubleshooting and FAQ

> [!IMPORTANT]
> GammaOS Pico is released **as it is**. **Feature requests, issues and pull requests are not
> accepted**, and there is no support channel. This page is the help there is.

## The console starts Android instead of GammaOS Pico

- Is the card in, and does it have `gammaos/` at its **root** (not inside another folder)?
- Was **Boot to Android** used? Hold **SELECT** while pressing Power, or set `boot=sd` in
  `gammaos/boot.cfg`.
- Is the card FAT32 or exFAT? See [[Installing]].
- Did an Android OTA update replace the bootloader? Flash GammaOS Pico again.

## My games do not show

- Are they in a folder the console knows (see [[Adding Games]]), with the system's extensions?
- Games are listed at power on: switch off and on after adding games.
- Folders of your own go in `gammaos/folders.txt`, one per line with the system first.
- A game with the same name as one already listed (same system) is listed once.

## A note says a game cannot start

The note says why: see the table in [[Adding Games]].

## A cover does not show

- The PNG must be in a `boxart` folder next to the game, named exactly like the game (see
  [[Box Art]]). It is converted at the next power on; a PNG left behind could not be read.

## Game Boy Advance games behave oddly

- Put Nintendo's BIOS on the card as `bios/gba_bios.bin` (see [[BIOS]]).
- Try the other emulator: in the in-game menu, Gameplay > GBA Core (gpSP needs the BIOS).

## Tilting or rumble does nothing

- On a Game Boy Advance game, check armGBA is the emulator (Gameplay > GBA Core) and that Motion
  Controls and Rumble are on (Gameplay > Core options). gpSP has neither.
- Yoshi Topsy-Turvy: do its calibration again, tilting the console each way it asks before
  pressing A (see [[In-Game Menu]]).

## The console does not start at all

- Charge it for a while, then try again with the card out (it should start Android).
- Flash the stock bootloader with SP Flash Tool or mtkclient (see [[Updating and Going Back]]):
  they work below the bootloader, whatever is in it.
- The last resort is AYANEO's full stock firmware for SP Flash Tool, from
  **[ayaneo.com/support/download](https://ayaneo.com/support/download)**.

## FAQ

**Does it change Android?** No. Only the bootloader is replaced. Android, its apps and data stay.
Android's OTA updates may not work while GammaOS Pico is installed: update Android first.

**Is there Wi-Fi, online play, achievements, a store, or updates over the air?** No. GammaOS Pico
is an offline OS.

**Can I ask for a feature, or report a bug?** No. GammaOS Pico is released as it is, and requests
are not accepted.

**Which systems?** Game Boy, Game Boy Color, Game Boy Advance, SNES, Mega Drive / Genesis, Master
System, Game Gear and SG-1000. No others are planned.

**Are games or BIOS files included?** Only a few freely licensed homebrew demo games. Use your own
games and BIOS.

**Do headphones work?** Yes: sound moves to the 3.5 mm jack as soon as headphones are plugged in,
and back to the speakers when they come out.

**Which version do I have?** Settings > About.
