# Project Management

This directory contains project-level planning and tracking documents.

---

## Documents

| File | Purpose | Update frequency |
|------|---------|-----------------|
| [roadmap.md](roadmap.md) | Phase-by-phase timeline with milestones | When phase status changes |
| [risks.md](risks.md) | Risk register with likelihood, impact, and mitigations | Review at start of each phase |
| [budget.md](budget.md) | Cost tracker — planned vs actual (ZAR) | After each purchase |
| [lab-notebook.md](lab-notebook.md) | Dated experiment and build journal | After every session |
| [initial-issues.md](initial-issues.md) | Draft GitHub issues ready to create on repo push | One-time setup |

---

## How We Manage Work

- **GitHub Issues** are the primary task tracker. Use the appropriate issue template.
- **Labels** indicate type (`hardware`, `firmware`, `docs`), phase (`phase-1`), and priority (`priority-high`).
- **Milestones** map to project phases (Phase 1, Phase 2, …).
- **PRs** are required for all changes to `develop`. No direct commits except by the maintainer for trivial typo fixes.
- **This directory** is for higher-level planning documents that don't fit naturally as GitHub Issues.

---

## Branch Strategy

```
main          ← stable, tagged releases only
  └── develop ← integration branch; all PRs target here
        └── feature/*, fix/*, docs/*, hardware/*, experiment/*
```

Collaborators branch from `develop`, open PRs back to `develop`. The maintainer periodically merges `develop` → `main` when a phase is complete and the codebase is stable.
