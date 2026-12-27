<p align="center"><a href="README.md">Deutsch</a> · <b>English</b></p>

<h1 align="center"><img src="bilder/en/titel.webp" width="100%" alt="FilMaNH Station – Everything you need, right at the printer. A touch display to build yourself."></h1>

<p align="center">
  <a href="https://github.com/NikolausH76/FilMaNH-Station/releases/download/v0.9.6/filmanh-station-0.9.6.img.xz"><img src="https://img.shields.io/badge/Raspberry_Pi-Get_the_image-2A59D6?style=for-the-badge" alt="Download the image for Raspberry Pi"></a>
  <a href="https://makerworld.com/en/models/3764952-filmanh-3d-printing-filament-management-enclosure"><img src="https://img.shields.io/badge/MakerWorld-Case-2A59D6?style=for-the-badge" alt="Case on MakerWorld"></a>
  <a href="https://github.com/NikolausH76/FilMaNH/blob/main/README.en.md"><img src="https://img.shields.io/badge/Mac_·_Windows_·_Android-FilMaNH-2A59D6?style=for-the-badge" alt="FilMaNH for Mac, Windows and Android"></a>
</p>

<p align="center">
  Free · no account · no cloud · in 7 languages<br>
  <a href="https://github.com/NikolausH76/FilMaNH/blob/main/handbook/station.md">User guide</a> · <a href="FEATURES.md">All features</a> · <a href="https://github.com/NikolausH76/FilMaNH-Station/releases">What’s new</a> · <a href="https://ko-fi.com/filmanh">Support</a>
</p>

The spool sits next to the printer, the computer is somewhere else. The station brings [FilMaNH](https://github.com/NikolausH76/FilMaNH/blob/main/README.en.md) to where you
print: a Raspberry Pi with a 7-inch touch display, optionally with a scale and a label printer.

## Put it on, tap, done

<img src="bilder/en/wiegen.webp" width="100%" alt="Weigh: 1,034 g on the scale, the matching spool is suggested">

Put the spool on the scale and the station suggests which one it is. One tap and the remaining amount is right again.
Without a scale, just enter the weight.

## A new spool in a few seconds

<img src="bilder/en/neu.webp" width="100%" alt="New spool: choosing the colour">

Tap brand, material and colour, and the label comes straight out of the printer next to it. With an NFC reader, the
station recognises original Bambu Lab and Snapmaker spools by their built-in chip.

## All your printers in view

<img src="bilder/en/drucker.webp" width="100%" alt="H2C printer with the current print, time left and AMS">

Time left, spools in the AMS, live view and the print in 3D. If a spool won’t last, it says so right there.

## What’s next?

<img src="bilder/en/plan.webp" width="100%" alt="Print plan: the A1 mini is free, the next print is shown in large type">

The print plan shows in large type which printer is free, what comes next and whether the filament is already loaded.
Plan, move and tick off prints right on the display.

## And when nobody touches it

<img src="bilder/en/ruhe.webp" width="100%" alt="Idle screen with time, weather and the current print">

Then the display shows the time, the weather and your running prints, and the model grows along with the print. The
landscape behind them follows the real weather, the time of day and the seasons.

## With your computer or on its own

| | With FilMaNH on the computer | Station on its own |
|---|---|---|
| **Spools and prints** | live on the computer | live on the station |
| **Computer must be running** | yes | no |
| **Phone app** | pairs with the computer | pairs with the station |

You can switch at any time and take all your data with you. For the details, see [Two modes](FEATURES.md#two-modes).

## Build it yourself

<a href="https://makerworld.com/en/models/3764952-filmanh-3d-printing-filament-management-enclosure"><img src="bilder/en/gehaeuse.webp" width="100%" alt="Open case with a Raspberry Pi, next to it the finished station"></a>

You print the case yourself. The files are free on [MakerWorld](https://makerworld.com/en/models/3764952-filmanh-3d-printing-filament-management-enclosure) and fit two displays.

## What you need

| Part | Note |
|---|---|
| **Raspberry Pi 4** | 2 GB or more, tested with it. A Raspberry Pi 5 should work (not tested). |
| **microSD card** | 16 GB or more |
| **7-inch touch display** | Both tested, with a case for each:<br>• **Raspberry Pi Touch Display 2** (7-inch): connects directly to the Pi, including power. Brightness can be set on the station.<br>• **HDMI touch display with 1024 × 600**, touch via USB. The case fits displays with a 165 × 106 mm board and a 154 × 86 mm picture area. |
| **Power supply** | official USB-C power supply for the Pi 4 (5.1 V, 3 A). If an HDMI display needs more power than the Pi provides over USB: a USB hub with its own power supply. |
| **Scale** (optional) | Dymo M5 via USB (other Dymo USB scales should work). It switches itself off after 3 minutes; the station then shows “Scale off”. |
| **Label printer** (optional) | Brother QL via USB, e.g. QL-570, QL-700, QL-800, QL-820NWB, QL-1100 |
| **Barcode scanner** (optional) | any USB scanner that types like a keyboard: FilMaNH labels and EAN codes |
| **NFC reader** (optional) | PN532 module (V3) on the pin header of the Pi, 4 wires; see the [manual](https://github.com/NikolausH76/FilMaNH/blob/main/handbook/station.md#nfc-reader) for wiring |
| **Case** (optional) | to print yourself, on [MakerWorld](https://makerworld.com/en/models/3764952-filmanh-3d-printing-filament-management-enclosure) |

**Without a display:** The station also runs without a screen. Flash the image, connect the network cable and power, then
set it up in FilMaNH on the computer (2.1.5 or later) under **Settings › Station**.

## Flash the image and set up

1. Download the image: [`filmanh-station-0.9.6.img.xz`](https://github.com/NikolausH76/FilMaNH-Station/releases/download/v0.9.6/filmanh-station-0.9.6.img.xz) (about 890 MB). Not every version comes with a new
   image – after setup, the station fetches the latest version itself.
2. Write it to the microSD card with [Raspberry Pi Imager](https://www.raspberrypi.com/software/): choose
   **Operating system › Use custom**, **without** OS customisation (Wi-Fi and country are set on the station).
3. Put the card in the Pi, connect the display, scale and label printer, power on.
4. The station starts straight into setup: language, country and time zone, Wi-Fi (not needed with a cable), then the
   **Main device**: **This station** or **Computer**.

The station looks for **updates** itself, every hour; to check right away, use **Check for updates** under
**Settings › System**. If there's a new version, the version number next to “FilMaNH Station” at the top turns red,
and the idle screen shows the hint too; it is installed with a tap under **Settings › System**. An update is just the
program (about 20 MB), not a new image. Updates are signed, and the station checks this before installing. Raspberry
Pi OS installs system security updates itself.

## Your data stays with you

Your data stays with you: on the station or on your computer – no account, no cloud, no analytics. The station only
goes online for its updates and the filament catalog (both on GitHub), for Raspberry Pi OS security updates, for the
time, for a shop link and – if you choose a place – for the weather from Open-Meteo. It only connects to Spoolman if you
set that up. The printers' access codes are stored encrypted on the station. More:
[privacy statement](https://github.com/NikolausH76/FilMaNH/blob/main/DATENSCHUTZ.md)

## Help out

Something doesn’t work or is missing? Open an [issue](https://github.com/NikolausH76/FilMaNH-Station/issues). What hasn’t been checked on a real device yet is listed
under [Built in, but not tested yet](FEATURES.md#built-in-but-not-tested-yet).

---

© 2026 N. Hass. Free to use, all rights reserved; the source code is not public. Case: see MakerWorld for the license. ([License](LICENSE.txt))

The image contains Raspberry Pi OS and free software under their own licenses: [third-party components](FREMDE-BAUSTEINE.txt).

FilMaNH Station is an independent project and not affiliated with Bambu Lab, Snapmaker, Raspberry Pi Ltd, Dymo or
Brother.
