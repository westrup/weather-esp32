# Weather ESP32

An ESPHome-based weather station for Eko, Sweden.

Started on December 26, 2026, using hardware
received as a Christmas gift from my brother Peter.

## Hardware

- M5Stack AtomS3 Lite (ESP32-S3, 8 MB flash)
- M5Stack ENV III
- SHT30 temperature and humidity sensor
- QMP6988 pressure sensor
- Grove cable

## Development environment

- Ubuntu on ThinkPad X1 Carbon
- ESPHome 2026.12.2
- ESP-IDF 6.1.1

## Current status

- [x] USB programming
- [x] I2C communication
- [x] Temperature measurements
- [x] Humidity measurements
- [x] Atmospheric pressure measurements
- [ ] Wi-Fi
- [ ] OTA firmware updates
- [ ] MQTT
- [ ] Deep sleep
- [ ] Power measurements using Nordic PPK2
- [ ] Outdoor enclosure
- [ ] Range testing at Eko

## First successful measurements

December 26, 2026:

- Temperature: 27.80 C
- Humidity: 66.71 %
- Pressure: 1009.77 hPa

## Long-term goal

A battery-powered weather station at the jetty,
approximately 70 meters from the house at Eko.
