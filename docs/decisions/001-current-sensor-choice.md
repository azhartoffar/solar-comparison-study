# ADR 001 — Current Sensor Choice: INA228 vs HSTS016L

**Date:** 2026-04-24
**Status:** Proposed
**Deciders:** [maintainer name — TBD, open for collaborator input]

---

## Context

The study requires measuring the output current of two solar panels simultaneously. Panel A (enerSol 580) has Isc = 14.19 A and Voc = 51.41 V. Panel B specs are TBD but expected to be similar.

Two sensor architectures are available:

1. **INA228 + external 50A/75mV shunt** — a 20-bit I²C power monitor IC with high accuracy, but the commonly available breakout boards include a fixed onboard shunt that must be modified (trace cut or desoldering) to accommodate the higher current range needed here.

2. **HSTS016L Hall-effect sensors** — 30A-rated hall-effect current sensors already owned, requiring only a voltage divider to interface to the 3.3V ESP32 ADC.

This decision is blocking hardware purchases and Phase 1 firmware development.

---

## Decision

*Not yet made — this ADR is open for discussion. See Open Questions below.*

---

## Rationale

*(To be completed once decision is made.)*

---

## Consequences

*(To be completed once decision is made.)*

---

## Alternatives Considered

### Option A — INA228 + External 50A/75mV Shunt

**Description:**
The Texas Instruments INA228 is a 20-bit I²C power monitor supporting bus voltages up to 85 V. Standard breakout boards (e.g., Adafruit #5832) include a 15 mΩ onboard shunt rated for ~4 A. For this application, the onboard shunt must be bypassed and replaced with an external 50A/75mV shunt (1.5 mΩ). This requires cutting a PCB trace on the breakout board or desoldering the SMD resistor and bridging the pads.

Two INA228 units would be used with different I²C addresses (0x40 and 0x41), sharing the existing I²C bus.

**Pros:**
- 20-bit ADC resolution — significantly higher precision than ESP32's 12-bit ADC
- I²C interface — does not consume ADC pins (ADC2 is unavailable with WiFi active)
- Integrated voltage, current, and power registers — no software multiplication needed
- Wide bus voltage range (0–85 V) — handles Voc safely without additional divider
- Factory-calibrated — reduced offset and gain error vs analogue path
- Clean, simple firmware interface (single I²C read per measurement)

**Cons:**
- Requires hardware modification to breakout board (trace cut or SMD desoldering) — risk of damaging the board
- Higher cost: ~R360 for two boards + ~R160 for two external shunts = ~R520 before shared components
- Kelvin connections to external shunt require care to avoid contact resistance errors
- Boards from some suppliers may not be genuine; quality may vary

**Estimated additional spend:** ~R540
**Risk:** Medium — breakout modification is delicate but straightforward with correct tools

---

### Option B — HSTS016L Hall-Effect Sensors + Voltage Dividers

**Description:**
Two HSTS016L 30A Hall-effect current sensors are already owned. These output an analogue voltage proportional to current (ratiometric, Vcc/2 at 0 A, ±66 mV/A typ.). With a 5 V supply the output sits at 2.5 V at zero current, requiring a voltage divider to bring it to the ESP32's 3.3 V ADC input range.

Voltage measurement would use separate resistive voltage dividers on each panel output, also connected to ADC1 pins.

**Pros:**
- Sensors already owned — near-zero additional cost (~R50 for resistors)
- No hardware modification required
- Galvanic isolation (Hall-effect) — tolerates ground potential differences
- Simple to wire: analogue output direct to ADC via divider

**Cons:**
- ESP32 ADC is 12-bit with notoriously poor linearity (known non-linearity esp. above 3.0 V)
- ADC2 pins cannot be used with WiFi active — limits available ADC channels; must use ADC1 only
- Lower accuracy than INA228 (estimated 2–5% vs 0.1%)
- Requires individual offset and gain calibration per sensor
- Separate voltage divider circuit needed for bus voltage measurement
- Four ADC channels consumed (2× current + 2× voltage)
- Analogue signal susceptible to interference in a mixed-signal enclosure
- Sensitivity ~66 mV/A: at 14 A full scale, full-scale output range is only ~924 mV above centre — reduces effective ADC resolution further

**Estimated additional spend:** ~R50
**Risk:** Low hardware risk; higher measurement uncertainty

---

## Open Questions

Before this ADR can be accepted, the following must be resolved:

- [ ] **Is the required accuracy achievable with the HSTS016L path?** The study needs to distinguish differences between panels that may be small (e.g., 3–5%). At 12-bit ADC with ~2–5% nonlinearity, can we reliably detect this? Or is INA228-grade accuracy required?
- [ ] **Can the breakout board modification be done reliably?** Does the maintainer or a collaborator have SMD rework capability? Has anyone done this modification with the Adafruit INA228 board specifically?
- [ ] **Is the INA228 available from local South African suppliers?** Importing from Adafruit adds cost and lead time. Check Micro Robotics stock.
- [ ] **Will 4 ADC1 channels be available with the HSTS016L path?** Verify the ESP32 pin map against other peripherals (SD card CS, flow sensor pulses) to confirm no conflict.

---

## References

- [INA228 Datasheet — Texas Instruments](https://www.ti.com/product/INA228)
- [Adafruit INA228 Breakout (#5832)](https://www.adafruit.com/product/5832)
- [HSTS016L Datasheet — TBD, check supplier]
- [ESP32 ADC known issues — Espressif documentation]
- Related issue: #1 (Resolve current sensor architecture decision)
