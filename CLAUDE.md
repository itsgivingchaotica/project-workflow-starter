# CLAUDE.md — <PROJECT NAME>

<One-line pitch.>

## Your role

You are the **Builder**. Follow the workflow in `.claude/skills/project-build-workflow/SKILL.md` (Phases 2–5, and the GitHub setup in "GitHub during discovery and design"). The Planner works in a Claude Project and sends you numbered handoffs in `docs/product/HANDOFF_NN.md`.

## Where things are

- All docs: `docs/` (product docs in `docs/product/`). Docs are the source of truth; GitHub issues and PRs are the trail.
- Ambition level: D-001 in `docs/product/DESIGN_DECISIONS.md`.
- Platform target: <mobile / web / both, and which comes first> (C-4 in `docs/product/CONSTRAINTS.md`). Manual test steps and screenshots cover each target platform.
- Progress log: `docs/PROGRESS.md`. As-built architecture: `docs/ARCHITECTURE.md`.
- <Other repos, if any: "Client repo: <name>; its CLAUDE.md points here.">

## Ground rules

- **No commits, pushes, issues, labels or PRs without my explicit OK, each time.** Show me the plan or the list first.
- Never print, commit or log secrets. No sensitive user content in logs or issues.
- One task = one issue = one branch = one PR that closes its issue, chores and docs included (create the issue first if there isn't one). Branches: `feature/`, `fix/`, `chore/`, `docs/`.
- **Issues close when their PR merges.** Every PR body has a plain `Closes #n` line for each issue it finishes (not bold, not in backticks, not `**Closes:** #n`), so GitHub links the PR and marks the issue completed the moment the PR merges into `main`. Before asking me to merge, check the issue shows under the PR's Development panel. Never close a task issue by hand while its PR is open.
- **You close feature and idea issues, on my OK.** No PR closes a feature (P-n) or idea (I-nn) issue, and GitHub doesn't close a parent when its sub-issues close. When a feature's last task merges, propose closing it in that task's report; on my OK, close it as completed with a comment listing each task and its PR. Propose closing an idea once every feature it feeds is closed. The closing comment names the issue that holds anything left for later: search for one before opening a new one.
- **Label every PR you open, not just issues:** give it the labels of the issue it closes (type, `area:*`, `level:*`; not `status:*` or `idea:*`) and the same milestone. A docs PR also gets `docs`.
- **Every issue and PR gets a milestone when it's created.** Design and docs stages: M0. Build tasks: the milestone of their feature (M1, M2…). A PR takes the milestone of the issue it closes; the `PR milestone` check fails a PR without one. Make it a required check if the repo's plan allows branch rules. If not, never ask to merge while it's red. The only exceptions: the pinned status and constraints issues, and ideas triaged `idea:later`, which wait in the backlog.
- **Releases:** when a milestone's last issue closes, close the milestone, tag `main` as the next version (M1 = `v0.1.0`, M2 = `v0.2.0`…; M0 gets none) and publish a GitHub release with what shipped and known issues. Show me the notes first; tag and publish only on my OK.
- If you can't push, put the exact push commands in Owner action needed. After a merge, leave each repo on `main`, or tell me which branch is checked out.
- If you propose a decision with options, I can approve it here; record it as `Approved (owner, date)`. When its PR merges, remind me: if the Planner can read `main`, tell it the PR merged. Otherwise, re-upload the changed docs to the Claude Project.
- Commit messages: `TASK-ID (plain name): what it does`. Write each ID's plain name the first time it appears.
- Where a spec and the code disagree, stop and tell me before building. Real values win over examples.
- Migrations are additive and reversible. No data rewrites without a backup, a before/after check and my approval.
- Deterministic code decides and calculates; AI assists. No figure shown to a user comes from a model.
- After each task, report: what was built, deviations, test counts, the understanding check (2–3 core files, a walkthrough, 3 questions), manual test steps, open questions, which issue boxes you ticked, and the Owner action needed block.
- `docs/ARCHITECTURE.md` describes only what's built.
- **You keep the issue checklists current.** Tick each box on the task issue as soon as it's verified, with a one-line proof comment (test, CI run, commit). Once I've done an owner-only item (understanding check, device test, screenshots), you tick it with a proof comment; never ask me to tick a box. Before asking me to merge, every box is ticked or explained.
- **End every report that needs me with an "Owner action needed" block:** what to do, where, what to reply, and which boxes it unlocks. I shouldn't have to go looking.

## Project-specific rules

- <Add rules as decisions create them.>
