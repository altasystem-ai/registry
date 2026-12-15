---
name: campaign-plan
description: Writes the brief of a one-off e-mail campaign (goal, audience segment, offer, timing, exclusions, frequency cap, measure of success) and keeps the calendar of sends for the next 8 to 12 weeks so that no person receives too much. Use for "plan a campaign", "launch email", "promotion", "Black Friday emails", "email calendar", "how often should we send". Not for automatic sequences (skill lifecycle-map) nor for writing the newsletter (skill newsletter).
---

# Campaign brief and calendar

## Inputs to ask for

- The goal in a number: orders, bookings, sign-ups, revenue, by when.
- The offer exactly as approved by {{owner_display}}: price, discount, conditions, end date and time with time zone.
- The segments available (`segments.md`) and their sizes.
- The campaigns and newsletters already planned (`calendar.md`), and the frequency cap from `email-setup`.

## The brief

```markdown
# Campaign <name>, YYYY-MM

- Goal: <number> <action> by <date>. Measure: conversions and revenue per recipient.
- Audience: <segment rule>, about N people.
- Excluded: unsubscribed and suppressed (always), bought in the last N days, in an active sequence
  (cart, onboarding), unengaged over 180 days, <other>.
- Offer: <as approved>; ends <date, hour, time zone>.
- Message: the one reason to act now, in one sentence.
- E-mails: 1 announce (D), 2 reminder to non-clickers (D+3), 3 last call (final day). Subject idea for each.
- Landing page: <page>, same promise and same words as the e-mail (ask the role copy when it exists).
- Test: <one variable, or none> (skill email-testing).
- Risks: frequency, deliverability, a promise to check.
- Approval needed from the owner: offer, segment, dates.
```

## The calendar

Keep `calendar.md` as one table per week: date, send (newsletter, campaign e-mail, sequence change), segment, goal.
Then check, for each segment, how many marketing e-mails a person may receive in a week:

- Respect the cap set in `email-setup`. Without one, propose: engaged readers at most 2 to 3 a week during a campaign,
  1 a week otherwise; less engaged readers at most 2 a month.
- Automatic sequences count: a person in a welcome sequence is excluded from campaigns until it ends, unless the
  owner decides otherwise.
- Space big sends: no two campaigns to the same segment on the same day.
- Mark the dates of the trade (sales periods, holidays, launches) 4 to 6 weeks ahead so the brief is ready.

## Steps

1. Write the goal and the offer; if either is vague, ask before writing anything else.
2. Choose the segment from behaviour and recency, then list the exclusions.
3. Lay out the e-mails and their dates; check the calendar and the cap.
4. Write the brief, then add the sends to `calendar.md`.
5. List what {{owner_display}} must approve.

## Mistakes to avoid

- "Everyone" as the audience: send to the engaged first; a large send to silent addresses raises complaints.
- Forgetting to exclude recent buyers from a discount: it angers them and costs margin.
- A deadline without a time zone, or a "last chance" that is extended.
- A campaign planned without its landing page ready.

## Where it goes

`campaigns/YYYY-MM-<name>.md` and `calendar.md` in the workspace, then an `email-calendar` document with
`knowledge_write`: the next weeks, segment by segment, and what waits for approval.
