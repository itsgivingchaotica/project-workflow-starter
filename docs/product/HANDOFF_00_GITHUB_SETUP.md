# Handoff #00 — GitHub setup

**From:** Planner (template; no edits needed)
**Status:** Ready to use. Send after the Idea Card is approved and saved at `docs/product/IDEA_CARD.md`.

## Before you start (owner)

1. `gh auth status` shows you signed in, with the `project` scope (`gh auth refresh -s project`).
2. `CLAUDE.md` has the project name and pitch filled in.
3. Paste the prompt below into Claude Code, in the repo.

## Goal

Before any code exists, the repo has everything it needs to record the design trail: labels, milestones, a board, pinned status issues, one issue per idea, and the approved Idea Card merged through a docs PR.

---

## Prompt for Claude Code

> **Handoff #00 (GitHub setup).** You are the Builder; follow `CLAUDE.md` and `.claude/skills/project-build-workflow/SKILL.md` ("GitHub during discovery and design"). Show me the full plan, including the list of issues with titles and labels, before you create anything, and wait for my OK.
>
> 1. **Labels:** run `bin/setup-labels`.
> 2. **Milestones:** run `bin/setup-milestones` (M0 Discovery & design, M1, M2; I'll rename M1/M2 after the scope is approved).
> 3. **Board:** run `bin/setup-board`, then tell me the settings I need to finish by hand (Status options, views, Workflows), and check the Workflows through the API once I say they're saved.
> 4. **Pinned issues:**
>    - "Project status": current stage (0.1 done → 0.2 next), level (not chosen yet), next decision. Labels: `docs`. Pin it.
>    - "Constraints (C-n)": empty table for now. Labels: `docs`, `area:product`. Pin it.
> 5. **Idea issues:** for each I-nn in `docs/product/IDEA_CARD.md`, create an issue with the `idea` template's fields, labels `idea` plus `idea:core` / `idea:later` / `status:parked` / `status:dropped` to match its triage, and milestone M0. For a dropped idea, add the reason as a comment, then close the issue as "not planned".
> 6. **Board:** add all of these issues to the board, with Status = Inbox (Approved for core ideas, Parked for parked ones).
> 7. **Idea Card PR:** on branch `docs/idea-card`, fill the issue numbers into the Idea Card's table and set its status to `Approved (owner, <date>) · PR #<n>`. Run `bin/check-docs`. Commit as `Docs: Idea Card (stage 0.1)` (after my OK), push, and open a PR using the Docs PR section of the template, labelled `docs` and `area:product`, milestone M0. From now on, every PR you open gets labels and a milestone like its issue, not only the issues.
> 8. **Report:** the label, milestone and issue counts, the board link, the PR link, and anything you couldn't do.
>
> Ground rules: nothing is created, committed or pushed without my OK; no secrets printed.

---

## What comes back to the Planner

The board link and the issue numbers, so later docs and issues can link to them. Paste the "Project status" issue into the Project chat when you start stage 0.2 (ambition level).
