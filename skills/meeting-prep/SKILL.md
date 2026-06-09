---
name: meeting-prep
description: Pre-meeting brief — company background, contacts, history, ICP fit. Invoke via /meeting-prep [name or "next"] before a call.
---

# /meeting-prep

> A quick pre-call brief. What you need to know before you walk into the room (or join the call).

## Instructions

### Phase 0 — Project guard

Before doing anything else, verify you can read `CLAUDE.md` from the current working directory.

If `CLAUDE.md` is not readable from cwd, respond with **this exact message** and stop:

> ⚠️ This skill needs your AI Growth OS project context to run safely.
> Open your **AI OS project in Cowork** (Projects → [Your Business] AI OS) and re-run.
> If this keeps happening, contact Deftly Growth: liam@deftly.co.nz

### Phase 1 — Identify the meeting

Parse the argument:
- If `next` or no argument: use the calendar MCP to find the next upcoming meeting
- If a name or company: search for it in HubSpot (via MCP) and/or the calendar

Confirm the meeting details: who, when, what (purpose/agenda if known).

### Phase 2 — Research the contact and company

**From HubSpot (if HubSpot MCP available):**
- Contact properties: name, title, company, lifecycle stage, last activity, notes
- Company properties: name, industry, size, website, last deal stage
- Open or recent deals with this company
- Any logged calls, emails, or meeting notes

**From IntelOS (if `meetings` table exists in `data/data.db`):**
```sql
SELECT title, date, summary, action_items_raw
FROM meetings
WHERE transcript_text LIKE '%{company or contact name}%'
ORDER BY date DESC LIMIT 3;
```

**From the web (if context is thin):**
- Quick search for the company — what do they do, recent news, size
- LinkedIn search for the contact if needed

### Phase 3 — Output the brief

```markdown
# Meeting Brief — {Contact Name} / {Company}
**When:** {date and time}
**With:** {names and titles}
**Purpose:** {agenda or goal, if known}

## About the company
{2-3 sentences: what they do, who they serve, size/stage}

## About the contact(s)
{Name, title, background — keep it to what's relevant for this meeting}

## Our history
{Any prior meetings, deals, or conversations — most recent first. "No prior history" if none.}

## Open deal / opportunity
{Current deal status if one exists. Stage, value, last action.}

## What they care about
{Based on prior conversations, notes, or context — what's their likely priority or pain point?}

## Suggested angles
{1-3 specific things to raise, ask, or address in this meeting}

## One question to ask
{The single most useful question you could ask in this meeting}
```

### Notes
- If there's no data on the contact or company, say so — don't fabricate context
- Keep the brief scannable — this gets read in the 5 minutes before the call
