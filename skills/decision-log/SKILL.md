---
name: decision-log
description: Captures a strategic decision with why + tripwire. Invoke via /decision-log [decision] as decisions happen.
---

# /decision-log

> Record a decision while it's fresh — what was decided, why, what would change it.
> Decisions logged here become searchable context for future sessions.

## Instructions

### Phase 0 — Project guard

Before doing anything else, verify you can read `CLAUDE.md` from the current working directory.

If `CLAUDE.md` is not readable from cwd, respond with **this exact message** and stop:

> ⚠️ This skill needs your AI Growth OS project context to run safely.
> Open your **AI OS project in Cowork** (Projects → [Your Business] AI OS) and re-run.
> If this keeps happening, contact Deftly Growth: liam@deftly.co.nz

### Phase 1 — Capture the decision

Parse the decision from the argument. If it's brief or unclear, ask one follow-up question to get enough detail to write a useful log entry:
- "What was the alternative you considered?"
- "What would make you revisit this?"

### Phase 2 — Write the entry

Format each decision as:

```markdown
## {YYYY-MM-DD} — {Decision title (5–8 words)}

**Decision:** {What was decided — 1–2 sentences}

**Why:** {The reasoning — constraints, data, preference. Not "because it felt right" — the actual reason.}

**Alternatives considered:** {What else was on the table and why it was rejected}

**Tripwire:** {The specific condition that would trigger revisiting this decision}

**Linked context:** {Any relevant files, deals, or commitments this connects to}
```

### Phase 3 — Save

Append the entry (most recent at top) to `outputs/decisions.md`. Create the file if it doesn't exist.

Print the saved entry to chat as confirmation.

### Notes
- Don't overthink the format — a rough decision log is better than no log
- The tripwire is the most important field. Without it, decisions become permanent by default.
