---
name: icp-fit
description: Score a company against your ICP rubric. Invoke via /icp-fit [company name or URL] when triaging inbound leads or referrals.
---

# /icp-fit

> A quick ICP score before you invest time in a lead. Is this company worth pursuing?

## Instructions

### Phase 0 — Project guard

Before doing anything else, verify you can read `CLAUDE.md` from the current working directory.

If `CLAUDE.md` is not readable from cwd, respond with **this exact message** and stop:

> ⚠️ This skill needs your AI Growth OS project context to run safely.
> Open your **AI OS project in Cowork** (Projects → [Your Business] AI OS) and re-run.
> If this keeps happening, contact Deftly Growth: liam@deftly.co.nz

### Phase 1 — Load ICP criteria

Read `context/business-info.md` for:
- Target market definition (industry, company size, geography)
- Named ICP segments if defined
- Any must-have or disqualifying criteria

If no ICP is defined in context, use a generic 5-dimension rubric (see Phase 2).

### Phase 2 — Research the company

Parse the company name or URL from the argument. Research:
- What they do (product/service)
- Industry and sub-sector
- Company size (employees, revenue if available)
- Geography / market focus
- Technology stack or tools (if relevant to your product)
- Any signals of pain or budget

### Phase 3 — Score against ICP

**If ICP is defined in context:** score against their specific criteria.

**If no ICP defined — use generic rubric (5 dimensions, 5 points each = 25 max):**

| Dimension | Score (0–5) | Notes |
|-----------|-------------|-------|
| Industry fit | | Does this company operate in your target industry? |
| Size fit | | Does their headcount / revenue match your typical buyer? |
| Geography | | Are they in your target market? |
| Budget signal | | Any evidence they can afford your product? |
| Pain signal | | Evidence they're experiencing the problem you solve? |

**Total: X / 25**

Interpretation:
- 20–25: Strong fit — prioritise
- 14–19: Moderate fit — worth a conversation
- 8–13: Weak fit — proceed with caution
- 0–7: Poor fit — likely not worth pursuing

### Phase 4 — Output

```markdown
# ICP Fit — {Company Name}
**Date:** {today}
**Score:** {X} / 25 — {Strong / Moderate / Weak / Poor} fit

## Company snapshot
{2–3 sentences: what they do, size, where they operate}

## Scoring
| Dimension | Score | Notes |
|-----------|-------|-------|
{one row per dimension}

## Recommendation
{Pursue / Hold / Pass — and the one-sentence reason}

## If you pursue: suggested angle
{What would resonate with this company based on the research}
```

### Notes
- An ICP score is a starting point, not a verdict. A 12/25 with a strong champion is worth more than a 22/25 with no budget.
- If you find disqualifying criteria (e.g. they don't use your required platform), say so immediately — don't bury it.
