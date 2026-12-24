# claude-solo-dev-project-improvement-workflow — Handoff Log

Session-by-session state. Updated by /log mid-session and /wrap at
session end.

For durable choices, see DECISIONS.md.
For the current work arc, see PLAN.md.
For things that didn't work, see FAILURES.md.

---

## 2026-12-16 — /improve batch pass

**Started from:** origin/master e219901 (PR #1 merged: improve.md points at /ce-code-review).

**Branch / worktree:** `claude/improve-2026-12-16` at
`C:\Users\mssha\projects\reference\claude-solo-dev-project-improvement-workflow-improve-2026-12-16`.
Local commits only; not pushed, not merged.

**Did:**
- README: /ce:review -> /ce-code-review; installer wording (skips existing unless -Force); /security-review is built into Claude Code.
- /add-workflow Step 5: stages only files Step 4 wrote, drops ignored paths via git check-ignore, skips an empty commit.
- Added HANDOFF.md, DECISIONS.md, FAILURES.md from templates/.
- ce-code-review (report-only): 2 actionable findings (P3), both fixed.
- gitleaks history + tree: no leaks. install.ps1 parses on PS 5.1 (0 errors).

**State:** Branch green. The installed ~/.claude commands were not touched; improve.md here is identical to the installed copy. The installed add-workflow.md comes from the sibling package, not this repo.

**Needs you:**
1. Merge `claude/improve-2026-12-16` (MsShawnP remote, public repo).
2. Track CLAUDE.md or keep it gitignored on this public repo? Default: keep ignored.
3. templates/CLAUDE.md vs sibling: sibling says "work on main by default", which conflicts with the worktree rule. Which wins? Default: leave this repo's template alone.
4. Leftover local branch `claude/xenodochial-kepler-989878` (merged) and worktree `...-fix-ce-review-2026-12-11` (branch already on origin/master): delete when convenient.

**Next:** Port the add-workflow Step 5 fix to claude-solo-dev-workflow (same pathspec bug there and in ~/.claude/commands/add-workflow.md); then change improve.md Step 3g in both repos together.

---

## 2026-12-20 18:51

**What changed:** improve.md Step 3g names a general-purpose reviewer subagent (PR #3, 5e0bf63)

**Why:** OPEN-ITEMS #43: the data-science-reviewer it named is not installed, so the step was skipped silently. Changed with claude-solo-dev-workflow#9.

**State:** Both packages' improve.md match. Installed copy unchanged.

**Next:** Shawn runs /update-workflow (OPEN-ITEMS #28).

---

## 2026-12-24 10:42

**What changed:** Voice v3 replaces the Economist style bullet.

**Why:** Shawn approved voice v3 on 2026-12-23; it replaces the Economist voice.

**State:** `templates/CLAUDE.md` only; no code or figure changed.

**Next:** Nothing open from this change.

---
