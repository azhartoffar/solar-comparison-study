# Hardware Specifications

Full specifications and references for all components in the solar comparison study.

---

## Solar Panels

### Panel A — enerSol 580

| Parameter | Value |
|-----------|-------|
| Model | enerSol 580 |
| Peak Power (Pmax) | 580 Wp |
| Voltage at Pmax (Vmp) | 43.44 V |
| Current at Pmax (Imp) | 13.35 A |
| Open Circuit Voltage (Voc) | 51.41 V |
| Short Circuit Current (Isc) | 14.19 A |
| Module Efficiency | TBD |
| Cell Type | TBD |
| Dimensions | TBD |
| Weight | TBD |
| Frame | TBD |
| Connector | TBD (MC4 assumed) |

**Datasheet:** [link TBD]

### Panel B — TBD

*Specifications to be completed once Panel B is sourced. See Issue #2.*

| Parameter | Value |
|-----------|-------|
| Model | TBD |
| Peak Power (Pmax) | TBD |
| Voltage at Pmax (Vmp) | TBD |
| Current at Pmax (Imp) | TBD |
| Open Circuit Voltage (Voc) | TBD |
| Short Circuit Current (Isc) | TBD |

---

## MPPT Controller — Cedar Pumps DC2-36V

Both systems use the same MPPT controller model.

| Parameter | Value |
|-----------|-------|
| Model | Cedar Pumps DC2-36V |
| Rated Output Voltage | 36 V |
| Input Voltage Range | 30–48 V |
| Input Current (max) | 17 A |
| Output Type | DC variable voltage to pump |
| MPPT Algorithm | Perturb & Observe (assumed) |
| Protection | Overcurrent, reverse polarity (verify with datasheet) |
| Enclosure | TBD |

**Notes:**
- Panel A Vmp (43.44 V) falls within the 30–48 V input range — compatible
- Panel A Voc (51.41 V) exceeds the 48 V upper input limit — panels must be covered before connecting or disconnecting to avoid overvoltage transients at open circuit
- Panel A Isc (14.19 A) is below the 17 A input current maximum — within spec

**Datasheet:** [link TBD]

---

## Microcontroller — ESP32 DevKit V1

| Parameter | Value |
|-----------|-------|
| Model | ESP32 DevKit V1 (38-pin) |
| SoC | Espressif ESP32-D0WDQ6 |
| CPU | Dual-core Xtensa LX6, 240 MHz |
| Flash | 4 MB |
| RAM | 520 KB SRAM |
| WiFi | 802.11 b/g/n 2.4 GHz |
| Bluetooth | BT 4.2 + BLE |
| GPIO | 34 usable |
| ADC | 12-bit, up to 18 channels (note: ADC2 unavailable with WiFi active) |
| I²C | Hardware I²C on GPIO 21 (SDA), GPIO 22 (SCL) |
| SPI | Hardware SPI on GPIO 18 (SCK), 19 (MISO), 23 (MOSI) |
| Operating voltage | 3.3 V (GPIO logic) |
| USB | Micro USB via CP2102 or CH340 bridge |
| Power input | 5 V via Vin or USB |

**Notes:**
- GPIO 34–39 are input-only (no internal pull-up)
- ADC2 pins conflict with WiFi; use ADC1 pins only for analogue measurements
- 3.3 V logic — all sensor interfaces must be 3.3 V compatible or level-shifted

---

## RTC — DS3231

| Parameter | Value |
|-----------|-------|
| Model | DS3231 (module with CR2032 holder) |
| Interface | I²C |
| I²C Address | 0x68 (fixed) |
| Accuracy | ±2 ppm (±1 min/year typ.) |
| Operating voltage | 2.3–5.5 V |
| Backup | CR2032 coin cell |
| Additional | Integrated temperature sensor (±3°C) |

---

## Voltage + Current Sensing

### Option 1 — INA228 (Proposed, unresolved)

| Parameter | Value |
|-----------|-------|
| IC | Texas Instruments INA228 |
| Interface | I²C |
| I²C Addresses | 0x40–0x4F (configurable via A0/A1 pins) |
| Bus voltage range | 0–85 V |
| Shunt voltage range | ±163.84 mV (full scale) |
| ADC resolution | 20-bit |
| Current accuracy | 0.1% (with matched external shunt) |
| Onboard shunt | 15 mΩ (typical breakout board) |
| External shunt needed | 50A/75mV (1.5 mΩ) for this application |
| Modification required | Cut onboard shunt trace or desolder SMD resistor |

**Notes for two-sensor use:**
- Sensor A: address 0x40 (A0=GND, A1=GND)
- Sensor B: address 0x41 (A0=VCC, A1=GND)

### Option 2 — HSTS016L (Already owned)

| Parameter | Value |
|-----------|-------|
| Model | HSTS016L |
| Type | Hall-effect current sensor |
| Current range | ±30 A |
| Output | Analogue voltage (ratiometric) |
| Supply voltage | 5 V |
| Output at 0 A | Vcc/2 (2.5 V with 5V supply) |
| Sensitivity | ~66 mV/A (verify with datasheet) |
| Bandwidth | TBD |

**Notes:**
- 5 V output requires voltage divider to 3.3 V for ESP32 ADC input
- ADC1 pins only (ADC2 conflicts with WiFi)
- Two units already owned

**Decision:** See [docs/decisions/001-current-sensor-choice.md](decisions/001-current-sensor-choice.md)

---

## Flow Sensors — BMT G1/2"

| Parameter | Value |
|-----------|-------|
| Model | BMT G1/2" Hall-effect flow sensor |
| Thread | G1/2" (BSP) |
| Flow range | 1–30 L/min (verify with datasheet) |
| Output | Pulse (open collector or push-pull) |
| Supply voltage | 5–24 V DC |
| Signal voltage | 5 V (requires voltage divider or level shift to 3.3 V) |
| K-factor | Approx. 450 pulses/litre (must be calibrated per unit) |
| Operating temperature | 0–80°C |

**Notes:**
- K-factor varies between units — calibrate each sensor individually in Phase 3
- Pull-up resistor required on signal line (3.3 kΩ to 3.3 V suggested)
- Connect to interrupt-capable GPIO pins for accurate pulse counting

---

## Micro SD Breakout Board

| Parameter | Value |
|-----------|-------|
| Interface | SPI |
| Voltage | 3.3 V (level shifting included on most breakout boards) |
| Card format | Micro SD / SDHC |
| Max card size | 32 GB (FAT32) |
| Recommended card | Class 10, ≤ 16 GB, known-good brand |

**Notes:**
- Use a dedicated CS (chip select) GPIO pin
- Format card as FAT32 before use
- Avoid SDXC cards (exFAT) — Arduino SD library requires FAT32

---

## Buck Converter (Panel A → ESP32 Power)

| Parameter | Required | Suggested Model |
|-----------|----------|-----------------|
| Input voltage | Up to 51.41 V (Panel A Voc) | LM2596HV or XL4015 |
| Input voltage rating | ≥ 60 V | Both rated 60 V |
| Output voltage | 5 V (adjustable) | Adjustable |
| Output current | ≥ 500 mA (ESP32 peak) | 2–3 A rated |
| Efficiency | > 85% preferred | TBD |

---

## Enclosure

| Parameter | Value |
|-----------|-------|
| Model | IP65 enclosure (90×115×55 mm) — owned |
| Rating | IP65 — dust-tight, water jet resistant |
| Material | ABS plastic |
| Cable entry | Via cable glands (4–6 required) |
| Mounting | External DIN or direct screw |

---

## Fuses and Protection

| Location | Rating | Type |
|----------|--------|------|
| Panel A positive lead | 20 A | DC-rated blade or ANL fuse |
| Panel B positive lead | 20 A | DC-rated blade or ANL fuse |
| MPPT A output lead | 15 A | DC-rated |
| MPPT B output lead | 15 A | DC-rated |

All fuses must be DC-rated. AC fuses are not suitable for DC circuits due to arc characteristics.

---

## Wire Sizing

| Circuit | Current | Recommended wire | Notes |
|---------|---------|-----------------|-------|
| Panel → MPPT | Up to 14.19 A | 2.5 mm² minimum | Per Isc of enerSol 580 |
| MPPT → Pump | Per pump rating | 2.5 mm² minimum | |
| Sensor signals | < 100 mA | 0.5 mm² / 24 AWG | |
| ESP32 power | < 1 A | 0.75 mm² | |
