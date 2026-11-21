# Cheats

New in 1.1.1. Every system has cheats: the in-game menu's **Cheats** page (in the Classic themes, the
**Cheats** tab) lists the game's cheats, and A, Left or Right turns each one on or off. The cheats
you turn on are on again the next time you play the game.

## Where the cheats come from

- **The card's cheat database.** The release's card carries RetroArch's cheat database (from
  [libretro-database](https://github.com/libretro/libretro-database), CC BY-SA 4.0) in
  `gammaos/cheats/`, one file per system. A game is found by its dump's checksum, whatever its file
  is called and also from a `.zip` or `.7z`, so the codes listed are the ones made for that dump.
  A dump the database has no cheats for (another revision or region, a hack) shows no Cheats page.
- **Your own cheats.** Put a RetroArch `.cht` file in `gammaos/cheats/<system>/`, named as the game
  (`gammaos/cheats/snes/Super Mario World.cht` for `roms/snes/Super Mario World.smc`). Its cheats
  come under **Your cheats**, and those the file marks as enabled are on at the first start. The
  system folders are `gb`, `gbc`, `gba`, `nes`, `snes`, `md` (Mega Drive / Genesis), `sms` and `gg`.

The cheats on are kept in `gammaos/cheats/<system>/<game>.on`, a code a line.

## The codes each system takes

| System | Codes |
|---|---|
| Game Boy Advance | GameShark, Action Replay, CodeBreaker (armGBA; gpSP has no cheats) |
| Game Boy, Game Boy Color | Game Genie, GameShark |
| NES | Game Genie, raw address codes (`AAAA:VV`, `AAAA?CC:VV`) |
| SNES | Game Genie, Pro Action Replay, raw address codes (snes9x and armSNES) |
| Mega Drive, Master System, Game Gear | Game Genie, Action Replay |

A code the emulator cannot read says **Not read**. Codes that ask for a value to be filled in
(`XX` or `??` in the database) are left out.

## Good to know

- Long lists come in parts: the first row, **Page**, steps through them with Left and Right.
- Some games need a master code first ("Must Be On", "Enable Code"): turn it on before the others.
- While any cheat is on, [[RetroAchievements]] waits: nothing unlocks, and the Achievements row says
  Paused. Turn every cheat off and achievements count again from there.
- No cheats while [[Playing Together]]: the other console would not have them.
