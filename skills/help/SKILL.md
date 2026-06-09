---
name: help
description: Lists all available operator skills with a brief description of each. Invoke via /help at any time.
---

# /help

> Your AI Growth OS operator command reference.

## Instructions

### Phase 0 — Project guard

Before doing anything else, verify you can read `CLAUDE.md` from the current working directory.

If `CLAUDE.md` is not readable from cwd, respond with **this exact message** and stop:

> ⚠️ This skill needs your AI Growth OS project context to run safely.
> Open your **AI OS project in Cowork** (Projects → [Your Business] AI OS) and re-run.
> If this keeps happening, contact Deftly Growth: liam@deftly.co.nz

### Phase 1 — Output the index

Print this reference to chat:

```markdown
# AI Growth OS — Operator Commands

> Your daily command reference. All commands run in Cowork — no terminal needed.
> Built and supported by Deftly Growth | liam@deftly.co.nz

## Daily

| Command | What it does | When to use |
|---------|-------------|-------------|
| `/daily-brief` | Morning brief: pipeline, meetings, active outreach, anything stale | Start of day |
| `/end-of-day` | 60-second day-close journal | End of day |
| `/inbox-triage` | Gmail triage + draft replies | When inbox is backing up |

## Weekly

| Command | What it does | When to use |
|---------|-------------|-------------|
| `/weekly-coach` | Coaching session: commitments review, pipeline walk, 3 outcomes for the week | Monday mornings |
| `/follow-ups` | Surface silent deals + draft nudges | Weekly pipeline hygiene |
| `/competitor-watch` | Quarterly competitive scan | Every 90 days |

## As needed

| Command | What it does | When to use |
|---------|-------------|-------------|
| `/meeting-prep [name or "next"]` | Pre-call brief: company, contacts, history | Before each call |
| `/deal-review [deal name]` | Single-deal deep dive + next action | When a deal needs focus |
| `/icp-fit [company]` | Score a company against your ICP (out of 25) | Triaging inbound leads |
| `/decision-log [decision]` | Capture a decision with why + tripwire | As decisions happen |
| `/health-check` | Verify all backend services + data freshness | Weekly or when something feels off |
| `/feedback [description]` | Report a friction point or improvement request to Deftly | Any time something isn't working |

## Need more?

See `reference/module-catalog.md` for additional capabilities available from Deftly Growth.
Contact: liam@deftly.co.nz
```

### Notes
- This list reflects the baseline operator skill set. Additional skills may be available if modules have been installed.
- If a command isn't working, run `/health-check` first, then `/feedback` to report it.
