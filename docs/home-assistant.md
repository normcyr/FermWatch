# Home Assistant integration

See the [MQTT and HTTP reference](reference.md) for message formats and configuration, or return to the [README](../README.md).

Home Assistant stays the source of truth: it already holds the data of your Tilt, RAPT Pill or any other sensor (as entities), and an automation pushes that data to the display over MQTT. The ESP8266 only displays what it receives, so nothing sensor-specific is needed in the firmware. Any Home Assistant entity can be sent, whatever integration provides it.

```
Sensor (Tilt, RAPT, ...) → Home Assistant entities → automation → MQTT → ESP8266 display
```

The firmware expects one retained JSON message per sensor, always in °C and SG (see [Sensor messages](reference.md#sensor-messages)). To show another sensor, copy the automation and change the topic, the name and the entities. Use one topic per sensor, otherwise a sensor overwrites the retained message of another.

### 24 h trend sensor

The trend is computed in Home Assistant, not on the ESP, with the **Statistics** helper.

**Using the UI (recommended):** go to **Settings → Devices & services → Helpers → Create helper → Statistics**, then set:

- **Entity**: `sensor.tilt_yellow_specific_gravity`
- **Statistic characteristic**: `Change` (`change`)
- **Max age**: 24 hours
- **Maximum number of stored samples**: 500
- **Precision**: 3 or 4

Name it `Tilt Yellow SG trend 24h`. The entity id is then `sensor.tilt_yellow_sg_trend_24h`, as used in the automation below.

**Using YAML (equivalent):** add to `configuration.yaml`, then restart Home Assistant or reload the entities:

```yaml
sensor:
  - platform: statistics
    name: Tilt Yellow SG trend 24h
    unique_id: tilt_yellow_sg_trend_24h
    entity_id: sensor.tilt_yellow_specific_gravity
    state_characteristic: change
    max_age:
      hours: 24
    sampling_size: 500
    precision: 4
```

`change` is the difference between the newest and the oldest value of the last 24 h, so the trend is only complete after 24 h of data. Check the exact entity id that Home Assistant created.

### Blueprint (recommended)

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fnormcyr%2FFermWatch%2Fblob%2Fmain%2Fhomeassistant%2Fblueprints%2Ffermwatch_sensor.yaml)

[homeassistant/blueprints/fermwatch_sensor.yaml](../homeassistant/blueprints/fermwatch_sensor.yaml) replaces both automations below. Import it, then go to **Settings → Automations & scenes → Create automation → FermWatch** once per sensor and fill in:

- the sensor name shown on the display and a unique MQTT topic (such as `fermwatch/tilt_yellow`);
- the gravity entity, and optionally the temperature and the 24 h trend entities (select at most one each);
- whether to remove the sensor from the display when its gravity entity stays `unavailable` or `unknown`, or stops reporting while keeping its last value (dead battery), and after how long.

It publishes the same retained JSON message as the manual automation and only includes the fields you selected. It requires Home Assistant 2024.10 or later.

### Manual automation

If you prefer not to use the blueprint, adapt the names and entities:

```yaml
alias: Send fermentation data to the ESP8266 display
description: ''
triggers:
  - trigger: state
    entity_id:
      - sensor.tilt_yellow_temperature
      - sensor.tilt_yellow_specific_gravity
      - sensor.tilt_yellow_sg_trend_24h
conditions: []
actions:
  - action: mqtt.publish
    data:
      topic: fermwatch/tilt_yellow
      retain: true
      payload: >-
        {"sensor": "Tilt Yellow",
         "temperature": "{{ states('sensor.tilt_yellow_temperature') }}",
         "sg": "{{ states('sensor.tilt_yellow_specific_gravity') }}",
         "trend": "{{ states('sensor.tilt_yellow_sg_trend_24h') }}"}
mode: queued
```

Notes:

- **Trigger on the sensors themselves** so the display updates when a value changes.
- **`retain: true`** lets the display recover its sensors after a restart.
- **`mode: queued`** keeps messages from being lost when several entities change at almost the same time.
- If the entity does not provide a value (for example no trend yet), you can omit that field: every field except `sensor` is optional.

### Stop displaying a silent sensor

If a sensor stops reporting (dead battery, out of range), Home Assistant can clear it from the display after a while by sending an empty message. The blueprint does this when enabled. Without it, this second automation does that when the gravity entity has not changed for 1 hour (note that `unavailable` also counts as a change, so adjust `for` to taste):

```yaml
alias: Clear Tilt Yellow from the ESP8266 display
description: ''
triggers:
  - trigger: state
    entity_id: sensor.tilt_yellow_specific_gravity
    to:
      - unavailable
      - unknown
    for: "01:00:00"
  - trigger: template
    value_template: >-
      {{ (now() - states.sensor.tilt_yellow_specific_gravity.last_reported).total_seconds() > 3600 }}
conditions: []
actions:
  - action: mqtt.publish
    data:
      topic: fermwatch/tilt_yellow
      retain: true
      payload: ""
mode: single
```

The next normal message brings the sensor back. The device-side `expireMinutes` setting does the same without Home Assistant, but only works while the device is running.

To check the result, use **Settings → Devices & services → MQTT → Configure → Listen to a topic** on `fermwatch/#`, or `mosquitto_sub -h "$MQTT_HOST" -u "$MQTT_USER" -P "$MQTT_PASS" -t 'fermwatch/#' -v`. The sensor then appears in the **Sensors** section of the device's web page.
