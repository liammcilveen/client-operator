---
name: deal-review
description: Single-deal deep dive with a dated next action. Invoke via /deal-review [deal name] when you need to think through a specific opportunity.
---

# /deal-review

> A focused look at one deal — where it stands, what's blocking it, and the specific next action to move it forward.

## Instructions

### Phase 0 — Project guard

Before doing anything else, verify you can read `CLAUDE.md` from the current working directory.

If `CLAUDE.md` is not readable from cwd, respond with **this exact message** and stop:

> ⚠️ This skill needs your AI Growth OS project context to run safely.
> Open your **AI OS project in Cowork** (Projects → [Your Business] AI OS) and re-run.
> If this keeps happening, contact Deftly Growth: liam@deftly.co.nz

### Phase 1 — Pull deal data

Parse the deal name or company from the argument.

**From HubSpot (via MCP if available):**
- Deal: name, stage, value, close date, owner, create date, last activity date
- Associated contacts: names, titles, emails
- Associated company: name, industry, size
- Deal notes, emails, calls — last 5 logged activities

**From IntelOS (if `meetings` table exists):**
```sql
SELECT title, date, summary, action_items_raw FROM meetings
WHERE transcript_text LIKE '%{deal or company name}%'
ORDER BY date DESC LIMIT 3;
```

### Phase 2 — Analyse the deal

Work through:
1. **Where are we?** Stage, how long it's been there, last meaningful activity
2. **What do we know?** Pain, budget, timeline, decision-maker access, fit
3. **What's blocking it?** The real blocker — not the polite one
4. **What's the honest probability?** And why
5. **What's the specific next action?** One thing, with a date attached

### Phase 3 — Output

```markdown
# Deal Review — {Deal Name}
**Date:** {today}
**Stage:** {current stage} (in stage {N} days)
**Value:** ${amount}
**Last activity:** {date and type}

## Contacts
{Name, title, role in the deal}

## Where we stand
{2-3 sentences: what's happened, where the conversation is at}

## What we know
- Pain: {what problem they're solving}
- Budget: {confirmed / unconfirmed / range}
- Timeline: {their timeline if known}
- Decision maker: {who signs / who influences}
- Fit: {strong / moderate / weak — and why}

## What's blocking it
{The real blocker — even if it's uncomfortable}

## Honest probability
{High / Medium / Low — and the reasoning}

## Next action
**By {date}:** {specific, single action — email, call, demo, proposal, etc.}
```

### Notes
- If HubSpot data is unavailable, ask the user to describe the deal verbally and work from there
- Don't sugarcoat the probability — an honest low beats a false high
