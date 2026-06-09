---
name: follow-ups
description: Surface silent deals and contacts that need a nudge, then draft follow-up messages. Invoke via /follow-ups weekly to keep pipeline moving.
---

# /follow-ups

> Surface the deals and relationships going quiet — then draft the nudge.

## Instructions

### Phase 0 — Project guard

Before doing anything else, verify you can read `CLAUDE.md` from the current working directory.

If `CLAUDE.md` is not readable from cwd, respond with **this exact message** and stop:

> ⚠️ This skill needs your AI Growth OS project context to run safely.
> Open your **AI OS project in Cowork** (Projects → [Your Business] AI OS) and re-run.
> If this keeps happening, contact Deftly Growth: liam@deftly.co.nz

### Phase 1 — Find what's gone quiet

**From HubSpot (via MCP if available):**
Query for open deals with no activity in the last 7 days:
- Deals in active stages (not Closed Won / Closed Lost)
- Last activity date > 7 days ago
- Sort by last activity (oldest first)

Also check contacts with `Lead Status` of active/nurturing but no recent touch.

**If HubSpot MCP not available:** ask the user "Which deals or contacts haven't you heard from lately? Let me help you draft follow-ups."

### Phase 2 — For each silent deal/contact

For each one surfaced, draft a follow-up message that:
- Reads naturally — not salesy, not apologetic
- References the last interaction if known
- Has a clear, low-friction ask (a quick call, a yes/no, a date)
- Matches the brand voice in `context/brand-voice.md` if that file exists; otherwise: professional, direct, brief

### Phase 3 — Output

```markdown
# Follow-ups — {YYYY-MM-DD}

## Silent deals ({N} found)

### {Deal/Contact Name}
**Last activity:** {date}
**Stage:** {stage}
**Draft:**
> {email or message draft}

---

### {Deal/Contact Name}
...
```

Save to `outputs/follow-ups-{YYYY-MM-DD}.md`.

### Notes
- Do NOT auto-send anything. Drafts only — review before sending.
- Keep drafts short. Three sentences max.
- If there are more than 5 silent deals, flag that as a pipeline health issue in the output.
