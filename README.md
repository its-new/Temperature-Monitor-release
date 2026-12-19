# ESP32 Temperature Monitor

A Wi-Fi temperature monitor for ESP32 boards with an e-ink or colour display. It reads up to two DS18B20
probes, shows the readings on its screen, and alerts you by **email**, **ntfy push notification**,
**SMS** (Textbelt) and/or a **beeper** when a temperature goes out of range or a probe fails. It
can also send the current readings on a schedule (e.g. pool temperature every 6 hours), and run on
a battery with deep sleep between readings. Everything is set up from a web page served by the
device itself — no app or cloud account needed.

Typical uses: fridges and freezers, hot tubs and spas, swimming pools, fish tanks, greenhouses,
garages, basements, water heaters, indoor/outdoor temperature.

| | |
|---|---|
| **Install the firmware** | **[Web installer](https://its-new.github.io/Temperature-Monitor-release/)** (Chrome or Edge, USB cable) |
| **Build the hardware** | [Hardware guide](docs/hardware.md): parts list, wiring, probes, battery, enclosure |
| **Downloads** | [Releases](https://github.com/its-new/Temperature-Monitor-release/releases) · [Changelog](CHANGELOG.md) |
| **Supported boards** | Heltec Vision Master E290 (2.9" e-ink) · ESP32-2432S028 "Cheap Yellow Display" (2.8" colour touch screen, 1 or 2 USB ports) |

> **Status:** early release (alpha) — see the release notes for what has been tested.

---

## Contents

- [Features](#features)
- [Supported hardware](#supported-hardware)
- [Wiring](#wiring)
- [Installing the firmware](#installing-the-firmware)
- [First-time setup](#first-time-setup)
- [The device screen](#the-device-screen)
- [The setup web page](#the-setup-web-page)
- [Setting up notifications](#setting-up-notifications)
- [Battery saver](#battery-saver)
- [Firmware updates](#firmware-updates)
- [Calibration](#calibration)
- [Testing alerts safely](#testing-alerts-safely)
- [Board button and resets](#board-button-and-resets)
- [How alerts behave](#how-alerts-behave)
- [Troubleshooting](#troubleshooting)
- [Security notes](#security-notes)
- [License](#license)
- [Planned](#planned)

---

## Features

- **Two probe slots**, each with its own name, icon, enable/disable switch, calibration and alarm limits.
  Settings follow each physical probe by its unique ID, so probes can be swapped between ports.
- **Clear fault reporting**: "Probe not found", "Read error", "Probe reset", "Probe fault",
  "Sensor bus fault" — with the last good reading and how long ago it was taken.
- **Alerts** for high/low temperature and probe faults, with a delay before alerting, reminders
  while still out of range, and a "back to normal" message.
- **Four notification channels**, each switched on/off independently, with a grid choosing which
  events go to which channel:
  - Email (Gmail or any SMTP server with SSL on port 465)
  - [ntfy](https://ntfy.sh) push notifications (public server or self-hosted)
  - SMS via [Textbelt](https://textbelt.com), with a daily limit to protect your credits
  - Beeper (piezo buzzer or speaker), with volume, repeat and quiet hours
- **17 icons and 13 presets** (Freezer, Fridge, Hot tub / spa, Swimming pool, Fish tank, …): a
  preset fills in the name, icon and suggested alert limits in one click.
- **Scheduled temperature reports (optional)**: the current readings sent every 15 minutes to
  24 hours on a fixed daily schedule (e.g. 8 AM, 2 PM, 8 PM, 2 AM), with the low and high since the
  last report — for a pool, spa, lake, aquarium or outdoor probe. Separate from alerts.
- **Battery saver**: deep sleep between readings, Wi-Fi only when there's something to send.
  With a LiPo on the board: battery level on screen and a low-battery alert.
- **Offline alert (optional)**: regular "I'm alive" pings to [healthchecks.io](https://healthchecks.io)
  alert you if the device goes silent — power cut, unplugged, Wi-Fi down or a crash.
- **"Updated" time on the screen**: because e-ink keeps showing the last image without power, the
  screen shows when it was last updated, so a stale display is easy to spot.
- **Testing tools**: send a test on any channel, or simulate a temperature or probe fault to
  check the whole alert chain without heating or freezing anything.
- **Event log** of the last 20 events, kept through power cuts.
- **Wi-Fi setup by phone**: with no network saved, the device opens its own setup network with a
  captive portal.
- **Login-protected setup page** (user name + optional password). The Status page stays visible
  without logging in.
- **Custom hostname**: reach the device at `http://<name>.local`.
- **°F / °C**, 12- or 24-hour time, screen rotation, time zone, partial e-ink refresh.
- **Easy install and updates**: a web installer in Chrome/Edge (no software needed), then
  **signed online updates** from the device's own setup page, or an update from a file.
- Button resets for a forgotten login and a full factory reset.

---

## Supported hardware

| Build (`env`) | Board | Display | Status |
|---|---|---|---|
| `e290` | Heltec Vision Master E290 (ESP32-S3) | 2.9" black/white e-ink, 296 × 128 | Supported |
| `cyd2usb` | ESP32-2432S028 "Cheap Yellow Display" (CYD) with **2 USB ports** (micro-USB + USB-C) | 2.8" colour TFT (ST7789), 320 × 240, touch | New (alpha) |
| `cyd` | ESP32-2432S028R "Cheap Yellow Display" with **1 micro-USB port** | 2.8" colour TFT (ILI9341), 320 × 240, touch | New (alpha, untested) |
| — | Waveshare 4.2" e-paper + ESP32 | 400 × 300 e-ink | Planned |
| — | Low-temperature 2.9" e-paper (outdoor) | 296 × 128 e-ink | Planned |

**Probes:** DS18B20 1-Wire temperature sensors (bare or waterproof). Both probes share one data
wire. A **4.7 kΩ pull-up resistor** between data and 3.3 V is required (many probe terminal
adapters include one).

**Optional:**
- A passive piezo buzzer or small speaker as a beeper for audible alarms.
- E290 only: a single-cell LiPo battery on the board's battery connector (charged over USB), or a
  USB power bank, for battery use — see [Battery saver](#battery-saver). The CYD's backlit screen
  needs USB power all the time, so it has no battery saver.

**Which board?** The E290's e-ink screen is readable in daylight, keeps its picture without power and
can run on a battery. The CYD is cheaper, has a bright colour screen with a touch panel and a speaker
connector, but needs USB power.

The E290's LoRa radio is not used, and its antenna doesn't need to be connected (see [Wiring](#heltec-vision-master-e290)).

---

## Wiring

### Heltec Vision Master E290

Use the 2 × 20 header. Pin numbers below are Heltec's header numbering (J2 = odd row, J3 = even row).

| E290 header pin | Signal | Connect to |
|---|---|---|
| **J2 pin 1** (or pin 17) | 3.3 V | Probe **red** (VDD) |
| **J2 pin 35** | GPIO17 (probe data) | Probe **yellow** (DATA) |
| **J2 pin 39** | GND | Probe **black** (GND) |

Tip: If you add a 3-pin connector between the board and the probes, put 3.3 V on the middle pin, so a plug inserted backwards swaps data and GND instead of reversing the power, which will damage the probes.

```
E290 3V  (J2-1) ───────┬──────────── Probe RED   (both probes)
                       │
                     4.7 kΩ
                       │
E290 GPIO17 (J2-35) ───┴──────────── Probe YELLOW (both probes)

E290 GND (J2-39) ─────────────────── Probe BLACK (both probes)
```

- For two probes, connect them in parallel (red to red, yellow to yellow, black to black) with a
  single pull-up resistor.
- Wire colours vary on some cheap probes. A DS18B20 wired backwards gets hot quickly — if a probe
  feels warm, unplug USB immediately.
- Check with a multimeter before connecting: J2-1 to J2-39 should read about 3.3 V.
- **LoRa antenna not needed.** This firmware doesn't use the E290's LoRa radio and never transmits
  on it; it puts the radio in its lowest-power sleep at start-up and before every deep sleep. Wi-Fi
  uses the ESP32's own antenna. (If you flash LoRa firmware such as Meshtastic back onto the board,
  connect the LoRa antenna first — transmitting without one can damage the radio.)

### Beeper (optional)

The beeper output is **GPIO47** (header **J3 pin 38**) by default;
the pin can be changed on the Device tab under **Advanced configuration**.

The firmware outputs a 2.7 kHz tone, so use a
**passive** piezo buzzer or a speaker — an "active" buzzer will only click.

- **Passive piezo buzzer:** GPIO47 (J3 pin 38) → 100 Ω → piezo (+); piezo (−) → GND.
- **Small 8 Ω speaker:** needs a transistor driver; an ESP32 pin cannot drive a speaker directly.
  GPIO47 → 1 kΩ → base of an NPN transistor (2N2222, 2N3904, BC337); emitter → GND; speaker in
  series with a 47 Ω resistor between **5 V** (J3 pin 2) and the collector.

### ESP32-2432S028 "Cheap Yellow Display" (CYD)

Everything plugs into the connectors on the back — no soldering on the board itself. The probes go
on **CN1** (4-pin JST 1.25 mm, often supplied with a cable), which has 3.3 V, GND and GPIO27:

| CN1 pin | Signal | Connect to |
|---|---|---|
| **3.3V** | 3.3 V | Probe **red** (VDD) |
| **IO27** | GPIO27 (probe data) | Probe **yellow** (DATA) |
| **GND** | GND | Probe **black** (GND) |
| IO22 | (free) | — |

```
CYD CN1 3.3V ──────┬──────────── Probe RED    (both probes)
                   │
                 [4.7 kΩ]   pull-up resistor
                   │
CYD CN1 IO27 ──────┴──────────── Probe YELLOW (both probes)

CYD CN1 GND  ─────────────────── Probe BLACK  (both probes)
```

Check the labels printed next to the connector: the pin order of the supplied cable's colours
varies. **Beeper:** plug a small speaker (8 Ω, about 0.5–2 W) into the 2-pin **SPEAK** connector:
the board has its own amplifier on GPIO26, so no transistor is needed. **Power:** a 5 V USB adapter
on either USB socket (the CYD has no battery charger).

The CYD also has an RGB LED on the back, which this firmware lights **red** while an alarm or probe
fault is active, and a light sensor (not used yet).

### Board buttons (E290)

| Button | Use |
|---|---|
| **User button** (GPIO21) | Read now (probes, battery, Wi-Fi signal, screen); silence the beeper; wake from battery saver sleep; hold for login reset or factory reset (see [Board button and resets](#board-button-and-resets)) |
| **RST** | Restart |
| **BOOT** | Only for flashing (hold while pressing RST if an upload won't connect) |

### Board buttons and touch screen (CYD)

| Button | Use |
|---|---|
| **Tap the screen** | Read now and silence the beeper (like a short press of BOOT) |
| **BOOT** (GPIO0) | Short press: read now, silence the beeper. Hold 10 s: login reset; keep holding to 30 s: factory reset (see [Board button and resets](#board-button-and-resets)). Also used for flashing. |
| **RST** | Restart |

---

## Installing the firmware

The easiest way is the **web installer** — no software to install:

**➜ https://its-new.github.io/Temperature-Monitor-release/**

1. Use **Chrome** or **Edge** on a Windows, Mac, Linux or ChromeOS computer (Android Chrome also
   works with a USB-C OTG cable). Safari, Firefox and iPhone/iPad can't talk to USB devices.
2. Connect the board with a USB **data** cable (some cables only charge): USB-C on the E290, either
   socket on the CYD.
3. On the installer page, choose your board and click **Connect**, pick the board's port
   (E290: "USB JTAG/serial debug unit"; CYD: "USB Serial" / "CH340" — Windows may need the
   [CH340 driver](https://www.wch-ic.com/downloads/CH341SER_EXE.html)), then **Install**.
   - **New board, or one running other firmware (e.g. Meshtastic):** choose **Erase device**.
   - **Re-installing over this firmware:** leave erase off to keep your settings (the installer
     rewrites the firmware but not the settings area).
4. Wait about a minute until it says the installation is complete, then unplug and replug the
   USB cable (or press **RST**). Continue with [First-time setup](#first-time-setup).

**If the board isn't found** (no port in the list, or "Failed to connect"): hold the **BOOT**
button while plugging in the USB cable (or hold BOOT, press and release RST, release BOOT), then
click Connect again. Close any other program using the port (Arduino/PlatformIO serial monitor,
Meshtastic web client, another installer tab). On Windows, try a different USB port or cable.

**Manual install** (any computer with Python): download `tempmon-<board>-v<version>-full.bin` from
the [releases page](https://github.com/its-new/Temperature-Monitor-release/releases) and run

```bash
pip install esptool
esptool.py --chip esp32s3 write_flash 0x0 tempmon-e290-v0.6.1-full.bin     # E290
esptool.py --chip esp32 write_flash 0x0 tempmon-cyd2usb-v0.8.0-full.bin     # CYD (2 USB)
```

The `-full.bin` is a complete image for a **new board**: it also blanks the settings area, so a
board that already has settings is reset to defaults. To update a configured board, use the
**Update** tab (online or "Install from a file") or the web installer without erase — both keep
the settings.

Once installed, later versions can be installed from the device's own setup page — see
[Firmware updates](#firmware-updates).

---

## First-time setup

1. **Power the device.** With no Wi-Fi saved, it opens an open Wi-Fi network called
   **`TempMon-XXXX`** (shown at the top of the screen, along with `192.168.4.1`).
2. **Join that network** from a phone or computer. The setup page usually opens by itself; if not,
   browse to **`http://192.168.4.1`**.
3. Click **Log in** (top right). Default user name: **`admin`**, password: **empty**.
4. Open the **Wi-Fi** tab, click **Scan for networks**, pick your network, enter its password
   (tick **Show password** to check it) and click **Connect**.
5. Within about 30 seconds the screen shows the device's address, e.g. **`tempmon-ab12.local`**.
   Rejoin your normal Wi-Fi and open **`http://tempmon-ab12.local`** (or the IP address shown on the
   Wi-Fi tab). The setup network closes about a minute after the device connects.
6. On the **Device** tab, set a **password** for the setup page.
7. Probes are detected automatically and placed in Slots 1 and 2. Name them on the **Probes** tab,
   then set limits on the **Alerts** tab and notifications on the **Notify** tab.
8. Optional: on the **Device** tab choose 12- or 24-hour time, and for battery use set the **Power
   source** and **Power mode → Battery saver** (do this last: once it sleeps, the page is only
   reachable after pressing the user button).

If the saved Wi-Fi network is unavailable for 30 seconds, the `TempMon-XXXX` setup network opens
again so you can fix the settings, while the device keeps retrying your network in the background.

---

## The device screen

The CYD shows the same information in colour on its 320 × 240 screen: a dark blue header, readings
in black (**red** when too high, **blue** when too low), a red banner for a probe fault, and an
amber bar for a new firmware version. With one probe, its icon sits beside the name and the reading
is shown in extra-large digits, centred on the screen. The pictures below are the E290's e-ink screen.

<p align="center">
<img src="docs/images/screen-two-probes.png" width="440" alt="Screen with two probes: Freezer and Fridge readings, Updated time and next reading">
<img src="docs/images/screen-one-probe.png" width="440" alt="Screen with one probe: large hot tub reading">
</p>
<p align="center">
<img src="docs/images/screen-alarm-update.png" width="440" alt="Screen with a HIGH alarm, a probe fault and the new firmware notice">
<img src="docs/images/screen-one-probe-24h.png" width="440" alt="Screen with one probe in 24-hour format">
</p>

*Two probes · one probe · an alarm, a probe fault and the new-firmware notice · 24-hour clock. These images are drawn from the firmware's screen
layout and fonts; the real panel looks the same in black on grey.*

**Start-up:** after power-up or a restart the screen shows a thermometer, the name, the firmware
version and "Starting..." until the first reading (a few seconds). Waking from battery-saver sleep
doesn't show it.

**Header line:** device name on the left; on the right, from left to right:

- **Battery icon and level** (`80%`, or `LOW BATT` with an empty battery), only when the Device
  tab's power source is a LiPo/Li-Ion battery on the board's battery connector.
- **Wi-Fi signal bars** (0–4). They only change when the signal moves clearly past a step, so small
  ups and downs don't redraw the screen. With no Wi-Fi connection the bars are empty. In battery
  saver mode Wi-Fi is only on briefly, so the bars show the signal from the last connection.
- The device's network address (`name.local`), or `Setup: TempMon-XXXX 192.168.4.1` while the
  setup network is open, or `ASLEEP - press button` while asleep in battery saver mode.

**Probe area:**

| Enabled probes | Layout |
|---|---|
| 2 | Screen split in two halves |
| 1 | One large reading |
| 0 | **Test mode** page: Wi-Fi details, address, firmware version, and a live list of every probe found on the wire with its raw reading |

Each probe shows its **icon** and **name** and the temperature in large digits, in the unit chosen
on the Device tab. With two probes the icon is small, before the name; with one probe it is large,
on the left, and the reading is centred on the screen. A badge on the right of the name shows **HIGH**, **LOW** or **SIM**
(simulation running).

**Bottom of the screen:** `Updated 2:05:32 PM` (larger text, centred) — the time of the last
reading, to the second, in 12- or 24-hour format (Device tab). The next reading is shown underneath in
small text: `next 2:10:32 PM`. E-ink keeps showing
the last image even with no power, so if the device stops (power cut, unplugged, crash) the time
stops too: a "next" time in the past means the device isn't working. Until the clock has been set
from the internet it shows `Last read 0h 3m after start` instead. For an alert when this happens, see
[Offline alert (healthchecks.io)](#offline-alert-healthchecksio).

**New firmware:** when the daily update check (or **Check for updates**) finds a newer version, a
small inverted bar above the "Updated" time shows `New firmware v0.7.1 available`. It goes away
once the update is installed; switch it off on the Update tab if you prefer.

When a probe has a problem, an inverted banner shows the message (e.g. **Probe not found**) with
the last good reading underneath: `last 38.2F, 12m ago`. A slot that is enabled but has no probe
assigned shows **Not set up**.

The e-ink screen only redraws when something visible changes (the "Updated" time changes with every reading, so in practice it redraws once per reading). It uses fast partial refresh, with a
full refresh every 30 updates to clear ghosting (you'll see one black/white flash).

---

## The setup web page

Open `http://<hostname>.local` (default `http://tempmon-xxxx.local`) or the device's IP address in
any browser on the same network. The page works on phones; use your browser's **Add to Home
Screen** for an app-like icon.

### Logging in

Without logging in, only the **Status** tab is shown (and the **Silence** button works, so anyone
at the device can stop an alarm). Click **Log in** (top right) and enter the **user name** and
**password** to see the other tabs.

- Default login: user **`admin`**, **no password** (leave the password box empty). The user name is
  always required.
- Change both on the **Device** tab.
- You stay logged in on that browser until you click **Log out** or don't use the page for 12 hours.
- **Remember me on this browser:** tick it when logging in to stay logged in, even after the device
  restarts or sleeps in battery saver mode — for **30 days** (default) or **until you log out**,
  set on the Device tab (**"Remember me" logins last**). The login box also fills in your user
  name next time. Log out to forget the browser; changing the password or a login reset (user
  button) forgets all remembered browsers.
- Changing the password logs out all other browsers.
- After 5 wrong attempts, logins are blocked for 30 seconds.
- Failed logins are recorded in the log with the IP address, browser/device type (e.g. "iPhone
  Safari"), and the user name and password that were tried (first 20 characters). Note that this
  means a mistyped real password is visible in the log to anyone who can log in.
- Forgot the login? See [Board button and resets](#board-button-and-resets).

### Status tab

- Each enabled probe: icon, name, temperature (in the unit set on the Device tab), raw
  (uncalibrated) reading, calibration offset, and HIGH / LOW / SIMULATED badges. Probes with a
  problem show the message and their last good reading.
- **Probes on the wire** (logged in only): every DS18B20 found, with its 16-character ID and raw reading.
- **Battery** level and voltage, when the power source is a LiPo on the board (outlined in red when low).
- Device time (once set from the internet).
- **New version available** when the update check has found newer firmware — shown to everyone,
  with a link to the Update tab when logged in.
- A **Silence** button appears while the beeper is sounding.
- In battery saver mode, a yellow bar at the top of every tab counts down until the device goes back
  to sleep, with a **Stay awake** button.

### Probes tab

One card per slot:

| Setting | Meaning |
|---|---|
| **Enabled** checkbox | Disabled slots are not read, not shown and never alert. Their settings are kept. |
| **Quick setup** | Choose a preset to fill in the name, icon and suggested alert limits (see below). Nothing changes until you click **Save Settings**. |
| **Name** | Up to 16 characters, shown on the screen and in notifications. |
| **Icon** | Tap one of the 17 icons. It is shown on the device screen and the Status tab. |
| **Probe** | Which physical probe (by ID) belongs to this slot. Probes found but not connected are marked "(not connected)". A probe can only be in one slot. |
| **Calibration offset (°C)** | Added to the raw reading. See [Calibration](#calibration). |
| **Ice-bath calibrate** | Sets the offset automatically from an ice-water bath. |
| **Reset calibration** | Sets the offset back to 0. |

**Read probes and update the screen every** (bottom of the tab): 5 seconds (for testing),
10 seconds (default), 30 seconds, 1, 2, 5, 10, 15 or 30 minutes, or 1, 2, 3 or 6 hours. Shorter keeps
the screen and Status page more up to date; longer uses less power. While a bad reading is being
confirmed as a probe fault, or an out-of-range reading is waiting out the alarm delay, the device
reads every 5 seconds anyway, so a long interval doesn't delay alerts.

**Battery saver** checkbox (under the interval, shown for 1 minute or longer): sleep between
readings — the same setting as Device → Power mode, so everything can be set in one place. Choosing
an interval **shorter than 1 minute** hides the checkbox; if battery saver was on, a red warning
says it will be turned off, and saving asks you to confirm. See [Battery saver](#battery-saver).

Click **Save Settings** at the bottom to save all slots and the reading interval at once.

**Presets** (suggested limits — adjust them on the Alerts tab to suit your equipment):

| Preset | Icon | Alert below | Alert above |
|---|---|---|---|
| Freezer | ❄ snowflake | — | 10 °F (−12.2 °C) |
| Fridge | fridge | 33 °F (0.6 °C) | 41 °F (5 °C) |
| Hot tub / spa | hot tub | 97 °F (36.1 °C) | 105 °F (40.6 °C) |
| Swimming pool | pool | 75 °F (23.9 °C) | 90 °F (32.2 °C) |
| Fish tank (tropical) | fish tank | 75 °F (23.9 °C) | 83 °F (28.3 °C) |
| Indoor | house | 50 °F (10 °C) | 90 °F (32.2 °C) |
| Outdoor | tree | — | — |
| Garage | garage | 36 °F (2.2 °C) | — |
| Basement | basement | 40 °F (4.4 °C) | — |
| Nursery | nursery | 65 °F (18.3 °C) | 75 °F (23.9 °C) |
| Greenhouse | plant | 40 °F (4.4 °C) | 95 °F (35 °C) |
| Wine cooler | bottle | 45 °F (7.2 °C) | 65 °F (18.3 °C) |
| Water heater | water heater | 110 °F (43.3 °C) | 150 °F (65.6 °C) |

The hot tub limits are only a starting point; check your spa manufacturer's guidance for safe
water temperatures.

**Icons:** thermometer, indoor/house, outdoor/tree, sun/heat, freezer, fridge, wine/beverage
cooler, fish tank, water, swimming pool, hot tub/spa, water heater, garage, greenhouse/plants,
bedroom, nursery, basement.

New probes are assigned to empty slots automatically. Once you choose probes manually on this tab,
automatic assignment is switched off so your choices are kept.

### Alerts tab

**Limits (per probe):** tick **Alert below** and/or **Alert above** and enter the temperatures in your
display unit.

**Timing:** times are entered as **mm:ss** (minutes:seconds), e.g. `2:00`, `0:30` or `15:00`. A
plain number is read as minutes (`5` = `5:00`). Short times like `0:20` make real-world testing
quick — e.g. pull a probe out and get a fault alert 20 seconds later.

| Setting | Default | Maximum | Meaning |
|---|---|---|---|
| Alarm after out of range for | 2:00 | 120:00 | How long a reading must stay out of range before alerting (avoids alerts from a door opened briefly). `0:00` = immediately. |
| Probe fault alert after | 10:00 | 120:00 | How long a probe problem must last before alerting. |
| Reminder | 30:00 | 1440:00 (24 h) | Repeat the alarm while still out of range. `0:00` = off. Reminders are not sent by SMS. |

Note: while confirming, probes are read every 5 seconds and a fault is only confirmed after 3 bad
readings, so very short times are rounded up to roughly the next reading.

**Test with a simulated reading:** see [Testing alerts safely](#testing-alerts-safely).

### Notify tab

One card per channel — **Beeper** first, then Email, ntfy, SMS (Textbelt), Offline alert
(healthchecks.io) and Temperature reports — each with its own on/off switch, a **Save & test**
button, and links to the service's website and sign-up page. See
[Setting up notifications](#setting-up-notifications) for details.

**What goes where** — a grid of events × channels:

| Event | Default channels |
|---|---|
| High/low alarm | Email, ntfy, SMS, Beeper |
| Back to normal | Email, ntfy |
| Probe fault | Email, ntfy, SMS, Beeper |
| Device events (restart, low battery, update) | ntfy |
| Temperature report | Email, ntfy (see [Temperature reports](#temperature-reports)) |

A channel only sends if it is both switched on in its card and ticked in the grid. Click **Save
notification settings** to save.

### Log tab

The last 20 events, newest first, with date and time (to the second): alarms, back-to-normal,
faults, messages sent / retried / failed, tests, simulations, failed logins, beeper silenced, GPIO changes,
device restarts, power mode / power source changes, battery low / OK, and Wi-Fi unavailable in
battery saver. Scheduled temperature reports are not logged when sent (they would push out the
alerts), only when they fail. The log survives power cuts and deep sleep. **Clear log** empties it.

### Wi-Fi tab

- Current connection, IP address, signal strength and `.local` address.
- **Device network name (hostname):** letters, numbers and hyphens, up to 32 characters. The page is
  then at `http://<name>.local` and the screen shows that name. Leave blank for the default
  (`tempmon-xxxx`). The `.local` name changes immediately; your router's device list shows the new
  name after the device restarts.
- **Scan for networks**, choose one, enter the password (**Show password** to check it) and
  **Connect**.

### Device tab

| Setting | Notes |
|---|---|
| Device name | Shown on the screen header, page title and notifications (up to 32 characters). |
| Display units | °F or °C, for the screen, page and notifications. |
| Time format | 12-hour (`1:05:32 PM`) or 24-hour (`13:05:32`): screen, log, reports and web page. |
| Rotate screen 180° | Turns the display upside down for mounting the other way up. |
| Invert screen colours | CYD only: tick if the picture looks like a negative (white background shows black). Applies straight away. |
| Screen brightness | CYD only: backlight 5–100 % (default 80 %), applied as you move the slider. |
| Time zone | About 50 zones worldwide, grouped by region, with daylight saving built in. **Use this browser's time zone** picks yours. Not listed? Choose **Fixed offset from UTC** and type the hours (e.g. `5.5`, `-3`; no daylight saving), or **Custom POSIX time zone string** (e.g. `CET-1CEST,M3.5.0,M10.5.0/3`). Used for the screen, log times, reports and quiet hours. The clock itself is set from the internet automatically. |
| Power mode | E290 only (the CYD has no Power section): **Always on** (USB power) or **Battery saver** (deep sleep between readings). See [Battery saver](#battery-saver). |
| Power source | **USB power adapter**, **USB power bank**, or **LiPo/Li-Ion battery connected to the board's battery connector**. See [Power source and battery level](#power-source-and-battery-level). |
| Low-battery alert / level | LiPo/Li-Ion only: alert when the battery drops below this voltage (default 3.50 V). |
| Stay awake period | Battery saver only: minutes the device stays awake after a button wake-up or power-up (1–60, default 10). |
| Setup page login | User name (required) and password (optional). Tick **Remove password** to clear it. |
| "Remember me" logins last | **30 days** (default) or **Until logged out** (no expiry). Applies to browsers where **Remember me** was ticked at login; with "until logged out" they stay logged in until **Log out**, a password change or a login reset. Only use it on your own devices. |
| Restart device | Reboots the device. |
| **Advanced configuration** (closed by default) | **Probe data GPIO** and **Beeper GPIO**. Only pins that are free on the board's headers are offered, each with its header position. Defaults: E290 probes **GPIO17** (J2 pin 35), beeper **GPIO47** (J3 pin 38); CYD probes **GPIO27** (CN1), beeper **GPIO26** (speaker connector). **Restore project defaults** puts them back. Check your wiring before changing them. Changing the probe GPIO restarts the device. |

### Update tab

Shows the installed firmware version and checks for new releases. See
[Firmware updates](#firmware-updates).

| Setting / button | Notes |
|---|---|
| Check for updates | Looks for a newer release now and shows its notes. |
| Install update | Downloads, checks the signature, installs and restarts. |
| Check for updates once a day | On by default. Sends a "firmware update available" message (Device events row). |
| Install updates automatically | Off by default. Always-on mode only. |
| Show "New firmware available" on the device screen | On by default. A small bar above the "Updated" time. |
| Install from a file | Upload a `tempmon-<board>-v<version>.bin` from the releases page. |

---

## Setting up notifications

All tests use the settings on the page (they are saved first). Each channel that sends a message can
be tested at most once every 30 seconds; the beeper can be tested as often as you like. A test shows the actual result — e.g. "login failed", "can't reach server",
"recipient rejected" — so you can fix problems immediately.

Messages that can't be sent are retried after 30 seconds, 2 minutes and 10 minutes. If Wi-Fi is
down, messages wait until it's back. Results appear in the Log.

### Email

| Field | Example |
|---|---|
| SMTP server | `smtp.gmail.com` |
| Port | `465` (SSL — the only port currently supported) |
| Account | `you@gmail.com` (also used as the From address) |
| Password | For Gmail, an **App Password** (see below) |
| Send to | Up to 3 addresses |

**Gmail App Password:** Google Account → **Security** → turn on **2-Step Verification** → **App
passwords** → create one (e.g. "Temperature Monitor") → paste the 16-character password into the
Password field. Your normal Gmail password will not work.

Tip: consider a separate Gmail account for the device (see [Security notes](#security-notes)).

### ntfy push notifications

[ntfy](https://ntfy.sh) ("notify") sends push notifications to your phone or computer. The device
posts each alert to a **topic** (a channel name) on an ntfy server, and every phone subscribed to
that topic receives it. The public server `https://ntfy.sh` is free and needs no account.

#### Setting it up (free, no account)

1. **Install the ntfy app** on each phone that should get alerts:
   [Android (Google Play)](https://play.google.com/store/apps/details?id=io.heckel.ntfy),
   [Android (F-Droid)](https://f-droid.org/en/packages/io.heckel.ntfy/) or
   [iOS (App Store)](https://apps.apple.com/us/app/ntfy/id1625396347).
   On a computer you can use the web app at [ntfy.sh/app](https://ntfy.sh/app) instead.
2. **Create a topic on the device:** on the **Notify** tab, in the ntfy card:
   - Server: leave as `https://ntfy.sh`.
   - Click **Generate** to create a long random topic name, e.g. `tempmon-k3x9q2m7a1b8c4d6`.
   - Leave **Access token** empty.
   - Tick **Send ntfy notifications**.
   - Click **Save & send test**.
3. **Subscribe on your phone:** in the ntfy app, tap **+** (subscribe to topic), type the **exact
   same topic name**, keep the default server (ntfy.sh) and subscribe. Tip: copy the topic from
   the setup page and paste it, or email it to yourself, to avoid typos.
4. Click **Save & send test** again — a **[TEST]** notification should appear on your phone within
   a few seconds.
5. Repeat step 3 on any other phone that should receive alerts (family members, etc.). Everyone
   subscribed to the topic gets every alert.

Then check the **What goes where** grid on the Notify tab to choose which events use ntfy (by
default: alarms, back-to-normal, probe faults and device restarts).

#### What the notifications look like

| Event | Title (example) | ntfy priority | Icon |
|---|---|---|---|
| High alarm | `Freezer: HIGH` | Urgent (5) | 🔥 🌡️ |
| Low alarm | `Fish tank: LOW` | Urgent (5) | ❄️ 🌡️ |
| Probe fault | `Freezer: Probe not found` | High (4) | ⚠️ |
| Back to normal | `Freezer: back to normal` | Default (3) | ✅ |
| Device restarted | `Garage Monitor started` | Low (2) | 🔌 |
| Test | `[TEST] Garage Monitor` | Low (2) | 🧪 |

The message body gives the device name, probe name, current reading and the limit. Simulated
alerts start with **[TEST]**.

**Make urgent alarms hard to miss:** in the ntfy app you can set how each priority behaves
(sound, vibration, and whether it may break through Do Not Disturb). On Android these are
per-priority notification channels in the app's settings; on iOS, allow ntfy notifications
(and Critical/Time-Sensitive alerts if offered) in the iPhone Settings app.

#### Phone settings so alerts arrive right away

If notifications only show up after you open or refresh the ntfy app, the phone isn't waking the
app in the background. The device has sent them correctly (the Log shows `ntfy sent`); the fix is
on the phone.

**Android**

1. **Turn on instant delivery:** open your topic in the ntfy app → topic settings → enable
   **Instant delivery**. Without it, the Google Play version relies on Google's push service for
   ntfy.sh, and messages can be delayed by minutes or even hours. With it, ntfy keeps its own
   connection open, even in doze mode, and shows a small permanent "ntfy" notification — that's
   expected. (The F-Droid version always uses instant delivery.)
2. **Don't let battery saving put ntfy to sleep:** phone Settings → Apps → ntfy → Battery →
   **Unrestricted**. On **Samsung** phones also check Settings → Battery → *Background usage limits*
   and make sure ntfy is **not** in *Sleeping apps* or *Deep sleeping apps*.
3. **Allow sound and pop-ups per priority:** ntfy has a separate notification channel for each
   priority. In the ntfy app's settings (or long-press the app icon → Notifications), make sure
   **Urgent** (alarms) and **High** (probe faults) have **sound** and **pop on screen** turned on.
4. **Check the connection:** in the topic, tap ⋮ → **Send test notification**. If the topic shows
   **Reconnecting**, the app can't reach the server.

**iPhone / iPad**

1. iPhone Settings → Notifications → **ntfy**: turn on **Allow Notifications**, **Lock Screen**,
   **Banners** and **Sounds**, and **Time Sensitive Notifications** if listed.
2. Check **Focus / Do Not Disturb**: turn it off while testing, or add ntfy to the allowed apps.
3. If notifications stop arriving, **remove the subscription and add it again** in the ntfy app —
   this re-registers the phone for push notifications.
4. Known iOS quirk: pop-ups arrive, but the message list inside the app may not update until you
   swipe down. If the pop-ups work, this is harmless.

**Check it works:** lock the phone, then click **Save & send test** on the Notify tab (or simulate
an alarm on the Alerts tab). The notification should appear within a few seconds without opening
the app. Note that tests are sent at **low** priority and may be silent by design — simulate an
alarm to check how a real (urgent) alert sounds.

#### How private is my topic?

On the free public server, **the topic name works like a password**: there is no login, and anyone
who knows (or guesses) the name can read your notifications and post to the topic. That's why the
**Generate** button makes a long random name. In practice:

- Use the generated name (or a similarly long random one); never a simple name like `freezer`.
- Only share the topic with people who should get the alerts.
- The device only sends temperatures, probe names and the device name — no passwords or personal
  data — so a hard-to-guess topic is normally enough.
- If a topic name leaks, generate a new one on the Notify tab, save, and re-subscribe on each phone.

#### Access tokens and passwords (optional)

The **Access token** field is only needed if your topic is **protected**, so that only logged-in
users can read or post to it. On ntfy.sh, an open topic stays open even if you send a token, so a
token adds nothing unless the topic is locked down. A topic can be protected in two ways:

1. **ntfy.sh paid plan:** paid plans let you *reserve* topics and restrict who can use them. After
   reserving the topic in your ntfy.sh account, create an **access token** there (it starts with
   `tk_`) and paste it into the device's **Access token** field.
2. **Your own ntfy server** (self-hosted, free): set up users and per-topic permissions on the server,
   set the device's **Server** to your server's address (e.g. `https://ntfy.example.com`), and enter
   either an access token (`tk_…`) or `username:password` in the **Access token** field.

The device sends a token as `Authorization: Bearer <token>`, and `user:password` as HTTP Basic login.
The token is stored on the device and never shown again on the page — it shows "(saved)". Tick
**Remove saved token** and save to delete it.

**On your phone**, the ntfy app only asks for a login when a topic needs one: when you subscribe to
a protected topic it shows a "login required" screen for the user name and password. On Android
you can also add logins in advance under the app's **Settings → Manage users**. For an open topic
on ntfy.sh, the app never asks — that's expected.

#### Troubleshooting ntfy

| Test result / symptom | Fix |
|---|---|
| "access denied - check the topic and login" | The topic is protected: enter a valid access token, or use a different (open) topic. |
| "can't reach server" | Check the device's Wi-Fi, and the Server address (must start with `https://` or `http://`). |
| Test says sent, but nothing arrives on the phone | The topic in the app doesn't match exactly (it's case-sensitive), or the app is subscribed on a different server. Also check the phone allows notifications from ntfy. |
| Notifications only appear after opening/refreshing the app, or arrive late | Phone settings — see [Phone settings so alerts arrive right away](#phone-settings-so-alerts-arrive-right-away). |
| Alert arrives but silently | Check the ntfy notification settings for that priority (faults are **High**, alarms **Urgent**, tests **Low**). |

### SMS (Textbelt)

1. Buy credits at [textbelt.com](https://textbelt.com) and copy your **API key**.
2. Enter the key and up to 3 phone numbers (US numbers as 10 digits, e.g. `5551234567`).
3. Click **Save & send test SMS**, and **Check credits** to see your balance.

Cost controls:
- **Max SMS per day** (default 10). The last allowed text says "SMS limit reached for today"; later
  alerts that day still go by email/ntfy.
- Each message uses one credit **per phone number**.
- Reminders are never sent by SMS.
- [Temperature reports](#temperature-reports) by SMS may use at most half the daily limit.
- When credits drop below **Warn when credits below** (default 10), a warning is sent by email/ntfy
  (once a day).

Messages are kept short (one SMS) and contain no links. (Free carrier email-to-SMS gateways have
been shut down by the major US carriers, so they are not supported.)

### Beeper

A passive piezo buzzer or small speaker on the board sounds alarms at the device (wiring:
[Beeper](#beeper-optional)). The GPIO is set on the Device tab, under **Advanced configuration**.

| Setting | Default | Notes |
|---|---|---|
| Use the beeper | off | |
| Volume | Medium | Low / Medium / High |
| Tone | 2700 Hz | Slider, 500–5000 Hz in 100 Hz steps. Releasing the slider plays a short preview at that pitch (nothing is saved until you save). Piezo buzzers are loudest near their rated frequency (usually 2–4 kHz); move it lower for a softer, deeper tone or to match a speaker |
| Repeat | on | Repeat the alarm pattern until silenced or timed out |
| Stop repeating after | 1 min | 0 = until silenced |
| Quiet hours | off | e.g. 22:00 to 07:00: no beeps during these hours |
| Alarms and faults still sound during quiet hours | on | |

Alarms and faults play a repeating beep-beep-beep pattern; other events play one short beep. The
beeper stops automatically when the temperature is back to normal. **Save & test beeper** plays one
alarm cycle even if the beeper is switched off. In battery saver mode the beeper can't sound while
the device sleeps: it plays one alarm cycle when the alarm starts.

### Temperature reports

Alerts only tell you when something is wrong. A **temperature report** sends the current readings
on a schedule even when everything is normal: handy for checking a pool, spa, lake, aquarium or
the outdoor temperature without opening the setup page. Reports are completely separate from
alerts: alarms, faults and "back to normal" messages are still sent the moment they happen.

Set it up on the **Notify** tab, **Temperature reports** card:

| Setting | Notes |
|---|---|
| Send temperature reports | On / off. |
| Every | 15 or 30 minutes, or 1, 2, 3, 4, 6, 8, 12 or 24 hours. |
| Starting at | The time the schedule is based on. Reports go out at the same times every day: every 6 hours starting at 8:00 AM means 2 AM, 8 AM, 2 PM and 8 PM. With 24 hours it's one daily report at that time. The card lists the times and the next report. |
| Temperature report row (in **What goes where**) | Which channels get reports: email and ntfy by default. The beeper is never used. |

A report looks like this:

```
Title:  Backyard: Pool 78.1F, Spa 102.0F
Pool: 78.1°F
   low 72.0°F, high 79.3°F in the last 6 hours
Spa: 102.0°F

Reported at 2:00 PM. Next report at 8:00 PM.
```

- The low and high are since the previous report (simulated readings are left out).
- A probe in alarm is marked **HIGH ALARM** / **LOW ALARM**; a probe with no reading shows why.
- ntfy reports use low priority, so they arrive quietly in the notification list without a sound
  or pop-up. Your alerts keep their high priority.
- SMS reports use Textbelt credits and may use at most **half** of the daily SMS limit; after
  that, SMS reports pause for the day so alerts still get through. Email and ntfy are not limited.
- Sent reports are not written to the event log (they would push out the alerts); failures are.
- The first report after switching on, or after a restart, is at the next scheduled time. The
  clock must be set from the internet first.
- **Save & send a report now** sends one immediately, to check it arrives.
- In **Battery saver** mode the device wakes up for each report time by itself.

### Offline alert (healthchecks.io)

**Optional — intended for critical monitoring** (e.g. a freezer full of food, a fish tank, a hot
tub in winter). Off by default.

A device that has lost power can't send a "power lost" message. Instead, the device sends a small
**"I'm alive" ping** to [healthchecks.io](https://healthchecks.io) on a schedule. If the pings
stop — power cut, unplugged, Wi-Fi or internet down, or a crash — healthchecks.io notices and
alerts you. It works independently of the device's own email/ntfy/SMS settings.

**Set up:**

1. Create a free account at [healthchecks.io](https://healthchecks.io).
2. **Add Check** and give it a name like "Garage freezer monitor". Leave Period and Grace Time for
   step 5.
3. Copy the check's **ping URL** (looks like `https://hc-ping.com/xxxxxxxx-xxxx-…`).
4. In healthchecks.io, under **Integrations**, choose how you want to be alerted (email is set up
   automatically; ntfy, SMS, phone apps and others are available).
5. On the device's **Notify** tab, in **Offline alert (healthchecks.io)**: paste the ping URL,
   choose **Ping every**, tick **Send heartbeat pings**, and click **Save & send test ping**. The
   card shows the **Period** and **Grace Time** to enter on healthchecks.io for your settings — set
   those on the check. The check should turn green ("up") in healthchecks.io.
6. Test it: unplug the device. After the period plus grace time, healthchecks.io sends a "down"
   alert. Plug it back in and you'll get an "up" message after the next ping.

Notes:
- **Ping every:** 1 minute to 24 hours. The device pings right after start-up, then on that
  interval. If a ping fails it retries every minute (in battery saver: at each wake-up); the first
  failure and the recovery are written to the Log.
- **How quickly you're told:** about Period + Grace Time after the device stops. Shorter pings mean
  faster alerts; in battery saver they also mean more battery use.
- **Battery saver:** the device doesn't wake up just to ping. Pings go out at the first regular
  wake-up after they're due, so the real interval is the ping interval rounded up to a whole
  number of reading intervals (e.g. ping every 1 hour with readings every 15 minutes → every hour;
  ping every 1 hour with readings every 2 hours → every 2 hours). Each ping turns on Wi-Fi, which
  uses far more power than a reading, so choose the longest interval you can accept, e.g. the same
  as the reading interval, or a few hours. The card works out the matching Period and Grace Time
  (Grace Time includes one reading interval so a slightly late wake-up doesn't cause a false alarm).

  | Reading interval | Ping every | healthchecks.io Period | Grace Time | Told within about |
  |---|---|---|---|---|
  | 15 minutes | 1 hour | 1 hour | 30 minutes | 1 hour 30 min |
  | 1 hour | 1 hour | 1 hour | 1 hour 15 min | 2 hours 15 min |
  | 6 hours | 6 hours | 6 hours | 7 hours | 13 hours |
- **Always on (USB):** pings are exact; 5–15 minutes is a good choice.
- Self-hosted healthchecks (or compatible services) work too: paste their ping URL.
- The ping URL is the only thing healthchecks.io needs; treat it like a password (anyone with it
  could send fake "I'm alive" pings).

---

## Battery saver

*E290 only* — the CYD's backlit screen needs USB power, so its setup page has no Power section.

For running on a battery or USB power bank, tick **Battery saver** under the reading interval on
the **Probes** tab (or set **Device → Power mode → Battery saver**). The ESP32 then deep-sleeps
between readings and draws very little power; the e-ink screen keeps showing the last reading
without using any power. Battery saver needs a reading interval of 1 minute or longer: choosing a
shorter one turns it off (with a warning), and turning it on with a shorter interval sets the
interval to 1 minute.

**Readings and Wi-Fi are separate.** A reading only wakes the processor for about a second; Wi-Fi
is what uses most of the battery. So you can read often (e.g. every 5 minutes, for an up-to-date
screen and quick alarms) while using Wi-Fi rarely: Wi-Fi turns on only for alerts, temperature
reports and healthchecks pings — each with its own schedule on the Notify tab, which can be hours
apart — plus once a day for the clock and the update check. For the longest battery life, keep
reports and pings infrequent (e.g. reports every 12–24 hours, pings every 6–24 hours).

**What happens on each wake-up (set by Probes → "Read probes and update the screen every", minimum 1 minute):**

1. Reads the probes and checks the alert rules (limits, delays, reminders work as normal).
2. Redraws the screen only if something visible changed (always a full, clean refresh).
3. Turns on Wi-Fi only when there is something to do: an alert or reminder to send, a
   healthchecks.io ping, or the daily clock update. Reconnecting usually takes about a second
   (the router's channel is remembered); each attempt gives up after about 12 seconds.
4. If an alarm is sounding and the beeper is on, plays one beep pattern.
5. Goes back to sleep. The LoRa radio and display power are switched off.

While an alarm or fault is being confirmed, it wakes every few seconds so alert delays still
work. Messages that couldn't be sent (no Wi-Fi) are kept and retried, with growing gaps
(1, 2, 5, 10, then 30 minutes) between Wi-Fi attempts so a dead router doesn't flatten the battery.

**Changing settings.** The web page can't be reached while the device sleeps. Press the board's
**user button**: it wakes up, connects, and stays awake for the **Stay awake period**
(default 10 minutes). Every page load or settings change restarts that timer. A yellow bar at
the top of the page counts down and has a **Stay awake** button. When the time is up the screen
header shows **ASLEEP - press button** and the device goes back to sleep.

**Restarts are always reported.** A wake-up from sleep is not a restart. A real restart (power
loss, reset button, crash, firmware update) always connects to Wi-Fi, logs "Device started" and
sends the "back online" message, then stays awake for the setup time before sleeping.

**Tips**

- Longer read intervals give longer battery life. A healthchecks.io ping or frequent alerts
  each turn on Wi-Fi, which costs far more power than a reading.
- If you use the [offline alert](#offline-alert-healthchecksio), set its grace period longer
  than your read interval.
- To measure the actual sleep current you need a battery and a USB power meter (or a multimeter
  in series). On USB the board's own USB/serial chip and power LED keep drawing current anyway.

### Power source and battery level

Set **Device → Power source** to match how the device is powered. Battery saver works the same
with any of them; the setting only changes what is shown and whether battery alerts are sent.

| Power source | Battery level | Notes |
|---|---|---|
| USB power adapter | not shown | Always-on mode is the normal choice. |
| USB power bank | not shown | The bank's charge **can't be read** over USB. When it runs flat the device just stops, so use the [offline alert](#offline-alert-healthchecksio) to find out. See the warning below. |
| LiPo/Li-Ion battery on the board's battery connector | % and volts on the screen header, Status and Device tabs | Optional **low-battery alert** (default below 3.50 V), plus an "OK again" message after charging. |

How it's measured: the board has a voltage divider on the battery connector, read by the ESP32
on GPIO7 (switched on by GPIO46 only while measuring). It is checked about once a minute (once
per wake-up in battery saver). Accuracy is roughly ±0.1 V, and the percentage is a rough guide
based on a typical LiPo curve. While USB is plugged in, the charger holds the connector at about
4.2 V, so the battery reads full even with no battery attached, or while it is still charging.

The alert is sent when two readings in a row are below the level, and the "battery OK" message
when it is back above the level by 0.15 V. Both go to the channels ticked in the **Device restarted /
low battery** row of the Notify tab (ntfy by default). The screen header shows **LOW BATT**.

> **Power banks that switch off.** Most USB power banks turn themselves off when the current is
> very low, and a sleeping device draws very little, so the bank may shut off within seconds to a
> minute and the device goes dead. Use a bank with an "always on" / low-current (trickle) mode,
> or better, a LiPo on the board's battery connector: no auto-off, no 5 V conversion losses, and
> the battery level can be read.

---

## Firmware updates

Version 0.6.0 and later can update themselves. Open the setup page, **Update** tab:

- **Check for updates** looks for a newer release. If there is one, its notes are shown with an
  **Install update** button. The device downloads it, checks it, installs it and restarts (about a
  minute). The page shows the progress and reconnects by itself. **Don't unplug the device while
  it's updating.**
- **Check for updates once a day** (on by default): when a new version comes out you get a message
  through the **Device events** row of the Notify tab (ntfy by default), the Status tab shows
  **New version available** (with a link to the Update tab when logged in), and the device screen
  shows `New firmware vX.Y.Z available` above the "Updated" time (can be switched off on the
  Update tab). In battery saver mode the daily check happens during a normal wake-up.
- **Install updates automatically** (off by default, Always-on mode only): installs new versions
  by itself after the daily check.
- **Install from a file:** for a device without internet access, or to go back to an earlier
  version. Download `tempmon-<board>-v<version>.bin` (the file **without** `-full`) from the
  [releases page](https://github.com/its-new/Temperature-Monitor-release/releases), choose it and
  click **Upload and install**. Files for another board, the `-full.bin` image and non-firmware
  files are refused.

Your settings, calibration and log are kept. The log shows "Firmware updated: v0.6.0 -> v0.6.1"
after the restart.

**How updates are protected:** every release is digitally signed (ECDSA P-256). The device checks
the signature and only installs firmware signed by the project, so a tampered download can't be
installed. If an update fails (power cut, Wi-Fi drop), the device keeps running the old version
and you can try again.

**Battery saver:** press the user button to wake the device before installing; it stays awake
while updating.

You can also update over USB at any time with the [web installer](#installing-the-firmware)
(leave **Erase device** off to keep your settings). Devices on v0.5.x or earlier need this once
to get v0.6.0, the first version with online updates.

---

## Calibration

DS18B20 probes are accurate to about ±0.5 °C out of the box, and most of the error is a constant
offset. An ice bath corrects it:

1. Fill a glass with **crushed ice**, top up with cold water and stir. Wait 2–3 minutes.
2. Put the probe in the middle of the glass, not touching the sides or bottom. Stir gently and wait
   until the reading is steady (about a minute).
3. On the **Probes** tab, click **Ice-bath calibrate (0 °C)** for that slot.

The device sets the offset so the probe reads exactly 0.00 °C (32.0 °F). Offsets larger than ±5 °C
are rejected (the probe is probably not in ice water). You can also type an offset manually.

The calibration is stored against the probe's ID, so it stays with the probe if you move it to the
other slot. The Status tab shows both the raw and calibrated reading.

---

## Testing alerts safely

On the **Alerts** tab, **Test with a simulated reading**:

- **Simulate reading:** pick a slot and type a temperature (e.g. above your high limit).
- **Simulate probe fault:** pretends the probe is disconnected.
- **Stop:** ends the simulation.

During a simulation the alert delay is skipped so alerts fire right away. Everything is clearly
marked: the screen shows **SIM**, the page shows **SIMULATED**, and notifications start with
**[TEST]**. Simulations end by themselves after **5 minutes** and are cleared by a restart, so a
forgotten test can't hide a real problem. Real alerts from the other probe are unaffected.

A good end-to-end test: set a high limit, simulate a reading above it, and check that the screen
shows HIGH, your phone/email receives the [TEST] alarm, and the Log lists it. Then click Stop.

---

## Board button and resets

The board's **user button** (E290: GPIO21 — not RST or BOOT; CYD: the **BOOT** button, and a tap
on the screen works like a short press):

| Action | Result |
|---|---|
| **Short press** | **Reads now:** re-scans and reads the probes, measures the battery, shows the current Wi-Fi signal (no smoothing) and updates the screen, as if the reading timer had run out. The reading timer restarts from the press, so the next reading is one interval later. Handy when testing, checking signal strength or the battery level. Also silences the beeper. In battery saver mode a press **wakes the device** for setup (see [Battery saver](#battery-saver)) and, while awake, restarts the stay-awake period. |
| **Hold 10 seconds** while running | **Login reset:** user name becomes `admin` with no password, all browsers are logged out, and the screen shows "Login reset". Wi-Fi and all other settings are kept. |
| **Hold while powering up**, and keep holding **10 seconds** (E290) | **Factory reset:** erases *everything* — Wi-Fi, probe names, limits, calibration, notification settings and the log — then restarts in setup mode (`TempMon-XXXX`). The screen shows a warning first; release the button before 10 seconds to cancel. |
| **CYD: keep holding BOOT for 30 seconds** while running | **Factory reset** (as above). After 10 seconds the screen shows "Login reset" and offers to erase everything; release then to keep your settings. (Holding BOOT at power-up would start the chip's download mode instead.) |

---

## How alerts behave

- Probes are read at the **reading interval** set on the Probes tab (default 10 seconds), and every
  **5 seconds** while a fault or an out-of-range reading is being confirmed. The wire is re-scanned
  every **15 seconds** to detect plugged or unplugged probes.
- With a long reading interval, reminders and "back to normal" messages are sent at the next reading.
- A probe fault is shown after **3** bad readings in a row and clears after **2** good readings,
  to avoid flicker.
- An alarm is raised once a reading has stayed beyond a limit for the **alarm delay**.
- It clears ("back to normal") only when the reading is **0.5 °C** back inside the limit, so a
  temperature hovering at the limit doesn't send a stream of alerts.
- While an alarm continues, a **reminder** is sent at the reminder interval (not by SMS), and the
  beeper sounds again.
- A probe problem lasting longer than the **fault delay** sends a fault alert; when the probe reads
  normally again, a "probe OK again" message is sent.
- On every real start-up (power-up, reset, crash, firmware update) a "device started" message is
  queued (by default to ntfy only). It tells you the power came back after an outage. Waking from
  deep sleep in battery saver mode is not a restart and sends nothing.
- In battery saver mode, alerts are checked at every wake-up and sent straight away; unsent
  messages are kept through sleep and retried.
- Notifications on different channels are independent: if email fails, ntfy still goes out.

---

## Troubleshooting

| Problem | What to check |
|---|---|
| Screen shows **No probes found** / **Sensor bus fault** | Wiring, the 4.7 kΩ pull-up between data and 3.3 V, probe connector. |
| **Probe not found** | That probe was unplugged or its cable is damaged. If you replaced a probe, assign the new one on the Probes tab. |
| **Read error** | Loose connection, very long cable, or missing pull-up. |
| **Probe reset** | Power glitch to the probe (reads exactly 85 °C). Check the 3.3 V wire. |
| Can't find `name.local` | Use the IP address shown on the Wi-Fi tab or in your router. Some Android phones and older Windows versions don't support `.local` names. |
| Setup page won't open on the setup network | Browse to `http://192.168.4.1` manually. Turn off mobile data if your phone keeps leaving the network. |
| Email test: "login failed" | Gmail needs an **App Password**, not your normal password. |
| ntfy test: "access denied" | Wrong topic, or the server needs a token / login. See [ntfy troubleshooting](#troubleshooting-ntfy). |
| SMS: "out of credits" | Top up at textbelt.com. |
| Upload can't connect | In battery saver mode, press the user button to wake the device first. Otherwise hold BOOT, tap RST, release BOOT, upload again. |
| Forgot the login | Hold the user button 10 s (login reset). |
| Page stops responding, screen says **ASLEEP - press button** | Battery saver mode: press the user button to wake it for setup. |
| Battery shows about 4.2 V (100 %) with no battery | Normal on USB: the charger holds the battery connector at 4.2 V. |
| Device on a power bank keeps going dead | The power bank switches itself off at low current. Use one with an always-on / trickle mode, or a LiPo on the board. |
| Screen shows `Last read 0h 3m after start` | The clock hasn't been set from the internet yet (no Wi-Fi or internet). |
| CYD: picture looks like a negative (white background shows black) | **Device → Invert screen colours.** Or you installed the firmware for the other CYD version (1 vs 2 USB ports): reinstall the right one. |
| CYD: screen stays black | Backlight off: check **Device → Screen brightness**. If it never lit up, the board may be a variant with the backlight on another pin — please open an issue. |
| CYD: tapping the screen does nothing | The touch panel's signal is read without calibration; press **BOOT** instead and report the board version in an issue. |

---

## Security notes

- The setup page uses plain HTTP on your local network. Use a password and keep the device on a
  trusted network.
- **HTTPS certificates are not yet verified** for email, ntfy, Textbelt and update-check
  connections. The connections are encrypted, but the device can't confirm it is talking to the
  real server. Consider using a separate email account for the device.
- **Firmware updates are signed.** Online updates are only installed if their ECDSA signature
  matches the project's public key built into the firmware, so a tampered or fake update can't be
  installed even without certificate checking. Uploading a file from the setup page requires the
  login and only accepts Temperature Monitor firmware for the same board.
- Secrets (Wi-Fi password, email password, API keys, ntfy token) are stored in the device's flash
  and never sent back to the web page — the page only shows "(saved)".
- The `TempMon-XXXX` setup network is open (no password) and only appears when no Wi-Fi is
  configured or the saved network is unreachable.

---

## License

Copyright © 2026 its-new. All rights reserved. The source code is proprietary; the published
firmware binaries may be used free of charge on your own devices. See [LICENSE](LICENSE) and
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

## Planned

More displays (colour touchscreen "Cheap Yellow Display", Waveshare 4.2" e-paper, a
low-temperature e-paper for outdoors), a solar/outdoor version, MQTT with Home Assistant
auto-discovery, and a two-point calibration wizard.

Problems or ideas? Open an [issue](https://github.com/its-new/Temperature-Monitor-release/issues).
