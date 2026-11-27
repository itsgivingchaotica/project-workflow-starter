# Glossary of IDs and terms — <PROJECT NAME>

**Status:** Living document · **Last updated:** <date>

One sentence per ID, so docs, issues and messages can be read without cross-referencing.
**House rule:** whenever an ID appears in a doc, issue or message, write its plain name next to it the first time, e.g. "D-001 (ambition level)".

## ID families

| Prefix | Meaning | Lives in | GitHub |
|---|---|---|---|
| I-nn | Raw idea from intake | `product/IDEA_CARD.md` | `idea` issue |
| D-0nn | Product or architecture decision (D-001 = ambition level) | `product/DESIGN_DECISIONS.md` | `decision` issue |
| C-n | Hard constraint | `product/CONSTRAINTS.md` | pinned Constraints issue |
| Q-nn | Open question (Planner) | `product/DESIGN_DECISIONS.md` | `question` issue |
| PO-nn | Question for the owner from the Builder | `PROGRESS.md` | `question` issue |
| P1–Pn | MVP features in priority order | `product/MVP_SCOPE.md` | `feature` issue |
| M0, M1… | Milestones (M0 = discovery and design) | `product/MVP_SCOPE.md` | GitHub milestones |
| L0–L4 | Ambition level | D-001 | `level:Ln` label |
| Task IDs | One piece of build work = one PR | `IMPLEMENTATION_PLAN.md` | `task` issue |
| K-n / TD-n | Known issues / accepted tech debt | `PROGRESS.md` | `bug` / `tech-debt` issue |

## IDs

| ID | Plain name | One sentence |
|---|---|---|
| D-000 | Documentation hierarchy | Which doc holds what, and who maintains it. |
| D-001 | Ambition level | The level (L0–L4) this project is built for. |
