# BIOS files

Two systems use a BIOS file of your own: the Game Boy Advance (optional but recommended) and the
Famicom Disk System (needed). Neither is included.

| System | File on the card | Size |
|---|---|---|
| Game Boy Advance | `bios/gba_bios.bin` | 16 KB (16 384 bytes) |
| Famicom Disk System | `bios/disksys.rom` | 8 KB (8 192 bytes) |

## The Game Boy Advance BIOS

Copy your own console's Game Boy Advance BIOS to the card as **`bios/gba_bios.bin`** (exactly
16 384 bytes). It is Nintendo's and is not included.

With it:

- Game Boy Advance games start on **Nintendo's own BIOS**, with the original boot logo and chime.
- The games get the exact BIOS routines they were made against.
- **gpSP**, the second Game Boy Advance emulator, can run (it needs the BIOS).

Without it, **armGBA** uses its built-in replacement BIOS, which runs most games but not all of them
the same way, and plays its own logo instead.

`gba_bios.bin` at the root of the card (where older cards had it) is read too. The BIOS logo's
settings are under [[Settings]] > BIOS Boot, and the BIOS each game uses can be chosen in the
[[In-Game Menu]] (Gameplay > Core options > BIOS).

## The Famicom Disk System BIOS

Famicom Disk System games (`.fds`) need the Disk System BIOS on the card as **`bios/disksys.rom`**
(8 KB). `disksys.rom` at the root of the card is read too. It is Nintendo's and is not included.

Without it, a Disk System game does not start, and a note says **"Disk System games need
disksys.rom in the bios folder"**. NES and Famicom cartridges (`.nes`, `.unf`) need no BIOS.

## The other systems

Game Boy, Game Boy Color, NES / Famicom cartridges, SNES and the Sega systems need no BIOS.
