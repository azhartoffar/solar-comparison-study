# Analysis

Python data analysis pipeline for the solar panel comparative performance study. Not yet written — this file describes the planned workflow.

---

## Environment Setup

```bash
cd analysis
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Python 3.10+ recommended.

---

## Planned Workflow

Data collected in Phase 7 will be processed in Phase 8 using the following pipeline:

### 1. Ingest and Clean (`notebooks/01_ingest.ipynb`)
- Load all CSV files from `data/`
- Parse ISO 8601 timestamps
- Detect and flag gaps, sensor dropouts, and out-of-range values
- Export cleaned parquet file

### 2. Calibration Application (`notebooks/02_calibrate.ipynb`)
- Apply per-sensor calibration factors (K-factors from Phase 3)
- Apply current sensor offset corrections
- Validate calibrated values against known bench measurements

### 3. Feature Engineering (`notebooks/03_features.ipynb`)
- Compute power (W = V × I) per panel
- Compute flow rate (L/min) from pulse count and calibrated K-factor
- Compute cumulative energy (Wh) and volume (L) per day
- Compute efficiency ratio: L/kWh for each system

### 4. Comparison Analysis (`notebooks/04_compare.ipynb`)
- Daily energy totals: paired comparison (Panel A vs B)
- Daily flow totals: primary comparison metric
- Statistical test: paired t-test or Wilcoxon signed-rank on daily flow
- Performance ratio over time: detect trends, degradation, anomalies

### 5. Visualisation (`notebooks/05_plots.ipynb`)
- Time-series: power and flow rate over full run
- Daily box plots: Panel A vs B
- Scatter: panel power vs flow rate (efficiency curve)
- Summary statistics table for write-up

---

## CSV Format

Data logged by the ESP32 firmware will use the following column schema:

```
timestamp,panel_a_v,panel_a_i,panel_a_w,panel_b_v,panel_b_i,panel_b_w,flow_a_lpm,flow_a_vol_l,flow_b_lpm,flow_b_vol_l
2026-07-01T08:00:00,43.12,12.87,554.8,42.90,13.10,562.0,4.21,0.07,4.35,0.07
```

---

## Output

The analysis produces:
- `analysis/output/summary_stats.csv` — daily totals and performance ratios
- `analysis/output/figures/` — publication-ready PNG plots
- `analysis/output/report.md` — auto-generated summary with embedded figures
