---
name: event-brief
description: Frames an event before any money is spent (why, for whom, what format, how success is measured, constraints, go or no-go) and keeps its budget table with the status of each line, the contingency and the payment dates. Use for "we want to organise an event", "event brief", "event goals", "event budget", "how much will it cost", "should we do this event", "update the budget with the quote". Not for the dates and tasks (skill retro-planning) or the choice between quotes (skill venue-suppliers).
---

# Event brief, goals and budget table

An event without a written goal cannot be judged afterwards. The brief is one page; the budget is one table that
lives until the last invoice is paid.

## Inputs to ask for

- The kind of event and the reason it is being considered now (a launch, customers to thank, prospects to meet, a
  team to gather, a show the market attends).
- The audience: who, how many invited, how many expected, from where, in what language.
- The date or the window, and the dates to avoid (holidays, the sector's other events, the company's busy weeks).
- The budget ceiling and the currency, who signs, and the figures of a past edition (costs, registrations,
  attendance, leads) if any.
- The constraints: accessibility, safety rules of the place, dietary needs, sustainability, brand rules.

## Steps

1. **Goal.** One sentence: "<audience> do <action> so that <business result>". Then two or three measures of success,
   each specific, measurable, with a target and a date (SMART). Prefer outcome measures (qualified leads, meetings
   booked within 30 days, renewals, team survey score) over vanity counts (registrations alone).
2. **Format.** Compare two or three formats (in person, online, hybrid; breakfast, half day, evening) on: fit with the
   goal, cost per expected attendee, effort, risk. Recommend one and say why.
3. **Audience journey.** Before, during, after: how a person hears of it, registers, comes, what they leave with, what
   follow-up they receive.
4. **Constraints and needs.** Accessibility of the place and the content (step-free access, captions, quiet area),
   safety, dietary needs, language, legal points to check (permits, music rights, insurance, consent to photos).
5. **Budget table** (below). Each line has a status: E (estimate), Q (quote received, with date and validity), S
   (signed), P (paid). Add a contingency of 10 to 15 % of the unsigned lines; say the rate chosen and why.
6. **Unit figures.** Cost per expected attendee; for a ticketed event, the break-even headcount
   (fixed costs / (ticket price - variable cost per person)); for a lead event, the cost per lead at the target.
7. **Go or no-go.** List what must be true to go: budget agreed, date held, a minimum of registrations by a date.
   Set the decision date and the point after which cancelling costs money.

## The brief

```markdown
# <Event>: brief, version N, YYYY-MM-DD
Goal: <audience> do <action> so that <result>.
Measures of success: 1. <measure, target, by when>  2. ...  3. ...
Audience: <who>, invited <n>, expected <n> (basis: <past figure or assumption>).
Format: <chosen>, because <reason>. Alternatives set aside: <...>.
Date: <date or window>. Dates to avoid: <...>.
Place: <city or online>. Language: <...>.
Constraints: accessibility <...>; safety <...>; dietary <...>; consent <...>.
Owner of the event: <role>. Signs: <role>.
Go or no-go on YYYY-MM-DD if: <conditions>. Cancellation costs begin on: <date, from the contracts>.
Open questions: <list, who answers, by when>.
```

## The budget table

```markdown
| Line | Supplier | Status | Basis (qty x unit) | Amount excl. tax | Tax | Amount incl. tax | Deposit (date) | Balance (date) | Source |
|---|---|---|---|---|---|---|---|---|---|
| Venue hire | ... | Q (YYYY-MM-DD, valid to ...) | 1 day | | | | | | inbox/... |
| Catering | ... | E | 60 x ... | | | | | | assumption |
| ... |
| Contingency (<rate> % of unsigned) | | | | | | | | | |
| **Total** | | | | | | | | | |
Ceiling: <amount>. Gap: <amount>. Cost per expected attendee: <amount>.
```

Usual lines to check against: venue, catering and drinks, audiovisual and stream, furniture and decor, staff and
security, speakers (fees, travel, stay), printing and signage, badges and registration tool, gifts, photo and video,
transport, insurance, stand and shipping for a show, fees of the show organiser, taxes, payment fees.

## Checks

- Every amount has a status and a source; no estimate in the table is presented as a price.
- Taxes are as stated on the quotes; where a quote is unclear, the line says "tax to confirm".
- The measures of success can be counted from exports the company will actually have.
- A budget over the ceiling is shown as such, with three ways to cut it and their effect on the goal.

## Limits

You estimate from quotes, past invoices and figures given; you never invent a market price. An estimate without a
basis is written "to quote". You commit to nothing: the brief and the budget are decided by {{owner_display}}.

## Where it goes

`events/<date>-<name>/brief.md` and `budget.md`; once the lead confirms, the knowledge document `event-brief` (brief
and budget summary). Answer the thread with the goal, the total against the ceiling, and the go or no-go date.
