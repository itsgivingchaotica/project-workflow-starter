# Project workflow starter

A GitHub template repository for starting any software project with the **project-build-workflow**: a Claude Project plans it, Claude Code builds it, and GitHub records every idea, decision, spec, task and PR along the way.

**Start here: [GETTING_STARTED.md](GETTING_STARTED.md)**

## What's inside

| Path | What it is |
|---|---|
| `GETTING_STARTED.md` | Step-by-step guide from an idea to your first merged PR |
| `docs/DEV_LOOP.md` | The 12-step dev loop on one page, with a printable desk card |
| `.claude/skills/project-build-workflow/SKILL.md` | The workflow itself, which Claude Code reads |
| `CLAUDE.md` | Project instructions for Claude Code (fill in the name and pitch) |
| `prompts/claude-project-instructions.md` | Text to paste into a new Claude Project's instructions |
| `.github/ISSUE_TEMPLATE/` | Issue forms: idea, decision, question, spec, screen, task, bug |
| `.github/PULL_REQUEST_TEMPLATE.md` | PR description standard |
| `.github/workflows/docs-check.yml` | CI that checks every doc has a status line and every link resolves |
| `bin/setup-labels`, `bin/setup-milestones`, `bin/setup-board` | One-time GitHub setup scripts (use `gh`) |
| `bin/check-docs` | The docs check that CI runs (you can run it locally too) |
| `docs/` | Empty templates for every doc in the workflow |

## Using it for a new project

1. **Use this template → Create a new repository.**
2. Follow [GETTING_STARTED.md](GETTING_STARTED.md), Part B.
3. Replace this README with your project's pitch and `Status: discovery`.
