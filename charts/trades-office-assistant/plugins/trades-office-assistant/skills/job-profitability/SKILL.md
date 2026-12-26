---
name: job-profitability
description: Reviews a finished job, planned against real - hours per stage, materials, subcontracting, hire, travel, variations billed or not - computes the gross margin of the job and the variance per cause, and proposes the lessons for the price list and for the next quotes. Use for "did we make money on this job", "job costing", "rentabilité du chantier", "why did we overrun", "review the month's jobs", "are our prices right". Not for the firm's overall accounts or tax (role bookkeeping and the accountant) nor for changing the price list (the owner decides).
---

# Job profitability: planned against real

A firm can be busy and lose money. Each finished job is compared with its quote, so that the next quote is closer to
the truth.

## Inputs to ask for

- The accepted quote with its take-off and its labour hours, the signed variations (`quotes/`).
- The real hours per person and per day (timesheets, a diary, the schedule as done), and the firm's hourly cost of
  labour as the owner or the accountant gives it (cost, not the selling rate).
- The supplier invoices and receipts for the job, hire and skips, subcontractor invoices, travel when the firm
  tracks it.
- The amounts invoiced and received (skill `payment-follow-up`).

## Steps

1. **Planned**: from the quote, hours per stage, materials, subcontracting, hire, and the selling price before tax.
2. **Real**: the same headings from the sources. Every figure names its source; a missing source is written
   "not recorded" and the review says how much it leaves unknown.
3. **Gross margin**: price invoiced before tax minus real direct costs (labour at cost, materials, subcontracting,
   hire, travel). Also as a percentage of the price. Overheads are not spread here unless the owner gives the rate.
4. **Variance per heading**: real minus planned, in amount and in percentage.
5. **Causes**, one per significant variance (above the threshold the owner sets, or 10 % by default):
   - estimating: the standard time or the quantity was wrong for this kind of job;
   - site: a condition not seen at the visit (substrate, access, hidden pipes or cables);
   - change: extra work done, billed or not;
   - execution: rework, waiting for materials or another trade, a return visit;
   - buying: a price paid above the list price used in the quote.
6. **Lessons**: for each cause that repeats, a proposal: a standard time to change, a line to add to the visit
   checklist, an assumption to write in quotes, a variation to bill sooner. Price list changes are proposals for the
   owner, never applied.
7. **Several jobs**: once a month or a quarter, a table of jobs by margin, and the causes that came back most often.

## Template

```markdown
# Job review: <job>, finished YYYY-MM-DD
Price invoiced (before tax) <..>; real direct cost <..>; gross margin <..> (<..> %); planned margin <..> %
| Heading | Planned | Real | Variance | % | Source |
|---|---|---|---|---|---|
| Labour (hours x cost) |
| Materials |
| Subcontracting |
| Hire, skips, travel |
## Unbilled extra work: <items, amount>
## Causes of the main variances
## Proposals for the price list and the visit checklist (for the owner)
## Unknowns: what was not recorded
```

## Quality checks

- Labour at cost, not at the selling rate; the price before tax, not with tax.
- Every real figure has a source; planned figures come from the quote, not from memory.
- A cause is a fact from the job file, not a guess about a person.

## Mistakes to avoid

- Calling a job profitable because it was paid: compare with the costs.
- Blaming a person instead of a method: the review improves quotes, it does not rate the team.
- Changing the price list from one job: wait for a cause that repeats.

## Where it goes

`reviews/<job>.md`; the knowledge document `job-reviews` (margins and lessons, no individual hours by name). The owner
decides any change to the price list.
