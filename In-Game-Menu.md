# The in-game menu

Press the **Menu** button during a game (hold it 1.5 s to go straight back to the menu).

![In a game](https://raw.githubusercontent.com/wiki/TheGammaSqueeze/GammaOSPico/images/in-game.png)

![The in-game menu](https://raw.githubusercontent.com/wiki/TheGammaSqueeze/GammaOSPico/images/igm.png)

Its first page:

| Row | |
|---|---|
| Resume | back to the game |
| Save state, Load state | Left / Right pick the slot (1 to 10), A saves or loads. Saving writes to the card while the game plays on |
| Display, Sound, Gameplay, System | pages of settings (below) |
| Reset game | restart the game |
| Exit game | back to the menu, the battery save written |

The pages hold what each emulator offers:

| Page | Game Boy Advance | Game Boy / Game Boy Color | SNES | Mega Drive, Master System, Game Gear, SG-1000 |
|---|---|---|---|---|
| Display | Brightness, LCD Filter, Aspect Ratio, Color Correction, BFI, Show FPS | Brightness, LCD Filter, Aspect Ratio, Palette (Game Boy), Color Correction, Correction Mode, Dark Filter, BFI, Show FPS | Brightness, LCD Filter, Aspect Ratio, Overscan, Hi-Res Blend, BFI, Show FPS | Brightness, Aspect Ratio, LCD Filter, BFI, Show FPS |
| Sound | Volume | Volume | Volume, Audio Filter | Volume |
| Gameplay | CPU Clock, Run-Ahead, Rewind, Benchmark, GBA Core (armGBA or gpSP), Core options, Latency LED, Panel Refresh | CPU Clock, Run-Ahead, Rewind | CPU Clock, Run-Ahead, Rewind, Turbo (auto-fire), Benchmark, Panel Refresh | CPU Clock, Run-Ahead, Rewind, Region, Refresh Rate |
| System | Resume on Power On, Resume on Game Open, BIOS Intro Background, Skip BIOS Intro, Battery | Resume on Power On, Battery | Resume on Power On, Battery | Resume on Power On, Battery |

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
  (1399 MHz on a new card)
- **Run-Ahead**: Off, Balanced, Responsive, Max: runs frames ahead to hide the game's own input lag
  (Balanced on a new card)
- **Rewind**: lets L2 rewind the game (L2 turns rewinding on and off); on, on a new card
- **Overscan** (SNES): Off, Crop 8, 12 or 16 px. **Audio Filter**: Linear, Gaussian, Cubic, Sinc,
  None. **Hi-Res Blend**: Off, Merge, Blur. **Turbo**: Off, A, B, A+B
- **Region** (Sega): Auto, USA, Europe, Japan
- **armGBA Core options**: BIOS (Nintendo's from the card, or armGBA's built-in), LCD Ghosting,
  Interlaced Rows, Audio Low-Pass Filter, Solar Sensor (for Boktai), Motion Controls and Rumble
  (both on, on a new card; see below)

## Tilt, gyro and rumble cartridges

Some cartridges had a motion sensor or a rumble motor inside. The console's own motion sensor and
vibration motor stand in for them, with nothing to set up:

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
