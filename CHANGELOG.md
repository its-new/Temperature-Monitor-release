# Changelog

All releases: https://github.com/its-new/Temperature-Monitor-release/releases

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
