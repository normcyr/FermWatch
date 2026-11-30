# MQTT and HTTP reference

See the [Home Assistant guide](home-assistant.md) for the blueprint and automation examples, or return to the [README](../README.md).

## MQTT

### Sensor messages

Publish one JSON message per sensor on `fermwatch/<anything>` (the device subscribes to `fermwatch/+`; the topic base is configurable). The sensor is identified by the `sensor` field of the payload, not by the topic, so use any topic name that is unique per sensor, such as `fermwatch/tilt_yellow`.

```json
{"sensor": "Tilt Yellow", "temperature": 20.4, "sg": 1.012, "trend": -0.004}
```

| Field | Meaning |
| ----- | ------- |
| `sensor` (or `name`) | required; sensor name shown on the display (max 23 characters), matched case-insensitively |
| `sg` (or `SG`) | specific gravity |
| `temperature` (or `temp`) | °C |
| `trend` | gravity change over 24 h, shown as `/d` |

- Always send °C and SG, whatever the display units.
- Every value field is optional. A message only updates the fields it contains, and pages for missing values are skipped.
- Values can be numbers or numeric strings. `unknown` / `unavailable` are ignored, so the last valid value stays.
- Publish with the **retain** flag so the display recovers its sensors after a restart.
- Up to 16 sensors. When the table is full, the sensor with the oldest message is replaced.
- Sensors that send nothing for `staleMinutes` (default 30) are shown with a `!` prefix. After `expireMinutes` (default 24 h) they are removed from the rotation.

### Device topics

| Topic | Direction | Payload |
| ----- | --------- | ------- |
| `fermwatch/<deviceName>/config/set` | HA → ESP | partial JSON configuration |
| `fermwatch/<deviceName>/config` | ESP → HA | current configuration (retained, no passwords) |
| `fermwatch/<deviceName>/status` | ESP → HA | `online` / `offline` (last will, retained) |

### Testing with mosquitto_pub

Keep the credentials in environment variables so they do not end up in files or shell history:

```bash
export MQTT_HOST=homeassistant.local
export MQTT_USER=your_user
export MQTT_PASS='your_password'
alias pub='mosquitto_pub -h "$MQTT_HOST" -u "$MQTT_USER" -P "$MQTT_PASS"'
```

Send test sensors (retained):

```bash
pub -r -t fermwatch/tilt_yellow -m '{"sensor":"Tilt Yellow","temperature":20.4,"sg":1.012,"trend":-0.004}'
pub -r -t fermwatch/rapt_blue -m '{"sensor":"RAPT","temperature":18.9,"sg":1.048,"trend":-0.002}'
```

To remove a sensor from the rotation, publish an **empty retained message** on its topic: `pub -r -n -t fermwatch/rapt_blue`. The display drops it immediately, and the broker forgets the retained message so it does not come back after a restart. (The topic's last segment is matched against the one the sensor used, or its name.) Silent sensors are also dropped automatically after `expireMinutes`.

Watch what the device publishes:

```bash
mosquitto_sub -h "$MQTT_HOST" -u "$MQTT_USER" -P "$MQTT_PASS" -t 'fermwatch/#' -v
```

### Changing the configuration over MQTT

Publish a partial JSON on `fermwatch/<deviceName>/config/set` (default name: `fermwatch`). Only the keys you send change; the result is saved and echoed on `.../config`.

```bash
pub -t fermwatch/fermwatch/config/set -m '{"pageSeconds":8}'
pub -t fermwatch/fermwatch/config/set -m '{"showTrend":false}'
pub -t fermwatch/fermwatch/config/set -m '{"tempUnit":"F","gravUnit":"P"}'
pub -t fermwatch/fermwatch/config/set -m '{"staleMinutes":60,"expireMinutes":2880}'
pub -t fermwatch/fermwatch/config/set -m '{"brightness":8,"scrollMs":50}'
```

| Key | Type | Range / values | Default |
| ----- | ------ | ---------------- | --------- |
| `topicBase` | string | the device subscribes to `<topicBase>/+` | `fermwatch` |
| `displayOn` | bool | `true` / `false` (matrix shut down, data still received) | `true` |
| `showName` | bool | `true` / `false` | `true` |
| `showSg`, `showTemp`, `showTrend` | bool | `true` / `false` | `true` |
| `tempUnit` | string | `C`, `F`, `K`, `R` | `C` |
| `gravUnit` | string | `SG`, `P` | `SG` |
| `pageSeconds` | int | 1-60 | 5 |
| `scrollMs` | int | 10-100 (ms per pixel) | 35 |
| `brightness` | int | 0-15 | 3 |
| `staleMinutes` | int | 1-1440 (`!` prefix) | 30 |
| `expireMinutes` | int | 1-10080 (sensor removed from rotation) | 1440 |
| `mqttHost`, `mqttPort`, `mqttUser`, `mqttPass` | string / int | broker settings | empty / 1883 |
| `ssid`, `password`, `deviceName` | string | changing any of these restarts the device | `fermwatch` |

`webPassword` is accepted only by the HTTP configuration endpoint, is never returned, and is not configurable over MQTT. The first time it is set, the device restarts so it can leave setup AP mode.

## HTTP API

| Method | Path | Description |
| -------- | ------ | ------------- |
| GET | `/` | configuration page |
| GET | `/api/config` | configuration (without passwords) |
| POST | `/api/config` | partial JSON, same keys as above; accepts `webPassword` (8-64 characters) to set/change the Web password; returns `{"ok":true,"restart":false}` |
| GET | `/api/state` | all sensors with values and age, MQTT state, IP, RSSI, firmware version |
| POST | `/update` | multipart upload (field `firmware`) of a `firmware.bin`; flashes it and restarts. Refused until a Web password is set |

```bash
curl --digest -u admin http://fermwatch.local/api/state
curl --digest -u admin -X POST http://fermwatch.local/api/config -H 'Content-Type: application/json' -d '{"pageSeconds":8}'
curl --digest -u admin -F firmware=@.pio/build/esp8266/firmware.bin http://fermwatch.local/update
```

These commands prompt for the Web password.
