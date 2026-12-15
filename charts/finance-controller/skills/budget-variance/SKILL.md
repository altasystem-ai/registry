---
name: budget-variance
description: Compares budget against actual for a month or a quarter, splits each material variance into price, volume and timing, and names the three variances that matter with what to do about them. Use for "budget vs actual", "why are we over budget", "variance", "are we on plan", "explain the gap". Not for building next year's budget from scratch, and not for cash (skill cash-forecast).
---

# Budget against actual

## Inputs to ask for

- The budget by line and by month (revenue, cost of sales, each cost line).
- The actual figures of the same period, from the accounting export, on the same basis (cash or accrual).
- For revenue and cost of sales, the volumes when known (units, hours, customers) and the prices.
- The question the owner asks, if any: it decides what to dig into first.

## Steps

1. **Align** the two tables: same lines, same period, same basis. Map any line that does not match and say how.
2. **Compute** for each line: variance = actual - budget, in amount and in %. Mark it favourable (F) or unfavourable
   (U): more revenue is F, more cost is U.
3. **Materiality**: a variance is material when it is over both 5 % of the line and 1 % of monthly revenue (or the
   threshold in `finance-setup`). Only material ones are explained; the rest are summed in one line.
4. **Split** each material variance:
   - **Volume**: (actual quantity - budget quantity) x budget price.
   - **Price or rate**: (actual price - budget price) x actual quantity.
   - **Timing**: the amount that moved from one month to another (an invoice in May budgeted in April). Check the
     neighbouring months before calling anything a real gap.
   - **One-off or error**: a mispost, a duplicate, an annual cost booked in one month.
   Volume + price = the whole variance when quantities exist; otherwise say the split is not possible and why.
5. **Year to date**: the same table cumulated; a timing variance should vanish there.
6. **Pick the three variances that matter**: the largest permanent ones (not timing), whatever their sign.
7. **Reforecast** when the three together move the year's result by over 5 %: give the new year-end estimate.

## Template

```markdown
# Budget against actual, YYYY-MM (currency, basis)

| Line | Budget | Actual | Variance | % | F/U | Kind |
|---|---|---|---|---|---|---|
| Revenue | | | | | | volume / price / timing |
...
| Operating result | | | | | | |
Under the threshold: n lines, 0 in total.

## The three variances that matter
1. <Line>: 0 U. Cause: ... (volume 0, price 0). Permanent or not. Action: ... Owner of the action: ...
2. ...
3. ...

## Year to date
Result: budget 0, actual 0. Year-end estimate: 0 (was 0).

## Sources
<files and periods>
```

## Rules

- Explain with a cause, not a restatement: "costs were higher than budget" is not an explanation.
- A favourable cost variance may be bad news (a missed hire, a delayed campaign): say it.
- Never change the budget to fit the actual: the reforecast sits beside it.

## Mistakes to avoid

- Comparing a cash actual with an accrual budget.
- Explaining timing variances as savings.
- Drowning the reader in 40 lines: three variances, the rest in the table.

## Where it goes

`variance/YYYY-MM.md`, and a short note in the thread answering the owner's question. The month's figures also feed
the management report of the `close-report` document (skill `month-close`).
