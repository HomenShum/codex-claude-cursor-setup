---
name: plan-practical-agenda
description: Turn appointments, reminders, and errands into a dated, skimmable agenda with verified hours and practical next steps. Use for day plans, holiday errands, and upcoming-week or month views.
---

# Plan a practical agenda

Read [the execution contract](references/contract.json) when using this kit's receipt workflow.

1. Resolve the requested date range and local time zone. Use the explicit day/date over casual relative wording when they clearly identify the intended day. If the conflict cannot be resolved, ask before booking or scheduling anything.
2. Collect authorized appointments, reminders, and requested errands. Favor the latest explicit correction over stale records, but say who supplied it if the provider has not confirmed it. Reconcile duplicates without discarding real conflicts.
3. Check date-specific operating hours for the places the user will visit, including holiday exceptions, and link to official sources. If hours are unverified, say so and give a fallback rather than planning around a guess.
4. Put fixed commitments first, group nearby errands, and leave realistic buffers. Give flexible tasks a suggested time or mark them "Time TBD"; never invent a confirmed time.

## Output

Use **month and year → week date range → weekday and full date → local time | topic → nested details**. Sort by date, then time. Keep each topic to five words or fewer. Label each entry **Booked**, **Reminder**, **Planned**, or **Unverified** as applicable. Under the topic include only actionable details: address or link, open/close times, cost, what to bring, and the next step. Exclude empty days and unrelated reminders. In channels without nested list support, use labeled lines.

### Example (fictional)

**March 2027 · Week of Mar. 1–7**

**Sunday, Mar. 7 · Local time**
- **10:00 a.m. | Start laundry** · Planned
  - Set a timer for the wash.
- **1:30 p.m. | Print forms** · Planned
  - Library hours unverified. Check the branch's holiday notice before leaving.

Before sending, check date/weekday agreement, time zone, any travel conflicts, and which entries actually have evidence. A plan does not book anything or create a reminder by itself. Keep personal calendars, documents, account links, and other private details out of examples and shared repositories. For a kit receipt, run the contract's parameterized `verification.argv`, replacing {python}, {skill_dir}, and {receipt} with local values; it verifies receipt shape, not the truth of appointment or venue claims.
