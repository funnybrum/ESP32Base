# esp32-base

Arduino-ESP32 3.x port of [esp8266-base](https://github.com/funnybrum/esp8266-base)
for ESP32-C3, ESP32-C6, and ESP32-S3.

Include `esp32-base.h` for `Logger`, `SettingsBase`, `WiFiManager`,
`WebServerBase`, `SystemCheck`, and `InfluxDBCollector`. Call `begin()` in setup
and `loop()` from the application loop, as with the ESP8266 library. Initialize
settings before Wi-Fi, then call `wifi.connect()` when setup is complete.

## Porting an ESP8266 caller

- Use `WiFiManager.h` for the base library's Wi-Fi manager. Arduino-ESP32
  provides `WiFi.h` and owns the `WebServer` class name. Name the application's
  `WebServerBase` subclass something like `PowerMonitorWebServer`.
- `SettingsBase<EEPROMSettings>` keeps the ESP8266 checksum and EEPROM data
  layout for persistent settings.
- `InfluxDBCollector` uses `beforePush()` and `afterPush()`. The optional
  `InfluxDBClient.h` query helper requires ArduinoJson 6.

## HTTP endpoints

`WebServerBase` provides `/logs`, `/reboot`, and Arduino's OTA updater at
`/update`. Applications add their own routes through `registerHandlers()`.
Wi-Fi falls back to a configuration AP at `192.168.0.1` when the configured
network is unavailable.

Set `device` to the device's HTTP address without a trailing slash. Use the
application `firmware.bin` for that board.

```sh
device=http://DEVICE_IP
curl -H "Origin: $device" -F 'image=@firmware.bin' "$device/update"
```
