# 🧪 Professor Vacuumus

> **Last checked:** 2026-12-10, README compared with the files in the repo (tests on real devices are still pending, see below)
> **Status:** running (2026-12-10): online test on GitHub Pages, download version as pre-release 0.9.2

[Deutsch](README.md) · **English** · 🇫🇷 Le jeu existe aussi en français.

## In short

Professor Vacuumus is a short computer game for the VACUUBRAND trade show booth. Visitors play a lab professor with a suction gun for 2 minutes. On the way they get to know five VACUUBRAND pumps and, if they wish, leave their contact details. At the booth it runs without internet on a laptop or tablet. There is an online version for trying it out.

## What it looks like

![Professor Vacuumus title screen](docs/screenshots/en/01-titel.png)

How the parts fit together:

```mermaid
flowchart LR
    A["Game files<br>(index.html, js/, css/)"] --> B["Browser<br>(Windows, Mac, iPad, Raspberry Pi)"]
    B --> C["Visitor plays<br>one round (2 min)"]
    C --> D["Registration and scores<br>in the device's browser storage"]
    D --> E["Admin area:<br>CSV export"]
    C --> F["QR code at the end:<br>contact page of the country"]
```

## Fact sheet

| | |
|---|---|
| Type | browser game (web page) for trade show booths, also as an app on a tablet |
| Runs where | Show version: on the device, double-click `index.html` or the start file, no internet. Online test: GitHub Pages |
| Address | online test <https://gsb-deleven.github.io/vacuubrand-game/>, tablet show version <https://gsb-deleven.github.io/vacuubrand-game/?messe>, downloads on the [release page](https://github.com/GSB-Deleven/vacuubrand-game/releases) |
| Technology | plain JavaScript, HTML and CSS on a canvas. No framework, no build step. Only third-party library: `js/lib/qrcode.js` (MIT licence) |
| Languages | German, English, French (countries CH, DE, UK/IE, FR) |
| Data | Registrations and scores stay in the device's browser storage. CSV export in the admin area. The online test only asks for a nickname |
| Credentials | Admin PIN in `js/config.js` (entry `adminPin`), change it before use. The `@claude` automation uses a secret in the repo's GitHub settings (Settings, Secrets and variables, Actions). Values are never in the repo |
| Version | 0.9.2, pre-release (`version` in `js/config.js`) |
| Cost | no licences, no subscriptions |

## How to use it

**To try it out:**

1. Open the online link: <https://gsb-deleven.github.io/vacuubrand-game/>.
2. Choose country and language (tap a flag, then the big **START** button).
3. Enter a nickname, read the instructions and play a round (keyboard, gamepad, joystick or touch; the in-game instruction page shows the keys).

**At the booth:**

1. On the [release page](https://github.com/GSB-Deleven/vacuubrand-game/releases) download `Professor-Vacuumus-v….zip` and unzip it.
2. Double-click the start file: `▶ START Windows.bat`, `▶ START Mac.command` or `▶ START Linux + Raspberry Pi.sh`.
3. Open the admin area with **Ctrl + Shift + A** (tablet: touch the logo for 3 seconds) and set show name, round time and PIN.
4. After the show, export the contacts as CSV in the admin area.

Detailed step-by-step guide for booth staff: [GUIDE.en.md](GUIDE.en.md).

[![Try online](https://img.shields.io/badge/🧪_Try_online-f9b000?style=for-the-badge)](https://gsb-deleven.github.io/vacuubrand-game/)
[![Guide](https://img.shields.io/badge/📖_Guide_for_booth_staff-46648c?style=for-the-badge)](GUIDE.en.md)
[![Ideas & feedback](https://img.shields.io/badge/💬_Ideas_&_feedback-4f8fcf?style=for-the-badge)](https://github.com/GSB-Deleven/vacuubrand-game/discussions)
[![Tasks](https://img.shields.io/github/issues/GSB-Deleven/vacuubrand-game?label=Tasks&style=for-the-badge&color=7be07b)](https://github.com/GSB-Deleven/vacuubrand-game/issues)

> [!NOTE]
> **🧪 Try it online: [gsb-deleven.github.io/vacuubrand-game](https://gsb-deleven.github.io/vacuubrand-game/)**
> The online version is for trying it out only. At the show, the offline version with registration and export is used: [download](https://github.com/GSB-Deleven/vacuubrand-game/releases).
>
> <details>
> <summary>Differences from the show version (expand)</summary>
>
> | | 🧪 Online test | 🎪 Show version (offline) |
> |---|---|---|
> | Start | link in the browser | download the ZIP, unzip, double-click the start file |
> | Registration | nickname only | first name, last name, company, email, consent |
> | Contacts / export | none | CSV/Excel export |
> | Admin area | no | yes, with PIN |
> | High scores | only on your own device | daily and show high scores at the booth |
> | Internet | needed (when loading the first time) | not needed |
> | The game itself | same | same |
>
> With **`?messe`** at the end of the link, the full booth version also runs online, e.g. on a tablet at the booth.
>
> </details>

## How to check that it works

- The title screen appears (professor with a demo in the background), then the country selection with the flags for CH, DE, UK and FR.
- A round starts after 3, 2, 1 and ends after 2 minutes with the result, medals and a QR code.
- The admin area shows the version number in small print. It must match the release page.
- The QR codes can be viewed on the check page: <https://gsb-deleven.github.io/vacuubrand-game/qr/>.

## When it is broken

| Symptom | Cause | Fix |
|---|---|---|
| Mac says "not opened" | macOS asks once on first start | Right-click `▶ START Mac.command`, **Open**, then **Open** again |
| High score list is empty although people played | Different browser or different start file: data is stored per browser | Always start with the same start file (see the top of `▶ START Mac.command`) |
| Tablet shows an old version | The offline cache kept the old files | Load the new version. As a developer, raise `VERSION` in `sw.js` with every change |
| Gamepad buttons wrong | Different device than expected | In the admin area use **Set up controller** |
| Raspberry Pi does not start into the game | Autostart not set up | [raspberry-pi/README.md](raspberry-pi/README.md) (German) |
| QR code for UK leads nowhere | The page needs `/gb`, not `/uk` | Check the link in `js/config.js` (`contactUrl` of the country) |
| Text is cut off or characters are missing | The pixel font does not know every character | Keep texts short, use known characters only (see [TECHNIK.md](TECHNIK.md), German) |
| More help | | [TECHNIK.md](TECHNIK.md), section "Testen und Fehlersuche" |

## Rebuilding it without AI

You need: a computer with a browser (Chrome, Edge or Safari) and a text editor. To publish, also a GitHub account. Nothing to install, there is no build step.

1. Download the repo as a ZIP (green **Code** button on GitHub, then **Download ZIP**) and unzip it. Or in a terminal:

   ```bash
   git clone https://github.com/GSB-Deleven/vacuubrand-game.git
   cd vacuubrand-game
   ```

2. Start the game: open `index.html` in the browser (double-click). That is all, no server needed.
3. Change settings: open `js/config.js` in a text editor (show name, round time, PIN, QR code links), save, reload the browser (F5).
4. Change texts: all game texts are in `js/i18n.js` in three languages. Every new text goes into all three languages and into [TEXTE.md](TEXTE.md).
5. Added or changed a game file? Register it in `index.html` and in `sw.js` (list `FILES`) and raise `VERSION` in `sw.js`, otherwise tablets keep the old version.
6. Put it online (GitHub Pages): create your own repo, upload the files, then Settings, Pages, source "Deploy from a branch", branch `main`, folder `/ (root)`. The file `.nojekyll` belongs in the repo.
7. Create the download ZIP: on GitHub under Actions start the workflow **Release erstellen** and enter the version number (e.g. `v0.9.3`). It builds the ZIP from the files.
8. More recipes (new language, new level, tests): [TECHNIK.md](TECHNIK.md), section "Anpassen: Kochrezepte" (German).

## Terms

| Word | Meaning |
|---|---|
| Lead | a contact of an interested person (name, company, email) who registered at the booth |
| Admin area | protected page for booth staff with export and settings |
| PWA | web page that can be put on the home screen like an app and runs offline |
| Service worker (`sw.js`) | helper in the browser that caches the files for offline use |
| GitHub Pages | free web hosting by GitHub for the online version |
| Release | published download version (ZIP) on GitHub |
| CSV | simple table file that Excel can open |
| Kiosk mode | full screen without menus, like at an arcade cabinet |
| `?messe` | suffix on the link that switches on the full booth version online |

## Structure of the repo

| Place | Content |
|---|---|
| `index.html` | entry page, loads all scripts |
| `js/` | game code: `config.js` (settings), `i18n.js` (texts), `game.js`, `level.js`, `entities.js`, `scenes.js`, `ui.js`, `input.js`, `touch.js`, `sound.js`, `sprites.js`, `storage.js`; `lib/qrcode.js` (third-party library) |
| `css/style.css` | look of registration and admin area |
| `assets/` | logo and app icons |
| `qr/` | check page and images of the QR codes |
| `raspberry-pi/` | start and autostart for Raspberry Pi and arcade cabinet |
| `▶ START …` | start files for Windows, Mac and Linux/Raspberry Pi |
| `sw.js`, `manifest.webmanifest` | offline mode and "Add to Home Screen" |
| `daten/` | sample data with invented people (loadable in the admin area via "Referenzdaten laden (Test)") |
| `docs/screenshots/` | images for the guides (sample data), `docs/wiki/` wiki pages |
| `ANLEITUNG.md`, `GUIDE.en.md` | guide for booth staff (DE, EN) |
| `TECHNIK.md`, `TEXTE.md`, `RELEASE_NOTES.md` | technical manual, all game texts, text of the download version |
| `.github/` | automations (release, `@claude`, portal), templates |
| `CLAUDE.md` | rules for the AI assistant |

## History and links

- Changes per version: [RELEASE_NOTES.md](RELEASE_NOTES.md) and the [release page](https://github.com/GSB-Deleven/vacuubrand-game/releases) (there is no separate changelog).
- Open tasks: [Issues](https://github.com/GSB-Deleven/vacuubrand-game/issues), overview in the epics #2 (show-ready), #3 (GitHub setup), #4 (ideas).
- The wiki has not been created yet (issue #15); the wiki texts already exist in `docs/wiki/`.
- Central index of all AI work (private): repo `GSB-Deleven/ki-doku`.

## More about the game

### 🎯 What is it about?

Professor Vacuumus is a short platformer in the style of the old Nintendo games. A crazy lab professor with wild orange hair cleans up the lab with his suction gun. On his back he carries a VACUUBRAND pump, which gets stronger and stronger during the round.

A round lasts **2 minutes**: long enough to be fun, short enough that no queue builds up at the booth.

Before playing, visitors register with their name, company and email. Whoever scores the most points wins a prize.

---

### 💡 What's in it for VACUUBRAND?

| | |
|---|---|
| 👀 **Attention** | A colourful demo runs on the screen all the time. It stands out in the aisle and draws people to the booth. |
| 📇 **Leads** | Every player enters first name, last name, company and email, with consent to be contacted. Newsletter sign-up is optional and recorded separately. |
| 🔬 **Products explained through play** | Each level is a real lab application with the matching pump. Visitors see ME 1C, BVC professional, PC 3001 VARIO select, MD 4C VARIO select and VACUU·PURE 10C in action. |
| 💬 **Conversation starter** | "Which pump did you have at the end?" is an easy way into a technical conversation. |
| 🏆 **Coming back** | There is a daily and an overall high score list. Anyone who narrowly lost often comes back. |

---

### 🕹️ How a round works

<table>
<tr>
<td width="50%"><b>1. Choose country and language</b> 🌍<br>Four flags (Switzerland, Germany, UK/Ireland, France), plus German, English or French. The country decides where the QR code at the end leads.</td>
<td width="50%"><b>2. Register</b> 📝<br>First name, last name, company, email and the consent tick box, in the chosen language. In the background the professor is already sucking up lab chaos.</td>
</tr>
<tr>
<td><img src="docs/screenshots/en/02-land.png" alt="Country selection with four flags and three languages"></td>
<td><img src="docs/screenshots/en/03-anmeldung.png" alt="Registration form with sample data"></td>
</tr>
<tr>
<td><b>3. Quick explanation</b> 📋<br>One page shows the keys, pumps and safety gear. Then the game counts down 3, 2, 1.</td>
<td><b>4. Play</b> 🎮<br>Walk, jump and suck, with keyboard, gamepad, joystick or touch screen. Flask blocks release stronger pumps and safety gear.</td>
</tr>
<tr>
<td><img src="docs/screenshots/en/05-anleitung.png" alt="Instructions before the round"></td>
<td><img src="docs/screenshots/en/08-zone3-verdampfer.png" alt="Game scene in the evaporation lab"></td>
</tr>
<tr>
<td><b>5. Result and medals</b> 🥇<br>Points, time bonus, medals and the ranking for today and for the whole show.</td>
<td><b>6. Contact</b> 📲<br>A large QR code leads to the VACUUBRAND contacts in the player's country. It stays on screen until someone clicks on.</td>
</tr>
<tr>
<td><img src="docs/screenshots/en/12-ergebnis.png" alt="Result with medals"></td>
<td><img src="docs/screenshots/en/13-kontakt-qr.png" alt="Contact page with QR code"></td>
</tr>
<tr>
<td><b>7. High scores</b> 🏆<br>Publicly only "First name + initial" is shown, no full names and no companies.</td>
<td><b>8. And again from the start</b> 🔁<br>Then the game returns to the title screen with the demo, ready for the next visitor.</td>
</tr>
<tr>
<td><img src="docs/screenshots/en/14-bestenliste.png" alt="High scores for today and the whole show"></td>
<td><img src="docs/screenshots/en/01-titel.png" alt="Title screen"></td>
</tr>
</table>

---

### 🧪 Five labs, five pumps

| Level | Pump | Application in the game |
|---|---|---|
| 1️⃣ Filtration lab | **ME 1C** | Filtration |
| 2️⃣ Cell culture lab | **BVC professional** with VHC hand piece | Liquid aspiration from well plates and Petri dishes |
| 3️⃣ Evaporation lab | **PC 3001 VARIO select** | Rotavap, vacuum concentrator, drying oven |
| 4️⃣ Chemistry lab | **MD 4C VARIO select** | Chemistry diaphragm pump for distillation and drying, the controller regulates automatically |
| 5️⃣ High vacuum pilot plant | **VACUU·PURE 10C** | Oil-free drying: freeze drying, Schlenk line, turbo backing |

At the end the **steam kraken** 🐙 is waiting. Only the VACUU·PURE 10C can handle it.

<table>
<tr>
<td width="33%"><img src="docs/screenshots/en/06-zone1-filtration.png" alt="Filtration lab with ME 1C"><br><sub>1️⃣ Filtration lab with <b>ME 1C</b></sub></td>
<td width="33%"><img src="docs/screenshots/en/07-zone2-zellkultur.png" alt="Cell culture lab with BVC professional"><br><sub>2️⃣ Cell culture lab with <b>BVC professional</b></sub></td>
<td width="33%"><img src="docs/screenshots/en/08-zone3-verdampfer.png" alt="Evaporation lab with PC 3001 VARIO select"><br><sub>3️⃣ Evaporation lab with <b>PC 3001 VARIO select</b></sub></td>
</tr>
<tr>
<td><img src="docs/screenshots/en/09-zone4-chemie.png" alt="Chemistry lab with MD 4C VARIO select"><br><sub>4️⃣ Chemistry lab with <b>MD 4C VARIO select</b></sub></td>
<td><img src="docs/screenshots/en/10-zone5-hochvakuum.png" alt="High vacuum pilot plant with VACUU·PURE 10C"><br><sub>5️⃣ High vacuum pilot plant with <b>VACUU·PURE 10C</b></sub></td>
<td><img src="docs/screenshots/en/11-endgegner.png" alt="Boss: steam kraken"><br><sub>🐙 Boss: <b>steam kraken</b></sub></td>
</tr>
</table>

The platforms in the game are **VACUU·LAN** lines, and the **VACUU·VIEW extended** gives 10 extra seconds as a "time vacuum". This way further products appear along the way.

---

### 🌍 Three languages, four countries

The game runs in **German, English and French** (a wish of the UK team). Before every round visitors choose their country and language, which suits international shows:

- 🇨🇭 Switzerland (German, French or English), 🇩🇪 Germany, 🇬🇧 UK/Ireland, 🇫🇷 France
- The QR code at the end leads to the contacts for the chosen country
- The title screen is in English for everyone. Booth staff set the device language (preselection in the country selection) and the language of the admin area (German/English)
- The export contains the country and language of each player
- Without a country selection (quick start) the QR code leads to the contacts worldwide
- The QR codes can be checked on a separate page: [qr/index.html](https://gsb-deleven.github.io/vacuubrand-game/qr/)

![Check page with all five QR codes](docs/screenshots/en/17-qr-pruefseite.png)

> [!NOTE]
> The English and French texts are drafts and are still being reviewed by marketing (see [TEXTE.md](TEXTE.md)).

---

### ⭐ Features

🔋 **Stronger pumps.** Each new pump has more range and more suction power.

🦺 **Safety gear.** Safety goggles, gloves, safety helmet and safety shoes each give an advantage. Whoever has all four plays with "full protection". Lab safety becomes part of the game along the way.

🔥 **Combo streaks.** Sucking things up quickly one after the other gives up to eight times the points. A large golden box shows the streak and a running timer.

🥇 **Six medals** with bonus points, e.g. "Kraken beaten", "Full protection" or "Unharmed". So even after a good round there is still something to chase.

⏱️ **Time bar.** The remaining time runs down as a coloured bar, from green via yellow to red.

🎵 **8-bit music and sound.** Every lab has its own tune, the boss its own theme. When the professor is hit, he shouts "Ouch!".

🎮 **Keyboard, gamepad, joystick and touch.** An Xbox or USB controller is detected automatically. That looks better at the booth and spares the laptop keyboard. On the tablet, on-screen buttons appear.

🔬 **Real lab enemies.** Test tubes, Eppis, round flasks, well plates, solvent vapour and molecules such as H₂O, O₂, N₂ or ethanol as ball-and-stick models.

---

### 🏆 High scores, leads and data protection

**High scores and prizes**

- **Daily high scores**, so that there is a winner every day
- **Overall high scores** for the whole show for a main prize
- Anyone who plays several times counts with their best result
- In the admin area, booth staff see the top 3 of today and of the whole show with full contact details and can call or email the winners directly

**Leads and data protection** 🔒

- All data stays **only on the show laptop**. Nothing is sent to the internet.
- Export as an **Excel file (CSV)**: one list with all contacts, one with all rounds played, each with country and language. The contacts can then go straight into the CRM or to sales.
- Consent is required, the newsletter is optional and ticked separately.
- After the show one button deletes all data.
- For events without lead collection there is a **Nickname only** switch in the admin area: people only enter a nickname and no contact data is captured. While it is on, the admin area shows a yellow warning bar.

![Admin area with top 3, export, settings and the "Nickname only" switch (sample data)](docs/screenshots/en/15-admin.png)

> [!IMPORTANT]
> The consent text should be checked by data protection before first use, for the UK/Ireland and France separately. It can be changed in a file, without programming skills.

---

### ⬇️ Download

The ready-made version to download: **[Professor Vacuumus, latest version](https://github.com/GSB-Deleven/vacuubrand-game/releases)**

1. Under "Assets" at the bottom, download `Professor-Vacuumus-v….zip`.
2. Unzip it (Windows: right-click → "Extract All", Mac: double-click, Raspberry Pi: right-click → "Extract Here").
3. Double-click the start file: `▶ START Windows.bat`, `▶ START Mac.command` or `▶ START Linux + Raspberry Pi.sh`.

Details and help if something does not start: [GUIDE.en.md](GUIDE.en.md#2-download-and-installation).

---

### 💻 What you need and where it runs

| | |
|---|---|
| 🖥️ Hardware | A normal company laptop **or a tablet**. Next to a large screen or TV it looks best. |
| 🎮 Optional | A USB gamepad or joystick |
| 📦 Installation | None. Download and unzip (or copy the folder), double-click, done. |
| 🌐 Internet | Not needed, the game runs completely offline |
| 💰 Licences | None. The game is developed in-house, without third-party software or subscriptions. |

| Device | How |
|---|---|
| 💻 Windows laptop | double-click `▶ START Windows.bat` |
| 🍎 Mac | double-click `▶ START Mac.command` |
| 📱 iPad / iPhone | open the online link, then **Share → "Add to Home Screen"**: starts like an app in full screen, also offline |
| 🤖 Android tablet / phone | open the online link, menu → **"Install app"** |
| 🍓 Raspberry Pi / arcade cabinet | starts straight into the game when switched on, see [`raspberry-pi/README.md`](raspberry-pi/README.md) (German) |
| 🕹️ Joystick, gamepad, arcade buttons | plug in, done. If buttons are in the wrong place: **Set up controller** in the admin area |

On touch devices, on-screen buttons appear automatically: ◀ ▶ on the left to walk, JUMP and SUCK on the right.

<p align="center"><img src="docs/screenshots/en/16-touch-ipad.png" alt="Game on the iPad with on-screen buttons" width="640"></p>

| Version | Address | Purpose |
|---|---|---|
| 🎪 **Show (laptop)** | double-click the start file | booth with registration, high scores and contact export |
| 📱 **Show (tablet)** | [gsb-deleven.github.io/vacuubrand-game/?messe](https://gsb-deleven.github.io/vacuubrand-game/?messe) | as above, but on the tablet. Open once, "Add to Home Screen", then it also works without Wi-Fi |
| 🧪 **Online test** | [gsb-deleven.github.io/vacuubrand-game](https://gsb-deleven.github.io/vacuubrand-game/) | **for testing only**: nickname only, no contact data, no data transfer |

---

### ⚙️ Customisable for every show

- Show name on the title screen (e.g. "ILMAC 2026")
- Round time
- Admin PIN
- Daily prize and main prize
- Texts of the registration and the consent, in three languages
- Device language, language of the admin area and the QR code links per country
- Pump slogans, points and time bonus

For events without lead collection there is a **Nickname only** switch in the admin area: people then only enter a nickname, like in the online version.

Show name, round time, PIN, prizes, languages and "Nickname only" can be set directly in the admin area, the rest in a well-commented settings file.

---

### ✅ Next steps before the show

1. 🔒 Agree the consent text with data protection
2. 🎁 Decide on the prizes (daily prize and main prize)
3. 🖥️ Organise a laptop, screen and possibly a gamepad and test everything once
4. 🔑 Change the admin PIN and give the booth staff a short briefing
5. ✏️ Have marketing review the game texts: all texts with suggestions are in [TEXTE.md](TEXTE.md)

---

### 📚 Read more and get involved

| | |
|---|---|
| 📖 [GUIDE.en.md](GUIDE.en.md) | Guide for booth staff: starting, controls, flow, admin area, export, tips · 🇩🇪 [ANLEITUNG.md](ANLEITUNG.md) |
| 🛠️ [TECHNIK.md](TECHNIK.md) | Technical manual with structure, files and all settings (German) |
| ✏️ [TEXTE.md](TEXTE.md) | all game texts in German, English and French |
| 🍓 [raspberry-pi/README.md](raspberry-pi/README.md) | Raspberry Pi and arcade cabinet (German) |
| 💬 [Discussions](https://github.com/GSB-Deleven/vacuubrand-game/discussions) | loose ideas, questions and feedback after the show |
| ✅ [Issues](https://github.com/GSB-Deleven/vacuubrand-game/issues) | concrete tasks, bugs and text changes, with templates |
| 🗂️ [Project board](https://github.com/GSB-Deleven/vacuubrand-game/projects) and [milestones](https://github.com/GSB-Deleven/vacuubrand-game/milestones) | overview of what has to be done before the show |
| 🤖 **@claude** | mention it in an issue or comment (or set the label "claude"): Claude implements the task and proposes a pull request |
| 📖 [Wiki](https://github.com/GSB-Deleven/vacuubrand-game/wiki) | all guides in one place (German) |

<sub>All screenshots show invented sample data.</sub>
