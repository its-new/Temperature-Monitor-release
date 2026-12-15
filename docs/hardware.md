# Hardware guide

Everything you need to build a Temperature Monitor with the **Heltec Vision Master E290**: parts,
wiring, probe placement, battery and enclosure. Using an **ESP32-2432S028 "Cheap Yellow Display"**
instead? See [Cheap Yellow Display (CYD)](#cheap-yellow-display-cyd). When the hardware is ready, install the firmware
with the [web installer](https://its-new.github.io/Temperature-Monitor-release/) and follow
[First-time setup](../README.md#first-time-setup).

- [Parts list](#parts-list)
- [Tools](#tools)
- [Wiring the probes](#wiring-the-probes)
- [Placing the probes](#placing-the-probes)
- [Power and battery](#power-and-battery)
- [Beeper (optional)](#beeper-optional)
- [Enclosure](#enclosure)
- [Checklist before powering up](#checklist-before-powering-up)
- [Cheap Yellow Display (CYD)](#cheap-yellow-display-cyd)

---

## Parts list

| Part | Qty | Notes |
|---|---|---|
| **Heltec Vision Master E290** (HT-VME290) | 1 | ESP32-S3 with a 2.9" e-ink screen. The LoRa radio is not used: the cheaper version without LoRa works too, and any LoRa band is fine. The LoRa antenna doesn't need to be connected. |
| **DS18B20 temperature probe** | 1–2 | Waterproof stainless-steel probe with a 3-wire cable (1 m, 2 m or 3 m). Get **316 stainless** for pools, spas and salt water. |
| **4.7 kΩ resistor** | 1 | Pull-up between the probe data wire and 3.3 V. One resistor for both probes. Many "DS18B20 terminal adapter" boards include it — then you don't need a separate one. |
| Jumper wires, female (Dupont) or a 2.54 mm screw-terminal adapter | 3+ | To connect the probe wires to the E290's 2 × 20 female header (2.54 mm pitch). |
| USB-C **data** cable | 1 | For installing the firmware (some cables only charge). |
| USB power adapter, 5 V 1 A or more | 1 | For always-on use. |
| *Optional:* 3.7 V LiPo battery, 1 cell, with **JST 1.25 mm (SH1.25 / "Micro JST 1.25") 2-pin** plug | 1 | For battery use (e.g. 1000–3000 mAh, with a built-in protection circuit). The E290 includes a matching plug with wires. **Check the polarity** — see [Power and battery](#power-and-battery). |
| *Optional:* beeper — a passive piezo buzzer (+ 100 Ω resistor), or a small 8 Ω speaker with an NPN transistor | 1 | For audible alarms. See [Beeper](#beeper-optional). |
| *Optional:* enclosure, cable gland (PG7 / M12 for 3–6 mm cable) | 1 | See [Enclosure](#enclosure). |
| *Optional:* extension cable | | For longer probe runs: 3-core cable or a twisted pair from Cat5/Cat6 network cable. |

## Tools

- A multimeter (recommended) to check voltages and polarity.
- Small screwdriver for terminal blocks; wire stripper.
- Soldering iron only if you solder the resistor or extend cables (heat-shrink tubing for joints).

---

## Wiring the probes

The E290 has a **2 × 20 female header**. Heltec numbers the pins on two connectors: **J2** (one
row) and **J3** (the other row).

> **Note:** Heltec's "HT-VME290 pin map" PDF wrongly labels J2 pins 3, 5 and 7 as 44, 43 and 17
> (every other pin number on it is correct). Go by the socket position: GPIO39 is **J2 pin 3** and
> GPIO38 is **J2 pin 5**.

| E290 header pin | Signal | Probe wire (usual colours) |
|---|---|---|
| **J2 pin 17** (or J2 pin 1) | 3.3 V | **Red** (VDD) |
| **J2 pin 35** | GPIO17 — probe data | **Yellow** (DATA) — some probes use white or blue |
| **J2 pin 39** | GND | **Black** (GND) |

```
E290 3V  (J2-17) ──────┬──────────── Probe RED    (both probes)
                       │
                     4.7 kΩ
                       │
E290 GPIO17 (J2-35) ───┴──────────── Probe YELLOW (both probes)

E290 GND (J2-39) ─────────────────── Probe BLACK  (both probes)
```

1. **Unplug USB** (and the battery) before wiring.
2. Connect the 4.7 kΩ resistor between 3.3 V and the data line (skip this if your terminal adapter
   has one built in — usually marked with a resistor on the board).
3. For two probes, connect them **in parallel**: red to red, yellow to yellow, black to black.
   Both share the one data pin; the firmware tells them apart by their built-in serial numbers.
4. Check with a multimeter before connecting the probes: J2-17 to J2-39 should read about 3.3 V
   when the board is powered.
5. Power up. Within a few seconds the screen shows each probe's temperature. If it says **No probes
   found**, check the wiring and the pull-up resistor.

> **Wire colours vary** on some cheap probes. A DS18B20 wired backwards gets hot within seconds —
> if a probe feels warm, unplug immediately and check the wiring.

**Longer cables:** probes work reliably up to about 10–15 m of total cable with the 4.7 kΩ pull-up.
For longer runs use a twisted pair (data + GND twisted together, e.g. one pair of a Cat5 cable plus
another wire for 3.3 V), and if readings become unreliable try a 2.2 kΩ pull-up instead.

**Which probe is which:** the setup page lists each probe by its ID. To tell them apart, hold one
probe in your hand and watch which reading rises, then assign and name it on the **Probes** tab.

---

## Placing the probes

The probe measures the temperature of whatever it touches, so placement matters as much as
accuracy.

| Use | Tips |
|---|---|
| **Freezer / fridge** | Run the thin cable through the door seal on the hinge side (the seal squashes around it). Place the probe in the middle of a shelf, away from the walls, fan and door. For fewer false alarms when the door is opened, put the probe in a small bottle of water (fridge) or water with some salt or glycol (freezer): it then follows the food temperature, not short air spikes. Keep the device itself outside. |
| **Hot tub / spa** | Use a 316 stainless probe. Put it in the water away from the heater outlet and jets, e.g. secured near the skimmer or in a floating thermometer housing. Keep the electronics dry and away from the tub, and power them from a GFCI-protected outlet. |
| **Swimming pool / lake** | 316 stainless probe on a long cable, about 30–50 cm below the surface, in moving water but away from returns, heaters and direct sun on the cable. Secure it to a ladder, float or skimmer basket. |
| **Aquarium** | A stainless probe is fine for fresh water; for salt water use a titanium or glass/plastic-covered probe. Place it away from the heater. |
| **Outdoor air** | In the shade, at least 1 m from walls and off the ground, ideally inside a small radiation shield (a stack of plant saucers works). Direct sun makes air readings far too high. |
| **Water heater / pipes** | Tape the probe tightly to the pipe with aluminium tape and cover it with pipe insulation. |
| **Greenhouse / garage / basement** | Mid-height, out of direct sun and away from heaters and vents. |

After placing a probe, calibrate it with an ice bath if you want the best accuracy — see
[Calibration](../README.md#calibration).

---

## Power and battery

**USB power (always on):** plug a 5 V USB adapter into the USB-C port. Leave **Device → Power mode**
on **Always on**.

**LiPo battery:** the E290 has a built-in charger and a **JST 1.25 mm 2-pin battery connector**
(Heltec calls it SH1.25-2P).

1. **Check the polarity first.** JST 1.25 plugs are wired differently by different battery makers.
   Compare the battery's red (+) and black (−) wires with the **+** and **−** marks next to the
   E290's battery connector. If they don't match, swap the wires in the plug (lift the small
   tabs with a needle) or use the plug supplied with the E290. **Reversed polarity can destroy the
   board.**
2. Use a single-cell (3.7 V nominal, 4.2 V full) LiPo or Li-ion battery **with a protection
   circuit**.
3. The battery charges whenever USB is connected.
4. On the setup page: **Device → Power source → LiPo battery on the board's battery connector**,
   and **Power mode → Battery saver**. See [Battery saver](../README.md#battery-saver).

**USB power bank:** works with Battery saver too, but most power banks switch themselves off
when the current is very low (as when the device sleeps). Use one with an "always on" or
low-current / trickle mode — or a LiPo on the board instead. See
[Power source and battery level](../README.md#power-source-and-battery-level).

**Battery life** depends mostly on how often Wi-Fi is used (alerts, temperature reports,
healthchecks pings, update checks): a reading without Wi-Fi costs very little, each Wi-Fi connection
much more. Longer reading intervals and fewer reports give the longest battery life.

> **Cold weather:** LiPo batteries must **not be charged below 0 °C (32 °F)**, and their capacity
> drops a lot in the cold. For an outdoor device in winter, keep the battery and board indoors
> (with only the probe cable outside) or use USB power. A dedicated outdoor/solar version is planned.

---

## Beeper (optional)

The beeper output is **GPIO38** (header **J2 pin 5**, shared with QuickLink SCL) by default
(firmware before v0.8.1: GPIO47, J3 pin 38 — a device set up then keeps it until you press
**Restore project defaults**). Another free pin can be chosen on
the setup page: **Device → Advanced configuration → Beeper GPIO** (the list shows each pin's header
position). The firmware outputs a 2.7 kHz tone, so use a **passive** piezo buzzer or a speaker — an
"active" buzzer will only click.

- **Passive piezo buzzer:** GPIO38 (J2 pin 5) → 100 Ω → piezo (+); piezo (−) → GND (J2 pin 39).
- **Small 8 Ω speaker:** needs a transistor driver; an ESP32 pin can't drive a speaker directly.
  GPIO38 → 1 kΩ → base of an NPN transistor (2N2222, 2N3904, BC337); emitter → GND; speaker in
  series with a 47 Ω resistor between **5 V** (J3 pin 2) and the collector.

Switch it on and set the volume on the setup page: **Notify → Beeper**.

---

## Enclosure

- Any small plastic box that fits the board (about 88 × 37 × 12 mm) with a window or cut-out for
  the 2.9" screen works. Search Printables or Thingiverse for "Vision Master E290 case" for
  3D-printable cases.
- Leave access to the **user button** (wake, silence, resets) and the **USB-C port**.
- Bring probe cables in through a cable gland or a grommet, with a drip loop so water can't run
  along the cable into the box.
- The electronics are not waterproof: in damp places (spa, pool, garage), mount the box under
  cover and away from splashes.
- Don't enclose the board in metal: it blocks Wi-Fi.

---

## Checklist before powering up

- [ ] Probe wires: red → 3.3 V (J2-17), yellow → GPIO17 (J2-35), black → GND (J2-39)
- [ ] 4.7 kΩ pull-up between 3.3 V and data (or a terminal adapter with one built in)
- [ ] Battery (if used): polarity checked against the board's + / − marks
- [ ] No bare wires touching each other or the board
- [ ] USB-C **data** cable for installing the firmware

Then install the firmware with the
[web installer](https://its-new.github.io/Temperature-Monitor-release/) and continue with
[First-time setup](../README.md#first-time-setup).

---

## Cheap Yellow Display (CYD)

The **ESP32-2432S028** ("Cheap Yellow Display") is an ESP32 with a 2.8" 320 × 240 colour touch
screen, a speaker amplifier and an RGB LED on one board. It needs **USB power all the time** (its
backlit screen goes dark without power, so there is no battery saver).

There are two versions; pick the matching firmware in the web installer:

| Version | How to tell | Firmware |
|---|---|---|
| ESP32-2432S028 with **2 USB ports** | A micro-USB **and** a USB-C socket | `cyd2usb` |
| ESP32-2432S028R with **1 USB port** | Only a micro-USB socket | `cyd` |

### Parts

| Part | Qty | Notes |
|---|---|---|
| ESP32-2432S028 / ESP32-2432S028R | 1 | Usually sold with a 4-pin **JST 1.25 mm** cable for its connectors. |
| DS18B20 probe(s) and one **4.7 kΩ** resistor | 1–2 / 1 | As for the E290 (see [Parts list](#parts-list)). |
| 4-pin JST 1.25 mm cable | 1 | For **CN1** — usually included. Or crimp/solder your own. |
| *Optional:* small speaker, 8 Ω, 0.5–2 W, with a 2-pin JST 1.25 mm plug | 1 | For the beeper. Plugs straight into the **SPEAK** connector. |
| USB cable and 5 V adapter | 1 | Micro-USB, or USB-C on the 2-port version. |

### Wiring

The probes go on **CN1**, which has everything they need: 3.3 V, GND and GPIO27.

| CN1 pin | Connect to |
|---|---|
| **3.3V** | Probe **red** (VDD) + one end of the 4.7 kΩ resistor |
| **IO27** | Probe **yellow** (DATA) + the other end of the 4.7 kΩ resistor |
| **GND** | Probe **black** (GND) |
| IO22 | not used |

Go by the labels printed on the board next to CN1, not by the colours of the supplied cable — they
vary between sellers. A small screw-terminal block or a piece of perfboard at the end of the CN1
cable makes it easy to connect both probes and the resistor.

**Beeper:** plug the speaker into **SPEAK**. Then on the setup page: **Notify → Beeper → Use the
beeper**, and try **Save & test beeper**. The beeper GPIO (26) is already set.

**RGB LED:** lights **red** while an alarm or a probe fault is active.

**Buttons and touch:** tap the screen or press **BOOT** to read the probes now (and silence an alarm).
Hold **BOOT** 10 seconds for a login reset, 30 seconds to erase all settings.

### Checklist (CYD)

- [ ] Probe wires on CN1: red → 3.3V, yellow → IO27, black → GND (check the board's labels)
- [ ] 4.7 kΩ between 3.3V and IO27
- [ ] Firmware for the right version (1 or 2 USB ports)
- [ ] If the colours look like a negative: **Device → Invert screen colours**

