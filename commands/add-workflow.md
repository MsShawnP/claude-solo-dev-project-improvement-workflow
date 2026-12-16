---
description: Add the solo-dev workflow to an existing directory (retrofit, no scaffolding new project)
---

Add workflow files to the current directory. Use this when you already have a project folder and want to bring it under the workflow without creating a new project from scratch.

**Argument (optional):** $ARGUMENTS — used as project name in CLAUDE.md if provided.

## Step 1 — Verify

Run from the directory you want to add the workflow to. Check:
- Current directory exists and is writable.
- It's a git repo (run `git rev-parse --is-inside-work-tree`). If not, ask: "Initialize git here? (y/n)" and run `git init` on confirmation.

## Step 2 — Gather minimal info

Ask only what's needed (not full /new-project interview):

1. "Project name in CLAUDE.md? (default: current folder name)"
2. "Tier? (Quick / Medium / Heavy)"
3. "Short description?"

## Step 3 — Check for collisions

Before creating any file, check for existing:
- `CLAUDE.md`, `PLAN.md`, `HANDOFF.md`, `DECISIONS.md`, `FAILURES.md`

For each existing file, ask:
> "<file> already exists. Skip / Overwrite / Backup-and-replace? (s/o/b)"

Default to skip if user gives no answer — never destroy existing content silently.

## Step 4 — Create files from templates

Look for templates in these locations (in order):
1. `~/projects/reference/claude-solo-dev-project-improvement-workflow/templates/`
2. `~/projects/reference/claude-solo-dev-workflow/workflow-package/templates/`

Copy from the first location that exists:
- `CLAUDE.md` → fill in name, tier, description
- `PLAN.md`, `HANDOFF.md`, `DECISIONS.md`, `FAILURES.md` as-is

If `src/` exists, also create `src/CLAUDE.md` from `src-CLAUDE.md` template (if available).
If `tests/` exists, also create `tests/CLAUDE.md` from `tests-CLAUDE.md` template (if available).

Keep a list of every file you wrote in this step, created or
overwritten (not backup copies). Steps 5 and 6 use this list.

## Step 5 — Commit (if user wants)

If Step 4 wrote no files, skip this step and say so in the summary.

Ask: "Stage and commit these new workflow files? (y/n)"

On yes:

1. Run `git check-ignore -- <paths from the Step 4 list>`. Drop every
   path it prints (some repos ignore `CLAUDE.md`); don't force-add
   them. Name them in the summary. Exit code 1 with no output means
   none are ignored; that is not an error.
2. If no paths remain, skip the commit and say why.
3. Stage the remaining paths in one command and commit:

```
git add -- <remaining paths from the Step 4 list>
git commit -m "chore: add solo-dev workflow files via /add-workflow"
```

Name only files Step 4 wrote. Never use `git add -A` or `git add .`,
and never list skipped files or `src/CLAUDE.md` / `tests/CLAUDE.md`
when no template existed for them: `git add` stops with "pathspec did
not match" on any path that isn't there, and an ignored path makes it
exit 1. Either way the commit doesn't happen.

## Step 6 — Final summary and next step

```
Workflow added to: <cwd>
Tier: <tier>
Files created: <list>
Files skipped: <list>

Next: /improve to audit and improve the project, or /clarify to scope new work.
```

---

**Notes:**
- This command intentionally does NOT create a GitHub remote or tag.
- This command intentionally does NOT copy any slash commands into `.claude/commands/` — globals handle everything.
- If the directory is genuinely empty (no code, no files besides .git), suggest the user use `/new-project` instead so they get the full scaffold.
