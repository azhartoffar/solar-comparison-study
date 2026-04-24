# Contributing to Solar Panel Comparative Performance Study

Thank you for your interest in contributing. This document explains how to work within this project effectively and consistently.

---

## Table of Contents

- [Getting Started](#getting-started)
- [Branch Naming](#branch-naming)
- [Commit Messages](#commit-messages)
- [Pull Request Flow](#pull-request-flow)
- [Logging Experiments](#logging-experiments)
- [Proposing Architecture Changes (ADRs)](#proposing-architecture-changes)
- [Reporting Hardware Issues](#reporting-hardware-issues)
- [Review Expectations](#review-expectations)
- [What NOT to Commit](#what-not-to-commit)

---

## Getting Started

1. **Fork** the repository on GitHub
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/solar-comparison-study.git
   cd solar-comparison-study
   ```
3. **Add the upstream remote:**
   ```bash
   git remote add upstream https://github.com/MAINTAINER_USERNAME/solar-comparison-study.git
   ```
4. **Branch from `develop`**, not from `main`:
   ```bash
   git checkout develop
   git pull upstream develop
   git checkout -b feature/your-feature-name
   ```

> `main` is protected and represents stable, reviewed work. `develop` is the integration branch. All PRs target `develop` unless they are hotfixes to `main`.

---

## Branch Naming

Use the following prefixes consistently:

| Prefix | Use for |
|--------|---------|
| `feature/` | New capability — firmware, dashboard, analysis |
| `fix/` | Bug fix or correction |
| `docs/` | Documentation changes only |
| `hardware/` | Schematics, BOM, hardware docs |
| `experiment/` | New experimental run or calibration |
| `chore/` | Maintenance — dependencies, config, CI |

**Examples:**
```
feature/flow-sensor-interrupt-handler
fix/i2c-address-conflict
docs/onboarding-improvements
hardware/enclosure-cable-gland-layout
experiment/calibration-flow-sensor-a
```

Keep names lowercase, hyphen-separated, and descriptive enough to understand at a glance.

---

## Commit Messages

This project uses [Conventional Commits](https://www.conventionalcommits.org/). The format is:

```
<type>(<scope>): <short summary>

[optional body — explain WHY, not WHAT]

[optional footer — e.g. Closes #12, BREAKING CHANGE:]
```

**Types:**

| Type | When to use |
|------|-------------|
| `feat` | New feature or capability |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `hardware` | BOM, schematics, specs |
| `experiment` | Experiment logs, calibration data |
| `test` | Test additions or changes |
| `chore` | Build, config, dependencies |
| `refactor` | Code restructuring without behaviour change |
| `perf` | Performance improvement |

**Scopes** (optional): `firmware`, `dashboard`, `analysis`, `docs`, `hardware`, `bom`, `adr`

**Examples:**
```
feat(firmware): add INA228 voltage/current polling on I2C
fix(dashboard): correct flow rate unit label from L/s to L/min
docs(safety): add fusing procedure for dual-panel wiring
hardware(bom): add XL4015 buck converter with ZAR pricing
experiment(calibration): flow sensor A pulses-per-litre result
```

**Rules:**
- Summary line ≤ 72 characters
- Use imperative mood ("add", "fix", not "added", "fixed")
- Reference issue numbers in footer where applicable: `Closes #12`

---

## Pull Request Flow

1. Push your branch to your fork
2. Open a PR from your branch **targeting `develop`** (not `main`)
3. Fill in the PR template completely — partial submissions slow review
4. Link the related issue in the PR description
5. Request a review from the maintainer or a relevant collaborator
6. Address review comments with new commits (do not force-push during review)
7. Once approved, the maintainer will merge (squash or merge commit depending on context)

**PR size:** Keep PRs focused. A PR that touches firmware, docs, and hardware simultaneously is harder to review and harder to revert if something breaks. Split where practical.

---

## Logging Experiments

Every physical test run should be logged as a GitHub Issue using the **Experiment Log** template:

1. Go to Issues → New Issue → Experiment Log
2. Fill in all fields: date, duration, conditions, panels involved, objective, results, CSV log filename, observations
3. Tag it with `experiment` and the relevant phase label (e.g. `phase-3`)
4. Attach or link any photos

This creates a permanent, searchable record of what was tested and what was learned — even if no code changes result.

---

## Proposing Architecture Changes

Significant technical decisions — especially ones that are hard to reverse — should be documented as **Architecture Decision Records (ADRs)** before implementation begins.

When to write an ADR:
- Choosing between two sensor options
- Choosing a communication protocol
- Deciding on data format or storage strategy
- Any decision where "why did we do it this way?" will be asked later

**Process:**
1. Copy [docs/decisions/template.md](docs/decisions/template.md) to `docs/decisions/NNN-short-title.md`
2. Fill in all sections; set status to `Proposed`
3. Open a PR with the ADR and invite discussion via PR comments
4. Once consensus is reached, update status to `Accepted` or `Rejected` and merge

See [docs/decisions/README.md](docs/decisions/README.md) for full ADR guidance.

---

## Reporting Hardware Issues

Use the **Hardware Issue** template when reporting:
- Component failures or unexpected behaviour
- Wiring errors discovered in the field
- Measurement anomalies that may indicate sensor problems
- Safety concerns

Include:
- Component name and model
- Observed vs expected behaviour
- Any measurements taken (voltage, current, resistance)
- Photos where relevant
- Safety implications if any

Tag with `hardware` and the component label if applicable.

---

## Review Expectations

- The maintainer aims to review PRs within **48–72 hours** on active phases, longer during field deployment
- Reviewers will check: correctness, safety implications (for hardware-related changes), consistency with ADR decisions, documentation completeness
- Do not merge your own PRs unless you are the sole contributor and have waited 24 hours
- Be constructive and specific in review comments — link to relevant docs or datasheets where helpful

---

## What NOT to Commit

The following must never be committed:

| Category | Examples |
|----------|---------|
| Raw data files | `data/*.csv`, `data/*.json` — gitignored |
| Secrets / credentials | `secrets.h`, `config.local.h`, `*.env` — gitignored |
| WiFi credentials | Hardcoded SSIDs/passwords in firmware |
| Large binaries | Compiled `.bin` files, large photos not in `hardware/photos/` |
| IDE-specific files | `.vscode/`, `.idea/` — gitignored |
| Arduino build output | `.pio/`, `build/` — gitignored |

If you accidentally stage a secret, do not push. Remove it with `git reset HEAD <file>` and consider the credential compromised if it was ever pushed.

Reference the [.gitignore](.gitignore) for the full list of ignored patterns.

---

## Questions?

Open an issue with the `question` label, or contact the maintainer directly. See [README.md](README.md) for contact details.
