# CatWalk egg firmware — Slovak localization fork

A step-counting cat that lives in an egg on your keychain or bag. The egg counts your steps all day
towards a daily goal, the cat gets hungry and happy with how much you walk and finds treasures along
the way, and you can play with it and set reminders to feed it and clean its litter box. It runs on
a Waveshare ESP32-S3-Touch-LCD-1.69 board (revision V2.1) in a 3D-printed case. The build guide is at
https://techbryan.com/tamagotchi-guide.

This is a fork of [Bryan Lin's original CatWalk project](https://github.com/bryanlin850/tamagotchi-step-counter).
It adds Slovak language support, regional display settings and manual home-screen sleep to the
**standalone firmware (1.0.10)**.
The firmware that pairs with the app remains unchanged.

## What's new in this fork

- **English / Slovenčina (EN / SK):** switch languages without resetting your cat, with Slovak
  diacritics throughout the interface. English remains the default.
- **12-hour / 24-hour clock:** choose AM/PM or 24-hour time independently of the language.
  This applies to the home screen, reminder and feeding times, and the time editor.
- **Localized date:** Slovak uses DD/MM/YYYY (day/month/year); English retains the original
  month-first order. Switching languages does not change the date stored in the clock.
- **Second settings page:** tap the right arrow in MENU to find the LANGUAGE and TIME FMT yellow
  tiles. Tap either tile to toggle its setting. BACK returns to the first menu page, then to the
  home screen. Before hatching, the same settings are accessible from INFO.
- **Persistent preferences:** language and time format are saved in flash and survive power cycles.
- **Manual display sleep:** a short PWR press on the home screen immediately darkens the display
  without interrupting step counting. Either physical button wakes the display. Short PWR presses
  elsewhere retain existing navigation behavior, and holding PWR for five seconds still switches
  the egg off. Home-screen button labels now read MENU and SLEEP (USPAŤ in Slovak).

The standalone build compiled successfully for the ESP32-S3. The Slovak interface and manual
display sleep were tested on a physical CatWalk egg; all 155 desktop regression tests passed.

## Firmware versions

There are two versions of the firmware. Pick one:

| | [With the app](with-the-app) | [On its own](on-its-own) |
| --- | --- | --- |
| What you need | An iPhone with the CatWalk app, and 2.4 GHz Wi-Fi | Nothing but the egg |
| Your cat | Hatched and rerolled in the app, then sent to the egg | Hatched and rerolled on the egg |
| Your steps | On the egg and in the app | On the egg |
| Settings | In the app or on the egg | On the egg |
| New versions | The egg updates itself over Wi-Fi | Flash it again over USB |
| Version | 1.1.0 (unchanged upstream firmware) | 1.0.10 + localization and manual sleep |

- **With the app** is the version developed by the original author. It pairs with CatWalk over
  Bluetooth and syncs over Wi-Fi. The app is in testing and isn't on the App Store yet: for now the way to get it is the
  guide's [flasher](https://techbryan.com/tamagotchi-guide/flash), which shows how once it has put
  this firmware on your egg.
- **On its own** needs no phone, no account and no Wi-Fi. The egg paints its cat itself. This fork
  builds on 1.0.10, which adds streaks, and provides the localization and manual sleep features above.

You can move an egg from one to the other, but it starts over as a new egg with a new cat each time.

## Install the localized standalone firmware

1. [Download this fork as a ZIP](https://github.com/zahumenskyduri/tamagotchi-step-counter/archive/refs/heads/main.zip)
   or clone it:

   ```bash
   git clone https://github.com/zahumenskyduri/tamagotchi-step-counter.git
   cd tamagotchi-step-counter/on-its-own
   ```
2. Follow the [standalone build and flashing instructions](on-its-own/README.md#flashing-it)
   for Arduino CLI or Arduino IDE. Use a Waveshare ESP32-S3-Touch-LCD-1.69 (V2.1) and a USB data cable.
3. After flashing, open MENU, tap the right arrow and select your preferred language and time format.
   If the egg has not hatched yet, open INFO to access the same settings.

When updating an existing standalone egg, use the normal sketch upload to preserve its cat and
settings. Do not erase the entire flash or use the merged whole-flash image if you want to keep them.

The original author's [browser flasher](https://techbryan.com/tamagotchi-guide/flash) installs
upstream firmware, not the customized firmware in this fork. Build and upload from this fork to
use the fork's changes.

For coding agents, each firmware folder has its own README and AGENTS.md with the build steps.

The app's own code isn't in this repository.

## License

For personal and other noncommercial use: build one, change it and share it, but don't sell it. See
[LICENSE.md](LICENSE.md) (PolyForm Noncommercial 1.0.0). The fonts are SIL OFL 1.1 (`licenses/`).
