<!--
Build PR: fill in every section.
Docs PR (design stage): delete the build sections and keep "Docs PR" only.
Labels: this template can't set them. Whoever opens the PR gives it the labels of the issue it
closes (type, area:*, level:*; not status:* or idea:*) and the same milestone. Docs PRs also get "docs".
Milestone: every PR needs one (the PR milestone check fails without it).
-->

## TASK-ID (plain name)
Implements `<spec path §n>` · Handoff #NN step n
Closes #<task issue>  <!-- plain text, one line per issue: GitHub marks the issue completed when this PR merges. Not bold, not in backticks. -->
Milestone: <same as the issue this PR closes>  <!-- set it on the PR too; the PR milestone check fails without one -->
Needs <owner/other-repo#PR> <!-- only if it depends on another repo's PR; delete otherwise -->

### What
2–4 sentences, plain language.

### Why / decisions
- D-0nn (plain name) …
- PO-nn answered: …

### Spec deviations
1. … (approved by owner, YYYY-MM-DD)

### Core logic (read these)
- `path/file`: what it holds

### Tests
- Suite N pass · type check N · mutation checks n/n caught
- Spec worked examples covered: §n 1–9

### Migrations
- `name`: additive, rollback tested | none

### Understanding check
Core files above, plus 3 questions the owner should be able to answer:
1. …
2. …
3. …

### How to check manually
<!-- One block per target platform; delete the ones this project doesn't have. -->
**Mobile (device / simulator):**
1. …

**Web (browser, with width):**
1. …

### Screenshots (demo data only, for any PR that changes a screen; each target platform)
<!-- Drop the files into a comment box (don't post it), copy each address into src. -->
| Screen 1 | Screen 2 |
|:---:|:---:|
| <img src="URL" width="250" alt="…"> | <img src="URL" width="250" alt="…"> |
| caption | caption |

**Recording:** one line on what it shows.

URL-of-recording-on-its-own-line

### Out of scope / follow-ups
- … (#issue)

---

## Docs PR
- **Doc(s):** `docs/product/…`
- **Stage:** 0.n (plain name)
- **Milestone:** M0 (or the milestone of the issue this closes)
- Closes #…  <!-- keep it plain: GitHub ignores "Closes" inside bold, so the issue wouldn't be marked completed on merge -->
- **What you're approving by merging:** …
