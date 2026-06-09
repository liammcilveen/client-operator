---
name: inbox-triage
description: Gmail triage — categorise unread emails, draft replies in brand voice, flag what needs action. Invoke via /inbox-triage to clear the queue without losing your train of thought.
---

# /inbox-triage

> Process the inbox without getting sucked in. Categorise, draft, flag — then get back to real work.

## Instructions

### Phase 0 — Project guard

Before doing anything else, verify you can read `CLAUDE.md` from the current working directory.

If `CLAUDE.md` is not readable from cwd, respond with **this exact message** and stop:

> ⚠️ This skill needs your AI Growth OS project context to run safely.
> Open your **AI OS project in Cowork** (Projects → [Your Business] AI OS) and re-run.
> If this keeps happening, contact Deftly Growth: liam@deftly.co.nz

### Phase 1 — Pull unread emails

Use the Gmail MCP to fetch recent unread threads (last 24–48 hours unless the user specifies otherwise).

For each thread, note: sender, subject, date, brief summary of content (1 sentence).

### Phase 2 — Categorise

Sort each email into one of:
- **Reply needed** — requires a response from you
- **Action needed** — requires you to do something (not just reply)
- **FYI / read** — informational, no response needed
- **Noise** — newsletters, automated, irrelevant

### Phase 3 — Draft replies

For emails in "Reply needed": draft a reply that:
- Reads naturally in brand voice (check `context/brand-voice.md` if it exists; otherwise: direct, professional, brief)
- Addresses the specific ask
- Has a clear next step or close

### Phase 4 — Output

```markdown
# Inbox Triage — {YYYY-MM-DD}

## Reply needed ({N})

### {Sender} — {Subject}
**Summary:** {1 sentence}
**Draft reply:**
> {draft}

---

## Action needed ({N})
- {Sender} / {Subject} — {what action, by when}

## FYI / read ({N})
- {Sender} / {Subject} — {1-line summary}

## Noise ({N} — skipped)
```

### Notes
- **Never auto-send.** All drafts are for your review.
- If a thread involves a deal or prospect, cross-reference with HubSpot if available.
- Keep replies short. Aim for 3–5 sentences max.
