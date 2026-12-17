# claude-solo-dev-project-improvement-workflow — Current Work Plan

The current arc of work. Updated when the arc changes, not every
session. For session-by-session state, see HANDOFF.md.

---

## Goal

Improvement pass (2026-12-16): the two slash commands and the README
say what the tools actually do, and /add-workflow's commit step works.

## Why this arc, why now

Batch /improve run on 2026-12-16; the 2026-10-01 audit's next review
(2026-12-30) was close. PR #1 (2026-12-11) fixed /ce:review in
improve.md only, and the sibling claude-solo-dev-workflow package
renamed its stale /ce:* references the same day, so the README here
lagged both.

## Business question this arc answers

Can the owner run /improve and /add-workflow on any repo without a
command failing or pointing at a tool that no longer exists?

## Tasks

- [x] README: /ce:review -> /ce-code-review (matches the sibling package)
- [x] README: describe install.ps1 accurately (skips existing commands
      unless -Force); /security-review is built into Claude Code
- [x] /add-workflow Step 5: stage only files Step 4 wrote; drop ignored
      paths with git check-ignore; skip an empty commit
- [x] Add HANDOFF.md, DECISIONS.md, FAILURES.md (from templates/)
- [x] Code review (ce-code-review, report-only) and fix its findings

## Out of scope for this arc

- improve.md Step 3g still names a data-science-reviewer agent that is
  not installed. improve.md is identical here, in the sibling package
  and in ~/.claude; change it in both repos together.
- Syncing templates/CLAUDE.md with the sibling's newer copy: the
  sibling says "work on main by default", which conflicts with the
  owner's worktree rule (see DECISIONS 2026-12-16).
- Tracking CLAUDE.md (gitignored on a public repo): owner call.
- The sibling's add-workflow.md has the same `git add` pathspec bug;
  fix it in that repo.
- A retained test for install.ps1 (no CI here; parse check run by hand).

## Definition of done for this arc

- [x] No `/ce:review` left in tracked files (`git grep ce:review` empty
      outside PLAN.md history)
- [x] README Quick start matches install.ps1's -Force/-DryRun behaviour
- [x] /add-workflow Step 5 never names a missing or ignored path; repro
      in a scratch repo exits 0
- [x] install.ps1 parses on Windows PowerShell 5.1 with 0 errors

---

## Arc history

When an arc completes, archive its goal, completion date, and outcome
here. Then start a new arc above. Provides continuity without bloating
the active plan.

### [Date completed] — [Goal]
- Outcome: [what shipped or what was decided]
- Tag: [git tag if one was created]

---

## Improvement history

Track when this project was reviewed and improved via /improve.
Each entry records what was found, what was fixed, and when to
check again.

<!-- Entries are added by /improve — don't delete this section -->

### 2026-10-01 — Audit (health check only)
- **Findings:** 1 critical, 5 important, 3 nice-to-have
- **Top concerns:** install.ps1 (README Quick start, Option A) fails to parse on Windows PowerShell 5.1, the only PowerShell on this machine: the file is UTF-8 without a BOM and its em dashes (lines 21, 61, 86, 87) decode as cp1252 curly quotes that end strings early. /improve Step 3g names /ce:review (now compound-engineering:ce-code-review) and an uninstalled data-science-reviewer agent, so both deep reviews get silently skipped; the installed ~/.claude/commands/improve.md is the same file. /add-workflow copies from this repo's templates first, which are older than the claude-solo-dev-workflow/workflow-package copies (missing "work on main" and the read-all-five-state-files session start).
- **Other items:** /add-workflow Step 5 `git add` names src/CLAUDE.md and tests/CLAUDE.md, which these templates never create, so the commit fails with "pathspec did not match". Commits 3e94889 and d75f49e claim wrap/log credential redaction and a CLAUDE.md secret policy that live only in ignored files (.claude/, CLAUDE.md) on a PUBLIC repo. The repo had no PLAN/HANDOFF/DECISIONS/FAILURES files (this PLAN.md is new). Nice: README misdescribes installer backups and credits /security-review to gstack; no parse/smoke check for install.ps1; leftover merged branch claude/xenodochial-kepler-989878 and empty .claude/worktrees dir.
- **Rule-11 review:** install.ps1 PS 5.1 parse failure: kept as critical (reviewer 1 confirmed facts, reviewer 2 confirmed severity).
- **Verified OK:** All 13 tracked files read. gitleaks history scan (5 commits) found no leaks; pre-commit gitleaks hook installed; .gitignore covers .env, keys, credentials, secrets. No large files; no branches unmerged against origin/master (on master at 3e94889, 0 ahead/0 behind). commands/improve.md matches the installed copy and the sibling package; templates PLAN/DECISIONS/FAILURES/HANDOFF match the sibling apart from line endings. README covers what/how/stack. Tests: no suite; PS 5.1 parse smoke check on install.ps1 FAILED (3 errors), -DryRun failed the same way (0 passed, 1 failed). Skipped: `pre-commit run --all-files` and a real install.ps1 run (writes outside repo); no DB tests apply (ports 5432-5434, 15432-15433 clear). Deep reviews: security and code-quality done manually (/security-review had no pending branch changes; /ce:review no longer exists); no data-correctness review (repo computes no numbers). Step 2 interview skipped (batch rule 5).
- **Action taken:** Audit only — no fixes this session
- **Next review:** 2026-12-30

### 2026-12-16 — Improvement pass
- **Trigger:** scheduled review (batch /improve run, no interview)
- **What was reviewed:** README, commands/improve.md, commands/add-workflow.md, install.ps1, templates, git hygiene, secrets (gitleaks history + tree), ce-code-review on the branch diff
- **What was fixed:** README /ce:review -> /ce-code-review; README installer and /security-review wording; /add-workflow Step 5 stages only files it wrote, drops ignored paths, skips empty commits; added HANDOFF/DECISIONS/FAILURES. Already fixed before this pass: install.ps1 PS 5.1 parse (2213e6c), improve.md /ce-code-review (c64fd61, PR #1).
- **Deferred:** improve.md data-science-reviewer reference (change with the sibling); templates/CLAUDE.md sync (doctrine conflict); tracking CLAUDE.md (owner); sibling add-workflow.md pathspec bug (other repo)
- **Next review:** 2027-01-13
