# Glumonitor

> **Anomaly Labs: software for people. Simple, capable, fast.**

**Versions 0.9.0 and older are deprecated: please install the latest release** (uninstall the old phone and watch apps first, see the release notes).

**AI consultation is here.** The phone app analyses your glucose data and helps with food decisions: what to enter in the pump, when to eat and why. It runs as an online service that we improve almost every day, so it is worth checking for a new version often. Analysis only, not medical advice.

📬 **Ideas and praise are very welcome:** [piotr.peszkoo@gmail.com](mailto:piotr.peszkoo@gmail.com) 😄

## Download

| For | File | What it is | Size |
|---|---|---|---|
| 🖥 **Windows 10 / 11** | [**Glumonitor-Desktop-win-x64.zip**](https://github.com/karolcgm/glumonitor-app/releases/latest/download/Glumonitor-Desktop-win-x64.zip) | The meter with alarms, history, statistics and the **installer wizard** for phone and watch. Unzip, run `Glumonitor.exe`. | 89 MB |
| 📱 **Android 8+ phone** | [**Glumonitor-Android.apk**](https://github.com/karolcgm/glumonitor-app/releases/latest/download/Glumonitor-Android.apk) | The phone app: reading, chart, widget, alarms, summary, help. Test version. | 12 MB |
| ⌚ **Wear OS 4+ watch** | [**Glumonitor-WearOS.apk**](https://github.com/karolcgm/glumonitor-app/releases/latest/download/Glumonitor-WearOS.apk) | The watch app with data fields and watch faces. Test version. | 13 MB |
| 🎨 **Windows (designer)** | [**GluFaceStudio-win-x64.zip**](https://github.com/karolcgm/glumonitor-app/releases/latest/download/GluFaceStudio-win-x64.zip) | Design your own watch faces and send them to the watch. | 65 MB |
| 🔐 Checksums | [SHA256SUMS.txt](https://github.com/karolcgm/glumonitor-app/releases/latest/download/SHA256SUMS.txt) | To verify that a download is intact. | 1 KB |

All files in one place: **[Releases](https://github.com/karolcgm/glumonitor-app/releases/latest)** · [What is new](CHANGELOG.md) · [How to install](#install-step-by-step). The easiest way to get the phone and watch apps is the wizard inside the Windows program.

**Glumonitor shows glucose where you are already looking.**  It is an unofficial suite for people who follow a Medtronic CareLink account (a *Care Partner*): an always-visible meter for Windows, an Android app with a widget, a Wear OS app with watch faces, an installer wizard that puts everything on your phone and watch, and **GluFaceStudio**, a designer for your own watch faces. Seven languages everywhere: Polski, English, Deutsch, Español, Français, Čeština, Українська.

<p align="center">
  <img src="docs/img/desktop-meter.gif" alt="The Glumonitor meter on a Windows desktop changing colour with the glucose zone" width="520">
</p>
<p align="center"><sub>The meter changes colour with the zone and always sits on top of your work. (Illustration with made-up values.)</sub></p>

<p align="center">
  <a href="https://github.com/karolcgm/glumonitor-app/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/karolcgm/glumonitor-app?label=latest%20release"></a>
  <a href="LICENSE"><img alt="License: freeware, all rights reserved" src="https://img.shields.io/badge/license-freeware%2C%20all%20rights%20reserved-orange"></a>
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4">
</p>

> **This is not a medical device.** Never use it to make treatment decisions, and do not rely on it instead of your pump's or sensor's own alarms. See [Important disclaimers](#important-disclaimers).

## What is in the box

| Product | What it is | Status | Download |
|---|---|---|---|
| **Glumonitor for Windows** | A number in the corner of your screen with trend, alarms, history, statistics and the **installer wizard** for phone and watch (bundled `adb`, animated step-by-step tutorials in 7 languages) | Ready | [Windows zip](https://github.com/karolcgm/glumonitor-app/releases/latest/download/Glumonitor-Desktop-win-x64.zip) |
| **Glumonitor for Android** | Reading, chart, home-screen widget, alarms including a **persistent alarm until silenced**, summary, in-app **Help** (quick start, FAQ, reporting problems), night mode, 7 languages (hamburger menu → *LANG*) | Test version | [Android apk](https://github.com/karolcgm/glumonitor-app/releases/latest/download/Glumonitor-Android.apk) |
| **Glumonitor for Wear OS** | Data fields for any watch face and **5 ready watch faces** | Test version | [Wear OS apk](https://github.com/karolcgm/glumonitor-app/releases/latest/download/Glumonitor-WearOS.apk) |
| **GluFaceStudio** | A separate designer for your own watch faces, 7 languages | Work in progress | [GluFaceStudio zip](https://github.com/karolcgm/glumonitor-app/releases/latest/download/GluFaceStudio-win-x64.zip) |

### On the phone

<p align="center">
  <img src="docs/img/phone-widget.gif" alt="Phone home screen with the widget and the app changing colour with the glucose zone" width="260">
</p>
<p align="center"><sub>Widget and app follow the same colour zones as the PC. (Illustration with made-up values.)</sub></p>

### Activity, infection and fast sugar

<p align="center">
  <img src="docs/img/phone-chart.png" alt="Phone main screen: glucose chart with a purple infection strip and blue activity strip at the top, tinted background with large icons, and a fast-sugar marker" width="360">
</p>
<p align="center"><sub>Emulator screenshot with made-up values.</sub></p>

- **Fast sugar** (cube icon): one tap records one dose you set in Options, in WW (10 g of carbohydrate) or grams. Taps add up, a marker appears on the chart, and a long press removes the last one.
- **Activity** (walking icon): a tap means light activity such as a walk; hold it for 3 seconds for intense exercise (shown in red). Switches itself off after 30 min, 1 h, 2 h or never, as you choose. Warns when glucose is low or falling while it is on.
- **Infection** (thermometer icon): stays on until you switch it off.
- **On the chart:** a solid strip at the top (purple for infection, blue for activity, split in half where they overlap), a light tint over the whole period and a large faint icon.
- **Infusion set change:** noticed when the insulin in the reservoir suddenly goes up.
- **Widget:** shows the illness and activity icons while they are on.
- **Shared family markers** (optional): what one phone marks or asks appears on the family's other phones; the server keeps it for 24 hours at most.

### AI consultation (phone)

- **Meal advice:** say or type what you want to eat. You get the grams to enter in the pump, when to eat and what to expect.
- **Analysis** of a day, a week or a month, in plain language, with follow-up questions. Describe what happened and the app answers that first.
- **It learns your situation:** your notes and earlier meal advice are kept on the phone with the time, and later answers take them into account, together with what was entered in the pump and how glucose behaved.
- **Simple to start:** switch it on in Options → AI and accept the terms. An access code is created automatically, one per followed account, shared by the family's phones.
- **Test version, free, with a daily limit of questions** shown in the app. It never gives insulin units and never changes pump settings.
- **Improving all the time:** the engine runs on our server, so answers get better without installing anything. New app features still need a new version, so check for updates often.

### On the watch

<p align="center">
  <img src="docs/img/watch-faces.gif" alt="Several Glumonitor watch faces cycling" width="300">
</p>
<p align="center"><sub>Five ready faces plus 18 designs you can start from in GluFaceStudio, all showing glucose. (Made-up values.)</sub></p>

<p align="center">
  <img src="docs/img/watch-faces-all.png" alt="All ready-made watch face designs" width="720">
</p>

## GluFaceStudio: design your own watch face

<p align="center">
  <img src="docs/img/editor.gif" alt="GluFaceStudio, the watch face designer, with English interface" width="760">
</p>

Pick a ready design or start from scratch, then change colours, hands, ticks, numerals, shapes, glow, fonts, a background photo and the glucose / pump / battery fields, with a live preview. *Send to watch* installs the face over Wi-Fi, no cable. The program speaks the same 7 languages (language selector in the toolbar; *Auto* follows Windows, a manual choice wins). Details are in [GluFaceStudio](#glufacestudio-details) below.

<p align="center">
  <img src="docs/img/editor-neon.png" alt="GluFaceStudio editing the Neon cyan design" width="620">
</p>

### Quick start
1. **[Download the latest release](https://github.com/karolcgm/glumonitor-app/releases/latest)** (a ready-to-run program, no installer and no .NET needed).
2. Unzip and run `Glumonitor.exe`. Confirm the notice that this is not a medical app.
3. Log in on the Medtronic page. The meter appears in the top-right corner of your screen.

Windows SmartScreen may warn about an unsigned file: "More info" → "Run anyway". SHA-256 checksums are in the description of every [release](https://github.com/karolcgm/glumonitor-app/releases/latest).

> ✅ **This is the official Glumonitor repository** (Anomaly Labs, Piotr Peszko).
> The only official releases are in the [Releases](https://github.com/karolcgm/glumonitor-app/releases) tab of this repository.
> Files from other places may be modified. Check the SHA-256 checksum given with the release.

---

## Why

The CarePartner app lives on a phone. If you look after someone with a Medtronic pump (for example a MiniMed 780G with SmartGuard), or use one yourself, and spend your day at a computer, you simply want to **see glucose in the corner of the screen** and hear an alarm when something happens. Glumonitor does exactly that, and your phone and watch get the same data and alarms.

## What it does

| | |
|---|---|
| **Meter in the screen corner** | A large number, a trend arrow, the age of the reading. The color changes with the zone (low / in range / high). |
| **Color events** | Rules such as "below 90 and two arrows down turns the meter purple". Conditions: below / above a value, any set of trend arrows, any color. Same rules on Windows and Android. |
| **Always on top** | Optional. If another window covers it, it comes back to the front. |
| **Appearance** | Transparent background with solid digits, gradient, small / medium / large or a smooth 0.5×–3× scale. |
| **Day and night** | Two separate appearance profiles with their own hours (for example 22:00–07:00). Auto / Day / Night mode. |
| **Alarms** | Urgent low, low, high, urgent high, rapid rise, rapid fall, no data, lost login. |
| **mg/dL and mmol/L** | Switch the unit in the tray menu or in settings. Thresholds are entered in the chosen unit and converted automatically. |
| **Sensible defaults** | On by default: urgent low (55, repeated every 10 min), low (70, every 20 min), high (160, every 30 min, not repeated while glucose is falling), rapid fall (below 90 with a double down arrow), no data and lost connection (every 30 min). Rapid rise and urgent high are off by default. Everything is configurable. |
| **Update notice** | Once a day the program asks the public GitHub API for the latest release (it sends none of your data) and shows a tray balloon. It never installs anything by itself; turn it off in Settings → General. Changes: [CHANGELOG](CHANGELOG.md). |
| **Alarm sounds** | Ten sounds per alarm type plus the classic set and three gentle ones (Gentle dawn, Soft droplets, Calm wave). Pick any, or point to your own file. |
| **Mute forever** | In Settings. "Urgent low" is never silenced by this mode. |
| **Seven trend arrows** | ⇈ ↑ ↗ → ↘ ↓ ⇊: double for a strong change, diagonal for a slight one. You set the threshold of each arrow (default 1 / 2 / 3 mg/dL per minute). Trend can come from CareLink, from the last few readings (you choose how many) or only from the last two readings. |
| **Rapid fall / rise alarms** | You set the rate of change, how many recent readings it is computed from, and the value range in which the alarm applies. |
| **Self-clearing alarms** | A "low/high" alarm clears by itself when the last readings (4 by default) clearly return to normal. "Urgent low/high" clear only after the value leaves the threshold zone. "No data" and "lost login" clear when data returns. |
| **7 languages** | Polski, English, Deutsch, Español, Français, Čeština, Українська. Defaults to the Windows language, changeable in settings. Missing yours? Add a JSON file. |
| **Diagnostic log** | Local, on your computer only: one file per day, kept for 30 days by default, then deleted. Tokens, passwords and e-mails are masked. Open the folder from Settings. |
| **Pump status bar** | An optional bar under the meter with icons: insulin in the reservoir (red drop when low), pump and transmitter battery, sensor time left. You set the thresholds; system notifications are optional. |
| **Volume and custom sounds** | A master volume and a per-alarm volume, your own .wav/.mp3 for each alarm, preview before saving. If a custom file cannot be played, the built-in sound is used. |
| **Silencing** | Clicking the meter silences the alarm. Snooze time is set per alarm. "Urgent low" has a hard snooze limit so it cannot be muted into sleep. |
| **History** | A chart for 1 / 3 / 6 / 12 / 24 hours with the thresholds. |
| **Statistics** | Mean, median, min / max, standard deviation, CV, GMI, time in ranges with a percentage bar. |
| **Safe behavior on failure** | No data or network: the meter turns grey and shows the age of the last reading. Lost login: it asks you to log in again. |
| **Tray and autostart** | An icon with the current value next to the clock, optional start with Windows. A short right-click menu; the rest lives in Settings. |

## Phone and watch (test version)

The Windows program has an **installer wizard for phone and watch** (tray menu → "Install on phone and watch…"). Everything is in the package (including `adb`). Before installing, the wizard also checks GitHub for the newest phone and watch apps and downloads them (checked against the release checksums); without internet it installs the versions from the package. The wizard guides you step by step, with pictures and an animation showing where to tap.

- **Phone (Android 8+)**: the same readings as on the PC, a chart, a widget, alarms with snooze from the notification and a **persistent alarm** that keeps playing until silenced (open the app or press volume down, even on a locked phone). CareLink as a follower (Care Partner) only.
- **Watch (Wear OS)**: data fields you can place on any watch face (glucose, phone battery, insulin, pump battery, sensor time) and five Glumonitor watch faces. Data arrives from the phone over Wear OS.
- During installation **the phone and the watch must be on** and unlocked. The wizard wakes them for you.

These are **test** versions: the apps are signed with a debug key, and installing them requires developer options on the devices. The Windows program and the phone app have 7 languages (on the phone: hamburger menu → **LANG**; *Auto* follows the system language and a manual choice always wins); the watch app is Polish only for now.

## Install step by step

The pictures below are drawn mock-ups (no personal data). The wizard in the program shows the same steps with an animation, in your language.

**1. On the PC.** Right-click the downloaded ZIP → *Extract all…*, then run `Glumonitor.exe` from the extracted folder (never from inside the ZIP). Right-click the meter or its tray icon → *Install on phone and watch…*.

![Extract](docs/install/pc1.png) ![Run](docs/install/pc2.png) ![Tray menu](docs/install/pc3.png)

**2. Phone: two ways.**
- **With a cable (adb):** turn on Developer options and USB debugging, plug in the phone and let the wizard install the app.
- **Manually, no cable:** download `Glumonitor-Android.apk` from the Releases page, open it on the phone and allow installing from this source (*install unknown apps*).

![Download](docs/install/m1.png) ![Allow source](docs/install/m2.png) ![Install](docs/install/m3.png)

**3. Watch (Wear OS).** Use the wizard: enable ADB debugging and Debugging over Wi-Fi on the watch, pair with the code and let it install the app and the watch faces.

![Watch: tap Software version 7 times](docs/install/w2.png) ![Watch: ADB debugging](docs/install/w3.png) ![Watch: Wi-Fi debugging](docs/install/w4.png)

**4. Important: turn developer options off afterwards.** On the phone, turn off USB debugging **and** the whole *Developer options* switch (Settings → Developer options → switch at the top). With developer options on, the Medtronic app may refuse to start. Glumonitor does not need them to run. On the watch, turning debugging off is not required but recommended (saves battery, safer).

![Phone: turn off](docs/install/c1.png) ![Phone: off](docs/install/c2.png) ![Watch: turn off](docs/install/w9.png)

<a id="glufacestudio-details"></a>
## GluFaceStudio details (work in progress)

A separate program to design your own Wear OS watch faces: 22 ready-made faces, shapes (rounded, ring, star…), gradients, strokes, neon glow and shadows, fonts, glucose and pump fields, undo/redo and keyboard shortcuts. **Send to watch** builds a signed face and installs it over Wi-Fi (pair the watch with **Connect watch…** or the wizard in Glumonitor).

**Code import / MCP.** *Code…* shows the face as JSON and applies pasted code with a clear list of problems (comments, trailing commas and ` ```json ` fences are fine; small mistakes are fixed and reported). *MCP…* shows how to connect an MCP client: the program is also an **MCP server** (`GluFaceStudio.exe --mcp`, stdio) with tools to read the format guide, validate, render a PNG preview, export the APK, send it to the watch and pair the watch. Command: `<path>\GluFaceStudio.exe --mcp` (stdio).

## Compatibility (what is actually tested)

This is a test version made by one person, so the honest list is short. "Verified" means I ran it on that device.

| Device | Status |
|---|---|
| **Samsung Galaxy Watch 7 (SM-L310, 44 mm), Wear OS 6 (Android 16)** | **Verified**: app, complications and the watch faces install and run; data arrives from the phone |
| Wear OS 6 emulator (round, API 36) | **Partly**: used for install and layout checks only |
| **Samsung Galaxy S24+ (SM-S926B), Android 17** | **Verified**: phone app, alarms, persistent alarm, summary screen, options. Status-bar and lock-screen icons work and the AOD shows a small glucose icon; the glucose chip (Android 16+) appears in the status bar and on the lock screen, not on the AOD. **Not yet verified on this phone**: the home-screen widget layouts (see below) |
| Windows 11 (x64) | **Verified**. Windows 10 should work but is not tested. Needs the Microsoft *WebView2 Runtime* for the CareLink login (preinstalled on Windows 11 and on current Windows 10) |
| Other Android phones (Android 8+, API 26) | **Needs checking.** The app is built for Android 8 and newer; only the phone above was tested |
| Other Wear OS 4 / 5 watches (Pixel Watch 2/3, Galaxy Watch 6/7 on older software, Mobvoi, Fossil Gen 6, ...) | **Needs checking.** Expected to work, because the watch faces target Wear OS 4 (API 33) and newer. Not tested on real devices |
| Wear OS 3 watches (API 30-32) | **Partly.** The app can install (minimum API 30), but the new watch faces use the Watch Face Format and need Wear OS 4+. A classic face for Wear OS 3 is included but is **not tested** |
| Wear OS 2, Tizen (old Galaxy Watch / Gear), watchOS, Fitbit | **Not supported** |

**Where it should definitely work:** a Samsung Galaxy Watch 7 or another watch with Wear OS 6, together with a recent Samsung phone. Everything else above is a best guess. Reports (device, Wear OS / Android version, what worked) are very welcome in [Issues](https://github.com/karolcgm/glumonitor-app/issues).

### What depends on the phone

| Feature | Needs | Notes |
|---|---|---|
| Readings, alarms, chart, summary, options | Android 8+ | the same on every phone |
| Notification with the current value | Android 8+ | on Android 13+ you must allow notifications once |
| **Lock screen and AOD icons** (white glucose + arrow, and active insulin) | Android 8+ for the lock screen; **AOD depends on the maker** | the system shows only small white notification icons there. **Extra steps are needed**, see below |
| Home-screen widget (resizable from 1 cell, strike-through when data is missing) | Android 8+ | the layout adapts to the widget size |
| Widget on the lock screen | newer Android versions only (Android 16+ on some phones) | the phone decides whether to offer it; not tested |
| Persistent alarm (silenced by volume down, also when locked) | Android 8+ | give the app *Notifications* and *Unrestricted battery* |

**Extra steps for the lock screen and AOD.** Open the phone app → menu → **Lock screen and AOD**: a short tutorial with buttons to the right system settings (allow notifications, keep the *Live reading* channel on, show notifications on the lock screen, switch on notification icons for the Always On Display, turn off battery saving for the app). Setting names differ between makers; the tutorial gives the Samsung and Pixel paths. Some phones show only the last few notification icons on the AOD, or none, and the app cannot change that.

### Known limitation: one login per CareLink account

Medtronic keeps only the **latest** login of a CareLink account alive for renewing the session. If you log in on the phone **and** on the PC with the same account, the device you logged in on earlier is signed out within about three hours. Use **one device at a time**, or give each device its **own follower (Care Partner) account**.

Small or square watch screens: the faces are drawn for a round 450 px canvas and scale to other round sizes, but only the 480 px screen was checked.

## Who it is for

- carers of children and relatives with type 1 diabetes (a **Care Partner / follower** account),
- Medtronic pump users with CareLink who work at a computer,
- anyone who prefers one small window to picking up the phone.

Tested on one follower account with a pump running the SmartGuard algorithm. Other models may need fixes, and reports are welcome.

## Privacy

Data goes directly between your device and Medtronic's servers. The only exceptions are features you switch on yourself: the AI consultation, shared family markers and app feedback send data to the Anomaly Labs server as described in the privacy policy. No advertising, no analytics. Full text: [privacy policy](PRIVACY.md). Please **do not paste tokens or glucose readings** into issues.

## Important disclaimers

> - **This is not a medical device.** It must not be used to make treatment decisions.
> - **It does not replace the alarms of your pump or sensor.** Cloud data is a few minutes late and may not arrive.
> - **An unofficial project, not affiliated with Medtronic.** It uses an undocumented CareLink interface that the manufacturer may change or block. You use it at your own risk and in line with the terms of your account.
> - The program shows this notice **on first start and requires you to confirm** that you read it. You will also find it in "About", in the history and in the settings.
> - The software is provided "as is", without warranty (see [LICENSE](LICENSE)).

## Roadmap

| Part | Status |
|---|---|
| Windows | **Ready** |
| Android phone: reading, chart, widget, alarms | **Test version** |
| Wear OS watch: data fields and watch faces | **Test version** |
| GluFaceStudio (watch face designer) | In progress |
| Activity, infection and fast sugar on the chart | **Test version** |
| AI consultation as an online service (phone) | **Test version, improved continuously** |
| AI consultation in the Windows program | Planned |
| More data sources (Nightscout, LibreLinkUp, Dexcom Share, xDrip+) | Planned |

## Feedback

Report a bug, a translation correction or an idea in [Issues](https://github.com/karolcgm/glumonitor-app/issues).

## Acknowledgements

The CareLink login and data flow were described based on an analysis of the open project [xDrip+](https://github.com/NightscoutFoundation/xDrip) (the `carelinkfollow` module). The Glumonitor code was written from scratch. Thanks to the xDrip+ and Nightscout communities.

## Official versions

The only official downloads are in [Releases](https://github.com/karolcgm/glumonitor-app/releases) of this repository, with SHA-256 checksums. Copies from other places are not official and may be modified.

## Author

**Created by Anomaly Labs**, Piotr Peszko

## Licence and privacy
Free to use, all rights reserved; the source code is not published. See [LICENSE](LICENSE) and the [privacy policy](PRIVACY.md).
