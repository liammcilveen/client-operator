---
name: daily-brief
description: Morning business brief — overnight pipeline changes, today's meetings, anything stale. Invoke via /daily-brief at the start of the day.
---

# /daily-brief

> A one-screen brief at the start of your day. Overnight changes, meetings today, active outreach, anything stale.
> Designed to replace the cobbled-together "what happened overnight?" queries with a single command.

## Instructions

You are producing a **morning brief** — short, scannable, prioritised. The reader has 90 seconds. Get to the point.

### Phase 0 — Project guard

Before doing anything else, verify you can read `CLAUDE.md` from the current working directory. This skill is designed to run inside your **AI Growth OS** Cowork project.

If `CLAUDE.md` is not readable from cwd, respond with **this exact message** and stop:

> ⚠️ This skill needs your AI Growth OS project context to run safely.
> Open your **AI OS project in Cowork** (Projects → [Your Business] AI OS) and re-run.
> If this keeps happening, contact Deftly Growth: liam@deftly.co.nz

Do not improvise. Do not fabricate data. Do not partially run.

### Phase 0.5 — Session prime check

Check whether this conversation has already been primed — look for a `/prime` summary earlier in the chat, or evidence that `HISTORY.md` and `context/group/key-metrics.md` have already been read in this session.

**If not primed**, read these files now (load into context — don't summarise):
- `HISTORY.md` — last 3 entries
- `context/group/key-metrics.md` — current scoreboard (if it exists)

**If already primed**, skip and proceed. Don't re-read.

### Phase 1 — Detect installed modules

Query `data/data.db` to see which tables exist:

```sql
SELECT name FROM sqlite_master WHERE type='table' ORDER BY name;
```

Use this list to determine which sections to include in the brief. If `data/data.db` does not exist, skip all DB queries and note "No data modules installed yet" in the brief.

### Phase 2 — Read context + calendar

Run these in parallel:

- Read `context/group/key-metrics.md` if it exists — note the `Last updated` date
- Read most recent file in `outputs/coach/` — to know this week's commitments
- Read most recent file in `outputs/daily-brief/` if any — to know what was flagged yesterday
- Use the calendar MCP to list today's events (full day)

### Phase 3 — Query data (only for installed modules)

Run only the queries whose tables exist (from Phase 1):

**If `hubspot_pipeline_daily` exists:**
```sql
SELECT date, active_deals, pipeline_value_aud, closed_won_value_aud
FROM hubspot_pipeline_daily ORDER BY date DESC LIMIT 3;
```

**If `meetings` exists (IntelOS):**
```sql
SELECT title, date, summary FROM meetings
WHERE date >= date('now', '-1 day') ORDER BY date DESC LIMIT 5;
```

**If `sdr_call_log` exists (SDR Caller module):**
```sql
SELECT COUNT(*) calls,
  SUM(CASE WHEN disposition='qualified_booked' THEN 1 ELSE 0 END) booked,
  SUM(CASE WHEN disposition='qualified_callback' THEN 1 ELSE 0 END) callbacks
FROM sdr_call_log WHERE started_at >= date('now', '-1 day');
```

**If `intent_signals` exists (Signal Hunter module):**
```sql
SELECT intent_level, COUNT(*) n FROM intent_signals
WHERE status='new' GROUP BY intent_level ORDER BY n DESC LIMIT 3;
```

### Phase 4 — Output the brief

Print to chat using this exact shape:

```markdown
# Daily Brief — {YYYY-MM-DD}

**This week's commitments:** {one-line from latest coach session, or "no commitments logged"}

## Scoreboard (Δ overnight)
{If hubspot_pipeline_daily installed:}
- Pipeline: ${X} ({+/-} vs yesterday) | Active deals: N
- Closed Won this week: $X
{If not installed:}
- Pipeline: *HubSpot DataOS module not installed — install to see pipeline here*

## Today
- **Meetings:** {list from calendar MCP with times, or "no meetings today"}
{If sdr_call_log installed:}
- **SDR last 24h:** N calls, M booked, K callbacks
{If meetings table installed:}
- **New transcripts overnight:** {title and date, or "none"}

## Surfaced overnight
- {anything flagged from yesterday's brief worth following up}
- {data freshness warning if key-metrics.md is > 2 days old}
{If intent_signals installed:}
- **New buying signals:** {breakdown by intent level}

## Installed modules
{List each detected module and its last-updated date — green if fresh (<2 days), amber if stale}
{If no modules installed: "No data modules installed yet. Ask Deftly Growth about DataOS."}

## One thing to do first
{Pick the single highest-leverage action for the morning. Tie to a deal, commitment, or open follow-up if possible. Be specific.}
```

### Phase 5 — Save the brief

Write to `outputs/daily-brief/YYYY-MM-DD.md`. If today's file already exists, overwrite it — only the latest brief is useful.

Do NOT update HISTORY.md or any other file.

### Notes
- If `key-metrics.md` is more than 2 days stale, surface that loudly — it likely means a DataOS collector failed
- Do not fabricate pipeline numbers. If the data isn't there, say so
- Do not include analysis or advice — that's `/weekly-coach`'s job. This is just *what's true right now*
