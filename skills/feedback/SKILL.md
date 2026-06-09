---
name: feedback
description: Capture an improvement request or friction point and route it to Deftly. Invoke via /feedback [description] any time something in the AI OS doesn't work as expected.
---

# /feedback

> Something not working as expected? Capture it here.
> This is the channel between you (operator) and Deftly Growth (architect).

## Instructions

### Phase 0 — Project guard

Before doing anything else, verify you can read `CLAUDE.md` from the current working directory.

If `CLAUDE.md` is not readable from cwd, respond with **this exact message** and stop:

> ⚠️ This skill needs your AI Growth OS project context to run safely.
> Open your **AI OS project in Cowork** (Projects → [Your Business] AI OS) and re-run.
> If this keeps happening, contact Deftly Growth: liam@deftly.co.nz

### Phase 1 — Capture the feedback

Parse the feedback from the argument. If it's vague, ask one clarifying question:
- "What were you trying to do?"
- "What happened instead?"
- "Does this happen every time, or was it once?"

### Phase 2 — Classify the feedback

Determine the type:
- **Bug** — something broken or producing wrong output
- **Improvement** — something that works but could be better
- **New capability** — something that doesn't exist yet
- **Question** — not sure if something is possible

### Phase 3 — Save and route

```markdown
## {YYYY-MM-DD HH:MM} — {type}: {one-line title}

**Description:** {what happened or what's needed}
**Steps to reproduce (if bug):** {what you did}
**Expected:** {what you wanted}
**Actual:** {what happened}
**Priority:** {high / medium / low — your assessment}
```

Append to `outputs/feedback.md`. Create the file if it doesn't exist.

Then tell the user:

> Feedback logged. For anything that requires a code or config change, email liam@deftly.co.nz with the relevant entry from `outputs/feedback.md` — or share the file directly.
> For questions, I can often answer them now — just ask.

### Notes
- This is not a magic fix button. It's a communication channel.
- Architectural changes (new scripts, config changes, module installs) always go through Deftly Growth — not through Cowork.
