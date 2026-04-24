# Architecture Decision Records

This directory contains Architecture Decision Records (ADRs) for the Solar Panel Comparative Performance Study.

---

## What is an ADR?

An ADR is a short document that captures an important technical or design decision, the context that led to it, the alternatives considered, and the consequences of the choice.

ADRs serve as institutional memory. When someone asks "why did we wire the sensors this way?" or "why didn't we use X instead?", the ADR contains the answer — including reasoning that is rarely visible in code or schematics alone.

---

## When to Write an ADR

Write an ADR when:

- You are choosing between two or more non-trivial technical options
- The decision is hard to reverse (changing sensor type mid-project, switching communication protocols)
- Multiple collaborators need to align before work can proceed
- Future contributors will likely ask "why did we do it this way?"

Do **not** write an ADR for:
- Trivial implementation details (which GPIO pin to use for a status LED)
- Decisions that are purely aesthetic with no functional difference
- Decisions already covered by an existing ADR

---

## ADR Lifecycle

| Status | Meaning |
|--------|---------|
| **Proposed** | Decision is under discussion — not yet agreed |
| **Accepted** | Decision made and in effect |
| **Rejected** | Alternative was proposed but not adopted (keep for context) |
| **Superseded** | Replaced by a newer ADR (link to replacement) |
| **Deprecated** | No longer relevant but preserved for history |

---

## How to Write an ADR

1. Copy [template.md](template.md) to a new file: `NNN-short-descriptive-title.md`
   - Use the next sequential number (e.g., if the last is `003-...`, create `004-...`)
   - Keep the title lowercase, hyphen-separated, and descriptive
2. Fill in all sections
3. Set initial status to `Proposed`
4. Open a PR and invite discussion in the PR comments
5. When consensus is reached, update status to `Accepted` or `Rejected` and merge

---

## Index

| ADR | Title | Status |
|-----|-------|--------|
| [001](001-current-sensor-choice.md) | Current sensor choice: INA228 vs HSTS016L | Proposed |
