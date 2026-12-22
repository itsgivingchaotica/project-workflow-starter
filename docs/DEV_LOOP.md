# The dev loop

**Status:** Reference card for Phase 3 of the workflow. Print [the PDF](dev-loop/dev-loop.pdf) for your desk.

One task = one issue = one branch = one PR. Green steps are yours; the rest are Claude Code's.

<img src="dev-loop/dev-loop.png" width="560" alt="The dev loop: 12 steps from picking a task to wrapping up, with the owner's steps highlighted">

## As a flow

```mermaid
flowchart TD
    A["1 · Pick the task<br/>board: Ready → In build"] --> B["2 · Branch from fresh main"]
    B --> C{"3 · Read the spec<br/>conflict with code?"}
    C -- yes --> Q[/"Question to you"/] --> C
    C -- no --> D["4 · Build and test<br/>tick issue boxes with proof"]
    D --> E["5 · Report<br/>and Owner action needed"]
    E --> F[["6 · YOU: understand and approve<br/>reply: OK to commit"]]
    F --> G["7 · Commit and push"]
    G --> H["8 · Open the PR<br/>board: In review · CI green"]
    H --> I[["9 · YOU: device test<br/>screenshots and recording"]]
    I --> J{"10 · Every box ticked<br/>or explained?"}
    J -- no --> E
    J -- yes --> K[["11 · YOU: merge<br/>chores · server · client"]]
    K --> L["12 · Wrap up<br/>issue closes · log · architecture · deviations to Planner · close feature if last"]
    L --> A

    classDef you fill:#b8f5d0,stroke:#111,color:#111;
    class F,I,K you;
```

## The steps

| # | Who | Step | What happens |
|---|---|---|---|
| 1 | Claude Code | Pick the task | Next issue from the handoff. Board: Ready → In build. |
| 2 | Claude Code | Branch | From a fresh `main`: `feature/` · `fix/` · `chore/` · `docs/`. |
| 3 | Claude Code | Read the spec | Spec and code disagree? A question to you before building. |
| 4 | Claude Code | Build and test | Code first, AI on top. Spec examples as tests, mutation checks. Ticks issue boxes with proof. |
| 5 | Claude Code | Report | Log "done, uncommitted". Deviations, tests, understanding check, Owner action needed. |
| 6 | **You** | Understand and approve | Read the 2–3 core files, answer the 3 questions, decide each deviation. Reply "OK to commit". |
| 7 | Claude Code | Commit and push | `TASK-ID (plain name): what it does`. You run the push if asked. |
| 8 | Claude Code | Open the PR | Template, a plain `Closes #n` line (not bold), the issue's labels and milestone. Board → In review. CI green. |
| 9 | **You** | Device test | Follow the PR's steps on demo data, on each target platform (phone and/or browser). Add screenshots and the recording. |
| 10 | Claude Code | Every box ticked? | Each issue box ticked or explained. Anything left is in Owner action needed. |
| 11 | **You** | Merge | Chores first, server before client. Delete the branch. |
| 12 | Claude Code | Wrap up | The merge marks the issue completed (via `Closes #n`); check it closed. Log "merged", architecture updated, deviations to the Planner. If it was the feature's last task, propose closing the feature and the ideas it completes. |

**Words that move it forward:** "OK to commit" · "merge" · "stash it".
**Never:** commit without the owner's OK · build past a spec conflict · real data in screenshots · secrets printed.

The full rules are in [the skill](../.claude/skills/project-build-workflow/SKILL.md), Phase 3. To change the card, edit [dev-loop/dev-loop.html](dev-loop/dev-loop.html) and re-export the PNG and PDF.
