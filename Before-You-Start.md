# Before you start

## What GammaOS Pico changes

GammaOS Pico replaces **one thing** on the console: its **bootloader** (the LK), in both of its
slots, `lk_a` and `lk_b`. Android, your Android apps and data, and every other partition stay as
they are.

- **With the GammaOS Pico microSD card in**, the console starts GammaOS Pico.
- **Without it** (or after **Boot to Android** in the menu), it starts Android as before.

Everything GammaOS Pico uses (the menu, the emulators, settings, saves, states, box art) is on the
card. Swap the card and you swap the whole setup.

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
- Battery saves, save states and settings are only on the card: **back the card up** now and then.
- AYANEO publishes the console's full stock firmware for SP Flash Tool at
  [ayaneo.com/support/download](https://ayaneo.com/support/download) (Konkr is an AYANEO brand):
  the last resort if a console no longer starts. Know where it is before you begin.

## Before you install

1. **Update Android to its latest version**: in Android's Settings, check for a system update and
   install every one offered. Do it now: OTA updates may not work afterwards.
2. **Charge the console** to at least 50 %. A flash that stops halfway is the main way to brick.
3. Have a **good USB cable** and a computer (Windows, or Linux for mtkclient).
4. Have a **microSD card** (any size; 32 GB or more is comfortable), which will be formatted.
5. Read [[Installing]] once from start to end before you begin.

## What it is not

GammaOS Pico is an **offline** OS: no Wi-Fi, no Bluetooth, no accounts, no store, no updates over
the air. It is released **as it is**: **no feature requests, issues or pull requests are accepted**,
and there is no support channel.
