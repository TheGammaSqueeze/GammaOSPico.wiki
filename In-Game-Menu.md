# The in-game menu

Press the **Menu** button during a game (hold it 1.5 s to go straight back to the menu). On the
**Konkr Pocket Block** the Menu button is the **side key**.

![In a game](https://raw.githubusercontent.com/wiki/TheGammaSqueeze/GammaOSPico/images/in-game.png)

![The in-game menu](https://raw.githubusercontent.com/wiki/TheGammaSqueeze/GammaOSPico/images/igm.png)

Its first page:

| Row | |
|---|---|
| Resume | back to the game |
| Achievements | the game's RetroAchievements and their settings (see [[RetroAchievements]]); No set for a game without one |
| Cheats | the game's cheats, each on or off, and the list they come from (see [[Cheats]]) |
| Controls | which button plays which of the game's buttons, and the hotkeys (see [[Buttons]]) |
| Netplay | Game Boy, Game Boy Color and Game Boy Advance: play together from where the game is (see [[Playing Together]]) |
| Save state, Load state | Left / Right pick the slot (1 to 10), A saves or loads. Saving writes to the card while the game plays on |
| Display, Sound, Gameplay, System | pages of settings (below) |
| Reset game | restart the game |
| Exit game | back to the menu, the battery save written |
| Swap Disk Side | Famicom Disk System games only: takes the disk out and puts the next side in (turns the disk over) |

The pages hold what each emulator offers:

| Page | Game Boy Advance | Game Boy / Game Boy Color | NES / Famicom Disk System | SNES | Mega Drive, Master System, Game Gear, SG-1000 |
|---|---|---|---|---|---|
| Display | Brightness, LCD Filter, Aspect Ratio, Color Correction, BFI, Show FPS | Brightness, LCD Filter, Aspect Ratio, Palette (Game Boy), Color Correction, Correction Mode, Dark Filter, BFI, Show FPS | Brightness, Aspect Ratio, LCD Filter, BFI, Show FPS | Brightness, LCD Filter, Aspect Ratio, Overscan, Hi-Res Blend, BFI, Show FPS | Brightness, Aspect Ratio, LCD Filter, BFI, Show FPS |
| Sound | Volume | Volume | Volume | Volume, Audio Filter | Volume |
| Gameplay | CPU Clock, Run-Ahead, Rewind, Fast Forward Speed, Benchmark, GBA Core (armGBA or gpSP), Core options, Latency LED, Panel Refresh | CPU Clock, Run-Ahead, Rewind, Fast Forward Speed, Core options | CPU Clock, Run-Ahead, Rewind, Fast Forward Speed, Region, Refresh Rate, Core options | CPU Clock, Run-Ahead, Rewind, Turbo (auto-fire), Fast Forward Speed, Benchmark, Panel Refresh, SNES Core (snes9x or armSNES), Core options | CPU Clock, Run-Ahead, Rewind, Fast Forward Speed, Region, Refresh Rate, Core options |
| System | Resume on Power On, Resume on Game Open, BIOS Intro Background, Skip BIOS Intro, Battery | Resume on Power On, Battery | Resume on Power On, Battery | Resume on Power On, Battery | Resume on Power On, Battery |

On the Konkr Pocket Block, which has no volume wheel, this is where the volume (Sound) and the
brightness (Display) are set during a game.

| Display | Gameplay |
|---|---|
| ![Display](https://raw.githubusercontent.com/wiki/TheGammaSqueeze/GammaOSPico/images/igm-display.png) | ![Gameplay](https://raw.githubusercontent.com/wiki/TheGammaSqueeze/GammaOSPico/images/igm-gameplay.png) |
| **System** | **Core options (armGBA)** |
| ![System](https://raw.githubusercontent.com/wiki/TheGammaSqueeze/GammaOSPico/images/igm-system.png) | ![Core options](https://raw.githubusercontent.com/wiki/TheGammaSqueeze/GammaOSPico/images/igm-core-options.png) |

The values:

- **LCD Filter**: Off, Scanlines, LCD Grid, Dot Matrix, LCD1x, LCD3x (Sega: Grid, Grid+)
- **Aspect Ratio**: Stretch, Fit, Pixel Perfect (SNES: 4:3, Pixel, NTSC, PAL, Stretch; Sega: Pixel,
  Core, Stretch, 4:3, Square, 16:9)
- **CPU Clock**: Automatic, or a fixed clock from 599 to 1999 MHz, for each system on its own
  (1399 MHz on a new card on the Konkr Pocket Advance, 1800 MHz on the Konkr Pocket Block)
- **Run-Ahead**: Off, Balanced, Responsive, Max: runs frames ahead to hide the game's own input lag
  (Balanced on a new card)
- **Rewind**: lets L2 rewind the game (it rewinds while L2 is held; the Controls page can make a
  press turn it on and off instead); on, on a new card
- **Fast Forward Speed**: Unlimited (as fast as the console goes), or at most 2x to 10x; Unlimited
  on a new card. Fast forward itself is R2

![Fast Forward Speed](https://raw.githubusercontent.com/wiki/TheGammaSqueeze/GammaOSPico/images/igm-gameplay-ff.png)
- **Overscan** (SNES): Off, Crop 8, 12 or 16 px. **Audio Filter**: Linear, Gaussian, Cubic, Sinc,
  None. **Hi-Res Blend**: Off, Merge, Blur. **Turbo**: Off, A, B, A+B
- **Region** (Sega): Auto, USA, Europe, Japan. **Region** (NES): Auto, NTSC, PAL, Dendy
- **armGBA Core options**: BIOS (Nintendo's from the card, or armGBA's built-in), LCD Ghosting,
  Interlaced Rows, Audio Low-Pass Filter, Solar Sensor (for Boktai), Motion Controls and Rumble
  (both on, on a new card; see below)

## Every emulator's own options

New in 1.1: **Gameplay > Core options** is there for every system, with the options each emulator
has itself (cropping among them), kept for each system (and for each SNES core: snes9x's and
armSNES's apart). snes9x's, for example:

![snes9x's options](https://raw.githubusercontent.com/wiki/TheGammaSqueeze/GammaOSPico/images/core-options-snes.png)

## Two SNES cores

New in 1.1.1: **Gameplay > SNES Core** picks the SNES emulator for the games that follow: **snes9x** (the
default) or **armSNES**, Magnominus's accurate SNES emulator (a port of ares), as **GBA Core** picks
armGBA or gpSP. The change applies from the next game started. Each core keeps its own save states
and core options, since one core's states do not load in the other. armSNES needs the console's
full clock; snes9x plays the games whose chips need firmware files (DSP-1 to DSP-4, ST010, ST011,
Cx4, ST018), which armSNES does not start without them. A [[Playing Together]] session always runs
snes9x on both consoles.

## The Classic themes' own in-game menu

New in 1.1: in the Classic themes the in-game menu is a sheet in the menu's own look, with its pages
as tabs along the top (L and R move between them): the first page, Display, Sound, Gameplay,
System, Core options, Achievements and Cheats.

![The Classic in-game menu](https://raw.githubusercontent.com/wiki/TheGammaSqueeze/GammaOSPico/images/classic-igm.png)

## NES, Famicom and Famicom Disk System

Save states, rewind, fast forward and run-ahead all work on NES games, and Disk System games keep
run-ahead at full speed like cartridges do. A Disk System game needs the Disk System BIOS (see
[[BIOS]]); its first page has **Swap Disk Side** to turn the disk over when the game asks.

## Tilt, gyro and rumble cartridges

Some cartridges had a motion sensor or a rumble motor inside. The console's own motion sensor and
vibration motor stand in for them, with nothing to set up, on the **Konkr Pocket Advance** and,
from 1.1, the **Konkr Pocket Block**:

| Game | What it uses |
|---|---|
| Yoshi Topsy-Turvy | tilt: turn the console left and right |
| WarioWare: Twisted! | gyro: turn the console like a steering wheel; and rumble |
| Kirby Tilt 'n' Tumble (Game Boy Color) | tilt in every direction; flick the console up to jump |
| Drill Dozer, Game Boy Color rumble cartridges | rumble |

The Game Boy Advance ones run on armGBA, which has a **Motion Controls** and a **Rumble** switch
in its Core options. The motor stops whenever the in-game menu is open.

> [!TIP]
> **Yoshi Topsy-Turvy** learns which way is left and right on its own calibration pages. They do
> not move: hold the console tilted one way and press A, then tilted the other way and press A.
> Calibrating with the console held flat leaves the game hard to control.

Settings changed here are saved to the card. Save states are kept per emulator (see
[[Saves and States]]).
