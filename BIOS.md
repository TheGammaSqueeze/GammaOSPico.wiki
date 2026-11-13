# The Game Boy Advance BIOS

Copy your own console's Game Boy Advance BIOS to the card as **`bios/gba_bios.bin`** (exactly
16 384 bytes). It is Nintendo's and is not included.

With it:

- Game Boy Advance games start on **Nintendo's own BIOS**, with the original boot logo and chime.
- The games get the exact BIOS routines they were made against.
- **gpSP**, the second Game Boy Advance emulator, can run (it needs the BIOS).

Without it, **armGBA** uses its built-in replacement BIOS, which runs most games but not all of them
the same way, and plays its own logo instead.

The other systems need no BIOS. `gba_bios.bin` at the root of the card (where older cards had it)
is read too. The BIOS logo's settings are under [[Settings]] > BIOS Boot, and the BIOS each game
uses can be chosen in the [[In-Game Menu]] (Gameplay > Core options > BIOS).
