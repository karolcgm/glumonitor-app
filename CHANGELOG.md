# Changelog

## [0.9.2]
### Added
- **Phone: meal photos.** Take a picture of a meal or of a nutrition table (and, if asked, a second one showing the portion) and add a few words before sending.
- **Phone: talking instead of typing.** Tap to talk, tap *Stop* to finish; up to 30 seconds with a progress bar, pauses no longer cut you off.
### Changed
- **Phone: one meal icon** opens a small meal window; the eating reminder is offered after *OK*.
- Advice at low sugar now takes the last 15 minutes of the trend, active insulin and the meal timing into account.
### Security
- **End-to-end encryption** of everything the phone sends to the AI service and receives from it.

## [0.9.1]
**Versions 0.9.0 and older are deprecated.** This release is signed with a new release key, so the phone and watch apps cannot be installed over an older version: uninstall the old app first (local history and notes on that device are lost), then install 0.9.1. The AI consultation no longer works in 0.9.0.
### Security
- Phone and watch apps are now closed release builds signed with the Glumonitor release key (no debug access to app data).
- The family access code is tied to the patient's pump as seen by a logged-in Care Partner; knowing the account name is no longer enough to obtain it. Requests are signed together with their address and code.
- App feedback is deleted from the server after 180 days.
### Added
- **Phone: shared family markers** (Options → General, off by default): fast sugar, activity, illness, meals with advice and notes entered on one phone appear on the family's other phones. The server keeps them encrypted for 24 hours at most; any phone in the family can add entries.
- **Phone: widget** shows the illness and activity icons while they are on; a counter of AI questions left today.
- New app icon.
### Fixed
- The Windows installer wizard explains what to do when the device has an older version with a different signature.
### Known issue
- After updating the phone app, open it once: on some phones monitoring does not resume until the app is opened.

## [0.9.0]
### Added
- **Phone: AI consultation as an online service.** Meal advice (grams to enter in the pump, when to eat, what to expect), analysis of a day, a week or a month, and follow-up questions. Switch it on in Options → AI; an access code is created automatically, one per followed account. Free test version with a daily limit of questions, shown in the app. It never gives insulin units and never changes pump settings. The engine runs on our server and is improved almost every day, so check for new versions often.
- **Phone: notes and meal journal.** Your descriptions and the meal advice you received are saved on the phone with the time (100 days) and used in later answers, together with what was entered in the pump and how glucose behaved.
- **Phone: activity, infection and fast sugar buttons**, shown on the chart. A tap on activity means light activity (a walk); hold for 3 seconds for intense exercise, shown in red.
- **Phone: widget** shows the illness and activity icons while they are on.
- **Phone: "App feedback"** in the menu: what works, what gets in the way, what is missing.
- **Phone: menu in groups** with help icons, theme icons next to the name, lock screen and AOD icons, watch alerts, restricted mode for a child's phone.
- **Pump alarm "insulin flow blocked"** and infusion set changes are recognised and taken into account by the AI consultation.
### Changed
- "Minutes ago" is counted from the moment a new reading arrives.
- The AI consultation no longer needs your own API key.
### Fixed
- **Windows: the login window no longer appears every few minutes while readings are still arriving.** It is shown only when the connection is really lost.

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
- Android app and Wear OS app as test versions, including the persistent alarm (silenced by volume down, also on a locked phone).
- GluFaceStudio: a watch-face designer with 10 ready designs and a live preview (work in progress; sending to the watch is not ready yet).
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
