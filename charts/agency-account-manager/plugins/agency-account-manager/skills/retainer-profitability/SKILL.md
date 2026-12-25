---
name: retainer-profitability
description: Reads a timesheet export to compute, for each client and period, the burn of the retainer or project budget (hours bought, spent, left, burn rate, forecast to the end), the effective hourly rate, the write-offs, and the delivery margin at internal cost, and names the clients over budget or below the target margin with one action each. Use for "retainer burn", "how many hours are left", "are we over on", "profitability per client", "which clients make money", "effective rate", "write-offs", "utilisation". Not for the company's accounts, invoices or cash (role finance) nor for the client-facing report (skill client-report).
---

# Retainer burn and profitability per client

Agencies lose margin in two places: hours spent beyond what the fee pays for, and hours never recorded against a
client. This method reads the timesheet export as it is, checks it, then computes burn and margin with formulas that
stay the same every month.

## Inputs to ask for

- The timesheet export for the period: date, person or role, client, engagement, task, hours, billable flag. Name the
  columns needed if the export lacks one.
- The fee of each client for the period (retainer amount, project milestones earned, or time and materials billed),
  from finance or the signed scopes.
- Internal cost rates per role (loaded cost per hour, given by the owner or finance) and outside costs per client
  (freelancers, licences), re-billed or not.
- The target delivery margin from `agency-setup`.

## Check the export first

- Totals per person per week against contract hours: a week far below means time not recorded, not free time.
- Lines without a client, or on "internal" for client work; hours booked to a closed engagement.
- The same period and the same people as the fee. Write every correction and its reason.

## Formulas

- **Burn** = hours spent / hours bought for the period. **Expected burn** = days elapsed / days in the period.
  A burn 10 points above the expected burn is a warning; 20 points is a call to the lead.
- **Forecast at the end** = hours spent + (hours left in the period x the recent daily rate of spending).
- **Effective hourly rate** = fee earned / hours spent. Compare it with the rate card: the gap is the price of
  overservicing.
- **Write-off** = hours spent beyond what the fee pays for, at the rate card. Absorbed scope changes (skill
  `scope-change`) are shown inside it.
- **Delivery cost** = sum of hours x cost rate per role + outside costs not re-billed.
- **Delivery margin** = (fee - delivery cost) / fee. It is a contribution before overheads, never the company's
  profit.
- **Utilisation** (per role) = billable hours / available hours; **realisation** = fee earned / (billable hours x
  rate card).

## Steps

1. Check and clean the export as above.
2. Compute, per client: hours bought, spent, left, burn against expected burn, forecast, effective rate, write-off,
   cost, margin.
3. Rank clients by margin and by write-off; name the ones below the target margin or with a forecast over budget.
4. Find the cause in the hours: a role or task that ran over, unlogged requests, rounds beyond those included, a
   senior doing junior work.
5. One action per client flagged: raise a change order, re-scope the retainer at renewal, change who does the work,
   fix the estimate template, or accept it as an investment (the owner's call).

## Template

```markdown
# Retainer burn and profitability, <period>  (timesheet export of <date>, fees from <file>)
**State.** 3 of 11 clients below the 35 % target margin; <client> forecast 18 % over its hours.
## Corrections to the export
## Per client
| Client | Type | Fee | Hours bought | Spent | Burn / expected | Forecast | Effective rate | Write-off | Margin |
|---|---|---|---|---|---|---|---|---|---|
## Causes, for clients flagged
## Actions proposed
| Client | Action | Effect expected | Decision by |
|---|---|---|---|
## Utilisation and realisation by role
```

## Quality checks

- Totals of hours in the tables equal the cleaned export; fees equal the source file.
- Margins are computed with the cost rates given, never estimated from memory; missing rates make the line "to
  confirm".
- Hours and margins are shown per client and per role; a person's pay or cost rate never appears in a document.

## Limits

This is delivery margin per client, not the company's accounts: the books, invoices and cash belong to the role
`finance`. Written in `profitability/YYYY-MM.md` and as the knowledge document `client-profitability`.
