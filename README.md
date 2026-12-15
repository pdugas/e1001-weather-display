# E1001 Weather Display

This is an ESPHome project to turn Seeed Studio's E1001 into a Weather Display managed by Home Assistant.

It includes a GitHub workflow that will automatically build the configuration(s) and then deploys a simple
website via GitHub pages that utilizes [ESP Web Tools](https://esphome.github.io/esp-web-tools/) for users to easily install onto their device.

## Quickstart (Home Assistant)

### 1) Let the device ask Home Assistant for forecasts

Nothing to install in Home Assistant. On each wake the display calls `weather.get_forecasts` itself (daily and hourly),
reads the dawn/dusk times from your sun entity, and formats everything in your local time zone.

It does need permission to perform actions: after the device is added to Home Assistant, open
**Settings → Devices & services → ESPHome → your device → Configure** and enable
**Allow the device to perform Home Assistant actions**. Requires ESPHome 2025.10 or newer.

### 2) Create your ESPHome device YAML

Create (or edit) a file like `/config/esphome/epaper-display-1.yaml`:

```yaml
esphome:
  name: epaper-display-1
  friendly_name: ePaper Display 1
  # Recommended: avoid mDNS name changes across flashes.
  name_add_mac_suffix: false

substitutions:
  # If set (non-empty), this becomes the title. If empty, the display falls back to the weather entity name.
  location_name: "Chez Dugas"

  # Your weather entity (e.g. `weather.nws`, `weather.pirateweather`).
  weather_entity_id: "weather.pirateweather"

  # Optional integrations
  # Set to an entity id to enable, or leave empty to disable.
  allergy_index_entity_id: "sensor.allergy_index_today"
  pollution_level_entity_id: "sensor.u_s_air_pollution_level"

packages:
  # Pick the entrypoint that matches your board:
  # - e1001-weather-display-esp32.yaml
  # - e1001-weather-display-esp32-c3.yaml
  # - e1001-weather-display-esp32-c6.yaml
  # - e1001-weather-display-esp32-s3.yaml
  #
  # Tip: pin to a commit SHA for stability:
  #   e1001: github://pdugas/e1001-weather-display/e1001-weather-display-esp32-s3.yaml@<sha>
  #
  # Local development option (repo checked out under /config/esphome/):
  #   e1001: !include e1001-weather-display/e1001-weather-display-esp32-s3.yaml
  e1001: github://pdugas/e1001-weather-display/e1001-weather-display-esp32-s3.yaml@main

api:
  encryption:
    key: !secret esphome_api_key

ota:
  - platform: esphome
    password: !secret esphome_ota_password

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  ap:
    ssid: "E1001 Fallback Hotspot"
    password: !secret wifi_ap_password

captive_portal:
```

### 3) Flash the firmware

- **ESP Web Tools (browser “web flasher”)** installs the **factory** firmware from GitHub Pages. It’s great for first install, but it does **not** compile your HA ESPHome YAML.
- To run *your* substitutions/entities (and the exact git ref you pinned), install from **Home Assistant → ESPHome Device Builder**:
  - **Install → Plug into this computer** (USB) is the most reliable
  - OTA works too once the node is stable and awake long enough

## Troubleshooting

- **Display says “Daily forecast unavailable”**
  - Enable **Allow the device to perform Home Assistant actions** for the device (Settings → Devices & services → ESPHome → your device → Configure). Without it Home Assistant rejects the forecast request.
  - Check `weather_entity_id` is a real weather entity that supports forecasts (Developer tools → Actions → `weather.get_forecasts`).
  - The device log shows `daily forecast request failed` when the request is refused.
  - `no forecast reply from Home Assistant after 5s` in the log means the request went out but nothing came back; check the weather entity and Home Assistant's own log.
- **No logs / device disappears**
  - Deep sleep run duration can be too short for Wi‑Fi + API + sensor reads. Increase `deep_sleep.run_duration` in your device YAML.
