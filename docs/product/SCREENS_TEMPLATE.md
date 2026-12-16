# <Area> screens — Spec

**Status:** Draft | Approved (owner, YYYY-MM-DD) · PR #
**Issue:** # · **Traceability:** P-n, D-0nn · **Mockups:** `screens/<area>-*.png`

Copy this file to `SCREENS_<AREA>.md` for each screen area.

## 1. User job
The one job this area answers.

## 2. Screens

### 2.1 <Screen name>
**Purpose:**
**Platforms:** mobile / web / both. If both, note what differs (layout, navigation, gestures vs hover, keyboard).

| Layout | What changes |
|---|---|
| Phone | |
| Tablet / small browser | |
| Desktop browser | |

Delete the rows for platforms this project doesn't target.

| Shown | Source (endpoint · field) | Rounding / format |
|---|---|---|
| | `GET /…` · `field` | |

| Action | Calls | Result / undo |
|---|---|---|
| | `POST /…` | |

| State | What the user sees |
|---|---|
| Loading | |
| Empty (first run) | |
| Partial | |
| Error | |
| Offline | |
| Stale | |
| AI-uncertain | |

**Copy:** exact labels and messages.

## 3. Feasibility flags

| Flag | From (DESIGN_INPUTS row) | Resolution | Decision / task |
|---|---|---|---|
| | | design change / backend task | D-0nn / # |
