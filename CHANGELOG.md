# Changelog

All releases: https://github.com/its-new/Temperature-Monitor-release/releases

## v0.8.3 — 2026-12-19

- **Beeper tone slider**: Notify → Beeper has a new **Tone** setting, 500–5000 Hz (default 2700 Hz,
  as before). Releasing the slider plays a short preview. Piezo buzzers are loudest near their
  rated frequency (usually 2–4 kHz); lower tones sound softer and deeper.
- E290: in battery saver sleep the screen header now shows **ASLEEP - press button**.
- **Notification settings are reset to defaults** by this update (beeper, email, ntfy, SMS and the
  routing grid): re-enter them on the Notify tab after updating.

## v0.8.2 — 2026-12-15

- **E290: the beeper default is back to GPIO47** (header **J3 pin 38**), as before v0.8.1. A device
  set up (or reset to defaults) on v0.8.1 keeps GPIO38 after updating; to move it back, use
  **Device → Advanced configuration → Restore project defaults**. Devices that were already on
  GPIO47 need nothing.
- Docs: 3.3 V for the probes is now shown on **J2 pin 1** (J2 pin 17 also works), with a tip to
  put 3.3 V on the middle pin of a 3-pin connector. The note about Heltec's pin-map PDF was removed.

## v0.8.1 — 2026-12-15

- **E290: the beeper now defaults to GPIO38** (header **J2 pin 5**, shared with QuickLink SCL)
  instead of GPIO47 (J3 pin 38). A device already set up keeps its saved beeper GPIO; use
  **Device → Advanced configuration → Restore project defaults** (or a factory reset) to move it to
  GPIO38. GPIO47 can still be chosen.
- Docs: Heltec's "HT-VME290 pin map" PDF wrongly labels J2 pins 3, 5 and 7 as 44, 43 and 17. Go by
  the socket position: GPIO39 is J2 pin 3, GPIO38 is J2 pin 5.

## v0.8.0 — 2026-12-06

- **New board: ESP32-2432S028 "Cheap Yellow Display" (CYD)**, 2.8" colour touch screen — both the
  2 USB ports version (`cyd2usb`) and the 1 micro-USB version (`cyd`, not yet tested on a real
  board). Probes on CN1 (GPIO27), beeper = a speaker on the SPEAK connector, RGB LED red during an
  alarm, tap the screen or press BOOT to read now. Screen brightness and colour inversion on the
  Device tab. USB power only (no battery saver).
- Web installer: choose your CYD version.
- CYD with one probe: the icon sits beside the probe name and the reading is shown in large digits,
  centred on the screen.
- The setup page only shows what the board has (e.g. no Power section on the CYD), and names the
  board's button correctly.
- The next reading time is now always shown under "Updated" (before, only with readings a minute
  or more apart).
- **Time zones worldwide:** about 50 zones grouped by region (with daylight saving), a button to use
  your browser's time zone, a fixed UTC offset you type in, or any POSIX time zone string.
- The beeper test can be repeated straight away (other tests still wait 30 seconds, so messages
  aren't sent too often).

## v0.7.2 — 2026-12-06

- **Screen header:** Wi-Fi signal bars on every screen (next to the hostname), and a battery icon
  with the battery level to their left when running from a LiPo/Li-Ion battery.
- **User button reads now:** each short press re-scans and reads the probes, measures the battery,
  shows the current Wi-Fi signal and updates the screen, as if the reading timer had run out. The
  reading timer restarts from the press. (It still silences the beeper and wakes the device in
  battery saver mode.)
- **One probe:** the temperature is centred on the screen.

## v0.7.1 — 2026-12-06

- **"Remember me" logins last:** new setting on the Device tab, next to the login user name and
  password: **30 days** (default) or **Until logged out** (no expiry). The login box shows which.

## v0.7.0 — 2026-12-06

- **Remember me:** tick it when logging in to stay logged in on that browser for 30 days, even after
  a restart or battery-saver sleep. The login box also remembers your user name.
- **Screen:** "Updated" time centred, with the next reading (now with seconds) underneath.
- **New version notice:** when a newer firmware is found, the Status tab shows
  **New version available** (also when not logged in) and the screen shows
  "New firmware vX.Y.Z available" above the "Updated" time. The screen notice can be switched off
  on the Update tab.
- **Notify tab:** each service now links to its website and sign-up page (Gmail app passwords,
  ntfy.sh and its apps, Textbelt, healthchecks.io). The buzzer is now called the **Beeper** and its
  card is at the top.
- **Device tab → Advanced configuration:** choose the GPIO for the probes and for the beeper from
  the board's free pins (defaults: probes GPIO17, beeper GPIO47). The beeper pin moved here from
  the Notify tab.
- **Device tab → Power:** Power source is above the stay-awake setting, now called
  **Stay awake period**; the battery option is now "LiPo/Li-Ion battery connected to the board's
  battery connector".
- A probe fault in two-probe mode shows "last … ago" in a smaller font so it fits.

## v0.6.3 — 2026-12-05

- Screen messages: titles too wide for the large font ("Updating firmware", "FACTORY RESET?") now use a
  smaller bold font instead of wrapping onto two lines.

## v0.6.2 — 2026-12-05

- New start-up screen: a thermometer graphic with the name, firmware version and "Starting...".

## v0.6.1 — 2026-12-05

- **Web installer fix (2026-12-05):** installing without "Erase device" now keeps your settings.
  Before, the installer wrote the complete image, which also blanked the settings area.

- **Offline alert (healthchecks.io):** pings can be 1 minute to 24 hours apart (was 1–60 minutes).
  In battery saver, pings go out at the next regular wake-up instead of waking the device extra
  times, so a slow ping schedule saves battery. The Notify tab now shows the Period and Grace Time
  to set on healthchecks.io.
- **Battery saver on the Probes tab:** a checkbox next to the reading interval. Choosing an interval
  under 1 minute turns battery saver off, with a warning; turning it on with a faster interval sets
  the interval to 1 minute.
- If you used a ping interval before, it's kept.

## v0.6.0 — 2026-12-04

- **Online firmware updates:** new **Update** tab. Check for new versions (and optionally once a
  day, with a "firmware update available" message), install with one click, or install from a
  downloaded file. Updates are digitally signed and checked by the device before installing;
  settings are kept.
- Web installer and public user guide, hardware guide.
- License: free use of the firmware binaries on your own devices (see LICENSE).

Devices on v0.5.0 need one install of v0.6.0 with the [web installer](https://its-new.github.io/Temperature-Monitor-release/)
(don't erase, to keep settings). Later versions can then be installed from the Update tab.

## v0.5.0-alpha — 2026-12-04

First public release. Board: Heltec Vision Master E290.

- Two DS18B20 probe slots with names, 17 icons, 13 presets (freezer, fridge, hot tub / spa,
  swimming pool, fish tank, …), enable/disable and ice-bath calibration.
- Alerts for high/low temperature and probe faults, with delays, reminders and "back to normal".
- Notifications by email, ntfy, SMS (Textbelt) and buzzer, with a routing grid and test buttons.
- Scheduled temperature reports (every 15 minutes to 24 hours) with the low and high since the last report.
- Optional offline alert through healthchecks.io.
- Battery saver: deep sleep between readings, wake with the user button; power source setting,
  battery level and low-battery alert for a LiPo on the board.
- E-ink screen with "Updated" time (with seconds), 12/24-hour time, 180° rotation.
- Web setup page with login, Wi-Fi setup network with captive portal, custom hostname, event log.

**Not yet tested:** buzzer tones, healthchecks.io offline alert, SMS (Textbelt), scheduled
temperature reports, battery-saver power consumption, factory reset and the setup network after a reset.

This version can't update itself online; install v0.6.0 or later with the web installer to get
online updates.
