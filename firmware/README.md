# Firmware

ESP32 firmware for the solar panel comparative performance study. Not yet written — this file describes the planned architecture.

---

## Planned Tech Stack

| Tool | Choice | Reason |
|------|--------|--------|
| Build system | PlatformIO (VS Code extension) | Dependency management, multi-env support, better than Arduino IDE for a project of this complexity |
| Framework | Arduino (ESP32 Arduino core) | Wide library ecosystem; familiar to most embedded contributors |
| Language | C++ (Arduino style) | Standard for ESP32 development |

---

## Planned Libraries

| Library | Purpose |
|---------|---------|
| `Wire.h` | I²C communication (built-in) |
| `SPI.h` | SPI for SD card (built-in) |
| `SD.h` or `SdFat` | SD card file I/O |
| `INA228` (TI or community) | INA228 power monitor driver — if ADR 001 chooses Option A |
| `RTClib` (Adafruit) | DS3231 RTC driver |
| `ESPAsyncWebServer` | Non-blocking web server for dashboard |
| `ArduinoJson` | JSON serialisation for dashboard API |
| `WiFi.h` | ESP32 WiFi (built-in) |
| `SPIFFS` or `LittleFS` | Serve dashboard HTML/JS from flash |

---

## Planned Firmware Modules

```
firmware/
├── platformio.ini          ← PlatformIO project config
├── src/
│   ├── main.cpp            ← Entry point, task setup
│   ├── sensors/
│   │   ├── ina228.cpp/h    ← INA228 driver (or adc_current.cpp/h)
│   │   ├── flow.cpp/h      ← Flow sensor pulse counting
│   │   └── rtc.cpp/h       ← DS3231 timestamp
│   ├── logging/
│   │   └── sd_logger.cpp/h ← CSV write, flush strategy
│   ├── dashboard/
│   │   └── web_server.cpp/h← ESPAsyncWebServer + JSON API
│   └── config.h            ← Pin assignments, I2C addresses, intervals
├── data/                   ← SPIFFS data: HTML, CSS, JS for dashboard
└── test/                   ← Unit tests (PlatformIO Unity)
```

---

## Build Instructions

*To be written once firmware development begins in Phase 1.*

1. Install [PlatformIO](https://platformio.org/) (VS Code extension recommended)
2. Clone the repository and open the `firmware/` directory as a PlatformIO project
3. Copy `config.example.h` to `config.h` and fill in WiFi credentials
4. Connect ESP32 via USB
5. Run `pio run --target upload`
6. Monitor serial output: `pio device monitor --baud 115200`

---

## WiFi Credentials

**Do not commit WiFi credentials to the repository.**

Store them in `firmware/src/secrets.h` (gitignored). A template `secrets.example.h` will be provided.

---

## Phase 1 Goal

A single INA228 (or HSTS016L) sensor reading voltage and current, logged to serial, timestamp from DS3231. No SD, no dashboard — just prove the sensor chain works end to end.
