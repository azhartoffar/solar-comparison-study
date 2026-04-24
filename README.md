# Solar Panel Comparative Performance Study

> Quantifying real-world performance differences between two solar panel types under identical operating conditions — using MPPT-driven pump flow rate as the ground-truth output metric.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Project Status](https://img.shields.io/badge/Status-Phase%201%3A%20Bench%20Prototyping-blue)]()
[![Contributors](https://img.shields.io/github/contributors/YOUR_USERNAME/solar-comparison-study)]()
[![Issues](https://img.shields.io/github/issues/YOUR_USERNAME/solar-comparison-study)]()

---

## What This Project Does

Two solar panels of different types are deployed side-by-side under identical operating conditions. Each panel drives an MPPT charge controller that powers a submersible water pump cycling water through a closed-loop container. An ESP32 microcontroller monitors and logs panel output (voltage, current, power) and pump output (water flow rate) at research-grade precision.

**Why flow rate as the primary metric?**
Flow rate is the single integrative measure that captures every downstream loss: panel efficiency under real-world spectrum, MPPT tracking quality, wiring resistance losses, and pump electromechanical efficiency. Rather than comparing manufacturer Wp ratings under STC conditions, this study measures what the panels actually accomplish in the real world.

The system logs timestamped CSV data to a local SD card and serves a live dashboard over WiFi — fully standalone, no cloud dependency.

---

## Current Status

| Phase | Description | Status |
|-------|-------------|--------|
| 1 | Bench prototyping — single sensor working with ESP32 | **Active** |
| 2 | Full sensor integration — all sensors, I²C bus, dashboard | Pending |
| 3 | Calibration — flow sensors, current offsets, voltage dividers | Pending |
| 4 | Enclosure build — perfboard, cable glands, fuses | Pending |
| 5 | Bench simulation — full system off bench PSU | Pending |
| 6 | Field deployment | Pending |
| 7 | Data collection — minimum 2 weeks continuous | Pending |
| 8 | Analysis — Python/pandas post-processing, write-up | Pending |

**Open blockers:**
- [Resolve current sensor architecture decision](docs/decisions/001-current-sensor-choice.md)
- [Document Panel B specifications](docs/hardware-specs.md)

---

## System Architecture

```mermaid
graph TB
    subgraph Gen["Power Generation"]
        PA["Panel A\nenerSol 580 — 580Wp\nVmp 43.44V / Imp 13.35A"]
        PB["Panel B\nTBD — ?Wp"]
    end

    subgraph MPPT["MPPT Controllers"]
        MA["Cedar Pumps DC2-36V\n(System A)"]
        MB["Cedar Pumps DC2-36V\n(System B)"]
    end

    subgraph Pumps["Closed-Loop Pump Rigs"]
        PUA["Pump A"] --> FSA["Flow Sensor A\nBMT G1/2"] --> CA["Container A"] --> PUA
        PUB["Pump B"] --> FSB["Flow Sensor B\nBMT G1/2"] --> CB["Container B"] --> PUB
    end

    subgraph Sense["Sensing Layer"]
        SA["V+I Sensor A\n(panel output only)"]
        SB["V+I Sensor B\n(panel output only)"]
    end

    subgraph Controller["ESP32 Central Controller"]
        ESP["ESP32 DevKit V1\nI2C Master / SPI"]
        RTC["DS3231 RTC\nI2C: 0x68"]
        SD["Micro SD Card\nSPI"]
    end

    subgraph Out["Outputs"]
        CSV["Timestamped CSV Log\n(SD card)"]
        DASH["Live Dashboard\n(WiFi — browser)"]
    end

    PA -->|"43V panel output"| SA
    PA --> MA
    PB --> SB
    PB --> MB
    MA --> PUA
    MB --> PUB
    SA -->|"I2C"| ESP
    SB -->|"I2C"| ESP
    FSA -->|"pulse interrupt"| ESP
    FSB -->|"pulse interrupt"| ESP
    RTC -->|"I2C"| ESP
    ESP --> SD --> CSV
    ESP -->|"WiFi"| DASH
    PA --> BUCK["60V Buck Converter"] -->|"5V rail"| ESP
```

---

## Repository Structure

```
solar-comparison-study/
├── docs/                    # All project documentation
│   └── decisions/           # Architecture Decision Records (ADRs)
├── firmware/                # ESP32 source code
├── dashboard/               # Web UI source (served from SPIFFS)
├── analysis/                # Python data analysis pipeline
├── hardware/                # Schematics, enclosure photos
├── data/                    # Raw CSV logs (gitignored)
└── project-management/      # Roadmap, risks, budget, lab notebook
```

---

## Quickstart

### Contributors (Firmware / Software)

```bash
git clone https://github.com/YOUR_USERNAME/solar-comparison-study.git
cd solar-comparison-study
git checkout develop       # all work branches off develop, not main
```

See [firmware/README.md](firmware/README.md) for build/flash instructions and [analysis/README.md](analysis/README.md) for Python environment setup.

### Hardware Collaborators

1. Read [docs/project-brief.md](docs/project-brief.md) for full project context
2. Review [docs/hardware-specs.md](docs/hardware-specs.md) and [docs/bom.md](docs/bom.md)
3. Weigh in on the open hardware decision: [docs/decisions/001-current-sensor-choice.md](docs/decisions/001-current-sensor-choice.md)
4. Follow [docs/onboarding.md](docs/onboarding.md) for first steps

### Reviewers / Replicators

1. Read this README and [docs/experimental-design.md](docs/experimental-design.md)
2. Check [docs/safety.md](docs/safety.md) before handling hardware
3. Open an issue tagged `question` if anything is unclear

---

## Documentation Index

| Document | Description |
|----------|-------------|
| [Project Brief](docs/project-brief.md) | Full background, objectives, and scope |
| [Hardware Specs](docs/hardware-specs.md) | Component ratings, datasheets, links |
| [Bill of Materials](docs/bom.md) | Component list, costs (ZAR), owned/needed |
| [Wiring Diagram](docs/wiring-diagram.md) | Mermaid system and I²C bus diagrams |
| [Experimental Design](docs/experimental-design.md) | Methodology, controls, validity threats |
| [Safety Guide](docs/safety.md) | DC solar safety and handling procedures |
| [Onboarding Guide](docs/onboarding.md) | New collaborator quickstart |
| [ADR 001: Current Sensor Choice](docs/decisions/001-current-sensor-choice.md) | Open architecture decision |
| [Roadmap](project-management/roadmap.md) | Phase-by-phase timeline |
| [Risk Register](project-management/risks.md) | Risks with likelihood, impact, mitigations |

---

## How to Get Involved

This project welcomes contributors with interests in **embedded systems, electronics, renewable energy, data analysis, or technical writing**. Hardware access is not required for many contributions.

- Browse [`good-first-issue`](https://github.com/YOUR_USERNAME/solar-comparison-study/issues?q=label%3Agood-first-issue) — many are documentation and research tasks
- Weigh in on the [current sensor decision](docs/decisions/001-current-sensor-choice.md) — electronics expertise welcome
- Review wiring diagrams and flag safety concerns
- Help with Python analysis pipeline (Phase 8)
- Improve documentation for clarity or completeness

Read [CONTRIBUTING.md](CONTRIBUTING.md) before your first PR.

---

## Maintainer

**[YOUR NAME]** · Cape Town, South Africa
[your.email@example.com](mailto:your.email@example.com)
GitHub: [@YOUR_USERNAME](https://github.com/YOUR_USERNAME)

---

## License

[MIT](LICENSE) — see LICENSE file for details.
