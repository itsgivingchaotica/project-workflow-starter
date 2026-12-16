# Handoff #NN — <goal>

**From:** Planner · **Date:**
**Status:** DRAFT | APPROVED (owner, date). Send after: <preconditions>

Copy this file to `HANDOFF_NN.md` for each batch of work.

## Before you start (owner)
1. Specs approved (PRs merged): <list>
2. In `docs/product/`: <files>
3. Paste the prompt below into Claude Code.

## Goal
One or two sentences, measurable.

---

## Prompt for Claude Code

> **Context.** <What's done.> Ambition level: L<n> (D-001). Build in the order below, one PR per numbered step, each closing its task issue and carrying that issue's labels and milestone, with green CI and my explicit OK to commit. Specs: <paths>. Where a spec and the code disagree, tell me before building; real values win over examples.
>
> **Order (deterministic first, AI on top):**
> 1. TASK-ID (plain name) #issue: scope, key rules, acceptance tests = spec §n examples
> 2. …
>
> **If time runs short,** cut in this order: … Ask me before cutting anything else.
>
> **Ground rules:** as in `CLAUDE.md`, plus: <project-specific ones>.
>
> **Report after each step** with test counts, the type-check count, spec deviations, the understanding check, and exact manual test steps for me.

---

## What comes back to the Planner
After each step: deviations (for the decision log). After step X: <sample output for review>. After the last step: <end-to-end result>.
