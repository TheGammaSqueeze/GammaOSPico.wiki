# Saves and states

Everything a game writes goes to the card, in folders GammaOS Pico makes as needed. Files are named
after the game (its file name without the extension).

| What | Where |
|---|---|
| Battery saves (Game Boy Advance, Game Boy, Game Boy Color, NES, Sega systems) | `saves/gba/<game>.sav` |
| Battery saves (SNES) | `saves/snes/<game>.srm` |
| Save states, slots 1 to 10 | `states/armgba/` (Game Boy Advance on armGBA), `states/gba/` (gpSP, Game Boy, Game Boy Color), `states/snes/` (snes9x), `states/armsnes/` (armSNES), `states/genesis/`, `states/nes/` (NES, Famicom and Disk System): `<game>.st0` to `.st9` |
| Where you left off (Resume on Power On, Resume on Game Open) | the same folders, `<game>.sus` |
| Game Boy palettes chosen per game | `saves/gbpal/` |

- Saving a state happens while the game plays on: no pause.
- **Battery saves** reach the card when you exit a game or switch off by holding Power (Game Boy
  Advance games also as they save). Do not pull the card out during a game.
- **States are per emulator**: a Game Boy Advance state made with armGBA does not load in gpSP.
- **Back the card up** on a computer now and then: copy `saves/` and `states/`.
- Battery saves from other emulators that use the same `.sav` / `.srm` format can be copied in
  under the game's name.

Settings, play time and the recently played list are in `gammaos/` (see [[Card Layout]]).
