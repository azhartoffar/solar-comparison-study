# Wiring Diagrams

All diagrams use [Mermaid](https://mermaid.js.org/) and render natively on GitHub.

---

## System Overview

```mermaid
graph TB
    subgraph PanelSide["Solar Input"]
        PA["Panel A\nenerSol 580\nVoc 51.41V / Isc 14.19A"]
        PB["Panel B\nTBD"]
        FPA["Fuse 20A\n(Panel A +ve)"]
        FPB["Fuse 20A\n(Panel B +ve)"]
    end

    subgraph MPPT["MPPT Controllers"]
        MA["Cedar DC2-36V\nSystem A"]
        MB["Cedar DC2-36V\nSystem B"]
        FMA["Fuse 15A\n(MPPT A output)"]
        FMB["Fuse 15A\n(MPPT B output)"]
    end

    subgraph Loops["Closed-Loop Pump Rigs"]
        PUA["Pump A"] -->|"water out"| FSA["Flow Sensor A\nBMT G1/2"] -->|"water"| CA["Container A"] -->|"water in"| PUA
        PUB["Pump B"] -->|"water out"| FSB["Flow Sensor B\nBMT G1/2"] -->|"water"| CB["Container B"] -->|"water in"| PUB
    end

    subgraph Sensing["Voltage + Current Sensing"]
        SA["Sensor A\n(INA228 or HSTS016L)"]
        SB["Sensor B\n(INA228 or HSTS016L)"]
    end

    subgraph Controller["ESP32 Controller Board"]
        BUCK["Buck Converter\n60V-rated → 5V"]
        ESP["ESP32 DevKit V1"]
        RTC["DS3231 RTC"]
        SD["Micro SD"]
    end

    PA -->|"+ve"| FPA --> SA
    SA -->|"panel +"| MA
    PA -->|"+ve tap"| BUCK --> ESP

    PB -->|"+ve"| FPB --> SB
    SB -->|"panel +"| MB

    MA -->|"36V out"| FMA --> PUA
    MB -->|"36V out"| FMB --> PUB

    SA -->|"I2C / analogue"| ESP
    SB -->|"I2C / analogue"| ESP
    FSA -->|"pulse GPIO"| ESP
    FSB -->|"pulse GPIO"| ESP
    RTC -->|"I2C"| ESP
    ESP -->|"SPI"| SD
```

---

## I²C Bus

All I²C devices share the same two-wire bus (SDA: GPIO 21, SCL: GPIO 22). Pull-up resistors (4.7 kΩ to 3.3 V) are required on the bus.

```mermaid
graph LR
    ESP["ESP32\nGPIO 21 SDA\nGPIO 22 SCL"]

    subgraph I2C_Bus["I2C Bus — 3.3V, 4.7kΩ pull-ups"]
        RTC["DS3231 RTC\n0x68 fixed"]
        SA["Sensor A\nINA228 @ 0x40\nor ADC pin"]
        SB["Sensor B\nINA228 @ 0x41\nor ADC pin"]
    end

    ESP --- I2C_Bus
```

**Address map (INA228 option):**

| Device | I²C Address | A0 | A1 |
|--------|-------------|-----|-----|
| DS3231 RTC | 0x68 | fixed | fixed |
| INA228 — System A | 0x40 | GND | GND |
| INA228 — System B | 0x41 | VS | GND |

*If HSTS016L option is chosen, sensors connect to analogue GPIO pins (ADC1 only), not I²C.*

---

## SPI Bus (Micro SD)

```mermaid
graph LR
    ESP["ESP32"]
    SD["Micro SD\nBreakout"]

    ESP -->|"GPIO 18 — SCK"| SD
    ESP -->|"GPIO 19 — MISO"| SD
    ESP -->|"GPIO 23 — MOSI"| SD
    ESP -->|"GPIO 5  — CS"| SD
    ESP -->|"3.3V"| SD
    ESP -->|"GND"| SD
```

---

## Flow Sensor Connections

Flow sensors output a 5 V pulse train. A voltage divider (or level shifter) brings this to 3.3 V for the ESP32 GPIO.

```mermaid
graph LR
    FS["BMT Flow Sensor\n5V pulse output"]
    DIV["Voltage Divider\n10kΩ / 20kΩ\n→ 3.3V"]
    GPIO["ESP32\nInterrupt GPIO\n(ADC1-capable)"]

    FS -->|"5V pulse"| DIV --> GPIO
    FS --->|"GND"| GPIO
```

**Suggested GPIO assignments:**

| Signal | GPIO | Notes |
|--------|------|-------|
| Flow Sensor A pulse | GPIO 34 | Input-only; interrupt-capable |
| Flow Sensor B pulse | GPIO 35 | Input-only; interrupt-capable |
| SD CS | GPIO 5 | |
| SDA (I²C) | GPIO 21 | Hardware I²C |
| SCL (I²C) | GPIO 22 | Hardware I²C |
| SPI SCK | GPIO 18 | Hardware SPI |
| SPI MISO | GPIO 19 | Hardware SPI |
| SPI MOSI | GPIO 23 | Hardware SPI |
| HSTS016L out A (if used) | GPIO 32 | ADC1 CH4 |
| HSTS016L out B (if used) | GPIO 33 | ADC1 CH5 |
| Voltage divider A (if used) | GPIO 34 | ADC1 CH6 |
| Voltage divider B (if used) | GPIO 35 | ADC1 CH7 |

---

## Power Supply Chain

```mermaid
graph LR
    PA["Panel A\n~43V at load"] -->|"positive rail"| BUCK["LM2596HV / XL4015\n60V-rated buck\nOut: 5V"]
    BUCK -->|"5V"| ESP["ESP32 Vin pin\n(internal 3.3V reg)"]
    ESP -->|"3.3V rail"| SENSORS["I2C sensors\nSD card\nRTC"]
```

**Note:** Set buck converter output to exactly 5.0 V before connecting ESP32. Verify with multimeter.

---

## Enclosure Cable Gland Plan

| Gland | Cable entry |
|-------|------------|
| Gland 1 | Panel A input (2-wire: +/−) |
| Gland 2 | Panel B input (2-wire: +/−) |
| Gland 3 | MPPT A output to Pump A (2-wire) |
| Gland 4 | MPPT B output to Pump B (2-wire) |
| Gland 5 | Flow sensor A signal + power (3-wire) |
| Gland 6 | Flow sensor B signal + power (3-wire) |
