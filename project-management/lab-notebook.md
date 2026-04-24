# Lab Notebook

Dated journal of all experimental sessions, build sessions, and notable observations.

Each entry follows the format below. Create a new entry for every session — even brief ones.

---

## Entry Template

```
### YYYY-MM-DD — [Session title]

**Duration:** Xh Ym
**Phase:** N
**Present:** [names]
**Location:** bench / field

**Objective:** What were you trying to accomplish?

**What was done:**
- 

**Results / Observations:**
- 

**Issues encountered:**
- 

**Next session goals:**
- 

**Files / issues created:** (link to any issues, CSV files, or commits)
```

---

## Entries

---

### 2026-04-24 — Project Repository Initialised

**Duration:** ~3h
**Phase:** Pre-phase / Setup
**Present:** [maintainer name]
**Location:** Desk

**Objective:** Set up the GitHub-ready project repository with full collaboration scaffolding before any hardware work begins.

**What was done:**
- Created complete directory structure
- Wrote README, CONTRIBUTING, CODE_OF_CONDUCT, CHANGELOG
- Created .gitignore and .gitattributes
- Created four GitHub issue templates and PR template
- Wrote docs: project-brief, hardware-specs, bom, wiring-diagram, experimental-design, safety, onboarding
- Created ADR directory with README, template, and ADR 001 (current sensor choice — Proposed)
- Created placeholder READMEs for firmware, dashboard, analysis, hardware
- Created project-management files: roadmap, risks, budget, this lab notebook
- Created draft GitHub issues list (initial-issues.md)
- Initialised git repository; created main and develop branches
- Made initial commit: `chore: initial repository structure with project management scaffolding`

**Results / Observations:**
- Repository structure is complete and collaboration-ready
- ADR 001 (current sensor choice) is the primary open question blocking hardware purchases
- Panel B is not yet specified — second open blocker

**Issues encountered:**
- None at this stage

**Next session goals:**
- Resolve ADR 001 (consult with collaborators or decide independently)
- Identify and document Panel B
- Purchase ESP32 DevKit V1 and buck converter (shared components — not blocked by ADR 001)
- Push repository to GitHub

**Files / issues created:** See project-management/initial-issues.md for full issue list
