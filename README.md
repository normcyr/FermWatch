# FermWatch

Fermentation display (ESP8266 + MAX7219 8×32): specific gravity, temperature and 24 h gravity trend for up to 16 sensors (Tilt, RAPT Pill, ...), received over MQTT from Home Assistant as one JSON message per sensor, with a built-in web page for configuration.

Source code: <https://github.com/normcyr/FermWatch>

Inspired by [ESP_DispSpotTrack](https://github.com/normcyr/ESP_DispSpotTrack) (same hardware) and [ESPTimeCast](https://github.com/mfactory-osaka/ESPTimeCast).

## How it works

Sensor (Tilt, RAPT, ...) → Home Assistant entities → automation → MQTT → FermWatch display

Home Assistant is the source of truth: an automation sends one retained JSON message per sensor. FermWatch displays the received values; it does not connect directly to the sensors or calculate the 24 h trend.

The display cycles through all sensors. For each sensor it shows one page per enabled value, in a narrow 3×5 font so the values fit in 32 columns:

| Page | Example |
| ------ | --------- |
| Sensor name: full-height standard font if it fits in 32 px, otherwise narrow font and scrolling | `RAPT`, `TILT YELLOW` |
| Specific gravity (or Plato) | `SG 1.012`, `3.1°P` |
| Temperature (°C, °F, K or °R) | `T 20.4°C`, `T 68.7°F`, `T 293.6K`, `T 528.4°R` |
| 24 h gravity trend (per day) | `-0.0042/d`, `-1.0°P/d` |

| Sensor name | Specific gravity | Temperature |
| --- | --- | --- |
| ![FermWatch displaying a sensor name](images/pic_title.jpg) | ![FermWatch displaying specific gravity](images/pic_sg.jpg) | ![FermWatch displaying temperature](images/pic_temp.jpg) |

## Hardware

- ESP8266 Wemos D1 Mini
- MAX7219 8×32 LED matrix (4× 8×8, FC16), 5 V USB power

```
GPIO14 (D5) → CLK
GPIO13 (D7) → CS
GPIO15 (D8) → DIN
GND → GND, 5V → VCC
```

**Enclosure:** like [ESPTimeCast](https://github.com/mfactory-osaka/ESPTimeCast), you can 3D print a case that holds the ESP8266 and the LED matrix together, to get a compact desktop display. Check the ESPTimeCast repository for printable case designs that fit this same hardware.

## Build and flash

Requires [PlatformIO](https://platformio.org/).

```bash
make build      # compile
make upload     # flash over USB (close the serial monitor first)
make monitor    # serial monitor, 115200 baud
make test       # unit tests of the display/MQTT logic, run on the computer
```

If the upload fails with a connection error, retry once. If the serial port is busy, stop any running monitor. Once a Web password is set, later updates can be done over Wi-Fi (see **Web interface**).

GitHub Actions checks formatting, runs the unit tests and builds the firmware on every push and pull request.

## First setup

1. Power the device. It first scrolls `FermWatch v<version>` once. Until a Web password is set, it opens the open `FermWatch-Setup` access point and shows `AP 192.168.4.1`; provision it only where nearby access is controlled.
2. Join that network from a phone or another computer and open `http://192.168.4.1`.
3. Under **Advanced settings**, set a Web password (8-64 characters), enter the Wi-Fi SSID/password and MQTT broker (host, port, user, password), then **Save**. The device restarts and joins your network.
4. Open `http://<device IP>` (or `http://fermwatch.local`). When prompted, use username `admin` and the Web password. The IP is printed on the serial monitor. A DHCP reservation in your router keeps it stable.
5. Choose the values to display, page duration, scroll speed and brightness, then **Save**. Sensors appear automatically when their first MQTT message arrives.
6. Follow the [Home Assistant guide](docs/home-assistant.md#blueprint-recommended) to publish sensor data with the recommended blueprint.

If the Wi-Fi is unavailable for more than 20 s, the access point comes back so the device stays reachable. Existing devices without a Web password also start in setup AP mode after upgrading; set the password once to resume normal Wi-Fi operation.

## Web interface

- **Sensors**: the list of sensors seen so far, with their last values and age. There is nothing to select: sensors identify themselves in their MQTT message.
- **Information to display**: sensor name, SG, temperature, 24 h trend (applies to all sensors).
- **Units**: temperature in °C, °F, K or °R; gravity in SG or °P (Plato). This only affects the display and the preview: MQTT data is always °C and SG.
- **Display on**: switch the LED matrix on or off (saved, so it stays off after a restart).
- **Page duration**, **scroll speed** (used if a text is wider than the display) and **brightness**.
- **Display preview**: cycles through the live pages of all sensors, or sample values when none was received.
- **Advanced settings**: sensor topic base, stale/removal timeouts, MQTT broker, Wi-Fi, device name.
- **Firmware update**: upload a `firmware.bin` (from `make build` or a GitHub release) to flash over Wi-Fi. The device restarts when done. Configuration is kept.
- The Web interface uses HTTP Digest authentication (`admin` plus the Web password). Passwords are never returned by the API or published over MQTT.
- Password fields left empty keep the stored value.
- The device serves plain HTTP, not HTTPS. Use it only on a trusted local network and do not expose it directly to the Internet; HTTP traffic, including configuration values, is not encrypted.

<img src="images/screenshot_webpage.png" alt="FermWatch web configuration page" width="528">

## Documentation

- [Home Assistant integration](docs/home-assistant.md): set up the recommended blueprint, the 24 h trend helper, or manual automations.
- [MQTT and HTTP reference](docs/reference.md): message formats, topics, configuration options, and API endpoints.

## Troubleshooting

| Symptom | Check |
| --------- | ------- |
| Display shows `AP 192.168.4.1` | No Wi-Fi configured or connection failed; configure it through the access point |
| Display shows `--` | No sensor message received yet, or all of them removed after `expireMinutes` |
| A sensor does not appear | Payload must be JSON with a `sensor` name and at least one of `sg`, `temperature`, `trend`; check the topic matches `<topicBase>/+` (one level) |
| Value prefixed with `!` | Sensor silent for longer than `staleMinutes` |
| Badge says "MQTT disconnected" | Broker host/credentials; serial log `[MQTT] failed rc=-2` (unreachable) or `rc=5` (refused) |
| `homeassistant.local` not found by the ESP | Use the broker's IP address instead of an mDNS name |
| Wi-Fi never connects | The ESP8266 only supports 2.4 GHz |
| Upload fails | Close the serial monitor, replug the board, retry |

See [.github/copilot-instructions.md](.github/copilot-instructions.md) for the architecture and code guidelines.

## Roadmap

Planned, in this order:

1. **ESP32 support**: same MQTT-based behavior as the ESP8266, one PlatformIO environment per board (classic 30-pin and C3), built in CI.
2. **MQTT Discovery**: the device announces itself to Home Assistant, with its status and display settings as entities.

Bluetooth (BLE) reception is out of scope: it would bypass Home Assistant, which is the source of truth here, so it belongs in a separate project.

## License

[MIT](LICENSE)
