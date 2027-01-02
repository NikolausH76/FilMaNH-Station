# All features

[← Back to the start page](README.md) · [Deutsch](FUNKTIONEN.md)

## Weigh

<img src="images/wiegen.png" alt="Weigh">

- Put the spool on the scale: the station suggests the spools whose weight matches; otherwise enter the number or
  scan the label
- Remaining = scale minus empty-spool weight, booked with one tap
- The scale wakes the station: spool on, display on

## New spool

<img src="images/neu.png" alt="New spool">

- Brand, material and colour from the catalog with over 7,000 filaments, or your own filament
- New and sealed or opened – then the weight on the scale counts
- Several identical spools at once, with price and storage location, straight with a label

## Printers

<img src="images/drucker.png" alt="Printers">

- Current print with time left, spools in the AMS and slots, printer messages
- **Live view** of the printer camera; **Show all printers** shows all cameras at once as tiles, also your own network cameras
  (RTSP, MJPEG or JPEG)
- **Temperatures:** nozzle, bed and chamber during the print; tap them for the history since the start of the print
- **Problems:** If a printer stops, cancels or disappears in the middle of a print, the display turns on and shows the reason
- **Notifications your way:** for each occasion on the computer, on the phone or not at all, e.g. pause coming up, bed cooled
  down, spool almost empty, maintenance due; if you like, also while the phone app is closed (via the free app ntfy)
- **Did it turn out well?** Count a print as waste with one tap when it's done; without an answer it counts as good
- **Printer not connected?** The station checks why and tells you what helps
- Chamber light, maintenance plan, printer storage, AMS humidity, 3D view of the current print
- **Check print file:** are the spools enough, what does the print cost?
- Bambu Lab (A1, P1, P2S, X1, H2, H3C) and Snapmaker U1 – also with Extended firmware (smooth live view, Spoolman,
  assigning spools via NFC tags); experimentally also Klipper, Creality, Prusa,
  Anycubic, Elegoo and Flashforge

## Print plan

<img src="images/druckplan.png" alt="Print plan">

- Which printer is free, what comes next, when it will be done and whether the filament is loaded
- Plan prints (from the slicer or a USB stick), note them for later, move, edit, tick off and remove them
- Quiet time and time for changing can be set; prints are started in the slicer or at the printer

## History and prints

<img src="images/druck.png" alt="Print">

- Every print with preview, 3D view, timelapse, filaments, costs (material, power, machine) and printer messages; the
  history can be filtered by printer
- If the printer does not hand over the print file, the details from the same earlier print are used (Bambu Lab).
  Otherwise you enter the usage yourself, on the computer, at the station or on the phone
- Decide and book open prints, undo a deduction, mark as waste, note, project
- Projects with a selling price from costs, labour and markup; sales with invoices, quotes, customers and revenue
  (documents are written on the computer)
- Statistics: prints, filament, costs, waste and purge waste, costs per month, per material, per printer and the most
  expensive models – for 30 days, the year or everything

## Models and items

- **Model catalog:** browse your own print models with picture, print time and cost, save them for later and plan them right
  away; broken 3D models show a hint (adding, organising and repairing on the computer)
- **Items with stock and storage place:** scan the label on the shelf, put in, take out, count, reprint (creating them on the
  computer)
- **Orders** show for each line what is in stock, where, and what is still missing
- **Tick off finishing steps:** remove supports, sand, check, pack – for each line, all at once or piece by piece

## Spools and labels

<img src="images/spule.png" alt="Spool">

- Remaining amount, location, opened and dried date, history per spool; edit everything, including the number (e.g.
  for your own storage system)
- **Change several spools at once:** location, labels, dried, archive, shop and price
- **From a list:** import spools from Excel, Numbers, Spoolman or Bambuddy (CSV) from a USB stick, or save them there
- Labels with number, colour and QR code: Brother QL via USB, Dymo LabelWriter and other label printers, also on A4
  sheets
- **NFC reader:** holding a spool to it opens the spool; write tags, create original Bambu Lab and Snapmaker spools
  from their built-in chip – without typing
- **Reorder:** what's below minimum stock and what will run out soon at the current usage

## Your own start page

- Hold a tile, then move it, hide it or bring it back
- Your own logo, light or dark, colourful or neutral, original or clear spools
- Also runs without any display, set up and operated from the computer

## Idle screen

<img src="images/werkstatt.webp" alt="Idle screen">

- After 3 minutes without a touch: the clock, running prints and – with a place set – the weather, readable from a few
  metres
- A moving lakeside landscape in the real weather, from sunrise to starry sky, with rain, snow, fog and thunderstorms;
  the trees follow the seasons
- In the evening the lights go on in the house, and on festive days something happens outside, matching your country: fireworks on
  New Year's Eve, the bunny at Easter, pumpkins at Halloween, red lanterns at Lunar New Year and more. Everything is
  mirrored in the lake
- On many days, it tells you what is being celebrated somewhere in the world
- The model grows along with the print
- At the bottom right, load and temperature of the Raspberry Pi and free space on the card and USB storage
- The progress bar in the colour of the filament that's printing right now
- How many metres of filament are left to print to HQ 49504 – and then back home
- With no print running, the display goes dark after an hour (adjustable) and saves power; on Touch Display 2 the
  backlight turns off completely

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
print files from Bambu Studio and OrcaSlicer to the station so it knows the usage per spool, along with the texts for
printer messages.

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

## Built in, but not tested yet

- **Raspberry Pi 5** and displays other than the two under [What you need](README.md#what-you-need)
- **Live view on X1, P1 and P2S** – tested with H2C, A1 mini and Snapmaker U1, on its own and under **Show all
  printers**
- **Your own network cameras** – not yet with a real camera; **ntfy** – not yet with a real phone
- **NFC reader inside the case** – tested uncovered on a Raspberry Pi 4
- **Dymo LabelWriter** and other label printers with a driver – tested with an office printer on the network on A4
  sheets
- **Klipper, Creality, Prusa, Anycubic, Elegoo and Flashforge** (experimental) and **Bambu H3C** – not yet on a device
  of our own

If you use any of these, a short [report](https://github.com/NikolausH76/FilMaNH-Station/issues) helps.
