# Smart Thermostat

A DIY, local-only thermostat built with [ESPHome](https://esphome.io) to replace a mechanical one. No vendor cloud.

## Hardware

- Seeed XIAO ESP32-C3
- BMP280 temperature sensor (I2C)
- 16x2 I2C LCD
- Push buttons
- 3D-printed case (designed in FreeCAD)

## Setup

1. Install ESPHome: `pip install esphome`
2. Create `secrets.yaml` next to the config (do not commit it):

   ```yaml
   wifi_ssid: "your-ssid"
   wifi_password: "your-password"
   ```

3. Flash over USB, replacing the file name with your config:

   ```sh
   esphome run smart_thermostat.yaml
   ```

## Home Assistant

Optional. The device is added through the ESPHome integration.

## Safety

The existing thermostat wiring carries **230 V AC**. Never connect it directly to the ESP32. Use a suitably rated, isolated interface, and switch off the mains before touching the wiring.