# Onboarding Guide

Welcome to the Solar Panel Comparative Performance Study. This guide helps a new collaborator get oriented quickly, regardless of their background.

---

## Step 1 — Understand the Project (20 minutes)

Start with these two documents:

1. **[README.md](../README.md)** — project pitch, current status, architecture diagram
2. **[docs/project-brief.md](project-brief.md)** — full context: what we're measuring, why, and how

Then review the open decision that is currently blocking hardware purchases:
- **[docs/decisions/001-current-sensor-choice.md](decisions/001-current-sensor-choice.md)**

---

## Step 2 — Clone and Set Up (5 minutes)

```bash
git clone https://github.com/YOUR_USERNAME/solar-comparison-study.git
cd solar-comparison-study
git checkout develop
```

There is no build step at this stage — Phase 1 firmware development has not yet begun. Once firmware development starts, see [firmware/README.md](../firmware/README.md) for PlatformIO setup.

For the Python analysis pipeline (Phase 8):

```bash
cd analysis
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

---

## Step 3 — Orient Yourself to the Directory Structure

```
solar-comparison-study/
├── README.md                    ← Start here
├── docs/                        ← All documentation
│   ├── project-brief.md         ← Full project context
│   ├── hardware-specs.md        ← Component specs
│   ├── bom.md                   ← Bill of materials + costs
│   ├── wiring-diagram.md        ← System wiring (Mermaid)
│   ├── experimental-design.md   ← Methodology and validity
│   ├── safety.md                ← Read before touching hardware
│   └── decisions/               ← Architecture Decision Records
├── firmware/                    ← ESP32 source (Phase 1 onwards)
├── dashboard/                   ← Web UI (Phase 2 onwards)
├── analysis/                    ← Python data pipeline (Phase 8)
├── hardware/                    ← Schematics, photos
├── data/                        ← CSV logs (gitignored — not committed)
└── project-management/
    ├── roadmap.md               ← Phase timeline
    ├── risks.md                 ← Risk register
    ├── budget.md                ← Cost tracker
    └── lab-notebook.md          ← Experiment journal
```

---

## Step 4 — Find Your Entry Point

### I'm interested in firmware / embedded systems
- Read [firmware/README.md](../firmware/README.md) for the planned tech stack
- Review the I²C and SPI sections in [docs/wiring-diagram.md](wiring-diagram.md)
- Check [docs/hardware-specs.md](hardware-specs.md) for sensor details
- The first firmware issue to pick up will be tagged `firmware` + `phase-1` on GitHub

### I'm interested in hardware / electronics
- Read [docs/hardware-specs.md](hardware-specs.md) and [docs/bom.md](bom.md)
- Review the open ADR: [docs/decisions/001-current-sensor-choice.md](decisions/001-current-sensor-choice.md) — your input is valuable
- Review wiring diagrams in [docs/wiring-diagram.md](wiring-diagram.md)
- Browse `hardware` issues on GitHub

### I'm interested in data analysis
- Read [docs/experimental-design.md](experimental-design.md) for the analysis plan
- Review [analysis/README.md](../analysis/README.md) for the Python pipeline description
- Analysis work begins in Phase 8; contributions to the analysis plan are welcome earlier
- Set up the Python environment (Step 2 above)

### I'm interested in documentation / technical writing
- Browse `docs` labelled issues on GitHub for open gaps
- Good first contributions: filling in Panel B specs once sourced, improving any unclear section, adding diagrams
- Any PR that improves clarity is welcome

---

## Step 5 — Pick a First Issue

Browse [GitHub Issues](https://github.com/YOUR_USERNAME/solar-comparison-study/issues) and filter by `good-first-issue`. These are scoped to be completable without deep context or hardware access.

If you want to tackle something larger, comment on the issue first to let the maintainer know — avoids duplicate work.

---

## Step 6 — Make a Contribution

1. Create a branch from `develop`:
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b docs/your-contribution-name
   ```
2. Make your changes
3. Commit using [Conventional Commits](https://www.conventionalcommits.org/) format
4. Push and open a PR targeting `develop`
5. Fill in the PR template completely

Full contribution guidance: [CONTRIBUTING.md](../CONTRIBUTING.md)

---

## Contact

**Maintainer:** [YOUR NAME]
**Email:** [your.email@example.com](mailto:your.email@example.com)
**GitHub:** [@YOUR_USERNAME](https://github.com/YOUR_USERNAME)

If you have a question that isn't answered by the docs, open a GitHub Issue with the `question` label — that way the answer benefits future contributors too.

---

## Expected Time Commitment

| Contribution type | Typical time |
|-------------------|-------------|
| Documentation improvement (typo, clarity) | 30 min |
| Filling in a spec or BOM entry | 1–2 hours |
| Reviewing an ADR and commenting | 1–2 hours |
| Small firmware change | 2–4 hours |
| New firmware feature (sensor driver) | 1–3 days |
| Full analysis pipeline | 1–2 weeks (Phase 8) |

There is no minimum commitment expected. One merged PR is a meaningful contribution.
