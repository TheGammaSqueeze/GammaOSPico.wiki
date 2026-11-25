# Before you start

## What GammaOS Pico changes

GammaOS Pico replaces the console's **bootloader** (the LK) and, since 1.2.0, changes one
instruction of its **secure firmware** (the tee). On both consoles each is written
to both of its slots: the bootloader to `lk_a` and `lk_b`, the secure firmware to `tee_a` and
`tee_b` (before 1.2.0 the Konkr Pocket Block got `lk_a` only). Android,
your Android apps and data, and every other partition stay as they are.

The secure firmware written is the console's own stock one (BW03 on the Konkr Pocket Advance, V02
on the Konkr Pocket Block) with the one change that lets the bootloader use the console's other
CPU cores (the [Big Core](In-Game-Menu#big-core) option). Android starts with it as before, and
going back to stock puts the stock one back. If your console's Android is another firmware
version, know that you get this version's secure firmware, and this version's stock one when you
go back, not the one your console had. A secure firmware the console cannot start leaves it dark
until SP Flash Tool or mtkclient write a working one.

- **With the GammaOS Pico microSD card in**, the console starts GammaOS Pico.
- **Without it** (or after **Boot to Android** in the menu), it starts Android as before.

Everything GammaOS Pico uses (the menu, the emulators, settings, saves, states, box art) is on the
card. Swap the card and you swap the whole setup. The same card works in both consoles.

## The risks

> [!CAUTION]
> **This is experimental software with no warranty.** Flashing a bootloader is the riskiest thing
> you can do to a console: an interrupted or wrong flash can leave it unable to start. The flash
> package includes the console's stock bootloader, and SP Flash Tool and mtkclient work below the
> bootloader so they can write it back, but **nothing is guaranteed**. You install it **at your own
> risk**, and nobody involved is responsible for a bricked or damaged console or lost data.

- **Android's OTA updates may stop working** while GammaOS Pico's bootloader is installed, and an
  OTA that does install may put the stock bootloader back (GammaOS Pico then no longer starts until
  you flash it again).
- **On the Konkr Pocket Block**, an Android update (OTA) installs into the console's second slot
  and switches to it, which starts that slot's stock bootloader: GammaOS Pico no longer starts
  until you install its bootloader again. Do that after every Android update.
- Battery saves, save states and settings are only on the card: **back the card up** now and then.
- AYANEO publishes the Konkr Pocket Advance's full stock firmware for SP Flash Tool at
  [ayaneo.com/support/download](https://ayaneo.com/support/download) (Konkr is an AYANEO brand):
  the last resort if a console no longer starts. Know where it is before you begin (for the Konkr
  Pocket Block, look for its firmware on the same page).

## Before you install

1. **Update Android to its latest version**: in Android's Settings, check for a system update and
   install every one offered. Do it now: OTA updates may not work afterwards (and on the Konkr
   Pocket Block, each one means installing the GammaOS Pico bootloader again).
2. **Charge the console** to at least 50 %. A flash that stops halfway is the main way to brick.
3. Have a **good USB cable** and a computer (Windows, or Linux for mtkclient).
4. Have a **microSD card** (any size; 32 GB or more is comfortable), which will be formatted.
5. Read [[Installing]] once from start to end before you begin.

## What it is not

GammaOS Pico works **fully offline**. From 1.1 it can join [[Wi-Fi]] (for [[RetroAchievements]]
and box art from the network) and link two consoles over Bluetooth ([[Playing Together]]); both
are off until you turn them on. There is no store, no account of its own and no updates over the
air. It is released **as it is**: **no feature requests, issues or pull requests are accepted**,
and there is no support channel.
