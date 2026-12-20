# claude-solo-dev-project-improvement-workflow — Decisions Log

Permanent record of choices that should survive session turnover.
If a decision is reversed, strike it through and add the replacement
below — don't delete.

---

## Format

Each entry:
- **Date** — when decided
- **Decision** — one sentence, imperative voice
- **Why** — the reasoning, including what was tried and rejected
- **Scope** — what this applies to (file, chunk, deliverable, or "global")
- **Do not** — explicit anti-instructions, if any

---

## Workflow files

### 2026-12-16 — Create HANDOFF, DECISIONS and FAILURES from this repo's own templates/
- **Why:** The batch /improve rule says create missing workflow files from the repo's own pattern. This repo ships templates/ for exactly these files, so they were the pattern.
- **Scope:** HANDOFF.md, DECISIONS.md, FAILURES.md

### 2026-12-16 — Leave CLAUDE.md gitignored (safe default for the owner)
- **Why:** .gitignore has excluded CLAUDE.md since ad6d80b, on a PUBLIC repo. The file holds only a design-system pointer and a no-secrets rule, but starting to publish it is a visibility call, which belongs to the owner.
- **Scope:** CLAUDE.md, .gitignore

## Slash commands

### 2026-12-16 — Keep commands/improve.md byte-identical to the sibling and the installed copy
- **Why:** improve.md here, claude-solo-dev-workflow/workflow-package/slash-commands/improve.md and ~/.claude/commands/improve.md match exactly (checked 2026-12-16). The stale data-science-reviewer reference in Step 3g is real but small and skipped gracefully; editing one copy would start drift between the two packages.
- **Scope:** commands/improve.md
- **Do not:** edit improve.md in only one of the two repos; change both in the same pass so the copies stay identical.

### 2026-12-16 — Do not sync templates/CLAUDE.md with the sibling's newer copy (safe default)
- **Why:** The sibling's template adds "Work on main branch by default. Do not create worktrees", which conflicts with the owner's global rule (worktree per change, then merge when gated). Doctrine that conflicts with itself is the owner's call.
- **Scope:** templates/CLAUDE.md

### 2026-12-16 — /add-workflow stages files by explicit path, after git check-ignore
- **Why:** The old step named seven fixed paths; two are never created from this repo's templates, so `git add` failed with "pathspec did not match" and committed nothing. Code review then found that an explicitly named ignored path makes `git add` exit 1. Step 4 now keeps a list of files it wrote; Step 5 drops ignored ones and stages the rest in one command.
- **Scope:** commands/add-workflow.md Steps 4-5
- **Do not:** replace the explicit paths with `git add -A` or `git add .`; that would sweep unrelated work into the workflow commit.

### 2026-12-20 — improve.md Step 3g names an installed reviewer

- **Decision:** Step 3g's data review spawns a general-purpose reviewer subagent with the checklist, instead of the uninstalled data-science-reviewer agent. Changed in claude-solo-dev-workflow in the same pass (its PR #9), so the two copies still match.
- **Why:** OPEN-ITEMS #43 (2026-12-20). The old step was skipped silently on every run.
