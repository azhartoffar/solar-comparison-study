# Bill of Materials

All costs in South African Rand (ZAR). Prices as of April 2026 from Cape Town suppliers.

---

## Already Owned — Micro Robotics Invoice 55578999

Total paid: **R1 437.50**

| # | Component | Qty | Unit cost | Total | Role in project | Notes |
|---|-----------|-----|-----------|-------|-----------------|-------|
| 1 | Arduino Uno R3 | 1 | — | — | Not used | Replaced by ESP32; keep for other projects |
| 2 | LCD 16×2 I²C display | 1 | — | — | Optional | Local readout on enclosure lid — Phase 4 decision |
| 3 | Micro SD breakout board | 1 | — | — | Data logging | SPI interface |
| 4 | Momentary switches 25-pack | 1 | — | — | Enclosure buttons | e.g. log-now, WiFi toggle |
| 5 | HSTS016L 30A current sensor | 2 | — | — | Panel I sensing | Hall-effect; used if ADR 001 selects Option 2 |
| 6 | DS3231 RTC module | 1 | — | — | Timestamps | I²C 0x68; CR2032 backup |
| 7 | Half-size breadboard 400-pin | 1 | — | — | Prototyping | Phase 1–2 |
| 8 | Jumper wire set | 1 | — | — | Prototyping | Phase 1–2 |
| 9 | 12V 2A AC adapter | 1 | — | — | Bench testing only | Not used in field |
| 10 | IP65 enclosure 90×115×55 mm | 1 | — | — | Main enclosure | Field deployment |
| 11 | ESP-01 WiFi module | 1 | — | — | Not used | ESP32 has WiFi built in |
| 12 | 4-channel level converter | 1 | — | — | Possibly used | 5V→3.3V for sensors if needed |
| 13 | BMT G1/2" flow sensor | 2 | — | — | Flow measurement | One per pump circuit |
| 14 | CR2032 battery | 1 | — | — | RTC backup | |

*Individual line-item prices not itemised — total invoice R1 437.50.*

---

## To Purchase — Shared Components (Both Options)

| Component | Qty | Est. unit (ZAR) | Est. total | Supplier | Notes |
|-----------|-----|-----------------|------------|----------|-------|
| ESP32 DevKit V1 | 1 | R120–150 | ~R140 | Micro Robotics / Communica | 38-pin preferred |
| LM2596HV or XL4015 buck converter | 1 | R45–80 | ~R60 | Micro Robotics / Takealot | Must be rated ≥ 60V input |
| DC blade fuse holder + 20A fuses | 4 sets | R25 | ~R100 | Communica / Mantech | DC-rated |
| Cable glands M16 (or suitable) | 5 | R12 | ~R60 | Hardware store / Mantech | IP65-rated |
| Terminal blocks (screw type) | 1 pack | R30 | ~R30 | Communica | For perfboard |
| 2.5 mm² wire (red + black, 3m each) | 1 | R40 | ~R40 | Hardware / Communica | Panel and pump wiring |
| Perfboard 10×10 cm | 2 | R20 | ~R40 | Micro Robotics | Main PCB and sensor boards |

**Shared subtotal: ~R470**

---

## Option A — INA228 + External Shunts (Research-Grade)

| Component | Qty | Est. unit (ZAR) | Est. total | Supplier | Notes |
|-----------|-----|-----------------|------------|----------|-------|
| INA228 breakout board | 2 | R180 | R360 | Micro Robotics (Adafruit #5832 or clone) | Requires trace modification |
| 50A/75mV shunt resistor | 2 | R80 | R160 | Communica / Mantech | External; replaces onboard shunt |
| Thin wire for shunt connections | 1 | R20 | R20 | Hardware | Short Kelvin connections |

**Option A additional spend: ~R540**
**Option A total new spend: ~R1 010**

**Pros:** 20-bit ADC, 0.1% accuracy, I²C (no ADC pin used), wide bus voltage range (0–85 V)
**Cons:** Requires hardware modification to breakout board (trace cut / desolder), higher cost

---

## Option B — HSTS016L + Voltage Dividers (Already Owned Sensors)

| Component | Qty | Est. unit (ZAR) | Est. total | Supplier | Notes |
|-----------|-----|-----------------|------------|----------|-------|
| Resistors for voltage dividers (set) | 1 | R15 | R15 | Micro Robotics | 10kΩ + 20kΩ per channel |
| Voltage reference / buffer op-amp (optional) | 1 | R25 | R25 | Communica | Improves ADC stability |
| Resistors for signal pull-ups | 1 | R10 | R10 | Micro Robotics | 3.3kΩ for flow sensors |

**Option B additional spend: ~R50**
**Option B total new spend: ~R520**

**Pros:** Sensors already owned, very low cost, no modification required
**Cons:** Lower precision (12-bit ADC, analogue noise), requires ADC1 pins (ADC2 conflicts with WiFi), offset calibration needed, 5V output requires voltage divider

---

## Voltage Measurement (Both Options)

Both sensing options require voltage measurement. Approach: resistive voltage divider on each panel output.

| Component | Qty | Est. cost | Notes |
|-----------|-----|-----------|-------|
| 100kΩ + 10kΩ resistors | 4 | R10 | Scales 0–55V to 0–5V; then further divide to 3.3V, or use 180kΩ + 33kΩ for direct 3.3V scaling |

---

## Budget Summary

| Category | Cost (ZAR) |
|----------|-----------|
| Already spent (Invoice 55578999) | R1 437.50 |
| Shared new components | ~R470 |
| **Option A path total new spend** | **~R1 010** |
| **Option B path total new spend** | **~R520** |
| **Option A grand total** | **~R2 448** |
| **Option B grand total** | **~R1 958** |

*All estimates. Update with actual receipts in [project-management/budget.md](../project-management/budget.md).*

---

## Decision Gate

Component purchasing for sensing is blocked pending resolution of [ADR 001](decisions/001-current-sensor-choice.md). Shared components (ESP32, buck converter, fuses, cable glands) can be purchased immediately.
