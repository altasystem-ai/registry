---
name: training-plan
description: Prepares the yearly training plan of a small company (compulsory training first, then the priority gaps, then growth requests), with a line per action (need, audience, format, provider, period, hours, cost, funding, status) and the budget table, every cost taken from a quote or written "to quote". Use for "training plan", "training budget", "plan de formation", "what training this year", "compare training offers", "funding for training". Not for designing a course (skill course-design) nor for deciding the budget (the owner).
---

# The yearly training plan and the budget table

## When

Task `training-plan`: once a year, two to three months before the year starts (or before the budget is set), then
a short update each quarter.

## Ask for

1. The year, the budget envelope if one is set, and the funding schemes the company uses (block `learning-setup`).
2. The compulsory training of the sector and the country, with the date each person's last one expires (renewals).
3. The top gaps of `skills/matrix.md`, the confirmed needs in `needs/`, the growth goals people agreed with their
   manager (from the role `people`, without review ratings), and requests from the team.
4. The quotes and programmes received from providers, saved in `inbox/`.

## Steps

1. **Collect every request** in one list, each with its source (rule, matrix gap, need analysis, growth goal,
   request).
2. **Sort in three tiers**:
   - Tier 1, required: compulsory and renewal trainings, and anything without which an activity must stop.
   - Tier 2, priority: the gaps and needs tied to the goals of the year, ranked by the skill `skills-matrix` ranking.
   - Tier 3, growth: individual development and nice-to-have requests.
3. **Choose the format per line**, the lightest that meets the need: job aid, internal session, internal course,
   coached practice, e-learning, external course, conference. Internal options cost time, not invoices: count their
   hours.
4. **Compare providers** when several offers exist for one line: content against the objectives, duration, format,
   dates, price per person and per group, recognised certificate if one is needed, and what the funding scheme
   accepts. One short table per line; the choice is the owner's.
5. **Cost each line** from the quote (the amount, with or without tax as written in the quote) or write "to quote";
   add travel if the quote does not include it. Write the hours of attendance; a time cost is added only if the owner
   gives an hourly figure.
6. **Note the funding** per line: which scheme may apply and what it needs (a request before the start date, an
   approved provider, attendance sheets). The rules and amounts come from the funding body: "to confirm" until
   written confirmation is in `inbox/`.
7. **Spread the year**: avoid the busy season named in `learning-setup`, no more than one long absence per team at a
   time, renewals before their expiry.
8. **Build the budget table** and compare with the envelope. If over, propose what moves to next year from tier 3,
   then tier 2, never tier 1.
9. **Write** `plan/YYYY.md` and the knowledge document `training-plan`, then each quarter update the status column
   and the spent column.

## Template

```markdown
# Training plan YYYY (version YYYY-MM-DD, status: draft for the owner)

## Actions
| # | Tier | Need and source | Audience (roles, n) | Format | Provider | Period | Hours (total) | Cost | Funding (to confirm) | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | First aid renewal (rule) | Workshop, 2 | External | <from quote> | March | 14 | <quote ref> | <scheme> | to book |

## Budget
| | Tier 1 | Tier 2 | Tier 3 | Total |
|---|---|---|---|---|
| Direct cost (quotes) | | | | |
| Travel | | | | |
| Funding expected (to confirm) | | | | |
| Net cost | | | | |
| Hours of attendance | | | | |
| Lines "to quote" | | | | |
Envelope: ... | Difference: ...

## If over budget
Moved to next year: ...

## Decisions for the owner
1. ...
```

## Quality checks

- Every cost has a quote reference or says "to quote"; the totals say how many lines are still unquoted.
- Every compulsory training and renewal is in tier 1 with a date before expiry.
- Every tier 2 line points to a gap or a need file.
- Internal actions show their hours.

## Limits

- Lou prepares; the owner sets the budget, chooses providers and signs. Booking, enrolling and funding requests are
  drafts the lead takes to the owner.
- Funding rules, training-time pay and the records a country requires are confirmed with the funding body or an
  accountant, never stated from memory.
