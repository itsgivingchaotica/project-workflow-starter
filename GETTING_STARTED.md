# Getting started: from an idea to your first merged PR

This guide walks you through starting a new project with the **project-build-workflow**, using a Claude Project for planning, Claude Code for building and GitHub to track everything.

Each step says **where** you work, **what to paste**, **what you get** and **when it's done**.

| Who | Where | Role |
|---|---|---|
| **You** (the Owner) | Everywhere | You approve every stage, spec, commit and merge |
| **Planner** | A chat **inside this project's Claude Project** (claude.ai), not any other chat | The *what* and *why*: idea, level, brief, scope, design, specs, handoffs |
| **Builder** | Claude Code, in the repo | The *how*: GitHub setup, code, tests, PRs, progress log |

The full rules are in [`.claude/skills/project-build-workflow/SKILL.md`](.claude/skills/project-build-workflow/SKILL.md). This guide only tells you what to do and in what order.

---

## Part A — One-time setup (do this once, ever)

### A1. Save the skill to your Claude account
Save **project-build-workflow** as a skill in Claude (it's the file in `.claude/skills/`). Then every Claude Project chat can use it.

### A2. Make this repo your template
1. Create a new GitHub repo (e.g. `project-workflow-starter`) and push these files to it.
2. On GitHub, open the repo's **Settings → General** and tick **Template repository**.

From now on, every new project starts with **Use this template**.

### A3. Tools on your computer
- Claude Code installed and signed in.
- GitHub CLI signed in: `gh auth login`. Then run `gh auth refresh -s project`, which the project board script needs.

**Done when:** the skill is saved, the template repo exists, and `gh auth status` shows you signed in.

---

## Part B — Starting a new project

### Step 1. Create the Claude Project *(claude.ai)*
1. Create a new Project named after your idea.
2. Open [`prompts/claude-project-instructions.md`](prompts/claude-project-instructions.md) and paste its text into the Project's **instructions**.
3. Leave the Project knowledge empty for now. You'll add docs to it as they're approved.

**Done when:** the Project exists with its instructions.

### Step 2. Brain dump → Idea Card *(Claude Project, new chat)*
Paste this, then everything in your head:

> Stage 0.1 (idea intake). Here's my brain dump. Give every raw idea an I-nn, then sort them into an Idea Card using the template in the workflow. Don't judge yet; ask me at most 5 questions, each with your recommendation.
>
> [your ideas, features, screens, inspirations, worries, in any order]

Answer the questions until the Idea Card is right, then say **"Approved"**.

**You get:** `IDEA_CARD.md` and an I-nn table where every idea is marked core, later, parked or dropped.
**Done when:** you've approved it. Download it, because it goes into the repo next.

### Step 3. Create the repo *(GitHub)*
1. On the template repo, click **Use this template → Create a new repository**.
   - Public or private? Public for a portfolio project (L0); private if you'll ever have real user data and aren't sure yet. You can change this later.
2. Clone it, and put your Idea Card at `docs/product/IDEA_CARD.md`.
3. Edit `CLAUDE.md`: fill in the project name, the one-line pitch, and the platform target (mobile, web or both).
4. Replace this repo's `README.md` with a one-paragraph pitch plus `Status: discovery`.

**Done when:** the repo exists with the Idea Card in it (not committed yet; Claude Code does that in Step 4).

### Step 4. GitHub setup: Handoff #00 *(Claude Code, in the repo)*
Open Claude Code in the repo and paste the prompt from [`docs/product/HANDOFF_00_GITHUB_SETUP.md`](docs/product/HANDOFF_00_GITHUB_SETUP.md).

Claude Code will show you the plan first. Approve it, and it:
- runs `bin/setup-labels`, `bin/setup-milestones` and `bin/setup-board`
- creates the pinned **Project status** and **Constraints** issues
- creates one `idea` issue per I-nn from the Idea Card
- opens a docs PR, `docs/idea-card`, that adds the Idea Card with the issue numbers filled in

**You:** review the PR and **merge it**. Merging a docs PR is how you approve a design stage.

**You (on GitHub):** finish the board settings the script prints: Status options, the Design and Build views, and the Workflows. Each workflow needs **Save and turn on workflow**.

**Done when:** labels, milestones, board (with workflows on) and idea issues exist, and the Idea Card PR is merged.

### Step 5. Ambition level *(Claude Project, new chat)*
> Stage 0.2 (ambition level). Here's the approved Idea Card [attach]. Recommend a level (L0–L4) using the level table, list the hard-to-reverse choices for it, and draft D-001 with options and your recommendation.

Approve, then in **Claude Code**:
> Create a `decision` issue for D-001 from this text [paste], then a docs PR `docs/level` that adds D-001 to `docs/product/DESIGN_DECISIONS.md` and closes the issue.

**You:** merge the PR. Add `DESIGN_DECISIONS.md` and `IDEA_CARD.md` to the Project knowledge.

### Step 6. Constraints *(Claude Project)*
> Stage 0.3 (constraints). Ask me about time, budget, skills, platform target (mobile, web or both, and which comes first), data sensitivity, outside APIs, AI use and legal needs. Then draft `CONSTRAINTS.md` with C-n IDs.

Then Claude Code updates the pinned Constraints issue and opens PR `docs/constraints`. You merge it.

### Step 7. Brief and MVP scope *(Claude Project)*
> Stage 0.4 (brief and scope). Draft `PRODUCT_BRIEF.md` and `MVP_SCOPE.md` (P1–Pn in priority order, milestones with measurable goals, non-goals, cut order). Start `GLOSSARY.md`.

Then Claude Code creates one `feature` issue per P-n, links its ideas, and opens PR `docs/brief-and-scope`. You merge it.

### Step 8. Backend shape *(Claude Project)*
> Stage 0.5 (backend shape). Before any screens, draft the domain model, the sources of truth, the data flow, `TARGET_ARCHITECTURE.md` sized to our level with a "what changes at L+1" column, and the scalability notes. Give each hard-to-reverse choice its own decision (options + recommendation).

Then Claude Code creates a `decision` issue for each choice and opens PR `docs/target-architecture`. You merge it.

### Step 9. Design inputs *(Claude Project)*
> Stage 0.6 (design inputs). Turn the backend shape into `DESIGN_INPUTS.md`: fast vs slow data, first-run data, freshness, computed vs AI, errors and limits, new possibilities, level limits.

PR `docs/design-inputs`. You merge it.

### Step 10. Brand and screens *(Claude Project, then Claude Code)*
1. **Claude Project:**
   > Stage 0.7 (client design). Propose a brand direction (tone, palette, type) on a design canvas. Then the screen inventory from the user jobs, and a `SCREENS_<AREA>.md` spec per area using `docs/product/SCREENS_TEMPLATE.md`. Every piece of data shown must name its endpoint.
2. **Claude Code**, for the feasibility pass:
   > Feasibility pass for `SCREENS_<AREA>.md` against `TARGET_ARCHITECTURE.md` and `DESIGN_INPUTS.md`. Flag anything that can't be computed, is too slow, or needs a new table. For each flag, propose a design change or a backend task. Create a `screen` issue with the mockup attached, and put the flags on it as comments.
3. Take the flags back to the Planner, settle each one (each settled flag becomes a D-0nn), and repeat until the screens and the data model agree.

PR `docs/screens-<area>` per area (spec + `screens/*.png`). You merge it.

### Step 11. Feature specs *(Claude Project)*
> Stage 0.8 (specs). Write `SPEC_<FEATURE>.md` for P1 using `docs/product/SPEC_TEMPLATE.md`. Worked examples must be hand-calculated; they are the acceptance tests. Add the AI feature contract if it uses a model.

Then Claude Code creates a `spec` issue with its review checklist and opens PR `docs/spec-<feature>`. When you merge it, Claude Code creates the `task` issues for that spec (one per task ID, milestone M1).

Repeat for each P-n in M1. When they're all merged, close milestone **M0**.

### Step 12. First build handoff *(Claude Project → Claude Code)*
> Write Handoff #01 using `docs/product/HANDOFF_TEMPLATE.md`: Day 0 setup (secrets check, implementation plan, CI), then the M1 tasks in deterministic-first order, with a cut order.

Copy the handoff into `docs/product/`, then paste its **Prompt for the Builder** section into Claude Code.

### Step 13. The build loop *(Claude Code + you)*
The whole loop on one page: [docs/DEV_LOOP.md](docs/DEV_LOOP.md) (print the PDF there for your desk).

For every task, Claude Code builds it on its own branch and reports back. **Your part each time:**
1. Read the **understanding check**: open the 2–3 core files and answer the 3 questions.
2. Do the manual test steps on each platform the project targets: your phone, the browser, or both.
3. Decide on each spec deviation. Approve it, or ask for the spec to be followed.
4. Say **"OK to commit"**. Claude Code commits, pushes and opens the PR, with the same labels and milestone as its issue.
5. When CI is green, say **"merge"** (or merge it yourself).
6. Copy the deviations into the Project chat, so the Planner can log them as decisions.

### Step 14. Close the milestone
> Milestone close for M1: end-to-end check from a fresh database, the figures audit, README with as-built facts and links to the design trail, demo script. Then close the GitHub milestone.

Then the Planner writes the next handoff (M2).

### Step 15. Level up (when you're ready)
> Level up from L<n> to L<n+1>: open a `decision` issue, write a level-up spec from the level table, and break it into task issues.

---

## Part C — Habits that keep it working

- **After every merged docs PR:** if the Planner can read `main`, tell it the PR merged. Otherwise, re-upload the changed doc to the Project knowledge: it doesn't update itself.
- **Start each Project chat** by pasting the pinned **Project status** issue text.
- **One chat per stage or spec.** Long chats drift.
- **Changing the workflow itself:** edit the saved skill first, then ask Claude Code to copy it into `.claude/skills/` in the template repo and in any active project (a small `chore/` PR each).

## Part D — Adopting the workflow in an existing project

For a project that already has repos, docs, a board or milestones, don't follow Part B. Paste this into Claude Code, in the folder that holds the project's repos:

> Adopt project-build-workflow in this project (chore; no feature changes). Source: `<path to your copy of project-workflow-starter>`. Follow the skill's "Adopting this workflow in an existing project" section: keep what exists and adapt, never duplicate. List what already exists (docs, IDs, board, milestones, labels, open issues, CI, uncommitted work), then show me the full plan and your choices for me before creating or changing anything.

## Part E — What you approve, and where

| You approve | By |
|---|---|
| A design stage (Idea Card, level, brief, architecture, screens, spec) | Merging its `docs/…` PR |
| A decision | The `decision` issue closes when its docs PR merges |
| A Builder's plan or deviation | Replying in Claude Code |
| A commit or push | Saying "OK to commit" in Claude Code |
| Shipping a task | Merging its PR when CI is green |
