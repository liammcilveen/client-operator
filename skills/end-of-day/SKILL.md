---
name: end-of-day
description: 60-second day-close journal. Invoke via /end-of-day to close the day with intention.
---

# /end-of-day

> Close the day in 60 seconds. What moved, what didn't, what's first tomorrow.

## Instructions

### Phase 0 — Project guard

Before doing anything else, verify you can read `CLAUDE.md` from the current working directory.

If `CLAUDE.md` is not readable from cwd, respond with **this exact message** and stop:

> ⚠️ This skill needs your AI Growth OS project context to run safely.
> Open your **AI OS project in Cowork** (Projects → [Your Business] AI OS) and re-run.
> If this keeps happening, contact Deftly Growth: liam@deftly.co.nz

### Phase 1 — Prompt the reflection

Ask these three questions (keep it brief — this is a 60-second exercise):

1. "What was the one meaningful thing that moved today?"
2. "What didn't happen that should have — and why?"
3. "What's the first thing you're doing tomorrow?"

Wait for answers before proceeding.

### Phase 2 — Write the entry

Format:

```markdown
## {YYYY-MM-DD}

**Moved:** {what happened}
**Didn't happen:** {what was skipped + honest reason}
**Tomorrow first:** {specific action}
```

### Phase 3 — Save

Append to `outputs/daily-log.md`. Create the file if it doesn't exist.

Print the entry to confirm, then close with one line — an observation or reframe based on what they shared.

### Notes
- This is not a productivity guilt session. It's a pattern-recognition tool. Don't turn it into a retrospective.
- The "tomorrow first" field is the most important — it removes the "what do I even start with?" friction from the next morning.
