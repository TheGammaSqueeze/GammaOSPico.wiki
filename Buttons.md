# Buttons

The buttons are the same on both consoles, except where a table says otherwise: the Konkr Pocket
Block has no volume wheel, its in-game menu is on the side key, and its bootloader combination
uses R1.

## At power on

| Hold while pressing Power | Starts |
|---|---|
| nothing | what the card is set to: GammaOS Pico, or Android after **Boot to Android** |
| **SELECT** | GammaOS Pico (the way back after Boot to Android) |
| **SELECT + START** | Android |
| **SELECT + START + R** (Konkr Pocket Advance) | the bootloader (fastboot), for updates |
| **SELECT + START + R1** (Konkr Pocket Block) | the bootloader (fastboot), for updates |

No card, or a card without GammaOS Pico on it, always starts Android. During the boot logo, hold
**B** to skip it.

## In the menu

| Button | |
|---|---|
| D-pad / left stick | move |
| A | pick, start a game |
| B | back |
| L / R | switch tabs; in a long library, the previous / next letter |
| Y | search |
| START | start the focused game |
| Volume wheel (Konkr Pocket Advance) | volume; with SELECT held, brightness |

The Konkr Pocket Block has no volume wheel: set the volume and the brightness in [[Settings]].

## In a game

| Button | |
|---|---|
| **Menu** (Konkr Pocket Advance), **the side key** (Konkr Pocket Block) | the in-game menu; hold 1.5 s to go back to the menu |
| **R2** | fast forward on / off (its top speed: **Fast Forward Speed**, see [[In-Game Menu]]) |
| **L2** (hold) | rewind, while held |
| **SELECT + START + L + R** (hold) | restart the game |
| **Volume wheel** (Konkr Pocket Advance) | volume; with SELECT held, brightness |
| **X / Y** | auto-fire B / A (Game Boy, Game Boy Color and Game Boy Advance) |
| **Power** (hold 1.2 s) | save your place and switch off |

On the Konkr Pocket Block, which has no volume wheel, the volume is on the in-game menu's
**Sound** page and the brightness on its **Display** page (see [[In-Game Menu]]).

## Classic and GBA Indigo themes

In the Classic themes' game list: **START** plays, **SELECT** sorts A to Z or Z to A, **X** shows
one system at a time, **L / R** jump (by letter in a long list).

## Changing the buttons (Controls)

Every system's buttons can be changed, and so can the hotkeys, from the in-game menu's
**Controls** page (a tab in the Classic themes). Any button of the console can be used, the ones
the games never used before included: on the Konkr Pocket Block its MODE key, its second side key
and its back key; on the Konkr Pocket Advance its spare buttons. A button with no name of its own
shows as **Button 1**, **Button 2** and so on.

| Row | |
|---|---|
| Buttons for | **All games**: the buttons are the same for every game of the system. **This game**: this game keeps its own, starting from the system's. Back to All games drops the game's own |
| Game buttons | each of the game's buttons (A, B, START, the d-pad...) and the console's button that plays it. **A**, then press the button you want. **Left / Right** step through the buttons, or None |
| Hotkeys | Fast forward, Fast forward (hold), Rewind, Rewind (hold), Save state, Load state, Reset Game, Open the menu, and Swap Disk Side for a Famicom Disk System game. **A**, then press up to three buttons together; they run the hotkey when held together, and the game does not see them meanwhile |
| Reset to default | every button back as it came |

- Several of the game's buttons may share one of the console's.
- The names follow each system's own pad: the Mega Drive's A, B, C, X, Y, Z and MODE, the Master
  System's and Game Gear's 1 and 2, the NES Zapper's trigger (R) and away from the screen (L).
  Turbo A and Turbo B press the game's A or B again and again while held (Game Boy, Game Boy
  Color, Game Boy Advance and SNES; the NES's own turbo buttons are its X and Y).
- A hotkey runs once its buttons have been held together for a moment, so a brush of a button
  never loads a state.
- Save state and Load state use the slot picked in the in-game menu. Not during a netplay
  session, nor Load state in RetroAchievements' hardcore.
- The **Menu** button (the side key on the Konkr Pocket Block), **Power** and
  **SELECT + START + L + R** always do what they do, whatever the map; the in-game menu itself is
  always worked with the buttons as they are printed, so it can never be locked out.
- The maps are kept on the card in `gammaos/controls/` (see [[Card Layout]]); GammaOS Pico Tool's
  card updates leave them as they are.
