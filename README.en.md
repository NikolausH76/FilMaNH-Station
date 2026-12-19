<p align="center">
  <img src="bilder/logo.png" width="104" alt="FilMaNH logo">
</p>

<h1 align="center">FilMaNH Station</h1>

<p align="center">
  <b>Weigh spools, add new ones and print labels – right next to the 3D printer</b><br>
  A Raspberry Pi with a 7-inch touch display, a scale and a label printer.<br>
  On its own with its own printers, or together with <a href="https://github.com/NikolausH76/FilMaNH">FilMaNH</a> on a Mac or Windows PC.
</p>

<p align="center">
  🌐 <b>Deutsch · English · Español · Français · Italiano · Nederlands · Polski</b><br>
  <sub>Interface in 7 languages</sub>
</p>

<p align="center">
  <a href="https://github.com/NikolausH76/FilMaNH-Station/releases/latest"><img src="https://img.shields.io/github/v/release/NikolausH76/FilMaNH-Station?label=Version&color=2A59D6" alt="Latest version"></a>
</p>

<p align="center"><a href="README.md">Deutsch</a> · <b>English</b></p>

<p align="center">
  <img src="fotos/station-start.jpg" width="800" alt="FilMaNH Station in its printed case, home screen">
</p>

<p align="center">
  <a href="https://github.com/NikolausH76/FilMaNH-Station/releases/download/v0.9.5/filmanh-station-0.9.5.img.xz"><img src="https://img.shields.io/badge/Image_for_Raspberry_Pi-Download-2A59D6?style=for-the-badge" alt="Download the Raspberry Pi image"></a>
  <a href="https://makerworld.com/en/models/3764952-filmanh-3d-printing-filament-management-enclosure"><img src="https://img.shields.io/badge/Case-on_MakerWorld-2A59D6?style=for-the-badge" alt="Case on MakerWorld"></a>
  <a href="https://github.com/NikolausH76/FilMaNH/blob/main/README.en.md"><img src="https://img.shields.io/badge/FilMaNH-Mac,_Windows,_Android-2A59D6?style=for-the-badge" alt="FilMaNH for Mac, Windows and Android"></a>
</p>

<p align="center">
  <a href="https://ko-fi.com/filmanh"><img src="https://img.shields.io/badge/Support_FilMaNH-Ko--fi-FF5E5B?style=for-the-badge" alt="Support FilMaNH on Ko-fi"></a>
</p>

## What it's about

The spool sits next to the printer, the computer is somewhere else. The station brings the essentials to where you
print: put the spool on the scale, tap, done – the remaining amount is right again. Add new spools from the catalog,
and the label comes straight out of the printer next to it. And when nobody touches it, the display shows in large
type what the printers are doing.

The station is an add-on to FilMaNH. It runs on a Raspberry Pi from a ready-made image – no keyboard, no command-line
setup.

## Two modes

| | **Main device: Computer** | **Main device: This station** |
|---|---|---|
| Who reads the printers | FilMaNH on the computer | the station |
| Where spools and prints live | on the computer | on the station |
| What the station can do | everything (from FilMaNH 1.9.0) | everything: printers, deductions, history, projects, sales, costs, statistics |
| Computer must be running | yes | no |

**Computer as main device:** the station pairs with FilMaNH (version 1.2.9 or later): in FilMaNH under
**Settings › Station** turn on “Allow station”, tap the computer on the station, check that both show the same 6-digit
code, then click **Allow** on the computer. No phone is needed.

**This station as main device:** the station connects to the printers itself and keeps the inventory. That suits you
if the computer isn't always on.

**Station as main device (FilMaNH 1.4.0 or later):** If you already use FilMaNH, you can transfer all data to the
station – spools, prints, projects, photos and access codes. The station then works on its own, and FilMaNH on the
computer can do everything as before; what you change there applies on the station. **Bring back** makes the computer the main device again at any time. The computer keeps forwarding
print files from Bambu Studio and OrcaSlicer to the station so it knows the usage per spool.

## Features

<table>
<tr>
<td width="50%" valign="top">

<img src="images/wiegen.png" alt="Weigh">

### Weigh

- Put the spool on the scale: the station suggests the spools whose weight matches; otherwise enter the number or
  scan the label
- Remaining = scale minus empty-spool weight, booked with one tap
- The scale wakes the station: spool on, display on

</td>
<td width="50%" valign="top">

<img src="images/neu.png" alt="New spool">

### New spool

- Brand, material and colour from the catalog with over 7,000 filaments, or your own filament
- New and sealed or opened – then the weight on the scale counts
- Several identical spools at once, with price and storage location, straight with a label

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="images/drucker.png" alt="Printers">

### Printers

- Current print with time left, spools in the AMS and slots, printer messages
- **Live view** of the printer camera; **Show all printers** shows all cameras at once as tiles
- Chamber light, maintenance plan, printer storage, AMS humidity, 3D view of the current print
- **Check print file:** are the spools enough, what does the print cost?
- Bambu Lab (A1, P1, P2S, X1, H2, H3C) and Snapmaker U1 – also with Extended firmware (smooth live view, Spoolman,
  assigning spools via NFC tags); experimentally also Klipper, Creality, Prusa,
  Anycubic, Elegoo and Flashforge

</td>
<td width="50%" valign="top">

<img src="images/druck.png" alt="Print">

### History and prints

- Every print with preview, 3D view, timelapse, filaments, costs (material, power, machine) and printer messages; the
  history can be filtered by printer
- Decide and book open prints, undo a deduction, mark as waste, note, project
- Projects with a selling price from costs, labour and markup; sales with invoices, quotes, customers and revenue
  (documents are written on the computer)
- Statistics: prints, filament, costs, waste and purge waste, costs per month, per material, per printer and the most
  expensive models – for 30 days, the year or everything

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="images/spule.png" alt="Spool">

### Spools and labels

- Remaining amount, location, opened and dried date, history per spool; edit everything, including the number (e.g.
  for your own storage system)
- Labels with number, colour and QR code: Brother QL via USB, Dymo LabelWriter and other label printers, also on A4
  sheets
- **NFC reader:** holding a spool to it opens the spool; write tags, create original Bambu Lab and Snapmaker spools
  from their built-in chip – without typing
- **Reorder:** what's below minimum stock and what will run out soon at the current usage

</td>
<td width="50%" valign="top">

<img src="images/werkstatt.png" alt="Idle screen">

### Idle screen

- After 3 minutes without a touch: running prints in large type, readable from a few metres; otherwise the clock and
  – with a place set – the weather
- The weather as a moving picture above a landscape that changes with the seasons
- The progress bar in the colour of the filament that's printing right now
- How many metres of filament are left to print to HQ 49504 – and then back home
- With no print running, the display goes dark after an hour (adjustable) and saves power; on Touch Display 2 the
  backlight turns off completely

</td>
</tr>
</table>

Everything in detail: [station manual](https://github.com/NikolausH76/FilMaNH/blob/main/handbook/station.md) – also on the station itself under the question mark.

## How it works together

- **FilMaNH on Mac and Windows:** [FilMaNH](https://github.com/NikolausH76/FilMaNH) is the program on the computer. If
  the computer is the main device, the station uses its inventory; if the station is the main device, the computer
  shows its state. If one of the devices can no longer find the other at its address (new address from the router,
  Wi-Fi instead of cable), it searches for it on its own.
- **Phone (Android and iPhone):** The FilMaNH apps pair with the main device – the computer or, when the station works
  on its own, the station (QR code under **Settings › Computers and phones**). Scan spools, put them in slots, weigh,
  view printers and live images, book prints, projects, invoices and orders.
- **Printers:** The station only reads the printers. On the printer it only switches the chamber light and, on
  some printers, the camera for the live view. It deletes files on the printer's storage only after you confirm, and
  never during a print. Bambu Lab and the Snapmaker U1 need neither LAN mode nor developer mode; Anycubic, the Elegoo
  Centauri Carbon 2 and usually Flashforge only work in LAN mode ([Other
  printers](https://github.com/NikolausH76/FilMaNH/blob/main/handbook/README.md#other-printers-experimental)).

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
| **Case** (optional) | to print yourself, see below |

**Without a display:** The station also runs without a screen. Flash the image, connect the network cable and power, then
set it up in FilMaNH on the computer (2.1.5 or later) under **Settings › Station**.

## Case to print

<p align="center">
  <img src="fotos/station-werkstatt.jpg" width="640" alt="Printed case with stand, idle screen">
</p>

The print files are available free of charge on [MakerWorld](https://makerworld.com/en/models/3764952-filmanh-3d-printing-filament-management-enclosure), in two versions:

- for the 7-inch Raspberry Pi Touch Display 2
- for a 7-inch HDMI touch display with 1024 × 600 (dimensions under [What you need](#what-you-need))

## Flash the image and set up

1. Download the image: [`filmanh-station-0.9.5.img.xz`](https://github.com/NikolausH76/FilMaNH-Station/releases/download/v0.9.5/filmanh-station-0.9.5.img.xz) (about 890 MB). Not every version comes with a new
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

## Privacy

Your data stays with you: on the station or on your computer – no account, no cloud, no analytics. The station only
goes online for its updates and the filament catalog (both on GitHub), for Raspberry Pi OS security updates, for the
time, for a shop link and – if you choose a place – for the weather from Open-Meteo. It only connects to Spoolman if you
set that up. The printers' access codes are stored encrypted on the station. More:
[privacy statement](https://github.com/NikolausH76/FilMaNH/blob/main/DATENSCHUTZ.md)

## Built in, but not tested yet

- **Raspberry Pi 5** and displays other than the two under [What you need](#what-you-need)
- **Live view on X1, P1 and P2S** – tested with H2C, A1 mini and Snapmaker U1, on its own and under **Show all
  printers**
- **NFC reader inside the case** – tested uncovered on a Raspberry Pi 4
- **Dymo LabelWriter** and other label printers with a driver – tested with an office printer on the network on A4
  sheets
- **Klipper, Creality, Prusa, Anycubic, Elegoo and Flashforge** (experimental) and **Bambu H3C** – not yet on a device
  of our own

If you use any of these, a short [report](https://github.com/NikolausH76/FilMaNH-Station/issues) helps.

## Questions and bugs

Please report them as an [issue](https://github.com/NikolausH76/FilMaNH-Station/issues).

---

© 2026 N. Hass. Free to use, all rights reserved; the source code is not public. Case: see MakerWorld for the license. ([License](LICENSE.txt))

The image contains Raspberry Pi OS and free software under their own licenses: [third-party components](FREMDE-BAUSTEINE.txt).

FilMaNH Station is an independent project and not affiliated with Bambu Lab, Snapmaker, Raspberry Pi Ltd, Dymo or
Brother.
