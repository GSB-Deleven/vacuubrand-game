# 🧪 Professor Vacuumus

> **Stand geprüft:** 2026-12-10, README gegen die Dateien im Repo abgeglichen (Geräte-Tests stehen noch aus, siehe unten)
> **Status:** läuft (2026-12-10): Online-Test auf GitHub Pages, Download-Version als Vorabversion 0.9.2 (Release)

**Deutsch** · [English](README.en.md) · 🇫🇷 Le jeu existe aussi en français.

## Kurz erklärt

Professor Vacuumus ist ein kurzes Computerspiel für den Messestand von VACUUBRAND. Besucher spielen 2 Minuten lang einen Laborprofessor mit einer Saugpistole. Dabei lernen sie fünf VACUUBRAND Pumpen kennen und hinterlassen ihre Kontaktdaten, wenn sie das möchten. Am Stand läuft es ohne Internet auf einem Laptop oder Tablet. Zum Ausprobieren gibt es eine Online-Version.

## So sieht es aus

![Titelbild von Professor Vacuumus](docs/screenshots/de/01-titel.png)

So hängen die Teile zusammen:

```mermaid
flowchart LR
    A["Spiel-Dateien<br>(index.html, js/, css/)"] --> B["Browser<br>(Windows, Mac, iPad, Raspberry Pi)"]
    B --> C["Besucher spielt<br>eine Runde (2 Min.)"]
    C --> D["Anmeldung und Punkte<br>im Browser-Speicher des Geräts"]
    D --> E["Admin-Bereich:<br>Export als CSV"]
    C --> F["QR-Code am Ende:<br>Ansprechpartner des Landes"]
```

## Steckbrief

| | |
|---|---|
| Art | Browsergame (Webseite) für Messestände, auch als App auf dem Tablet |
| Läuft wo | Messe-Version: auf dem Gerät, per Doppelklick auf `index.html` oder die Start-Datei, ohne Internet. Online-Test: GitHub Pages |
| Adresse | Online-Test <https://gsb-deleven.github.io/vacuubrand-game/>, Tablet-Messe-Version <https://gsb-deleven.github.io/vacuubrand-game/?messe>, Downloads auf der [Release-Seite](https://github.com/GSB-Deleven/vacuubrand-game/releases) |
| Technik | reines JavaScript, HTML und CSS auf einer Zeichenfläche. Kein Framework, kein Build-Schritt. Einzige fremde Bibliothek: `js/lib/qrcode.js` (MIT-Lizenz) |
| Sprachen | Deutsch, Englisch, Französisch (Länder CH, DE, UK/IE, FR) |
| Daten | Anmeldungen und Punkte bleiben im Browser-Speicher des Geräts. Export als CSV im Admin-Bereich. Im Online-Test gibt es nur einen Spitznamen |
| Zugangsdaten | Admin-PIN in `js/config.js` (Eintrag `adminPin`), vor dem Einsatz ändern. Für die `@claude`-Automatik gibt es ein Geheimnis in den GitHub-Einstellungen des Repos (Settings, Secrets and variables, Actions). Werte stehen nie im Repo |
| Version | 0.9.2, Vorabversion (`version` in `js/config.js`) |
| Kosten | keine Lizenzen, keine Abos |

## So benutzt du es

**Zum Ausprobieren:**

1. Online-Link öffnen: <https://gsb-deleven.github.io/vacuubrand-game/>.
2. Land und Sprache wählen (Flagge antippen, dann den grossen **START**-Knopf).
3. Spitznamen eingeben, die Anleitung lesen und die Runde spielen (Tastatur, Gamepad, Joystick oder Touch; die Tasten zeigt die Anleitungsseite im Spiel).

**Am Messestand:**

1. Auf der [Release-Seite](https://github.com/GSB-Deleven/vacuubrand-game/releases) die Datei `Professor-Vacuumus-v….zip` laden und entpacken.
2. Die Start-Datei doppelklicken: `▶ START Windows.bat`, `▶ START Mac.command` oder `▶ START Linux + Raspberry Pi.sh`.
3. Mit **Strg + Shift + A** (Tablet: 3 Sekunden aufs Logo) den Admin-Bereich öffnen, Messename, Rundenzeit und PIN einstellen.
4. Nach der Messe im Admin-Bereich die Kontakte als CSV exportieren.

Die ausführliche Schritt-für-Schritt-Anleitung fürs Standpersonal: [ANLEITUNG.md](ANLEITUNG.md).

[![Online testen](https://img.shields.io/badge/🧪_Online_testen-f9b000?style=for-the-badge)](https://gsb-deleven.github.io/vacuubrand-game/)
[![Anleitung](https://img.shields.io/badge/📖_Anleitung_Standpersonal-46648c?style=for-the-badge)](ANLEITUNG.md)
[![Ideen & Feedback](https://img.shields.io/badge/💬_Ideen_&_Feedback-4f8fcf?style=for-the-badge)](https://github.com/GSB-Deleven/vacuubrand-game/discussions)
[![Aufgaben](https://img.shields.io/github/issues/GSB-Deleven/vacuubrand-game?label=Aufgaben&style=for-the-badge&color=7be07b)](https://github.com/GSB-Deleven/vacuubrand-game/issues)

> [!NOTE]
> **🧪 Online testen: [gsb-deleven.github.io/vacuubrand-game](https://gsb-deleven.github.io/vacuubrand-game/)**
> Die Online-Version ist nur zum Ausprobieren. An der Messe läuft die Offline-Version mit Anmeldung und Export: [herunterladen](https://github.com/GSB-Deleven/vacuubrand-game/releases).
>
> <details>
> <summary>Unterschiede zur Messe-Version (aufklappen)</summary>
>
> | | 🧪 Online-Test | 🎪 Messe-Version (offline) |
> |---|---|---|
> | Start | Link im Browser | ZIP herunterladen, entpacken, Doppelklick auf die Start-Datei |
> | Anmeldung | nur Spitzname | Vorname, Name, Firma, E-Mail, Einwilligung |
> | Kontakte / Export | keine | CSV/Excel-Export |
> | Admin-Bereich | nein | ja, mit PIN |
> | Bestenliste | nur auf dem eigenen Gerät | Tages- und Messe-Bestenliste am Stand |
> | Internet | nötig (beim ersten Laden) | nicht nötig |
> | Spiel selbst | gleich | gleich |
>
> Mit **`?messe`** am Ende des Links läuft auch online die volle Stand-Version, z. B. auf einem Tablet am Stand.
>
> </details>

## So prüfst du, ob es läuft

- Der Titelbildschirm erscheint (Professor mit Demo im Hintergrund), danach die Länderwahl mit den Flaggen für CH, DE, UK und FR.
- Eine Runde startet nach 3, 2, 1 und endet nach 2 Minuten mit Ergebnis, Medaillen und QR-Code.
- Im Admin-Bereich steht die Versionsnummer klein auf der Seite. Sie muss zur Release-Seite passen.
- Die QR-Codes lassen sich auf der Prüfseite ansehen: <https://gsb-deleven.github.io/vacuubrand-game/qr/>.

## Wenn es kaputt ist

| Symptom | Ursache | Lösung |
|---|---|---|
| Mac meldet «nicht geöffnet» | macOS fragt beim ersten Start einmal nach | Rechtsklick auf `▶ START Mac.command`, **Öffnen**, nochmals **Öffnen** |
| Bestenliste ist leer, obwohl vorher gespielt wurde | Anderer Browser oder andere Start-Datei: Die Daten liegen pro Browser | Immer mit derselben Start-Datei starten (steht im Kopf von `▶ START Mac.command`) |
| Tablet zeigt eine alte Version | Der Offline-Speicher hat die alten Dateien behalten | Neue Version laden. Als Entwickler bei jeder Änderung `VERSION` in `sw.js` erhöhen |
| Gamepad-Knöpfe falsch | Anderes Gerät als erwartet | Im Admin-Bereich **Controller einrichten** |
| Raspberry Pi startet nicht ins Spiel | Autostart nicht eingerichtet | [raspberry-pi/README.md](raspberry-pi/README.md) |
| QR-Code für UK führt ins Leere | Die Seite braucht `/gb`, nicht `/uk` | Link in `js/config.js` prüfen (`contactUrl` des Landes) |
| Text wird abgeschnitten oder Zeichen fehlen | Die Pixelschrift kennt nicht alle Zeichen | Texte kurz halten, nur bekannte Zeichen nutzen (siehe [TECHNIK.md](TECHNIK.md)) |
| Mehr Hilfe | | [TECHNIK.md](TECHNIK.md), Abschnitt «Testen und Fehlersuche» |

## Nachbauen ohne KI

Was du brauchst: einen Computer mit Browser (Chrome, Edge oder Safari) und einen Texteditor. Zum Veröffentlichen zusätzlich ein GitHub-Konto. Installieren musst du nichts, es gibt keinen Build-Schritt.

1. Das Repo als ZIP herunterladen (auf GitHub grüner Knopf **Code**, dann **Download ZIP**) und entpacken. Oder per Terminal:

   ```bash
   git clone https://github.com/GSB-Deleven/vacuubrand-game.git
   cd vacuubrand-game
   ```

2. Das Spiel starten: Die Datei `index.html` im Browser öffnen (Doppelklick). Das ist schon alles, es läuft ohne Server.
3. Eigene Einstellungen ändern: `js/config.js` im Texteditor öffnen (Messename, Rundenzeit, PIN, Links der QR-Codes), speichern, Browser neu laden (F5).
4. Texte ändern: alle Spieltexte stehen in `js/i18n.js` in drei Sprachen. Jeder neue Text kommt in allen drei Sprachen hinein und in [TEXTE.md](TEXTE.md).
5. Neue Spieldatei hinzugefügt oder geändert? In `index.html` und in `sw.js` (Liste `FILES`) eintragen und `VERSION` in `sw.js` erhöhen, sonst behalten Tablets die alte Version.
6. Online stellen (GitHub Pages): eigenes Repo anlegen, Dateien hochladen, unter Settings, Pages die Quelle «Deploy from a branch», Zweig `main`, Ordner `/ (root)` wählen. Die Datei `.nojekyll` gehört ins Repo.
7. Download-ZIP erstellen: auf GitHub unter Actions den Workflow **Release erstellen** starten und die Versionsnummer eintragen (z. B. `v0.9.3`). Er baut aus den Dateien das ZIP.
8. Weitere Rezepte (neue Sprache, neues Level, Tests): [TECHNIK.md](TECHNIK.md), Abschnitt «Anpassen: Kochrezepte».

## Begriffe

| Wort | Bedeutung |
|---|---|
| Lead | ein Kontakt eines Interessenten (Name, Firma, E-Mail), der sich am Stand angemeldet hat |
| Admin-Bereich | geschützte Seite für das Standpersonal mit Export und Einstellungen |
| PWA | Webseite, die sich wie eine App auf den Home-Bildschirm legen lässt und offline läuft |
| Service Worker (`sw.js`) | Hilfsprogramm im Browser, das die Dateien für den Offline-Betrieb zwischenspeichert |
| GitHub Pages | Gratis-Webhosting von GitHub für die Online-Version |
| Release | veröffentlichte Download-Version (ZIP) auf GitHub |
| CSV | einfache Tabellendatei, die Excel öffnen kann |
| Kiosk-Modus | Vollbild ohne Menüs, wie am Arcade-Automaten |
| `?messe` | Anhang am Link, der online die volle Stand-Version einschaltet |

## Aufbau des Repos

| Ort | Inhalt |
|---|---|
| `index.html` | Einstiegsseite, lädt alle Skripte |
| `js/` | Spielcode: `config.js` (Einstellungen), `i18n.js` (Texte), `game.js`, `level.js`, `entities.js`, `scenes.js`, `ui.js`, `input.js`, `touch.js`, `sound.js`, `sprites.js`, `storage.js`; `lib/qrcode.js` (fremde Bibliothek) |
| `css/style.css` | Aussehen von Anmeldung und Admin-Bereich |
| `assets/` | Logo und App-Symbole |
| `qr/` | Prüfseite und Bilder der QR-Codes |
| `raspberry-pi/` | Start und Autostart für Raspberry Pi und Arcade-Automat |
| `▶ START …` | Start-Dateien für Windows, Mac und Linux/Raspberry Pi |
| `sw.js`, `manifest.webmanifest` | Offline-Betrieb und «Zum Home-Bildschirm» |
| `daten/` | Beispieldaten mit erfundenen Personen (im Admin-Bereich über «Referenzdaten laden (Test)» ladbar) |
| `docs/screenshots/` | Bilder für die Anleitungen (Beispieldaten), `docs/wiki/` Wiki-Seiten |
| `ANLEITUNG.md`, `GUIDE.en.md` | Anleitung fürs Standpersonal (DE, EN) |
| `TECHNIK.md`, `TEXTE.md`, `RELEASE_NOTES.md` | Technik-Handbuch, alle Spieltexte, Text der Download-Version |
| `.github/` | Automatiken (Release, `@claude`, Portal), Vorlagen |
| `CLAUDE.md` | Regeln für die KI-Assistenz |

## Verlauf und Links

- Änderungen je Version: [RELEASE_NOTES.md](RELEASE_NOTES.md) und die [Release-Seite](https://github.com/GSB-Deleven/vacuubrand-game/releases) (einen eigenen Changelog gibt es nicht).
- Offene Aufgaben: [Issues](https://github.com/GSB-Deleven/vacuubrand-game/issues), Überblick in den Epics #2 (Messe-bereit), #3 (GitHub einrichten), #4 (Ideen).
- Das Wiki ist noch nicht angelegt (Issue #15), die Wiki-Texte liegen schon in `docs/wiki/`.
- Zentraler Index aller KI-Arbeiten (privat): Repo `GSB-Deleven/ki-doku`.

## Mehr über das Spiel

### 🎯 Worum geht's?

Professor Vacuumus ist ein kurzes Jump'n'Run im Stil der alten Nintendo-Spiele. Ein verrückter Laborprofessor mit wilden orangen Haaren räumt mit seiner Saugpistole das Labor auf. Auf dem Rücken trägt er eine VACUUBRAND Pumpe, und die wird im Lauf der Runde immer stärker.

Eine Runde dauert **2 Minuten**. Das ist lang genug, dass es Spass macht, und kurz genug, dass am Stand keine Schlange entsteht.

Vor dem Spielen melden sich die Besucher mit Namen, Firma und E-Mail an. Wer die meisten Punkte holt, gewinnt einen Preis.

---

### 💡 Was bringt das VACUUBRAND?

| | |
|---|---|
| 👀 **Aufmerksamkeit** | Auf dem Bildschirm läuft dauernd eine bunte Demo. Die fällt im Messegang auf und lockt Leute an den Stand. |
| 📇 **Leads** | Jeder Spieler gibt Vorname, Name, Firma und E-Mail an, mit Einwilligung zur Kontaktaufnahme. Die Anmeldung zum Newsletter ist freiwillig und wird separat erfasst. |
| 🔬 **Produkte spielerisch erklärt** | Jedes Level ist eine echte Laboranwendung mit der passenden Pumpe. Die Besucher sehen ME 1C, BVC professional, PC 3001 VARIO select, MD 4C VARIO select und VACUU·PURE 10C im Einsatz. |
| 💬 **Gesprächseinstieg** | „Welche Pumpe hattest du am Schluss?“ ist ein einfacher Einstieg ins Fachgespräch. |
| 🏆 **Wiederkommen** | Es gibt eine Tages- und eine Gesamt-Bestenliste. Wer knapp verloren hat, kommt oft nochmals vorbei. |

---

### 🕹️ So läuft eine Runde

<table>
<tr>
<td width="50%"><b>1. Land und Sprache wählen</b> 🌍<br>Vier Flaggen (Schweiz, Deutschland, UK/Irland, Frankreich), dazu Deutsch, Englisch oder Französisch. Das Land bestimmt, wohin der QR-Code am Ende führt.</td>
<td width="50%"><b>2. Anmelden</b> 📝<br>Vorname, Name, Firma, E-Mail und das Häkchen für die Einwilligung, in der gewählten Sprache. Im Hintergrund saugt der Professor schon mal Laborchaos weg.</td>
</tr>
<tr>
<td><img src="docs/screenshots/de/02-land.png" alt="Länderwahl mit vier Flaggen und drei Sprachen"></td>
<td><img src="docs/screenshots/de/03-anmeldung.png" alt="Anmeldeformular mit Beispieldaten"></td>
</tr>
<tr>
<td><b>3. Kurz erklärt</b> 📋<br>Eine Seite zeigt Tasten, Pumpen und Schutzausrüstung. Danach zählt das Spiel 3, 2, 1 herunter.</td>
<td><b>4. Spielen</b> 🎮<br>Laufen, springen und saugen, mit Tastatur, Gamepad, Joystick oder Touchscreen. Aus den Kolben-Blöcken kommen stärkere Pumpen und Schutzausrüstung.</td>
</tr>
<tr>
<td><img src="docs/screenshots/de/05-anleitung.png" alt="Anleitung vor der Runde"></td>
<td><img src="docs/screenshots/de/08-zone3-verdampfer.png" alt="Spielszene im Verdampfer-Labor"></td>
</tr>
<tr>
<td><b>5. Ergebnis und Medaillen</b> 🥇<br>Punkte, Zeitbonus, Medaillen und die Platzierung von heute und von der ganzen Messe.</td>
<td><b>6. Kontakt</b> 📲<br>Ein grosser QR-Code führt zu den VACUUBRAND Ansprechpartnern im Land des Spielers. Er bleibt stehen, bis jemand weiterklickt.</td>
</tr>
<tr>
<td><img src="docs/screenshots/de/12-ergebnis.png" alt="Ergebnis mit Medaillen"></td>
<td><img src="docs/screenshots/de/13-kontakt-qr.png" alt="Kontakt-Seite mit QR-Code"></td>
</tr>
<tr>
<td><b>7. Bestenliste</b> 🏆<br>Öffentlich erscheint nur „Vorname N.“, also keine vollen Namen und keine Firmen.</td>
<td><b>8. Und wieder von vorn</b> 🔁<br>Danach geht es zurück zum Titelbild mit der Demo, bereit für den nächsten Besucher.</td>
</tr>
<tr>
<td><img src="docs/screenshots/de/14-bestenliste.png" alt="Bestenliste heute und ganze Messe"></td>
<td><img src="docs/screenshots/de/01-titel.png" alt="Titelbild"></td>
</tr>
</table>

---

### 🧪 Fünf Labore, fünf Pumpen

| Level | Pumpe | Anwendung im Spiel |
|---|---|---|
| 1️⃣ Filtrationslabor | **ME 1C** | Filtration |
| 2️⃣ Zellkultur-Labor | **BVC professional** mit VHC-Handstück | Medienabsaugung aus Wellplatten und Petrischalen |
| 3️⃣ Verdampfer-Labor | **PC 3001 VARIO select** | Rotavap, Vakuum-Konzentrator, Trockenschrank |
| 4️⃣ Chemielabor | **MD 4C VARIO select** | Chemiefeste Membranpumpe für Destillation und Trocknung, der Controller regelt automatisch |
| 5️⃣ Hochvakuum-Technikum | **VACUU·PURE 10C** | Ölfreie Trocknung: Gefriertrocknung, Schlenk-Line, Turbo-Vorvakuum |

Am Schluss wartet die **Dampf-Krake** 🐙. Die schafft nur die VACUU·PURE 10C.

<table>
<tr>
<td width="33%"><img src="docs/screenshots/de/06-zone1-filtration.png" alt="Filtrationslabor mit ME 1C"><br><sub>1️⃣ Filtrationslabor mit <b>ME 1C</b></sub></td>
<td width="33%"><img src="docs/screenshots/de/07-zone2-zellkultur.png" alt="Zellkultur-Labor mit BVC professional"><br><sub>2️⃣ Zellkultur-Labor mit <b>BVC professional</b></sub></td>
<td width="33%"><img src="docs/screenshots/de/08-zone3-verdampfer.png" alt="Verdampfer-Labor mit PC 3001 VARIO select"><br><sub>3️⃣ Verdampfer-Labor mit <b>PC 3001 VARIO select</b></sub></td>
</tr>
<tr>
<td><img src="docs/screenshots/de/09-zone4-chemie.png" alt="Chemielabor mit MD 4C VARIO select"><br><sub>4️⃣ Chemielabor mit <b>MD 4C VARIO select</b></sub></td>
<td><img src="docs/screenshots/de/10-zone5-hochvakuum.png" alt="Hochvakuum-Technikum mit VACUU·PURE 10C"><br><sub>5️⃣ Hochvakuum-Technikum mit <b>VACUU·PURE 10C</b></sub></td>
<td><img src="docs/screenshots/de/11-endgegner.png" alt="Endgegner Dampf-Krake"><br><sub>🐙 Endgegner <b>Dampf-Krake</b></sub></td>
</tr>
</table>

Die Plattformen im Spiel sind **VACUU·LAN** Leitungen, und die **VACUU·VIEW extended** gibt als „Zeitvakuum“ 10 Sekunden extra. So tauchen weitere Produkte ganz nebenbei auf.

---

### 🌍 Drei Sprachen, vier Länder

Das Spiel läuft auf **Deutsch, Englisch und Französisch** (Wunsch des UK-Teams). Vor jeder Runde wählen die Besucher ihr Land und ihre Sprache. Das passt für internationale Messen:

- 🇨🇭 Schweiz (Deutsch, Französisch oder Englisch wählbar), 🇩🇪 Deutschland, 🇬🇧 UK/Irland, 🇫🇷 Frankreich
- Der QR-Code am Ende führt zu den Ansprechpartnern des gewählten Landes
- Das Titelbild ist für alle auf Englisch. Das Standpersonal stellt die Gerätesprache (Vorwahl in der Länderwahl) und die Sprache des Admin-Bereichs (Deutsch/Englisch) selbst ein
- Im Export stehen Land und Sprache jedes Spielers
- Ohne Länderwahl (Schnellstart) führt der QR-Code zu den Ansprechpartnern weltweit
- Die QR-Codes lassen sich auf einer eigenen Seite prüfen: [qr/index.html](https://gsb-deleven.github.io/vacuubrand-game/qr/)

![Prüfseite mit allen fünf QR-Codes](docs/screenshots/de/17-qr-pruefseite.png)

> [!NOTE]
> Die englischen und französischen Texte sind Entwürfe und werden noch vom Marketing geprüft (siehe [TEXTE.md](TEXTE.md)).

---

### ⭐ Was alles drin ist

🔋 **Stärkere Pumpen.** Jede neue Pumpe hat mehr Reichweite und mehr Saugkraft.

🦺 **Schutzausrüstung.** Schutzbrille, Handschuhe, Schutzhelm und Sicherheitsschuhe haben je einen Vorteil im Spiel. Wer alle vier hat, spielt mit „Vollschutz“. Das Thema Laborsicherheit kommt damit ganz nebenbei ins Spiel.

🔥 **Combo-Serien.** Wer schnell hintereinander einsaugt, bekommt bis zu achtfache Punkte. Ein grosser goldener Kasten zeigt die Serie und einen ablaufenden Timer.

🥇 **Sechs Medaillen** mit Bonuspunkten, zum Beispiel „Krake bezwungen“, „Vollschutz“ oder „Unverletzt“. Damit gibt es auch nach einer guten Runde noch etwas zu jagen.

⏱️ **Zeitleiste.** Die restliche Zeit läuft als farbiger Balken ab, von Grün über Gelb zu Rot.

🎵 **8-Bit-Musik und Sound.** Jedes Labor hat eine eigene Melodie, der Endgegner ein eigenes Thema. Wenn der Professor getroffen wird, ruft er „Autsch!“.

🎮 **Tastatur, Gamepad, Joystick und Touch.** Ein Xbox- oder USB-Controller wird automatisch erkannt. Das sieht am Stand hochwertiger aus und schont die Laptop-Tastatur. Auf dem Tablet erscheinen Bildschirm-Tasten.

🔬 **Echte Laborgegner.** Reagenzgläser, Eppis, Rundkolben, Wellplatten, Lösemitteldampf und Moleküle wie H₂O, O₂, N₂ oder Ethanol als Kugelmodelle.

---

### 🏆 Bestenliste, Leads und Datenschutz

**Bestenliste und Preise**

- **Tages-Bestenliste**, damit es jeden Tag einen Gewinner gibt
- **Gesamt-Bestenliste** über die ganze Messe für einen Hauptpreis
- Wer mehrmals spielt, zählt mit seinem besten Ergebnis
- Das Standpersonal sieht im Admin-Bereich die Top 3 von heute und von der ganzen Messe mit den vollen Kontaktdaten und kann die Gewinner direkt anrufen oder anschreiben

**Leads und Datenschutz** 🔒

- Alle Daten bleiben **nur auf dem Messe-Laptop**. Es wird nichts ins Internet geschickt.
- Export als **Excel-Datei (CSV)**: eine Liste mit allen Kontakten, eine mit allen gespielten Runden, jeweils mit Land und Sprache. Die Kontakte können danach direkt ins CRM oder an den Vertrieb.
- Die Einwilligung ist Pflicht, der Newsletter freiwillig und separat angekreuzt.
- Nach der Messe löscht ein Knopf alle Daten.
- Für Anlässe ohne Lead-Sammlung gibt es im Admin den Schalter **Nur Spitzname**: Die Leute geben nur einen Spitznamen ein, es werden keine Kontaktdaten erfasst. Solange er an ist, zeigt der Admin einen gelben Warnbalken.

![Admin-Bereich mit Top 3, Export, Einstellungen und Schalter „Nur Spitzname“ (Beispieldaten)](docs/screenshots/de/15-admin.png)

> [!IMPORTANT]
> Den Einwilligungstext sollte die Datenschutzstelle vor dem ersten Einsatz noch einmal anschauen, für UK/Irland und Frankreich jeweils separat. Er lässt sich in einer Datei ändern, ohne Programmierkenntnisse.

---

### ⬇️ Herunterladen

Die fertige Version zum Herunterladen: **[Professor Vacuumus, neueste Version](https://github.com/GSB-Deleven/vacuubrand-game/releases)**

1. Unten bei „Assets“ die Datei `Professor-Vacuumus-v….zip` laden.
2. Entpacken (Windows: Rechtsklick → „Alle extrahieren“, Mac: Doppelklick, Raspberry Pi: Rechtsklick → „Hier entpacken“).
3. Start-Datei doppelklicken: `▶ START Windows.bat`, `▶ START Mac.command` oder `▶ START Linux + Raspberry Pi.sh`.

Details und Hilfe, falls etwas nicht startet: [ANLEITUNG.md](ANLEITUNG.md#2-herunterladen-und-installieren).

---

### 💻 Was es braucht und wo es läuft

| | |
|---|---|
| 🖥️ Hardware | Ein normaler Firmen-Laptop **oder ein Tablet**. Mit einem grossen Bildschirm oder TV daneben wirkt es natürlich am besten. |
| 🎮 Optional | Ein USB-Gamepad oder Joystick |
| 📦 Installation | Keine. ZIP herunterladen und entpacken (oder Ordner kopieren), Doppelklick, läuft. |
| 🌐 Internet | Nicht nötig, das Spiel läuft komplett offline |
| 💰 Lizenzen | Keine. Das Spiel ist selbst entwickelt, ohne fremde Software oder Abos. |

| Gerät | So geht's |
|---|---|
| 💻 Windows-Laptop | `▶ START Windows.bat` doppelklicken |
| 🍎 Mac | `▶ START Mac.command` doppelklicken |
| 📱 iPad / iPhone | Online-Link öffnen, dann **Teilen → „Zum Home-Bildschirm“**: startet wie eine App im Vollbild, auch offline |
| 🤖 Android-Tablet / Handy | Online-Link öffnen, Menü → **„App installieren“** |
| 🍓 Raspberry Pi / Arcade-Automat | startet beim Einschalten direkt ins Spiel, Anleitung in [`raspberry-pi/README.md`](raspberry-pi/README.md) |
| 🕹️ Joystick, Gamepad, Arcade-Knöpfe | einstecken, fertig. Falls Knöpfe falsch liegen: im Admin **Controller einrichten** |

Auf Touch-Geräten erscheinen automatisch Bildschirm-Tasten: links ◀ ▶ zum Laufen, rechts SPRUNG und SAUGEN.

<p align="center"><img src="docs/screenshots/de/16-touch-ipad.png" alt="Spiel auf dem iPad mit Bildschirm-Tasten" width="640"></p>

| Version | Adresse | Wofür |
|---|---|---|
| 🎪 **Messe (Laptop)** | Doppelklick auf die Start-Datei | Stand mit Anmeldung, Bestenliste und Kontakt-Export |
| 📱 **Messe (Tablet)** | [gsb-deleven.github.io/vacuubrand-game/?messe](https://gsb-deleven.github.io/vacuubrand-game/?messe) | wie oben, aber auf dem Tablet. Einmal öffnen, „Zum Home-Bildschirm“, danach läuft es auch ohne WLAN |
| 🧪 **Online-Test** | [gsb-deleven.github.io/vacuubrand-game](https://gsb-deleven.github.io/vacuubrand-game/) | **nur zum Testen**: nur ein Spitzname, keine Kontaktdaten, keine Datenübertragung |

---

### ⚙️ Anpassbar für jede Messe

- Messename auf dem Startbildschirm (z. B. „ILMAC 2026“)
- Rundenzeit
- Admin-PIN
- Tagespreis und Hauptpreis
- Texte der Anmeldung und der Einwilligung, in drei Sprachen
- Gerätesprache, Sprache des Admin-Bereichs und die Links der QR-Codes pro Land
- Pumpen-Slogans, Punkte und Zeitbonus

Für Anlässe ohne Lead-Sammlung gibt es im Admin den Schalter **Nur Spitzname**: Dann geben die Leute nur einen Spitznamen ein, wie in der Online-Version.

Messename, Rundenzeit, PIN, Preise, Sprachen und „Nur Spitzname“ gehen direkt im Admin-Bereich, der Rest in einer gut kommentierten Einstellungsdatei.

---

### ✅ Nächste Schritte bis zur Messe

1. 🔒 Einwilligungstext mit dem Datenschutz abstimmen
2. 🎁 Preise festlegen (Tagespreis und Hauptpreis)
3. 🖥️ Laptop, Bildschirm und eventuell ein Gamepad organisieren und einmal durchtesten
4. 🔑 Admin-PIN ändern und das Standpersonal kurz einweisen
5. ✏️ Spieltexte durch das Marketing prüfen lassen: alle Texte mit Vorschlägen stehen in [TEXTE.md](TEXTE.md)

---

### 📚 Weiterlesen und mitmachen

| | |
|---|---|
| 📖 [ANLEITUNG.md](ANLEITUNG.md) | Anleitung fürs Standpersonal: Starten, Steuerung, Ablauf, Admin-Bereich, Export, Tipps · 🇬🇧 [GUIDE.en.md](GUIDE.en.md) |
| 🛠️ [TECHNIK.md](TECHNIK.md) | Technisches Handbuch mit Aufbau, Dateien und allen Einstellungen |
| ✏️ [TEXTE.md](TEXTE.md) | alle Spieltexte auf Deutsch, Englisch und Französisch |
| 🍓 [raspberry-pi/README.md](raspberry-pi/README.md) | Raspberry Pi und Arcade-Automat |
| 💬 [Discussions](https://github.com/GSB-Deleven/vacuubrand-game/discussions) | lose Ideen, Fragen und Feedback nach der Messe |
| ✅ [Issues](https://github.com/GSB-Deleven/vacuubrand-game/issues) | konkrete Aufgaben, Fehler und Textänderungen, mit Vorlagen |
| 🗂️ [Project-Board](https://github.com/GSB-Deleven/vacuubrand-game/projects) und [Milestones](https://github.com/GSB-Deleven/vacuubrand-game/milestones) | Überblick, was bis zur Messe erledigt sein muss |
| 🤖 **@claude** | in einem Issue oder Kommentar erwähnen (oder Label „claude“ setzen): Claude setzt die Aufgabe um und schlägt einen Pull Request vor |
| 📖 [Wiki](https://github.com/GSB-Deleven/vacuubrand-game/wiki) | alle Anleitungen an einem Ort |

<sub>Alle Screenshots zeigen erfundene Beispieldaten.</sub>
