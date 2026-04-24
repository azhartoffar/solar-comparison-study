# Hardware

Physical build assets for the solar panel comparative performance study.

---

## Directory Structure

```
hardware/
├── schematics/     ← Circuit schematics (KiCad or hand-drawn, exported as PDF/PNG)
└── photos/         ← Build and installation photos
```

---

## Schematics

Schematics will be added as the build progresses. Format: KiCad project files (.kicad_sch) with exported PDF and PNG for easy viewing on GitHub.

If KiCad is not available, hand-drawn schematics scanned or photographed at ≥ 300 DPI are acceptable for early phases.

For software-rendered wiring diagrams, see [docs/wiring-diagram.md](../docs/wiring-diagram.md).

**Planned schematics:**
- `schematics/esp32-sensor-board.kicad_sch` — main controller board with I²C sensors, SD, and power
- `schematics/voltage-divider.kicad_sch` — voltage measurement dividers (if HSTS016L path chosen)
- `schematics/power-supply.kicad_sch` — buck converter and fuse arrangement

---

## Photos

Document the build at each phase. File naming convention:

```
YYYY-MM-DD_phase-N_description.jpg
```

Examples:
```
2026-05-01_phase-1_breadboard-prototype.jpg
2026-06-01_phase-4_enclosure-wiring.jpg
2026-06-15_phase-6_field-installation.jpg
```

**Guidelines:**
- Minimum resolution: 1920 × 1080 px
- Include at least one full-context shot (whole setup) and one close-up per phase
- Label key components in photos where clarity aids understanding
- Ensure no personal information is visible in backgrounds

---

## Enclosure Plan

Main enclosure: IP65, 90×115×55 mm (owned).

Internal layout (planned):
- ESP32 DevKit V1 (mounted on perfboard)
- Micro SD breakout
- DS3231 RTC
- Buck converter (Panel A → 5V rail)
- INA228 breakout × 2 (or HSTS016L signal conditioning board)
- Terminal blocks for external connections
- Fuse holders (×4) — may require second small enclosure if space is tight

All external connections via IP65-rated cable glands.
