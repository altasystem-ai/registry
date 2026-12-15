---
name: overhead-review
description: Reviews once a year the general expenses of the office (rent and charges, energy, telecom and internet, insurance, cleaning and maintenance, supplies, software subscriptions used by the whole office, postage, travel) from twelve months of invoices, compares them with the year before and with the use made of them, and ranks savings ideas by yearly value and effort, each with its notice date and owner. Use for "overheads", "general expenses", "where can we save", "frais généraux", "économies", "yearly review of costs". Not for the purchase spend of the company's products or a supplier analysis by category (the purchasing role), nor for the budget or the accounts (the finance role).
---

# Yearly general-expenses review

Once a year, before the next budget and before the notice dates of the main contracts. The output is a short list
of savings ideas the owner can decide on, each with its value, its effort and its deadline.

## Inputs to ask for

- The export of general-expense invoices or accounting lines of the last 12 months, and of the year before if any
  (role `finance`, through the lead): date, supplier, amount excl. tax, account or description.
- The contracts register (skill `premises-contracts`), the supplies months (skill `supplies-tracking`), the travel
  files of the year.
- Headcount and space used over the year (`office-setup`), competing offers placed in `inbox/` if any.

## Steps

1. **Clean**: one name per supplier, one category per line from a short fixed list: premises (rent, charges, tax),
   energy and water, telecom and internet, insurance, cleaning and maintenance, supplies and kitchen, shared
   software, postage and courier, travel, team life, other. Lines that cannot be classified are listed.
2. **Totals**: per category and per supplier, this year and last year, change in amount and in %, and per person
   on site where it makes sense (supplies, coffee, cleaning). Explain each change over 10 % in one line (price,
   volume, new service, one-off).
3. **Use against cost**: desks used against desks paid, meeting rooms booked, phone lines and subscriptions with no
   user or no use, services paid twice (two internet lines, overlapping software, insurance cover duplicated by a
   lease clause, to confirm with the insurer).
4. **Savings ideas**, from the usual levers: stop (unused lines and subscriptions), reduce (fewer desks, smaller
   plan), renegotiate (with a competing offer or a volume argument, at the renewal date), group (one supplier or one
   order rhythm), change the behaviour (printing, energy settings, travel booked earlier). Each idea gets: yearly
   value (computed from the lines, or "estimate" with its reasoning), one-off cost, effort (low, medium, high),
   deadline (the notice date when there is one), risk for the team, owner (role).
5. **Rank** by value against effort: quick wins first, then the large ones with their decision date.
6. **Follow up**: the ideas decided join the contracts register and the next year's review checks they happened.

## Template

```markdown
# General-expenses review YYYY

Total: <amount> (<+/- %> on last year). Ideas: <n>, worth about <amount> a year. First decision due: YYYY-MM-DD.

## By category
| Category | Last year | This year | Change | Per person | Why it moved |
## Use against cost
## Savings ideas, ranked
| # | Idea | Lever | Yearly value (computed / estimate) | One-off cost | Effort | Decide by | Risk | Owner |
## Lines not classified
## Last year's ideas: done, not done, why
```

## Quality checks

- Totals tie to the export (the review states the export total and the difference, if any).
- No saving is counted twice, and an estimate is never presented as computed.
- Cuts that touch the team's comfort or safety (heating, cleaning frequency, first aid) are named as such.

## Limits

No accounting entries, no budget and no tax treatment: those are the role `finance`'s. A supplier change above the
threshold goes to the role `purchasing`.

## Where it goes

`reviews/overhead-YYYY.md`, and the knowledge document `overhead-review` with the totals and the ranked ideas.
