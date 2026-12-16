# Design inputs (backend → design) — <PROJECT NAME>

**Status:** Draft
**Stage:** 0.6 (design inputs) · **From:** [TARGET_ARCHITECTURE.md](TARGET_ARCHITECTURE.md) · **Issue/PR:** —

What the client design must respect, and what it can take advantage of.

| Topic | What design must know |
|---|---|
| **Cheap and instant** | Data the API can return fast enough for any screen |
| **Slow or async** | Jobs that need progress, "working…" or notify-when-done states |
| **First run** | What data exists at sign-up, so every screen needs a real empty state |
| **Freshness** | How stale data can be; what is cached or offline |
| **Computed vs AI** | Exact content (show it as fact) vs AI-made content (label it, let the user override it) |
| **Errors and limits** | Rate limits, cost caps and failure modes the UI must explain |
| **Possibilities** | What the backend makes newly possible (projections, undo, history) |
| **Platform** | What each target platform can and can't do: mobile (push, camera, offline storage, store review) vs web (screen sizes, browser support, PWA install, SEO) |
| **Level limits** | e.g. L0: no push notifications, one currency; L2+: app store rules (mobile) or SEO and browser support (web) |
