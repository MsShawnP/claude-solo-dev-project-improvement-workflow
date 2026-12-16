# claude-solo-dev-project-improvement-workflow — Failure Log

What was attempted that didn't work, why it didn't work, and what was
tried next.

Lower bar than DECISIONS.md — capture failures even when they didn't
produce a durable rule. The whole point: future-you (or future-Claude)
shouldn't re-attempt dead ends because the lesson got lost.

---

## Format

### YYYY-MM-DD — [One-line failure description]

**Attempted:** [What was tried]

**Why it didn't work:** [Concrete reason]

**What we tried instead:** [The next attempt]

**Status:** Resolved / open / abandoned

**Tags:** [keywords for future text-search]

---

## Entries

### 2026-12-16 — Byte-level README edit with an LF-only assertion aborted

**Attempted:** A Python byte replace on README.md that asserted the file had no `\r`.

**Why it didn't work:** The index stores LF, but `core.autocrlf=true` checks files out as CRLF, so the assertion fired. `git ls-files --eol` shows `i/lf w/crlf` for every file.

**What we tried instead:** Replace without the assertion (bytes untouched except the match); autocrlf normalizes on commit. Check `git ls-files --eol` before any scripted edit here.

**Status:** Resolved

**Tags:** line endings, autocrlf, CRLF

### 2026-12-16 — First /add-workflow staging fix still failed on ignored files

**Attempted:** Told Step 5 to stage only created files and "leave out" an ignored CLAUDE.md.

**Why it didn't work:** ce-code-review showed `git add` on a named ignored path stages the rest but exits 1, so an agent stops before the commit. The list of created files was also never recorded.

**What we tried instead:** Step 4 keeps the list; Step 5 runs `git check-ignore` first and notes that its exit 1 with no output means nothing is ignored.

**Status:** Resolved

**Tags:** git add, check-ignore, add-workflow
