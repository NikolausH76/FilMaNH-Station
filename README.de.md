<p align="center"><a href="README.md">English</a> · <b>Deutsch</b></p>

<h1 align="center"><img src="bilder/titel.webp" width="100%" alt="FilMaNH Station – Alles Wichtige direkt am Drucker. Ein Touch-Display zum Selberbauen."></h1>

<p align="center">
  <a href="https://github.com/NikolausH76/FilMaNH-Station/releases/download/v0.9.6/filmanh-station-0.9.6.img.xz"><img src="https://img.shields.io/badge/Raspberry_Pi-Image_laden-2A59D6?style=for-the-badge" alt="Image für Raspberry Pi laden"></a>
  <a href="https://makerworld.com/de/models/3764952-filmanh-3d-druck-filament-verwaltung-gehause"><img src="https://img.shields.io/badge/MakerWorld-Gehäuse-2A59D6?style=for-the-badge" alt="Gehäuse auf MakerWorld"></a>
  <a href="https://github.com/NikolausH76/FilMaNH/blob/main/README.de.md"><img src="https://img.shields.io/badge/Mac_·_Windows_·_Android-FilMaNH-2A59D6?style=for-the-badge" alt="FilMaNH für Mac, Windows und Android"></a>
</p>

<p align="center">
  Kostenlos · ohne Konto · ohne Cloud · in 7 Sprachen<br>
  <a href="https://github.com/NikolausH76/FilMaNH/blob/main/handbuch/station.md">Handbuch</a> · <a href="FUNKTIONEN.md">Alle Funktionen</a> · <a href="https://github.com/NikolausH76/FilMaNH-Station/releases">Neuigkeiten</a> · <a href="https://ko-fi.com/filmanh">Unterstützen</a>
</p>

Die Spule liegt neben dem Drucker, der Rechner steht woanders. Die Station bringt [FilMaNH](https://github.com/NikolausH76/FilMaNH/blob/main/README.de.md) dorthin, wo gedruckt
wird: ein Raspberry Pi mit 7-Zoll-Touch-Display, auf Wunsch mit Waage und Etikettendrucker.

## Auflegen, antippen, fertig

<img src="bilder/wiegen.webp" width="100%" alt="Wiegen: 1.034 g auf der Waage, die passende Spule ist vorgeschlagen">

Leg die Spule auf die Waage, und die Station schlägt vor, welche es ist. Ein Tippen, und der Rest stimmt wieder. Ohne
Waage gibst du das Gewicht einfach ein.

## Neue Spule in ein paar Sekunden

<img src="bilder/neu.webp" width="100%" alt="Neue Spule: Farbe auswählen">

Hersteller, Material und Farbe antippen, das Etikett kommt gleich aus dem Drucker daneben. Mit einem NFC-Leser erkennt
die Station Original-Spulen von Bambu Lab und Snapmaker am eingebauten Chip.

## Alle Drucker im Blick

<img src="bilder/drucker.webp" width="100%" alt="Drucker H2C mit laufendem Druck, Restzeit und AMS">

Restzeit, Spulen im AMS, Live-Bild und der Druck in 3D. Reicht eine Spule nicht, steht es gleich dabei.

## Was kommt als Nächstes?

<img src="bilder/plan.webp" width="100%" alt="Druckplan: Der A1 mini ist frei, der nächste Druck steht groß da">

Der Druckplan zeigt groß, welcher Drucker frei ist, was als Nächstes dran ist und ob das Filament schon eingelegt ist.
Drucke einplanen, verschieben und abhaken geht direkt am Display.

## Und wenn niemand tippt

<img src="bilder/ruhe.webp" width="100%" alt="Ruhe-Anzeige mit Uhrzeit, Wetter und laufendem Druck">

Dann zeigt das Display Uhr, Wetter und deine laufenden Drucke, und das Modell wächst mit dem Druck. Die Landschaft
dahinter folgt dem echten Wetter, der Tageszeit und den Jahreszeiten.

## Mit Rechner oder ganz allein

| | Mit FilMaNH am Rechner | Station allein |
|---|---|---|
| **Spulen und Drucke** | liegen auf dem Rechner | liegen auf der Station |
| **Rechner muss laufen** | ja | nein |
| **Handy-App** | koppelt sich mit dem Rechner | koppelt sich mit der Station |

Du kannst jederzeit wechseln und nimmst alle Daten mit. Die Einzelheiten stehen unter
[Zwei Betriebsarten](FUNKTIONEN.md#zwei-betriebsarten).

## Selber bauen

<a href="https://makerworld.com/de/models/3764952-filmanh-3d-druck-filament-verwaltung-gehause"><img src="bilder/gehaeuse.webp" width="100%" alt="Gehäuse offen mit Raspberry Pi, daneben die fertige Station"></a>

Das Gehäuse druckst du selbst. Die Dateien gibt es kostenlos auf [MakerWorld](https://makerworld.com/de/models/3764952-filmanh-3d-druck-filament-verwaltung-gehause), passend für zwei Displays.

## Was man braucht

| Teil | Hinweis |
|---|---|
| **Raspberry Pi 4** | ab 2 GB, damit geprüft. Ein Raspberry Pi 5 sollte gehen (nicht geprüft). |
| **microSD-Karte** | ab 16 GB |
| **7-Zoll-Touch-Display** | Beide geprüft, für beide gibt es ein Gehäuse:<br>• **Raspberry Pi Touch Display 2** (7 Zoll): kommt direkt an den Pi, auch der Strom. Helligkeit an der Station einstellbar.<br>• **HDMI-Touch-Display mit 1024 × 600**, Touch über USB. Das Gehäuse passt zu Displays mit einer Platine von 165 × 106 mm und 154 × 86 mm Bildfläche. |
| **Netzteil** | offizielles USB-C-Netzteil für den Pi 4 (5,1 V, 3 A). Braucht ein HDMI-Display mehr Strom, als der Pi über USB abgibt: ein USB-Hub mit eigenem Netzteil. |
| **Waage** (optional) | Dymo M5 per USB (andere USB-Waagen von Dymo sollten gehen). Sie schaltet sich nach 3 Minuten selbst ab; die Station zeigt dann „Waage aus“. |
| **Etikettendrucker** (optional) | Brother QL per USB, z. B. QL-570, QL-700, QL-800, QL-820NWB, QL-1100 |
| **Barcode-Scanner** (optional) | jeder USB-Scanner, der wie eine Tastatur tippt: FilMaNH-Etiketten und EAN-Codes |
| **NFC-Leser** (optional) | Modul PN532 (V3) an der Stiftleiste des Pi, 4 Kabel; Anschluss im [Handbuch](https://github.com/NikolausH76/FilMaNH/blob/main/handbuch/station.md#nfc-leser) |
| **Gehäuse** (optional) | zum Selberdrucken, auf [MakerWorld](https://makerworld.com/de/models/3764952-filmanh-3d-druck-filament-verwaltung-gehause) |

**Ohne Display:** Die Station läuft auch ohne Bildschirm. Image aufspielen, Netzwerkkabel und Strom anschließen, dann in
FilMaNH am Rechner (ab 2.1.5) unter **Einstellungen › Station** einrichten.

## Image aufspielen und einrichten

1. Das Image laden: [`filmanh-station-0.9.6.img.xz`](https://github.com/NikolausH76/FilMaNH-Station/releases/download/v0.9.6/filmanh-station-0.9.6.img.xz) (etwa 890 MB). Nicht jede Version bringt ein neues
   Image mit – nach dem Einrichten holt sich die Station die neueste Version selbst.
2. Mit dem [Raspberry Pi Imager](https://www.raspberrypi.com/software/) auf die microSD-Karte schreiben:
   **Betriebssystem › Eigenes Image** wählen, **ohne** eigene Einstellungen (WLAN und Land stellt man an der Station
   ein).
3. Karte in den Pi, Display, Waage und Etikettendrucker anschließen, Strom an.
4. Die Station startet direkt in die Einrichtung: Sprache, Land und Zeitzone, WLAN (mit Kabel geht es ohne), dann das
   **Hauptgerät**: **Diese Station** oder **Rechner**.

**Updates** sucht die Station selbst, jede Stunde; sofort geht es unter **Einstellungen › System** mit **Nach Updates
suchen**. Gibt es eine neue Version, ist die Versionsnummer oben neben „FilMaNH Station“ rot, auch die Ruhe-Anzeige
zeigt den Hinweis; installiert wird auf Knopfdruck unter **Einstellungen › System**. Ein Update ist nur das Programm
(etwa 20 MB), kein neues Image. Updates sind signiert, die Station prüft das vor dem Einspielen. Sicherheitsupdates
des Systems spielt Raspberry Pi OS selbst ein.

## Deine Daten bleiben bei dir

Die Daten bleiben bei dir: auf der Station oder auf deinem Rechner – kein Konto, keine Cloud, keine Analyse. Ins
Internet geht die Station nur für ihre Updates und den Filament-Katalog (beides auf GitHub), für die
Sicherheitsupdates von Raspberry Pi OS, für die Uhrzeit, für einen Shop-Link und – wenn du einen Ort wählst – für das
Wetter von Open-Meteo. Mit Spoolman verbindet sie sich nur, wenn du das einrichtest. Die Zugangscodes der Drucker liegen
verschlüsselt auf der Station. Mehr dazu:
[Datenschutzerklärung](https://github.com/NikolausH76/FilMaNH/blob/main/DATENSCHUTZ.md)

## Mithelfen

Etwas geht nicht oder fehlt? Schreib ein [Issue](https://github.com/NikolausH76/FilMaNH-Station/issues). Was noch nicht am
Gerät geprüft ist, steht unter [Eingebaut, aber noch nicht getestet](FUNKTIONEN.md#eingebaut-aber-noch-nicht-getestet).

---

© 2026 N. Hass. Kostenlos nutzbar, alle Rechte vorbehalten; der Quellcode ist nicht öffentlich. Gehäuse: Lizenz siehe MakerWorld.
*Free to use, all rights reserved; the source code is not public. Case: see MakerWorld for the license.* ([Lizenz / License](LICENSE.txt))

Das Image enthält Raspberry Pi OS und freie Software unter ihren eigenen Lizenzen: [Fremde Bausteine](FREMDE-BAUSTEINE.txt).
*The image contains Raspberry Pi OS and free software under their own licenses.*

Die FilMaNH Station ist ein unabhängiges Projekt und nicht mit Bambu Lab, Snapmaker, Raspberry Pi Ltd, Dymo oder
Brother verbunden. *FilMaNH Station is an independent project and not affiliated with Bambu Lab, Snapmaker,
Raspberry Pi Ltd, Dymo or Brother.*
