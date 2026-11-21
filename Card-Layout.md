# The card's files

| Path | What |
|---|---|
| `gammaos/boot.cfg` | `boot=sd` starts GammaOS Pico, `boot=android` starts Android (set by Boot to Android; hold SELECT at power on to come back) |
| `gammaos/menu.pack`, `gammaos/current-*.pack` | the menu and its themes, for both consoles' screens |
| `gammaos/lang-*.pack` | the menu languages |
| `gammaos/names.pack` | the letters game names in other scripts are drawn with |
| `gammaos/settings.bin` | your settings |
| `gammaos/folders.txt` | folders of your own to look for games in (see [[Adding Games]]) |
| `gammaos/playtime.txt` | each game's play time and last played |
| `gammaos/recent.txt` | the recently played list |
| `gammaos/archives.idx` | what each .zip / .7z holds, so they are not opened at every power on |
| `gammaos/cart_header.bin`, `gammaos/blackbox.bin` | the boot logo's cartridge header, and a record kept for diagnosing crashes |
| `cores/` | the emulators (`armgba-pico`, `gpsp-pico`, `gambatte-pico`, `snes9x-pico`, `armsnes-pico`, `genesis-plus-gx-pico`, `armnes-pico`) and RetroAchievements (`ra-pico`) |
| `gammaos/controls/` | your button maps: one file per system (`gba.map`, `snes.map`...) and, in a folder per system, a game's own when you gave it one ([[Buttons]]) |
| `gammaos/cheats/` | the cheat database (one `.gcd` file per system) and, in a folder per system, your own `.cht` files and the cheats you turned on ([[Cheats]]) |
| `gammaos/net/` | your saved Wi-Fi networks (`wifi.dat`, scrambled for this console), whether Wi-Fi was on, and what box art lookups remembered (see [[Wi-Fi]]) |
| `gammaos/ra/` | your RetroAchievements account (scrambled for this console), unlocks waiting to be sent, badges and the sets kept for playing offline (see [[RetroAchievements]]) |
| `bios/connsys/` | the Wi-Fi and Bluetooth chip's firmware for both consoles (comes with each release; leave it as it is) |
| `bios/certs/` | the trusted roots HTTPS connections are checked against (comes with each release) |
| `bios/gba_bios.bin` | your Game Boy Advance BIOS (see [[BIOS]]) |
| `bios/disksys.rom` | your Famicom Disk System BIOS (see [[BIOS]]) |
| `roms/<system>/` | your games (see [[Adding Games]]) |
| `roms/<system>/boxart/` | covers (see [[Box Art]]) |
| `saves/`, `states/` | battery saves and save states (see [[Saves and States]]) |
| `licences/` | the licences of the emulators and of the demo games |

Files in `gammaos/` that GammaOS Pico writes (settings, play time, recent, the index) can be
deleted with the console off; they are made again with defaults.

The same card works in the Konkr Pocket Advance and the Konkr Pocket Block: it can move from one
console to the other with its games, saves and settings.

When updating, copying a new card package over the card replaces the menu, the emulators, the
languages, `bios/connsys/` and `bios/certs/`, and leaves your games, saves, states, settings,
`folders.txt`, `gammaos/net/` and `gammaos/ra/` as they are.
