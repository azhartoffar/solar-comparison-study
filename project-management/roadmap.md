# Roadmap

Phase-by-phase timeline. Dates are estimates and will be updated as the project progresses.

---

## Phase Overview

```
Phase 1 ─── Bench prototype
Phase 2 ─── Full sensor integration
Phase 3 ─── Calibration
Phase 4 ─── Enclosure build
Phase 5 ─── Bench simulation
Phase 6 ─── Field deployment
Phase 7 ─── Data collection (2+ weeks)
Phase 8 ─── Analysis and write-up
```

---

## Detailed Phase Breakdown

### Phase 1 — Bench Prototyping
**Goal:** Single sensor chain working end-to-end on a breadboard.
**Status:** Active
**Target start:** 2026-04-24
**Target complete:** TBD

Deliverables:
- [ ] ADR 001 resolved (current sensor choice)
- [ ] ESP32 purchased and on hand
- [ ] Buck converter purchased and tested
- [ ] Single voltage + current sensor reading on serial monitor with correct values
- [ ] Single DS3231 timestamp working
- [ ] firmware/src/main.cpp with basic sensor read loop committed

Milestone: `phase-1-complete` on GitHub

---

### Phase 2 — Full Sensor Integration
**Goal:** All four sensors active, SD logging working, dashboard live on WiFi.
**Status:** Pending
**Target start:** After Phase 1 complete
**Target complete:** TBD

Deliverables:
- [ ] Both V+I sensors reading on I²C bus
- [ ] Both flow sensors counting pulses on GPIO interrupts
- [ ] DS3231 providing timestamps
- [ ] CSV rows writing to SD card correctly
- [ ] Basic dashboard served over WiFi showing live values
- [ ] No I²C address conflicts confirmed

Milestone: `phase-2-complete`

---

### Phase 3 — Calibration
**Goal:** Accurate, quantified sensor offsets and scale factors for all channels.
**Status:** Pending
**Target start:** After Phase 2 complete
**Target complete:** TBD

Deliverables:
- [ ] Flow sensor A: pulses-per-litre (K-factor) determined by volumetric test
- [ ] Flow sensor B: pulses-per-litre determined
- [ ] Current sensor offsets determined at 0 A (if HSTS016L path)
- [ ] Voltage divider ratios verified with calibrated multimeter
- [ ] Calibration constants committed to firmware config
- [ ] Calibration procedure documented in lab notebook

Milestone: `phase-3-complete`

---

### Phase 4 — Enclosure Build
**Goal:** All components mounted on perfboard in IP65 enclosure, ready for outdoor use.
**Status:** Pending
**Target start:** After Phase 3 complete
**Target complete:** TBD

Deliverables:
- [ ] Perfboard layout designed and documented
- [ ] All components soldered to perfboard
- [ ] Cable glands installed and sealed
- [ ] All connections terminated at terminal blocks
- [ ] Enclosure lid closes with weatherproof seal
- [ ] IP65 integrity verified (no gaps)
- [ ] Enclosure photo documentation in hardware/photos/

Milestone: `phase-4-complete`

---

### Phase 5 — Bench Simulation
**Goal:** Full system operating correctly powered from bench PSU before field exposure.
**Status:** Pending
**Target start:** After Phase 4 complete
**Target complete:** TBD

Deliverables:
- [ ] Full system runs for 48 hours on bench PSU without failure
- [ ] SD card log verified: no gaps, correct timestamps, correct values
- [ ] Dashboard accessible over WiFi continuously
- [ ] Both pump circuits flowing correctly
- [ ] Brownout / restart recovery tested (what happens if panel goes dark then returns?)

Milestone: `phase-5-complete`

---

### Phase 6 — Field Deployment
**Goal:** System mounted at field location, both panels connected, continuous logging underway.
**Status:** Pending
**Target start:** After Phase 5 complete
**Target complete:** TBD

Deliverables:
- [ ] Panel mounting locations assessed (shading, tilt, azimuth documented)
- [ ] Panels mounted at equal tilt and azimuth
- [ ] All wiring terminated in field (per docs/safety.md)
- [ ] System powered from Panel A, logging confirmed
- [ ] Dashboard accessible from field WiFi network
- [ ] Initial field data spot-checked for plausibility

Milestone: `phase-6-complete`

---

### Phase 7 — Data Collection
**Goal:** Minimum 14 days (target 21–30 days) of continuous, uninterrupted logged data.
**Status:** Pending
**Target start:** After Phase 6 complete
**Target complete:** TBD (weather and availability dependent)

Deliverables:
- [ ] ≥ 14 days of continuous CSV data with no gaps > 60 s
- [ ] Lab notebook entries for each day noting any anomalies
- [ ] Data backed up from SD card to secondary storage

Milestone: `phase-7-complete`

---

### Phase 8 — Analysis and Write-Up
**Goal:** Quantitative comparison of Panel A vs Panel B with statistical conclusions.
**Status:** Pending
**Target start:** After Phase 7 complete
**Target complete:** TBD

Deliverables:
- [ ] All analysis notebooks running end-to-end
- [ ] Statistical test result (t-test or Wilcoxon) documented
- [ ] Publication-ready figures in analysis/output/figures/
- [ ] Summary report written
- [ ] CHANGELOG updated with v1.0.0 entry

Milestone: `phase-8-complete` / `v1.0.0` tag

---

## Current Blockers

| Blocker | Blocking | Issue |
|---------|---------|-------|
| ADR 001 unresolved | Phase 1 hardware purchases | #1 |
| Panel B unspecified | Phase 1 planning, BOM completion | #2 |
