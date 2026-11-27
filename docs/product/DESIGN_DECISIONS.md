# Decision log and open questions — <PROJECT NAME>

**Status:** Living document. Each entry has its own status.

Owner decisions are recorded separately from Claude's suggestions. IDs are explained in [GLOSSARY.md](../GLOSSARY.md).

**Status values:** Proposed (Claude) · Preliminary (owner direction) · **Approved** (owner, date; source of truth) · Deferred · Superseded

---

## D-000 — Documentation hierarchy

**Status:** Approved (owner, <date>)

| Document | Role | Maintained by |
|---|---|---|
| `docs/product/IDEA_CARD.md` | The idea and every raw idea's triage | Planner + owner |
| `docs/product/CONSTRAINTS.md` | Constraints C-n | Planner + owner |
| `docs/product/PRODUCT_BRIEF.md` | Problem, user, core job, principles | Planner + owner |
| `docs/product/MVP_SCOPE.md` | Features P-n, milestones, cut order | Planner + owner |
| `docs/product/DESIGN_DECISIONS.md` | This log | Planner + owner |
| `docs/product/TARGET_ARCHITECTURE.md` | Intended design, built/designed labels | Planner; Builder flags differences |
| `docs/product/DESIGN_INPUTS.md` | Backend capabilities and limits for design | Planner |
| `docs/product/SPEC_*.md`, `SCREENS_*.md` | Feature and screen specs | Planner + owner |
| `docs/product/HANDOFF_NN.md` | Handoffs to the Builder | Planner |
| `docs/ARCHITECTURE.md` | As-built only | Builder |
| `docs/IMPLEMENTATION_PLAN.md` | Task IDs, order, ground rules | Builder |
| `docs/PROGRESS.md` | Progress log, PO-nn questions, approvals | Builder |
| `docs/GLOSSARY.md` | One sentence per ID | Planner |

## D-001 — Ambition level

**Status:** Proposed (Claude) · **Issue:** #

| Option | Level | What it means here |
|---|---|---|
| A | L0 Portfolio / learning | |
| B | L1 Private beta | |
| C | L2 Public launch | |

**Recommendation (Claude):**
**Hard-to-reverse choices this level decides:** tenancy, ID type, money and time types, auth provider, database, API style, where sensitive data lives.
**Owner decision:**

---

## Open questions

| ID | Question | Blocks | Status | Issue |
|---|---|---|---|---|
| Q-01 | | | Open | # |
