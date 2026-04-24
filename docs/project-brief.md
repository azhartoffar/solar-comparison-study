# Project Brief — Solar Panel Comparative Performance Study

## Objective

Determine which of two solar panel types performs better under real-world conditions in Cape Town, South Africa, using an instrumented test rig that captures panel electrical output and pump mechanical output simultaneously.

The primary comparison metric is **water flow rate** (L/min), which integrates all downstream losses and represents real useful work done. Secondary metrics are panel voltage, current, and power.

---

## Background and Motivation

Solar panel specifications are stated under Standard Test Conditions (STC: 1000 W/m², 25°C cell temperature, AM1.5 spectrum). Real-world performance deviates from STC due to operating temperature, actual irradiance spectrum, dust, and partial shading. Two panels with different Wp ratings, or even the same Wp rating from different manufacturers, can perform very differently in the field.

This project takes a practical engineering approach: instead of measuring irradiance and modelling expected output, it places both panels in identical physical conditions and measures what they actually deliver at the load. The load is a submersible pump whose flow rate is directly observable, reproducible, and independent of electrical instrumentation accuracy.

---

## System Description

### Two Independent Test Rigs (Panel A and Panel B)

Each rig comprises:
- One solar panel
- One Cedar Pumps DC2-36V MPPT controller
- One submersible pump in a closed-loop water circuit
- One BMT G1/2" Hall-effect flow sensor on the pump outlet
- One voltage + current sensor measuring panel output

Both rigs share a single ESP32 controller, RTC, and SD card for synchronised logging.

### ESP32 Central Controller

The ESP32 DevKit V1 acts as I²C master for voltage/current sensors and RTC, reads flow sensor pulse interrupts on two GPIO pins, logs timestamped CSV records to a micro SD card, and serves a live web dashboard over WiFi.

Power for the ESP32 is derived from Panel A via a 60V-rated buck converter — the system is fully standalone with no mains supply required in the field.

### Data Collection

Each CSV row contains:
- ISO 8601 timestamp (from DS3231 RTC)
- Panel A: voltage (V), current (A), power (W)
- Panel B: voltage (V), current (A), power (W)
- System A: flow rate (L/min), cumulative volume (L)
- System B: flow rate (L/min), cumulative volume (L)

Sampling interval: 1 second (target). Data is flushed to SD every N seconds to balance write wear against data loss risk.

---

## Hardware Summary

### Panel A
- Model: enerSol 580
- Pmax: 580 Wp
- Vmp: 43.44 V | Imp: 13.35 A
- Voc: 51.41 V | Isc: 14.19 A

### Panel B
- Model: TBD (to be documented — see Issue #2)

### MPPT Controller (both systems)
- Cedar Pumps DC2-36V
- Input voltage range: 30–48 V
- Input current: 0–17 A
- Rated output: 36 V

### Current Sensing (unresolved — see ADR 001)
- Option 1: INA228 + 50A/75mV external shunt (research-grade)
- Option 2: HSTS016L Hall-effect sensors + voltage dividers (already owned)

### Flow Sensors
- BMT G1/2" Hall-effect type, one per system
- Calibration: pulses-per-litre determined experimentally (Phase 3)

---

## Development Phases

| Phase | Description |
|-------|-------------|
| 1 | Bench prototyping — single sensor working end-to-end |
| 2 | Full sensor integration — all sensors on I²C, dashboard live |
| 3 | Calibration — flow sensor K-factors, sensor offsets |
| 4 | Enclosure build — perfboard, cable management, IP65 |
| 5 | Bench simulation — full system on bench PSU before field |
| 6 | Field deployment — mount panels, connect rigs |
| 7 | Data collection — minimum 2 weeks continuous operation |
| 8 | Analysis — Python/pandas post-processing and write-up |

---

## Constraints

- **Location:** Cape Town, South Africa (33°S latitude, Mediterranean climate)
- **Suppliers:** Micro Robotics, Communica, Mantech, Takealot
- **Budget:** Limited personal funding — cost decisions documented in `project-management/budget.md`
- **Outdoor rating:** All field components must be IP65 or better
- **Electrical:** 14 A @ 51 V DC — all connections must be correctly rated and protected
- **Data integrity:** Research-grade timestamps; SD write strategy must minimise data loss

---

## Success Criteria

1. Minimum 14 days of continuous, uninterrupted data collection
2. Timestamp accuracy ≤ 1 second (DS3231 drift over 2 weeks)
3. Current measurement accuracy ≤ 2% of reading
4. Flow rate accuracy ≤ 5% of reading (post-calibration)
5. No gaps in CSV log exceeding 60 seconds except planned maintenance
6. Written analysis comparing panels with statistical summary
