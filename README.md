<p align="center">
  <img src="bilder/logo.png" width="104" alt="FilMaNH-Logo">
</p>

<h1 align="center">FilMaNH Station</h1>

<p align="center">
  <b>Wiegen, Spulen anlegen und Etiketten drucken – direkt neben dem 3D-Drucker</b><br>
  Ein Raspberry Pi mit 7-Zoll-Touch-Display, Waage und Etikettendrucker.<br>
  Allein mit eigenen Druckern oder zusammen mit <a href="https://github.com/NikolausH76/FilMaNH">FilMaNH</a> auf dem Mac oder Windows-PC.
</p>

<p align="center">
  🌐 <b>Deutsch · English · Español · Français · Italiano · Nederlands · Polski</b><br>
  <sub>Oberfläche in 7 Sprachen</sub>
</p>

<p align="center">
  <a href="https://github.com/NikolausH76/FilMaNH-Station/releases/latest"><img src="https://img.shields.io/github/v/release/NikolausH76/FilMaNH-Station?label=Version&color=2A59D6" alt="Neueste Version"></a>
</p>

<p align="center"><b>Deutsch</b> · <a href="README.en.md">English</a></p>

<p align="center">
  <img src="fotos/station-start.jpg" width="800" alt="FilMaNH Station im gedruckten Gehäuse mit Startbildschirm">
</p>

<p align="center">
  <a href="https://github.com/NikolausH76/FilMaNH-Station/releases/download/v0.9.5/filmanh-station-0.9.5.img.xz"><img src="https://img.shields.io/badge/Image_für_Raspberry_Pi-Download-2A59D6?style=for-the-badge" alt="Image für Raspberry Pi laden"></a>
  <a href="https://makerworld.com/de/models/3764952-filmanh-3d-druck-filament-verwaltung-gehause"><img src="https://img.shields.io/badge/Gehäuse-auf_MakerWorld-2A59D6?style=for-the-badge" alt="Gehäuse auf MakerWorld"></a>
  <a href="https://github.com/NikolausH76/FilMaNH"><img src="https://img.shields.io/badge/FilMaNH-Mac,_Windows,_Android-2A59D6?style=for-the-badge" alt="FilMaNH für Mac, Windows und Android"></a>
</p>

<p align="center">
  <a href="https://ko-fi.com/filmanh"><img src="https://img.shields.io/badge/FilMaNH_unterstützen-Ko--fi-FF5E5B?style=for-the-badge" alt="FilMaNH auf Ko-fi unterstützen"></a>
</p>

## Worum es geht

Die Spule liegt neben dem Drucker, der Rechner steht woanders. Die Station bringt das Wichtigste dorthin, wo
gedruckt wird: Spule auf die Waage legen, antippen, fertig – der Rest stimmt wieder. Neue Spulen aus dem Katalog
anlegen, das Etikett kommt gleich aus dem Drucker daneben. Und wenn niemand tippt, zeigt das Display groß, was die
Drucker gerade tun.

Die Station ist ein Zusatz zu FilMaNH. Sie läuft auf einem Raspberry Pi im fertigen Image – ohne Tastatur, ohne
Einrichtung per Kommandozeile.

## Zwei Betriebsarten

| | **Hauptgerät: Rechner** | **Hauptgerät: Diese Station** |
|---|---|---|
| Wer liest die Drucker aus | FilMaNH auf dem Rechner | die Station |
| Wo liegen Spulen und Drucke | auf dem Rechner | auf der Station |
| Was die Station kann | alles (ab FilMaNH 1.9.0) | alles: Drucker, Buchen, Verlauf, Projekte, Verkauf, Kosten, Auswertung |
| Rechner muss laufen | ja | nein |

**Rechner als Hauptgerät:** Die Station koppelt sich mit FilMaNH (ab Version 1.2.9): In FilMaNH unter
**Einstellungen › Station** „Station erlauben“ einschalten, an der Station den Rechner antippen, an beiden Geräten den
gleichen 6-stelligen Code prüfen, am Rechner **Erlauben**. Ein Handy braucht man dafür nicht.

**Diese Station als Hauptgerät:** Die Station verbindet sich selbst mit den Druckern und führt den Bestand. Das passt,
wenn der Rechner nicht immer läuft.

**Station als Hauptgerät (ab FilMaNH 1.4.0):** Wer schon mit FilMaNH arbeitet, kann alle Daten auf die Station
übertragen – Spulen, Drucke, Projekte, Fotos und Zugangscodes. Danach arbeitet die Station allein, und FilMaNH auf dem
Rechner kann alles wie vorher; was dort geändert wird, gilt auf der Station. Mit **Zurückholen** wird der Rechner
jederzeit wieder Hauptgerät. Druckdateien aus Bambu Studio und OrcaSlicer bringt der Rechner weiter zur Station,
damit sie den Verbrauch je Spule kennt.

## Funktionen

<table>
<tr>
<td width="50%" valign="top">

<img src="bilder/wiegen.png" alt="Wiegen">

### Wiegen

- Spule auflegen: Die Station schlägt die Spulen vor, deren Gewicht passt; sonst Nummer eingeben oder Etikett scannen
- Rest = Waage minus Leergewicht, mit einem Tippen gebucht
- Die Waage weckt die Station: Spule drauf, Display an

</td>
<td width="50%" valign="top">

<img src="bilder/neu.png" alt="Neue Spule">

### Neue Spule

- Hersteller, Material und Farbe aus dem Katalog mit über 7.000 Filamenten, oder ein eigenes Filament
- Neu und verschlossen oder angebrochen – dann zählt das Gewicht auf der Waage
- Mehrere gleiche Spulen auf einmal, mit Preis und Lagerort, gleich mit Etikett

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="bilder/drucker.png" alt="Drucker">

### Drucker

- Laufender Druck mit Restzeit, Spulen in AMS und Slots, Hinweise des Druckers
- **Live-Bild** der Druckerkamera; **Alle Drucker anzeigen** zeigt alle Kameras gleichzeitig als Kacheln
- Innenlicht, Wartungsplan, Speicher des Druckers, Feuchte der AMS, 3D-Ansicht des laufenden Drucks
- **Druckdatei prüfen:** Reichen die Spulen, was kostet der Druck?
- Bambu Lab (A1, P1, P2S, X1, H2, H3C) und Snapmaker U1 – auch mit Extended Firmware (flüssiges Live-Bild, Spoolman,
  Spulen per NFC-Aufkleber zuordnen); experimentell auch Klipper, Creality, Prusa,
  Anycubic, Elegoo und Flashforge

</td>
<td width="50%" valign="top">

<img src="bilder/druck.png" alt="Druck">

### Verlauf und Drucke

- Jeder Druck mit Vorschaubild, 3D-Ansicht, Zeitraffer, Filamenten, Kosten (Material, Strom, Maschine) und Meldungen
  des Druckers; der Verlauf lässt sich nach Drucker filtern
- Offene Drucke entscheiden und buchen, Buchung zurücknehmen, als Ausschuss markieren, Notiz, Projekt
- Projekte mit Verkaufspreis aus Kosten, Arbeitszeit und Aufschlag; Verkauf mit Rechnungen, Angeboten, Kunden und
  Umsatz (Belege schreiben am Rechner)
- Auswertung: Drucke, Filament, Kosten, Ausschuss und Spülabfall, Kosten je Monat, je Material, je Drucker und die
  teuersten Modelle – für 30 Tage, das Jahr oder alles

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="bilder/spule.png" alt="Spule">

### Spulen und Etiketten

- Rest, Lagerort, Öffnungs- und Trockendatum, Verlauf je Spule; alles bearbeiten, auch die Nummer (z.B. für ein
  eigenes Lagersystem)
- Etiketten mit Nummer, Farbe und QR-Code: Brother QL per USB, Dymo LabelWriter und andere Etikettendrucker, auch auf
  A4-Bögen
- **NFC-Leser:** Spule davorhalten öffnet sie; Aufkleber beschreiben, Original-Spulen von Bambu Lab und Snapmaker mit
  ihrem eingebauten Chip anlegen – ohne etwas einzutippen
- **Nachkaufen:** was unter Mindestbestand ist und was nach dem Verbrauch bald leer wird

</td>
<td width="50%" valign="top">

<img src="bilder/werkstatt.png" alt="Ruhe-Anzeige">

### Ruhe-Anzeige

- Nach 3 Minuten ohne Berührung: laufende Drucke groß, lesbar aus ein paar Metern; sonst Uhr und – mit gewähltem Ort – das Wetter
- Das Wetter als bewegtes Bild über einer Landschaft, die sich mit den Jahreszeiten ändert
- Der Fortschrittsbalken in der Farbe des Filaments, das gerade druckt
- Wie viele Meter Filament noch zu drucken sind bis zum Headquarter 49504 – und danach zurück nach Hause
- Ohne laufenden Druck wird das Display nach einer Stunde dunkel (einstellbar) und spart Strom; beim Touch Display 2
  geht die Beleuchtung ganz aus

</td>
</tr>
</table>

Alles im Einzelnen: [Handbuch für die Station](https://github.com/NikolausH76/FilMaNH/blob/main/handbuch/station.md) – auch an der Station selbst unter dem Fragezeichen.

## Zusammenspiel

- **FilMaNH auf Mac und Windows:** [FilMaNH](https://github.com/NikolausH76/FilMaNH) ist das Programm auf dem Rechner.
  Ist der Rechner das Hauptgerät, nutzt die Station dessen Bestand; ist die Station das Hauptgerät, zeigt der Rechner
  ihren Stand an. Findet eines der Geräte das andere nicht mehr unter seiner Adresse (neue Adresse vom Router, WLAN
  statt Kabel), sucht es von selbst danach.
- **Handy (Android und iPhone):** Die FilMaNH-Apps koppeln sich mit dem Hauptgerät – mit dem Rechner oder, wenn die
  Station allein arbeitet, mit der Station (QR-Code unter **Einstellungen › Rechner und Handys**). Spulen scannen, in
  Slots legen, wiegen, Drucker und Live-Bild ansehen, Drucke buchen, Projekte, Rechnungen und Aufträge.
- **Drucker:** Die Station liest die Drucker nur aus. Am Drucker schaltet sie nur das Innenlicht und bei
  manchen Druckern die Kamera für das Live-Bild. Dateien auf dem Druckerspeicher löscht sie nur nach Bestätigung und nie
  während eines Drucks. Bei Bambu Lab und am Snapmaker U1 braucht es weder LAN-Modus noch Entwicklermodus; Anycubic, der
  Elegoo Centauri Carbon 2 und meist auch Flashforge gehen nur im LAN-Modus ([Weitere
  Drucker](https://github.com/NikolausH76/FilMaNH/blob/main/handbuch/README.md#weitere-drucker-experimentell)).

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
| **Gehäuse** (optional) | zum Selberdrucken, siehe unten |

**Ohne Display:** Die Station läuft auch ohne Bildschirm. Image aufspielen, Netzwerkkabel und Strom anschließen, dann in
FilMaNH am Rechner (ab 2.1.5) unter **Einstellungen › Station** einrichten.

## Gehäuse zum Drucken

<p align="center">
  <img src="fotos/station-werkstatt.jpg" width="640" alt="Gedrucktes Gehäuse mit Standfuß, Ruhe-Anzeige">
</p>

Die Druckdateien gibt es kostenlos auf [MakerWorld](https://makerworld.com/de/models/3764952-filmanh-3d-druck-filament-verwaltung-gehause), in zwei Versionen:

- für das Raspberry Pi Touch Display 2 mit 7 Zoll
- für ein 7-Zoll-HDMI-Touch-Display mit 1024 × 600 (Maße unter [Was man braucht](#was-man-braucht))

## Image aufspielen und einrichten

1. Das Image laden: [`filmanh-station-0.9.5.img.xz`](https://github.com/NikolausH76/FilMaNH-Station/releases/download/v0.9.5/filmanh-station-0.9.5.img.xz) (etwa 890 MB). Nicht jede Version bringt ein neues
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

## Datenschutz

Die Daten bleiben bei dir: auf der Station oder auf deinem Rechner – kein Konto, keine Cloud, keine Analyse. Ins
Internet geht die Station nur für ihre Updates und den Filament-Katalog (beides auf GitHub), für die
Sicherheitsupdates von Raspberry Pi OS, für die Uhrzeit, für einen Shop-Link und – wenn du einen Ort wählst – für das
Wetter von Open-Meteo. Mit Spoolman verbindet sie sich nur, wenn du das einrichtest. Die Zugangscodes der Drucker liegen
verschlüsselt auf der Station. Mehr dazu:
[Datenschutzerklärung](https://github.com/NikolausH76/FilMaNH/blob/main/DATENSCHUTZ.md)

## Eingebaut, aber noch nicht getestet

- **Raspberry Pi 5** und andere Displays als die beiden unter [Was man braucht](#was-man-braucht)
- **Live-Bild bei X1, P1 und P2S** – geprüft mit H2C, A1 mini und Snapmaker U1, einzeln und unter **Alle Drucker
  anzeigen**
- **NFC-Leser im Gehäuse** – geprüft ist er offen am Raspberry Pi 4
- **Dymo LabelWriter** und andere Etikettendrucker mit Treiber – geprüft mit einem Bürodrucker im Netz auf A4-Bögen
- **Klipper, Creality, Prusa, Anycubic, Elegoo und Flashforge** (experimentell) und **Bambu H3C** – noch an keinem
  eigenen Gerät

Wer etwas davon nutzt: Eine kurze [Rückmeldung](https://github.com/NikolausH76/FilMaNH-Station/issues) hilft.

## Fragen und Fehler

Bitte als [Issue](https://github.com/NikolausH76/FilMaNH-Station/issues) melden.

---

© 2026 N. Hass. Kostenlos nutzbar, alle Rechte vorbehalten; der Quellcode ist nicht öffentlich. Gehäuse: Lizenz siehe MakerWorld.
*Free to use, all rights reserved; the source code is not public. Case: see MakerWorld for the license.* ([Lizenz / License](LICENSE.txt))

Das Image enthält Raspberry Pi OS und freie Software unter ihren eigenen Lizenzen: [Fremde Bausteine](FREMDE-BAUSTEINE.txt).
*The image contains Raspberry Pi OS and free software under their own licenses.*

Die FilMaNH Station ist ein unabhängiges Projekt und nicht mit Bambu Lab, Snapmaker, Raspberry Pi Ltd, Dymo oder
Brother verbunden. *FilMaNH Station is an independent project and not affiliated with Bambu Lab, Snapmaker,
Raspberry Pi Ltd, Dymo or Brother.*
