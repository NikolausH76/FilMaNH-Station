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
  <a href="https://github.com/NikolausH76/FilMaNH-Station/releases/download/v0.2.6/filmanh-station-0.2.6.img.xz"><img src="https://img.shields.io/badge/Image_für_Raspberry_Pi-Download-2A59D6?style=for-the-badge" alt="Image für Raspberry Pi laden"></a>
  <a href="gehaeuse"><img src="https://img.shields.io/badge/Gehäuse-3MF_zum_Drucken-2A59D6?style=for-the-badge" alt="Gehäuse zum Drucken"></a>
  <a href="https://github.com/NikolausH76/FilMaNH"><img src="https://img.shields.io/badge/FilMaNH-Mac,_Windows,_Android-2A59D6?style=for-the-badge" alt="FilMaNH für Mac, Windows und Android"></a>
</p>

## Worum es geht

Die Spule liegt neben dem Drucker, der Rechner steht woanders. Die Station bringt das Wichtigste dorthin, wo
gedruckt wird: Spule auf die Waage legen, antippen, fertig – der Rest stimmt wieder. Neue Spulen aus dem Katalog
anlegen, das Etikett kommt gleich aus dem Drucker daneben. Und wenn niemand tippt, zeigt das Display groß, was die
Drucker gerade tun.

Die Station ist ein Zusatz zu FilMaNH. Sie läuft auf einem Raspberry Pi im fertigen Image – ohne Tastatur, ohne
Einrichtung per Kommandozeile.

## Zwei Betriebsarten

| | **Mit Rechner** | **Allein** |
|---|---|---|
| Wer liest die Drucker aus | FilMaNH auf dem Rechner | die Station |
| Wo liegen Spulen und Drucke | auf dem Rechner | auf der Station |
| Was die Station tut | wiegen, Spulen anlegen, Etiketten, Drucker ansehen | alles: Drucker, Buchen, Verlauf, Projekte, Kosten, Auswertung |
| Rechner muss laufen | ja | nein |

**Mit Rechner** koppelt sich die Station mit FilMaNH (ab Version 1.2.9): In FilMaNH unter **Einstellungen ›
Station** „Station erlauben“ einschalten, an der Station den Rechner antippen, an beiden Geräten den gleichen
6-stelligen Code prüfen, am Rechner **Erlauben**. Ein Handy braucht man dafür nicht.

**Allein** verbindet sich die Station selbst mit den Druckern und führt den Bestand. Das passt, wenn der Rechner
nicht immer läuft.

**Station als Hauptgerät (ab FilMaNH 1.4.0):** Wer schon mit FilMaNH arbeitet, kann alle Daten auf die Station
übertragen – Spulen, Drucke, Projekte, Fotos und Zugangscodes. Danach arbeitet die Station allein, und FilMaNH auf
dem Rechner zeigt ihren Stand an: Spulen, Drucker mit Live-Stand, Verlauf, Auswertung. Ändern geht dann nur an der
Station. Mit **Zurückholen** wird der Rechner jederzeit wieder Hauptgerät. Druckdateien aus Bambu Studio bringt der
Rechner weiter zur Station, damit sie den Verbrauch je Spule kennt.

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
- Allein: Innenlicht, Wartungsplan, Speicher des Druckers, Feuchte der AMS, 3D-Ansicht des laufenden Drucks
- Bambu Lab (A1, P1, P2S, X1, H2) und Snapmaker U1 – auch mit Extended Firmware (flüssiges Live-Bild, Spoolman,
  Spulen per NFC-Aufkleber zuordnen)

</td>
<td width="50%" valign="top">

<img src="bilder/druck.png" alt="Druck">

### Verlauf und Drucke (allein)

- Jeder Druck mit Vorschaubild, 3D-Ansicht, Zeitraffer, Filamenten, Kosten (Material, Strom, Maschine) und Meldungen
  des Druckers; der Verlauf lässt sich nach Drucker filtern
- Offene Drucke entscheiden und buchen, Buchung zurücknehmen, als Ausschuss markieren, Notiz, Projekt
- Projekte mit Verkaufspreis aus Kosten, Arbeitszeit und Aufschlag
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
- Etiketten auf dem Brother QL per USB, mit Nummer, Farbe und QR-Code
- **Nachkaufen:** was unter Mindestbestand ist und was nach dem Verbrauch bald leer wird

</td>
<td width="50%" valign="top">

<img src="bilder/werkstatt.png" alt="Werkstattmodus">

### Werkstattmodus

- Nach 3 Minuten ohne Berührung: Uhr und alle Drucke groß, lesbar aus ein paar Metern
- Beim Wechsel und danach jede Minute einmal das Startvideo – gegen Einbrennen des Bildschirms
- Der Fortschrittsbalken in der Farbe des Filaments, das gerade druckt
- Ohne laufenden Druck wird das Display nach 15 Minuten dunkel

</td>
</tr>
</table>

## Zusammenspiel

- **FilMaNH auf Mac und Windows:** [FilMaNH](https://github.com/NikolausH76/FilMaNH) ist das Programm auf dem Rechner.
  Mit Rechner nutzt die Station dessen Bestand; als Hauptgerät zeigt der Rechner den Stand der Station an. Findet
  eines der Geräte das andere nicht mehr unter seiner Adresse (neue Adresse vom Router, WLAN statt Kabel), sucht es
  von selbst danach.
- **Handy (Android und iPhone):** Die FilMaNH-Apps koppeln sich mit dem Hauptgerät – mit dem Rechner oder, wenn die
  Station allein arbeitet, mit der Station (QR-Code unter **Einstellungen**). Spulen scannen, in Slots legen,
  wiegen, Drucker ansehen.
- **Drucker:** Die Station liest die Drucker nur aus. Am Drucker schaltet sie nur das Innenlicht, beim Snapmaker U1
  dazu die Kamera, solange das Live-Bild offen ist. Dateien auf dem Druckerspeicher löscht sie nur nach Bestätigung
  und nie während eines Drucks. LAN-Modus oder Entwicklermodus braucht es nicht.

## Was man braucht

| Teil | Hinweis |
|---|---|
| **Raspberry Pi 4** | ab 2 GB, damit geprüft. Ein Raspberry Pi 5 sollte gehen (nicht geprüft). |
| **microSD-Karte** | ab 16 GB |
| **7-Zoll-HDMI-Touch-Display, 1024 × 600** | Touch über USB. Das Image ist auf 1024 × 600 eingestellt. Das Gehäuse passt zu Displays mit einer Platine von 165 × 106 mm und 154 × 86 mm Bildfläche. |
| **Netzteil** | offizielles USB-C-Netzteil für den Pi 4 (5,1 V, 3 A). Braucht das Display mehr Strom, als der Pi über USB abgibt: ein USB-Hub mit eigenem Netzteil. |
| **Waage** (optional) | Dymo M5 per USB (andere USB-Waagen von Dymo sollten gehen). Sie schaltet sich nach 3 Minuten selbst ab; die Station zeigt dann „Waage aus“. |
| **Etikettendrucker** (optional) | Brother QL per USB, z. B. QL-570, QL-700, QL-800, QL-820NWB, QL-1100 |
| **Barcode-Scanner** (optional) | jeder USB-Scanner, der wie eine Tastatur tippt: FilMaNH-Etiketten und EAN-Codes |
| **Gehäuse** (optional) | zum Selberdrucken, siehe unten |

## Gehäuse zum Drucken

<p align="center">
  <img src="fotos/station-werkstatt.jpg" width="640" alt="Gedrucktes Gehäuse mit Standfuß, Werkstattmodus">
</p>

Im Ordner [`gehaeuse`](gehaeuse) liegen die Teile als 3MF zum Drucken und als STEP zum Anpassen:

| Datei | Was |
|---|---|
| `Gehaeuse-vorne.3mf` | Rahmen mit Display-Fenster und Logo |
| `Rueckdeckel.3mf` | Rückdeckel |
| `Pi-Halter.3mf` | Halter für den Pi 4 außen auf der Rückseite |
| `Klemme-4x.3mf` | vier Klemmen, die das Display halten |
| `Standfuss.3mf` | Standfuß, die Station steht darin um 31° zurückgeneigt |
| `FilMaNH-Station-Druckteile.3mf` | alle Teile zusammen, mit Farben für das Logo (Bambu Studio) |
| `FilMaNH-Station-Gehaeuse.step` | das ganze Gehäuse zum Ändern im CAD |

Verschraubt wird alles mit M3-Schrauben.

Das Gehäuse steht unter [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.de): drucken, ändern und
weitergeben erlaubt – mit Namensnennung, nicht kommerziell, Änderungen unter denselben Bedingungen.

## Image aufspielen und einrichten

1. Das Image laden: [`filmanh-station-0.2.6.img.xz`](https://github.com/NikolausH76/FilMaNH-Station/releases/download/v0.2.6/filmanh-station-0.2.6.img.xz) (etwa 860 MB). Nicht jede Version bringt ein neues
   Image mit – nach dem Einrichten holt sich die Station die neueste Version selbst.
2. Mit dem [Raspberry Pi Imager](https://www.raspberrypi.com/software/) auf die microSD-Karte schreiben:
   **Betriebssystem › Eigenes Image** wählen, **ohne** eigene Einstellungen (WLAN und Land stellt man an der Station
   ein).
3. Karte in den Pi, Display, Waage und Etikettendrucker anschließen, Strom an.
4. Die Station startet direkt in die Einrichtung: Sprache, Land und Zeitzone, WLAN (mit Kabel geht es ohne),
   dann **Mit Rechner** oder **Allein**.

**Updates** sucht die Station selbst, jede Stunde; sofort geht es mit einem Tipp auf die Versionsnummer unten in den
**Einstellungen**. Gibt es eine neue Version, ist die Versionsnummer oben neben „FilMaNH Station“ rot, auch der
Werkstattmodus zeigt den Hinweis; installiert wird auf Knopfdruck unter **Einstellungen**. Ein Update ist nur das
Programm (etwa 10 MB), kein neues Image. Updates sind signiert, die Station prüft das vor dem Einspielen.
Sicherheitsupdates des Systems spielt Raspberry Pi OS selbst ein.

## Datenschutz

Die Daten bleiben bei dir: auf der Station oder auf deinem Rechner – kein Konto, keine Cloud, keine Analyse. Ins
Internet geht die Station nur für ihre Updates (hier auf GitHub), für die Sicherheitsupdates von Raspberry Pi OS und
für die Uhrzeit. Die Zugangscodes der Drucker liegen verschlüsselt auf der Station.

## Eingebaut, aber noch nicht getestet

- **Raspberry Pi 5** und andere Displays als 7 Zoll mit 1024 × 600
- **Live-Bild bei X1, P1 und P2S** – geprüft mit H2C, A1 mini und Snapmaker U1, einzeln und unter **Alle Drucker
  anzeigen**
- **Spoolman** am Snapmaker U1 (Extended Firmware)
- **NFC-Aufkleber** am Snapmaker U1 (Extended Firmware): Spulen über den Aufkleber den Köpfen zuordnen – noch nicht
  mit einem echten Aufkleber

Wer etwas davon nutzt: Eine kurze [Rückmeldung](https://github.com/NikolausH76/FilMaNH-Station/issues) hilft.

## Fragen und Fehler

Bitte als [Issue](https://github.com/NikolausH76/FilMaNH-Station/issues) melden.

---

© 2026 N. Hass. Kostenlos nutzbar, alle Rechte vorbehalten; der Quellcode ist nicht öffentlich. Gehäuse: CC BY-NC-SA 4.0.
*Free to use, all rights reserved; the source code is not public. Case: CC BY-NC-SA 4.0.* ([Lizenz / License](LICENSE.txt))

Das Image enthält Raspberry Pi OS und freie Software unter ihren eigenen Lizenzen: [Fremde Bausteine](FREMDE-BAUSTEINE.txt).
*The image contains Raspberry Pi OS and free software under their own licenses.*

Die FilMaNH Station ist ein unabhängiges Projekt und nicht mit Bambu Lab, Snapmaker, Raspberry Pi Ltd, Dymo oder
Brother verbunden. *FilMaNH Station is an independent project and not affiliated with Bambu Lab, Snapmaker,
Raspberry Pi Ltd, Dymo or Brother.*
