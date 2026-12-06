# Third-party notices

The Temperature Monitor firmware binaries include the following third-party software. Each
component is licensed under its own terms, which apply to that component.

| Component | Used for | License |
|---|---|---|
| [Arduino core for the ESP32](https://github.com/espressif/arduino-esp32) | Board support, Wi-Fi, web server, HTTP, updates | LGPL-2.1 |
| [ESP-IDF](https://github.com/espressif/esp-idf) (incl. FreeRTOS, lwIP, mbedTLS) | Operating system, networking, TLS, signature checks | Apache-2.0 (FreeRTOS: MIT; lwIP: BSD) |
| [LovyanGFX](https://github.com/lovyan03/LovyanGFX) (CYD builds only) | Colour screen driver and fonts | FreeBSD (BSD-2-Clause); bundled fonts under their own permissive or GPL-with-font-exception terms |
| [heltec-eink-modules](https://github.com/todd-herbert/heltec-eink-modules) by Todd Herbert | E-ink display driver (E290 builds only) | No license stated by the author; includes GFX_Root |
| [GFX_Root](https://github.com/ZinggJM/GFX_Root) by Jean-Marc Zingg (in heltec-eink-modules) | Drawing functions | GPL-3.0 |
| [Adafruit GFX](https://github.com/adafruit/Adafruit-GFX-Library) fonts (FreeSans, from GNU FreeFont) | Screen fonts | BSD (library); GPL-3.0 with font exception (fonts) |
| [DallasTemperature](https://github.com/milesburton/Arduino-Temperature-Control-Library) | DS18B20 probes | LGPL-2.1 |
| [OneWire](https://github.com/PaulStoffregen/OneWire) | 1-Wire bus | MIT-style permissive license |
| [ArduinoJson](https://github.com/bblanchon/ArduinoJson) | JSON | MIT |

The web installer page uses [ESP Web Tools](https://github.com/esphome/esp-web-tools)
(Apache-2.0), loaded from its public CDN.

The full license texts are available at the linked project pages. For components under the
LGPL or GPL, you have the rights those licenses give, including the right to obtain their
source code from the linked projects.
