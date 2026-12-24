# Changelog

Format after [Keep a Changelog](https://keepachangelog.com/). Versions refer to the Windows app (`desktop/`).

## [0.9.4]
### Fixed (important for alarms)
- **Phone: an alarm could silence itself.** The alarm opened the app, and merely showing the app counted as acknowledging it, so the sound was cut after a moment and the alarm was snoozed. Now only you can silence it: *Silence*, tapping the notification, touching the app or volume down.
- **Phone: the app could appear instead of the lock screen.** It no longer shows over the lock screen (the night mode you switch on yourself still does).
### Changed
- **Phone: the alarm no longer opens a full screen.** Sound, vibration and the notification stay; the screen may not light up by itself.
- "No reading" now appears after 15 minutes, so a single late reading no longer strikes the value through (phone, watch, Windows).

## [0.9.3]
### Fixed (important for alarms)
- **A glucose value below the sensor range was silently dropped.** CareLink sends it without a number, so the apps kept showing the last value and no low alarm fired. It is now shown as **<40** and raises the urgent low alarm (phone and Windows).
- **Data that stops right after a low or a fast fall** keeps the urgent low alarm for up to an hour, even if the "no data" alarm is switched off (phone).
- Pump values of -1 ("no data") are no longer shown as units or battery percent.
### Changed
- **Two missed readings:** the last value is struck through and labelled "no reading" (phone, widget, notification, watch, Windows).
- **Meal timing** now uses a 15-minute glucose forecast: eat and dose at once when a low is near, otherwise wait as usual.
### Added
- **Phone: meal card** with grams, carbs/protein/fat, glycemic index, a change to confirm and another suggestion on request; food allergies, coeliac and other conditions, favourite foods.
- **Phone: history screen** to browse and compare saved days.
- **Phone: steps** as five-minute bars under the chart, shared with the family (needs the physical activity permission).
- **Shared family markers** now also carry fast sugar entries, their clearing, and the meals the child eats.
- **Phone: setup wizard** on first run, app reset, age, weight and height for the patient.

## [0.9.2]
### Added
- **Phone: meal photos.** Take a picture of a meal or of a nutrition table (and, if asked, a second one showing the portion) and add a few words before sending.
- **Phone: talking instead of typing.** Tap to talk, tap *Stop* to finish; up to 30 seconds with a progress bar, pauses no longer cut you off.
### Changed
- **Phone: one meal icon** opens a small meal window; the eating reminder is offered after *OK*.
- Advice at low sugar now takes the last 15 minutes of the trend, active insulin and the meal timing into account.
### Security
- **End-to-end encryption** of everything the phone sends to the AI service and receives from it.

## [0.8.5]
### Changed
- **The "minutes ago" counter** (Windows, phone, widget, notification, watch) now counts from the moment a new reading arrived and resets to 0 on every update, instead of counting from the sensor time. Readings come every 5 minutes but reach CareLink a few minutes late, so the old counter ran 3-8 minutes even when everything was fine. Now 0-5 minutes is normal and 8 or more really means that a reading is late. A reading that arrives more than 7 minutes late shows its true age. Alarm timing ("no data") is unchanged.
### Added
- **Phone: AI consultation (preliminary, under active development).** Menu → *AI consultation*, or the fork-and-wave icon in the top bar. It analyses your glucose data and helps improve it: it estimates the calories and the carbohydrates of a meal (the grams to enter in the pump), suggests when to eat relative to the bolus, and points out patterns and likely causes of highs and lows. It is the app's own "intelligent engine": fixed rules (thresholds, safety floors) work together with the part that understands what you ate and explains it in plain words. For now the language part works through the API of **Claude (Anthropic)** or **ChatGPT (OpenAI)**, your choice, with your own API key (stored encrypted on the phone and never written to logs); it is off until you add a key and accept the consent screen. **Phone only for now**: the Windows program does not have the AI consultation yet.
  - **Meal advice by voice or text:** tap the icon, say what you are about to eat, and get the carbs to enter in the pump (grams and exchange units), a timing suggestion (eat now, wait N minutes, correct first) and a one-line reason.
  - **Timing rules:** built from sugar level, trend, active insulin and the insulin type (Fiasp and Lyumjev act faster than NovoRapid, Humalog or Apidra). Low glucose is always a hard rule. A high that does not move despite active insulin is treated as a sign of a bad infusion site or insulin.
  - **Eating reminder:** when the advice is "wait until about 170", the phone notifies you when glucose gets there, when the time is up, or when it is not falling and waiting no longer makes sense.
  - **Analysis of 1, 7, 14 or 30 days** (quick or deep): patterns by hour, meals with what followed, corrections share, suspected infusion-site problems, rises without a logged meal. All numbers are computed in the app; the AI only explains them.
  - **Patient notes and "today" chips:** a private text field (kept only on the phone) where the caregiver describes how this particular patient behaves, plus quick switches for illness, fever, an old infusion site, heat, stress. They are sent with each question and take priority over the general rules.
  - **A conversation, not a one-shot:** follow-up questions and corrections in the same thread.
  - **Privacy and safety:** no name, account or device ids are sent; every answer ends with a fixed disclaimer; the engine never gives insulin doses or pump settings.
  - **This is a first, preliminary algorithm.** We are actively improving it: checking its advice against real glucose, pump and meal data and correcting it where it is wrong. Expect rough edges, and treat every suggestion as a suggestion.

### Also added in this version
- **Phone: lock screen and AOD icons**: a white glucose + arrow icon and a second one with the active insulin (menu → *Lock screen and AOD* has a tutorial with buttons to the right system settings). AOD support depends on the phone maker. Not yet verified on the AOD of the test phone.
- **Phone: menu in sections** (Account, Data, Devices, Settings, Alarms).
- **Phone widget**: strike-through glucose when data is missing or stale; content centred with larger side margins; resizable from one cell.
- README: compatibility by phone and Android version, the extra steps, and the one-login-per-account limitation.
- **Windows: "Bar" size** (tray menu → *Meter size* → *Bar*): a thin strip with a small counter (zone-coloured digits, arrow, age) on the same dark background as the pump strip; with the pump strip switched on, its items follow in the same line.

## [0.8.0]
### Fixed
- **Sessions no longer expire every 3 hours.** The program and the phone app now renew the CareLink session early and regularly (every 30 minutes after logging in) instead of waiting for it to run out. The Windows renewal request now sends the same `Accept` header as the phone, which the server required.
### Added
- **Phone: Summary screen** (menu → *Summary*): today / 7 / 30 / 90 days with time in range, time below and above (70, 200 and your own thresholds), number and length of events, mean, median, SD, CV, GMI and a daily profile chart. The app keeps its own history of readings (100 days) on the phone.
- **Phone: Options in tabs** (*Alarms*, *Graphics*, *General*); the menu is shorter (language, night hours, alarm channel and permissions moved to Options).
- **Phone: own chart lines** (default 50, 70, 160, 200; add, remove, colours) and **tap or drag on the chart** to read the time and value of any reading.
- **Phone: pump data as outline icons** (reservoir, active insulin, batteries, sensor) and the **home-screen widget shows** reservoir, active insulin, pump battery and sensor time (each can be switched off).
- **Log viewers** on the phone and in Windows (view, filter, copy, save), and a diagnostic log of login and renewal.
### Changed
- The source is now published under a *source-available, reference-only* licence (see `LICENSE`).

## [0.7.0]
### Changed
- **Name: Glumonitor.**
- **New default alarm profile**, also applied once to existing settings (sounds and volumes are kept; if you had muted every alarm, they stay muted): urgent low 55 (repeat every 10 min), low 70 (every 20 min), high 160 (every 30 min, not repeated while glucose is falling), rapid fall below 90 with a double down arrow, no data and lost connection (every 30 min). Rapid rise and urgent high are off by default.
- The right-click menu in the tray is short now (history, mute, size, settings, installer, about, quit). Autostart, always on top, opacity, day/night, unit, gradient, mute forever and the log folder are in Settings.
### Added
- **Phone: Day / Night / Auto appearance** (switches ☀ ☾ A in the top-right corner; night hours under hamburger menu → *Appearance*). Night uses a dark theme and the darker zone colours of the Windows night profile; Auto switches by hours (22:00–07:00 by default, editable); a manual choice always wins.
- **GluFaceStudio in 7 languages** (language selector in the toolbar, *Auto* follows Windows, a manual choice wins), including preset names and the preview labels.
- **Installation tutorial in every supported language**: the pictures in the in-app wizard are drawn in the chosen language; the pictures in this repository are in English.
- **Phone app in 7 languages** (pl, en, de, es, fr, cs, uk). *Auto* follows the system language (English when unsupported); **LANG** in the hamburger menu picks one manually and that choice overrides Auto until you pick Auto again. Translations: `mobile/tools/translations.tsv` + `mobile/tools/gen_lang.py`.
- **Installer wizard for phone and watch** (tray menu): detects the phone (USB cable) and the Wear OS watch (Wi-Fi), pairs, installs the apps and the chosen watch faces. It bundles `adb` and the app files and downloads nothing.
- Step-by-step tutorial with screenshots, an animated highlight and a "finger", a warning that both devices must stay on, and automatic screen wake-ups.
- **Color events** (Windows and phone): the meter changes color when a reading matches your own conditions (below / above a value, chosen trend arrows). By default: below 90 mg/dL with two arrows down (a possible sharp fall) turns it purple.
- Three gentle alarm sounds: Gentle dawn, Soft droplets, Calm wave.
- Android app (`mobile/`) and Wear OS app (`watch/`) as test versions, including the persistent alarm (silenced by volume down, also on a locked phone).
- GluFaceStudio (`desktop/src/GluFaceStudio/`): a watch-face designer with 10 ready designs and a live preview (work in progress; sending to the watch is not ready yet).
### Removed
- The infusion set change reminder (the Windows tray item, settings and status-bar icon, and the phone screen and settings).

## [0.6.0]
### Added
- Update notice: once a day the program asks the public GitHub API for the latest release (it sends none of your data), shows a balloon and an "A new version is available" menu item.

## [0.5.0]
### Added
- 10 built-in alarm sounds, a different default for each alarm type, selection and preview in settings.
- Mute alarms forever (tray menu); "urgent low" is never silenced by this mode.
### Changed
- New layout of the "Alarms" tab: every alarm in its own frame, fields in one column.

## [0.4.0]
### Added
- Seven trend arrows (⇈ ↑ ↗ → ↘ ↓ ⇊) with configurable thresholds and a choice of trend source: from CareLink, from the last few readings, or from the last two.
### Changed
- A fall of about 1 mg/dL/min is now a slight fall ↘ (it used to be ↓).

## [0.3.0]
### Added
- An optional pump status bar (insulin, batteries, sensor, infusion set).
- Master volume and a separate volume per alarm, custom sounds with a built-in fallback.

## [0.2.0]
### Added
- mg/dL and mmol/L, rapid fall and rise alarms, alarms that clear themselves after a return to normal, 7 languages, a diagnostic log (30 days, local only).

## [0.1.0] – [0.1.2]
- First releases: a desktop meter, CareLink login as a follower, alarms for low / high / urgent low / urgent high / no data, history.
