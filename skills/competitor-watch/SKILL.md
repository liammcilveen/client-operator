---
name: competitor-watch
description: Quarterly competitor positioning scan. Invoke via /competitor-watch to see what's changed in your competitive landscape.
---

# /competitor-watch

> A structured look at your competitive landscape — what's changed, what they're saying, where you stand.

## Instructions

### Phase 0 — Project guard

Before doing anything else, verify you can read `CLAUDE.md` from the current working directory.

If `CLAUDE.md` is not readable from cwd, respond with **this exact message** and stop:

> ⚠️ This skill needs your AI Growth OS project context to run safely.
> Open your **AI OS project in Cowork** (Projects → [Your Business] AI OS) and re-run.
> If this keeps happening, contact Deftly Growth: liam@deftly.co.nz

### Phase 1 — Identify competitors

Read `context/business-info.md` to identify:
- Your product/service
- Named competitors (if listed)
- Target market

If no competitors are named in context, ask: "Who are your top 2–3 competitors? I'll research them."

### Phase 2 — Research each competitor

For each competitor, search for recent activity (last 90 days):
- Website: positioning, pricing, features — what's changed?
- LinkedIn: recent posts, company news, hiring signals
- Review sites (G2, Capterra, Trustpilot if relevant): recent reviews, rating trends
- News: any funding, partnerships, product launches

### Phase 3 — Output

```markdown
# Competitor Watch — {YYYY-MM-DD}

## Summary
{1–2 sentences: what's the headline in your competitive landscape right now?}

## {Competitor Name}
**Positioning:** {how they describe themselves}
**Recent changes:** {anything new in last 90 days}
**Strengths vs you:** {where they're stronger}
**Weaknesses vs you:** {where you have the edge}
**Watch:** {one thing to keep an eye on}

---

## {Competitor Name}
...

## Implications for you
{2–3 specific things this research suggests you should do or stop doing}
```

Save to `outputs/competitor-analysis-{YYYY-MM-DD}.md`.

### Notes
- Focus on what's actionable. "They exist" is not useful. "They just launched X which competes directly with our Y" is.
- Flag any pricing changes immediately — pricing intel is time-sensitive.
