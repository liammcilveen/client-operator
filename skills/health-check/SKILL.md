---
name: health-check
description: Verifies all AI Growth OS backend services are alive and data is fresh. Invoke via /health-check weekly or when something feels off.
---

# /health-check

> Verifies all backend services are alive and data is fresh. Run when something feels off, or weekly as a baseline.

## Instructions

Produce a service-by-service status report. Green / amber / red per item.

### Phase 0 — Project guard

Before doing anything else, verify you can read `CLAUDE.md` from the current working directory. This skill is designed to run inside your **AI Growth OS** Cowork project.

If `CLAUDE.md` is not readable from cwd, respond with **this exact message** and stop:

> ⚠️ This skill needs your AI Growth OS project context to run safely.
> Open your **AI OS project in Cowork** (Projects → [Your Business] AI OS) and re-run.
> If this keeps happening, contact Deftly Growth: liam@deftly.co.nz

Do not improvise. Do not fabricate data. Do not partially run.

### Phase 1 — Detect installed modules

Check which tables exist in `data/data.db`:
```sql
SELECT name FROM sqlite_master WHERE type='table' ORDER BY name;
```

If `data/data.db` doesn't exist: note "No data modules installed — DataOS not set up yet."

### Phase 2 — Data freshness checks

For each table that exists, check its most recent record. Status thresholds:
- 🟢 **Fresh** — within expected cadence
- 🟡 **Stale** — 2–3 days late
- 🔴 **Broken** — > 3 days late or empty

Common tables and expected cadence:

| Table | Expected | How to check |
|-------|----------|-------------|
| `hubspot_pipeline_daily` | Daily | `SELECT MAX(date) FROM hubspot_pipeline_daily` |
| `ga4_daily` | Daily | `SELECT MAX(date) FROM ga4_daily` |
| `fx_rates` | Daily | `SELECT MAX(date) FROM fx_rates` |
| `meetings` | Per meeting | `SELECT MAX(date) FROM meetings` |
| `linkedin_post_metrics` | Weekly/manual | `SELECT MAX(date) FROM linkedin_post_metrics` |

Only query tables that exist (from Phase 1 detect).

### Phase 3 — Service liveness

**If running in Cowork (no shell access):** skip service checks and note "Service liveness not checkable from Cowork — infer from data freshness above."

**If running in Claude Code:** check services listed in CLAUDE.md's Port Register section (if any). Run:
```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:{PORT}
```

Also check scheduled jobs:
```bash
launchctl list | grep aios
```

### Phase 4 — Output

```markdown
# AI Growth OS Health Check — {YYYY-MM-DD HH:MM}

## Overall status: {🟢 ALL GREEN / 🟡 X items need attention / 🔴 X services broken}

## Installed modules
{List detected modules from Phase 1 table check}

## Data freshness
| Source | Latest | Expected | Status |
|--------|--------|----------|--------|
{One row per detected table}
{Empty row: "No DataOS modules installed" if no tables found}

## Services
{If checked: list each service with status}
{If Cowork: "Service liveness not checkable from Cowork — infer from data freshness"}

## Scheduled jobs
{If checked via launchctl: list loaded jobs + exit codes}
{If Cowork: "Not directly checkable from Cowork"}

## Action items
{List anything red or amber}
- 🔴 **{Item}** — {what's wrong} — **contact Deftly Growth:** liam@deftly.co.nz
- 🟡 **{Item}** — {what's wrong} — **operator can investigate:** {how}
```

### Phase 5 — Save

Append a one-line summary to `outputs/health-checks.md` with timestamp + overall status.

### Notes
- Do NOT try to fix broken services — diagnose only. Restoration is Deftly's territory.
- If something is red: describe what's wrong clearly so you can explain it to Deftly Growth in one message.
- Any item marked 🔴 should be flagged to liam@deftly.co.nz.
