# Experimental Design

## Research Question

*Under identical operating conditions in Cape Town, South Africa, does Panel A (enerSol 580) or Panel B (TBD) deliver greater useful energy output over a representative operating period?*

---

## Why Flow Rate is the Primary Metric

Standard electrical metrics (V, I, W) measure what a panel *produces*. Flow rate measures what the system *accomplishes*. The chain is:

```
Solar irradiance
  → Panel conversion efficiency (affected by temperature, spectrum, soiling)
    → MPPT tracking efficiency (affected by input impedance matching)
      → Pump electromechanical efficiency (affected by DC voltage level)
        → Water flow rate  ← ground truth
```

Because both systems use identical MPPT controllers, identical pump models, and identical hydraulic circuit geometry, any difference in flow rate is attributable to differences in panel output under the prevailing irradiance. This sidesteps the need for pyranometers, temperature correction factors, or explicit efficiency modelling.

Secondary metrics (panel V, I, P) provide diagnostic granularity: they allow us to distinguish between MPPT tracking issues and panel output issues, and to verify that the two MPPT controllers are behaving consistently.

---

## Controls

For the comparison to be valid, the following must be controlled or measured:

| Variable | Control method |
|----------|---------------|
| Solar irradiance | Panels mounted at identical tilt, azimuth, and height; no differential shading |
| Panel temperature | Both panels exposed to the same airflow; no artificial shading or cooling of either |
| Hydraulic circuit | Identical pump models, identical container sizes, identical inlet/outlet geometry |
| MPPT controller | Identical Cedar DC2-36V units for both systems |
| Data timing | Single shared RTC (DS3231) timestamps all measurements simultaneously |
| Wiring resistance | Equal cable lengths and cross-sections for both systems |
| Panel soiling | Both panels cleaned on the same schedule |

---

## Validity Threats and Mitigations

| Threat | Description | Mitigation |
|--------|-------------|------------|
| Differential shading | A shadow falling on one panel but not the other during part of the day | Mount panels in an open, obstruction-free location; inspect shadow pattern at all hours; document any shading events in lab notebook |
| Pump wear differential | One pump degrading faster than the other during the test | Monitor flow rate trends independent of solar input; replace or rotate pumps if deviation detected |
| MPPT misconfiguration | One MPPT controller misconfigured or faulty | Bench-test both controllers at identical input conditions before deployment |
| Sensor calibration drift | K-factors or current offsets drifting over the test period | Perform post-hoc calibration check; record calibration values before and after field run |
| Panel soiling asymmetry | One panel dirtier than the other | Clean both panels on same schedule; record cleaning events |
| WiFi dropout | ESP32 losing WiFi and consuming extra power or resetting | Dashboard is non-critical; log to SD regardless of WiFi state; test brownout behaviour |
| Data loss at SD write | Power interruption during SD write corrupting the file | Write complete CSV rows atomically; flush every N seconds; use known-good SD card |
| Cable resistance mismatch | Unequal wiring resistance causing voltage drop difference | Measure and match cable lengths; measure resistance before deployment |
| Clock drift | RTC drifting over 2-week run | DS3231 spec ±2 ppm ≈ ±2.4 s/2 weeks — acceptable; record start and end clock vs reference |

---

## Synchronisation Requirements

All four channels (Panel A: V, I; Panel B: V, I; Flow A; Flow B) must be sampled synchronously to allow valid per-timestamp comparison. The ESP32 will:

1. Read both INA228s (or ADC channels) in sequence within a single sampling tick
2. Read accumulated pulse counts from both flow sensor interrupt counters
3. Append a single timestamped CSV row containing all six values
4. Reset interval counters for the next tick

Target sample interval: **1 second**. At 1 Hz, 14 days of data = ~1.2 million rows at approximately 120 bytes/row = ~140 MB. A 2 GB SD card is sufficient.

---

## Data Collection Duration

Minimum **14 days** of continuous operation is required because:

1. Cape Town weather includes variable cloud cover — a short run may be unrepresentative
2. Diurnal patterns (morning/afternoon sun angle) must be averaged across many days
3. Any systematic panel soiling effect requires several days to emerge
4. 14 days provides sufficient data for statistical significance tests (paired t-test on daily energy totals)

Preferred: 21–30 days to span a wider range of seasonal irradiance conditions.

---

## Analysis Plan

Post-collection analysis (Phase 8, Python/pandas):

1. **Data cleaning** — identify and flag gaps, sensor dropouts, and anomalous readings
2. **Timestamp alignment** — verify all rows have valid ISO 8601 timestamps
3. **Daily energy totals** — integrate power (W) over time for each panel; compare daily Wh
4. **Daily flow totals** — sum cumulative flow (L) per day for each system; primary comparison
5. **Efficiency ratio** — compute flow rate per watt of panel output for each system
6. **Statistical test** — paired t-test or Wilcoxon signed-rank test on daily flow totals (Panel A vs B)
7. **Visualisation** — time-series plots, scatter (Panel W vs Flow rate), box plots of daily totals
8. **Conclusions** — which panel performed better, by what margin, with what confidence

---

## Assumptions and Limitations

- The pumps are assumed to have identical hydraulic efficiency curves. If one pump is defective, results will be confounded — mitigated by pre-deployment bench testing.
- The study is not double-blind and cannot control for manufacturing variance within a panel model. Results apply to the specific units tested.
- No irradiance sensor (pyranometer) is used. Panel comparisons are therefore relative, not absolute efficiency statements.
- Cape Town results may not generalise to other climates.
