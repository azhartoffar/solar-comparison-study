# Risk Register

Likelihood: Low / Medium / High
Impact: Low / Medium / High / Critical
Priority = Likelihood × Impact

Last reviewed: 2026-04-24

---

## Active Risks

### R01 — Current Sensor Damage from Overvoltage Transient

**Likelihood:** Medium
**Impact:** High
**Priority:** High

**Description:** When panel connections are made or broken under illumination, inductive transients or open-circuit voltage spikes (Panel A Voc = 51.41 V) may exceed the rated input voltage of the INA228 (85 V — some margin) or the HSTS016L supply pin. More critically, if the panel circuit is connected with the MPPT disconnected, the full Voc appears at the sensor terminals.

**Mitigation:**
- Always cover panels before making or breaking connections (see docs/safety.md)
- Verify sensor input voltage ratings before final wiring
- Add transient voltage suppressor (TVS) diode across sensor input if rated margin is < 20%
- Bench test with bench PSU before connecting panel output

**Residual risk:** Low if mitigation followed consistently

---

### R02 — WiFi Dropout Causing ESP32 Reset or Power Drain

**Likelihood:** Medium
**Impact:** Low

**Description:** Persistent WiFi reconnection attempts can increase ESP32 power draw and occasionally trigger watchdog resets on some firmware configurations.

**Mitigation:**
- Implement WiFi reconnect with exponential back-off
- SD logging must be independent of WiFi state — data must log even when WiFi is down
- Set hardware watchdog; test recovery after simulated WiFi dropout
- Dashboard is a convenience feature only — its failure must not affect logging

**Residual risk:** Low

---

### R03 — Asymmetric Shading

**Likelihood:** Medium
**Impact:** High

**Description:** A shadow from a structure, tree, or the other panel falls on one panel but not the other during part of the day, systematically biasing the comparison.

**Mitigation:**
- Survey mounting location at all hours of the day before deployment
- Document shade-free arc for both panel positions
- Note and flag any shading events in lab notebook during data collection
- Post-hoc: identify time periods with implausible power asymmetry and exclude if necessary

**Residual risk:** Medium (cannot fully control environment)

---

### R04 — Pump Failure or Degradation

**Likelihood:** Low
**Impact:** High

**Description:** One pump fails, clogs, or degrades during the 2–4 week field run, invalidating flow rate data for that system.

**Mitigation:**
- Bench-test both pumps before deployment at rated voltage
- Monitor flow rate trends daily; a sudden step-change indicates pump issue
- Keep one spare pump if budget allows
- Water circuit: use clean water; filter inlet to prevent clogging

**Residual risk:** Low-Medium

---

### R05 — SD Card Data Corruption or Failure

**Likelihood:** Low
**Impact:** Critical

**Description:** SD card corruption due to power loss during write, card failure, or filesystem issue results in loss of logged data.

**Mitigation:**
- Write complete CSV rows atomically; never write partial rows
- Flush to card every 5–10 seconds (balance wear vs data loss window)
- Use a quality brand SD card (Samsung, SanDisk); avoid no-brand cards
- Test card integrity before deployment (H2testw or similar)
- Back up SD card data to a second device every few days during collection
- Consider writing to two cards (if second SPI slot available)

**Residual risk:** Low-Medium

---

### R06 — Calibration Drift During Data Collection

**Likelihood:** Low
**Impact:** Medium

**Description:** Flow sensor K-factors or current sensor offsets drift over the test period, introducing systematic error that is not detected until analysis.

**Mitigation:**
- Perform calibration checks before and after field run
- Record calibration constants with timestamps
- Design firmware to apply calibration constants at analysis time (store raw counts/voltages), not in firmware — allows re-calibration post-hoc

**Residual risk:** Low

---

### R07 — Weather Damage to Enclosure or Wiring

**Likelihood:** Low
**Impact:** High

**Description:** Unexpected rain ingress, UV degradation, or wind damage affects the enclosure or exposed wiring during the field run.

**Mitigation:**
- Verify IP65 enclosure seal before deployment
- Use UV-rated conduit or cable trunking for all external cable runs
- Inspect installation after first rain event
- Check cable gland torque after thermal cycling

**Residual risk:** Low

---

### R08 — MPPT Controller Misconfiguration or Fault

**Likelihood:** Low
**Impact:** High

**Description:** One Cedar DC2-36V unit behaves differently from the other (factory misconfiguration, hidden fault, or firmware difference between units), biasing the comparison independently of panel performance.

**Mitigation:**
- Bench-test both MPPT units at identical input voltages and loads before deployment
- Compare output voltage and power delivery under identical conditions
- During field data collection, compare power-in vs flow-rate ratio between systems and flag anomalies

**Residual risk:** Low

---

### R09 — Budget Overrun

**Likelihood:** Medium
**Impact:** Low

**Description:** Component costs exceed projections, requiring compromise on the sensing architecture.

**Mitigation:**
- HSTS016L path is the budget fallback — already owned sensors, ~R520 total new spend
- Track actual vs projected spend in budget.md
- Defer optional components (LCD display, spare pump) if budget is tight

**Residual risk:** Low

---

### R10 — Panel B Not Sourced in Time

**Likelihood:** Medium
**Impact:** Medium

**Description:** Panel B is not yet specified or purchased. Sourcing delays push back Phase 1 start.

**Mitigation:**
- Phase 1 bench prototyping can proceed with Panel A only
- Panel B specification and purchase is tracked as Issue #2 (high priority)
- Identify Panel B type before committing to mounting hardware (panels may have different dimensions)

**Residual risk:** Low-Medium

---

## Risk Summary Table

| ID | Risk | Likelihood | Impact | Priority | Status |
|----|------|-----------|--------|---------|--------|
| R01 | Sensor overvoltage damage | Medium | High | High | Open |
| R02 | WiFi dropout / reset | Medium | Low | Low | Open |
| R03 | Asymmetric shading | Medium | High | High | Open |
| R04 | Pump failure | Low | High | Medium | Open |
| R05 | SD card data loss | Low | Critical | High | Open |
| R06 | Calibration drift | Low | Medium | Low | Open |
| R07 | Weather damage | Low | High | Medium | Open |
| R08 | MPPT misconfiguration | Low | High | Medium | Open |
| R09 | Budget overrun | Medium | Low | Low | Open |
| R10 | Panel B sourcing delay | Medium | Medium | Medium | Open |
