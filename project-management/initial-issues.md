# Initial GitHub Issues

Draft issues to create on GitHub once the repository is pushed. Create these in order — the first three are blockers.

Use the labels defined below. Create the labels on GitHub before creating issues (Labels page in repo Settings → Issues).

---

## Label Definitions to Create First

| Label | Colour | Description |
|-------|--------|-------------|
| `hardware` | #e4b429 | Physical components, wiring, enclosure |
| `firmware` | #0075ca | ESP32 firmware |
| `docs` | #0e8a16 | Documentation |
| `analysis` | #5319e7 | Python data analysis |
| `good-first-issue` | #7057ff | Good for new contributors |
| `blocked` | #d93f0b | Waiting on something else |
| `priority-high` | #b60205 | Needs to be resolved before other work can proceed |
| `question` | #d876e3 | Open question needing discussion |
| `phase-1` | #c5def5 | Phase 1: Bench prototyping |
| `phase-2` | #bfd4f2 | Phase 2: Full sensor integration |
| `phase-3` | #b3d7ff | Phase 3: Calibration |
| `phase-4` | #a8d0ff | Phase 4: Enclosure build |
| `phase-5` | #99c9ff | Phase 5: Bench simulation |
| `phase-6` | #85bdff | Phase 6: Field deployment |
| `phase-7` | #6eb0ff | Phase 7: Data collection |
| `phase-8` | #52a3ff | Phase 8: Analysis |
| `experiment` | #f9d0c4 | Test run or calibration session |
| `adr` | #fef2c0 | Architecture Decision Record |

---

## Issues

---

### Issue 1 — Resolve current sensor architecture decision

**Title:** Resolve current sensor architecture decision
**Labels:** `hardware`, `adr`, `priority-high`, `blocked`, `phase-1`
**Milestone:** Phase 1

**Body:**

ADR 001 documents two options for measuring panel output current:

- **Option A:** INA228 + external 50A/75mV shunt — research-grade I²C sensor requiring breakout board modification (~R540 additional)
- **Option B:** HSTS016L Hall-effect sensors + voltage dividers — already owned, lower cost (~R50 additional), lower precision

This is a blocker for:
- [ ] Purchasing sensing components
- [ ] Writing firmware sensor drivers
- [ ] Finalising wiring diagram

**To resolve this issue:**
1. Read [docs/decisions/001-current-sensor-choice.md](docs/decisions/001-current-sensor-choice.md)
2. Answer the open questions in the ADR (esp: required accuracy, board modification feasibility, local availability)
3. Open a PR updating ADR 001 status to `Accepted` with the chosen option

---

### Issue 2 — Document Panel B specifications

**Title:** Document Panel B specifications
**Labels:** `hardware`, `docs`, `priority-high`, `phase-1`
**Milestone:** Phase 1

**Body:**

Panel B has not yet been specified or purchased. The project cannot be fully designed without knowing Panel B's Voc (to confirm MPPT input compatibility) and Imp (to confirm sensor current range).

**Tasks:**
- [ ] Identify the Panel B model
- [ ] Verify Voc is within Cedar DC2-36V input range (30–48 V)
- [ ] Verify Imp is within sensor range (< 17 A)
- [ ] Update [docs/hardware-specs.md](docs/hardware-specs.md) with full Panel B specs
- [ ] Update [docs/bom.md](docs/bom.md) with Panel B cost
- [ ] Update wiring diagram if Panel B dimensions require enclosure changes

---

### Issue 3 — Source remaining components and update budget

**Title:** Source remaining components and update budget
**Labels:** `hardware`, `priority-high`, `phase-1`
**Milestone:** Phase 1

**Body:**

Once ADR 001 is resolved, the following shared components can be purchased immediately (not blocked by sensing choice):

- [ ] ESP32 DevKit V1 × 1 (~R140, Micro Robotics)
- [ ] 60V-rated buck converter × 1 (~R60)
- [ ] DC fuse holders + 20A fuses × 4 sets (~R100, Communica/Mantech)
- [ ] IP65 cable glands × 5 (~R60)
- [ ] Screw terminal blocks (~R30)
- [ ] 2.5 mm² wire, red/black (~R40)
- [ ] Perfboard × 2 (~R40)

After resolving ADR 001, purchase either:
- INA228 × 2 + 50A shunts × 2 (Option A), OR
- Resistors for voltage dividers (Option B)

Update [project-management/budget.md](project-management/budget.md) with actual receipts after each purchase.

---

### Issue 4 — Set up PlatformIO project structure for firmware

**Title:** Set up PlatformIO project structure for firmware
**Labels:** `firmware`, `phase-1`
**Milestone:** Phase 1

**Body:**

Create the `firmware/` PlatformIO project with:
- [ ] `platformio.ini` targeting ESP32 DevKit V1
- [ ] `src/main.cpp` with empty setup()/loop()
- [ ] `src/config.h` with GPIO pin assignments and I²C address constants
- [ ] `secrets.example.h` template for WiFi credentials
- [ ] `.gitignore` entries for `.pio/` (already in root .gitignore — verify)

See [firmware/README.md](firmware/README.md) for planned structure.

---

### Issue 5 — Implement DS3231 RTC timestamp read

**Title:** Implement DS3231 RTC timestamp read
**Labels:** `firmware`, `good-first-issue`, `phase-1`
**Milestone:** Phase 1

**Body:**

Add DS3231 RTC support to the firmware:
- [ ] Add RTClib dependency to platformio.ini
- [ ] Implement rtc.cpp/h module with `getTimestamp()` returning ISO 8601 string
- [ ] Test on bench: serial output of timestamp at 1 Hz
- [ ] Handle RTC not found (I²C error) gracefully

This is a good first issue — isolated module, no hardware dependencies beyond the DS3231 breakout already owned.

---

### Issue 6 — Implement SD card CSV logging

**Title:** Implement SD card CSV logging
**Labels:** `firmware`, `phase-2`
**Milestone:** Phase 2

**Body:**

Add SD card logging to the firmware:
- [ ] Add SD or SdFat library dependency
- [ ] Implement sd_logger.cpp/h with `logRow(SensorData)` and periodic flush
- [ ] CSV column headers written on first boot / new file
- [ ] File named by date: `YYYYMMDD.csv`
- [ ] Flush strategy: every 10 seconds (configurable in config.h)
- [ ] Log to serial if SD is unavailable (don't crash)
- [ ] Test for data integrity after simulated power cut

---

### Issue 7 — Implement flow sensor pulse counting

**Title:** Implement flow sensor pulse counting with interrupt handler
**Labels:** `firmware`, `phase-1`
**Milestone:** Phase 1

**Body:**

Add flow sensor support:
- [ ] Attach interrupt handlers to GPIO 34 and GPIO 35
- [ ] Count pulses in volatile uint32_t counters (atomic read)
- [ ] Compute flow rate (L/min) from pulse count over sampling interval using K-factor constant
- [ ] Compute cumulative volume (L) since boot
- [ ] Expose getPulseCount(), getFlowRate(), getVolume() from flow.cpp/h
- [ ] Test with bench PSU powering pump — verify plausible flow rates

---

### Issue 8 — Implement INA228 driver (if Option A chosen)

**Title:** Implement INA228 I²C driver for dual-sensor configuration
**Labels:** `firmware`, `hardware`, `phase-1`
**Milestone:** Phase 1
**Blocked by:** Issue 1 (ADR 001 resolution)

**Body:**

If ADR 001 selects the INA228 option:
- [ ] Add INA228 library dependency (TI official or community)
- [ ] Configure sensor A at address 0x40, sensor B at 0x41
- [ ] Implement ina228.cpp/h with `readVoltage()`, `readCurrent()`, `readPower()`
- [ ] Apply calibration register values for external 1.5 mΩ shunt
- [ ] Test on bench: compare readings to calibrated multimeter
- [ ] Handle I²C bus error gracefully

---

### Issue 9 — Implement HSTS016L ADC current sensing (if Option B chosen)

**Title:** Implement HSTS016L current sensing via ESP32 ADC
**Labels:** `firmware`, `hardware`, `phase-1`
**Milestone:** Phase 1
**Blocked by:** Issue 1 (ADR 001 resolution)

**Body:**

If ADR 001 selects the HSTS016L option:
- [ ] Wire voltage dividers for sensor outputs (5V → 3.3V)
- [ ] Wire voltage dividers for panel voltage measurement
- [ ] Implement adc_current.cpp/h using ADC1 channels only
- [ ] Average multiple ADC reads per sample to reduce noise (e.g., 16-sample average)
- [ ] Apply offset and gain calibration constants from config.h
- [ ] Test on bench: compare to calibrated clamp meter

---

### Issue 10 — Build live web dashboard (Phase 2)

**Title:** Build live web dashboard served from ESP32 SPIFFS
**Labels:** `firmware`, `phase-2`
**Milestone:** Phase 2

**Body:**

Implement the dashboard described in [dashboard/README.md](dashboard/README.md):
- [ ] Set up ESPAsyncWebServer serving static files from LittleFS
- [ ] Implement `/api/latest` JSON endpoint
- [ ] Build dashboard HTML with Chart.js showing live V, I, W, and flow rate
- [ ] Test in browser on local WiFi
- [ ] Ensure dashboard failure does not affect SD logging

---

### Issue 11 — Calibrate flow sensors (Phase 3)

**Title:** Calibrate flow sensor K-factors (pulses per litre)
**Labels:** `experiment`, `phase-3`
**Milestone:** Phase 3

**Body:**

Calibrate both BMT G1/2" flow sensors individually:
- [ ] Procedure: collect a known volume of water (e.g., 1 L measured in graduated container) and count pulses
- [ ] Repeat 5× per sensor; average K-factor
- [ ] Document results in lab notebook entry
- [ ] Update K-factor constants in firmware config.h
- [ ] Update hardware-specs.md with measured K-factors

---

### Issue 12 — Verify MPPT controllers at bench before field deployment

**Title:** Bench-test both MPPT controllers at identical inputs
**Labels:** `hardware`, `experiment`, `phase-5`
**Milestone:** Phase 5

**Body:**

Before field deployment, verify both Cedar DC2-36V units are performing identically:
- [ ] Apply identical input voltage (from bench PSU) to both units
- [ ] Connect identical resistive loads to both outputs
- [ ] Measure and compare output voltage and current
- [ ] Confirm MPPT tracking behaviour is similar
- [ ] Document results in lab notebook

---

### Issue 13 — Write Python data ingestion and cleaning notebook

**Title:** Write Phase 8 data ingestion and cleaning notebook
**Labels:** `analysis`, `phase-8`
**Milestone:** Phase 8

**Body:**

Implement `analysis/notebooks/01_ingest.ipynb`:
- [ ] Load all CSV files from data/ directory
- [ ] Parse and validate timestamps
- [ ] Detect gaps, out-of-range values, sensor dropouts
- [ ] Export cleaned DataFrame to parquet
- [ ] Document data quality summary

---

### Issue 14 — Write Python comparative analysis notebook

**Title:** Write Phase 8 comparative analysis and statistical test notebook
**Labels:** `analysis`, `phase-8`
**Milestone:** Phase 8

**Body:**

Implement `analysis/notebooks/04_compare.ipynb`:
- [ ] Compute daily flow totals for Panel A and Panel B
- [ ] Run paired t-test or Wilcoxon signed-rank test
- [ ] Compute effect size and confidence interval
- [ ] Produce summary statistics table
- [ ] Write conclusions section

---

### Issue 15 — Add Panel B when sourced: update all affected docs

**Title:** Update all documentation once Panel B is specified
**Labels:** `docs`, `hardware`, `good-first-issue`
**Blocked by:** Issue 2

**Body:**

Once Panel B is identified and purchased, update:
- [ ] [docs/hardware-specs.md](docs/hardware-specs.md) — full Panel B spec table
- [ ] [docs/bom.md](docs/bom.md) — Panel B row with actual cost
- [ ] [project-management/budget.md](project-management/budget.md) — actual spend
- [ ] [docs/wiring-diagram.md](docs/wiring-diagram.md) — update "TBD" labels
- [ ] [README.md](README.md) — update architecture diagram Panel B node
- [ ] Confirm Panel B Voc is within Cedar DC2-36V input range

This is a good first issue for a new collaborator — documentation only, no code.
