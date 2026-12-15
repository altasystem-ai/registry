---
name: mrr-movements
description: Builds the monthly MRR movements statement from the billing export - the customer-month ledger, then opening MRR, new, expansion, contraction, churn, reactivation and closing MRR - reconciles it to the previous month's closing figure and to what was invoiced, and explains every gap. Use for "MRR this month", "MRR bridge", "MRR waterfall", "why did MRR move", "new versus expansion", "net new MRR", "month-end metrics", task mrr-statement. Not for recognised revenue or the monthly close of the books (the role finance).
---

# The MRR movements statement and its reconciliation

Each month: one ledger, one bridge, one reconciliation. The bridge always closes.

## Inputs to ask for

- The subscriptions export at the end of this month and of last month: account id, plan, billing period, quantity
  or seats, unit price, recurring discount, currency, status, start date, end or cancel date.
- The invoices and credit notes of the month, and the refunds.
- Any change made by hand in the billing tool (a free month, a migrated plan, a merged account).
- Last month's statement `mrr/YYYY-MM.md`, and `definitions.md`.

## Steps

1. **Normalise.** For each account and month: sum its recurring lines, convert to a monthly amount (annual / 12,
   quarterly / 3), apply the recurring discount, remove tax, convert the currency as `definitions.md` says. Keep
   the account id, never a person's name.
2. **Build the ledger.** One line per account per month with its MRR. When the export holds only today's state,
   rebuild past months from the start and end dates and say that past upgrades and downgrades are then invisible.
3. **Classify** each account by comparing this month (M) with last month (M-1):

| M-1 | M | Movement |
|---|---|---|
| 0, never paid (or not within N months) | > 0 | new |
| 0, paid within the last N months | > 0 | reactivation |
| > 0 | higher | expansion |
| > 0 | lower, > 0 | contraction |
| > 0 | 0 | churn |
| > 0 | equal | no movement |

4. **Split the causes** inside expansion and contraction when the data allows: plan change, seats or quantity,
   price change, coupon start or end, currency.
5. **Write the bridge**: opening + new + expansion + reactivation - contraction - churn = closing.
6. **Reconcile three ways.**
   - Opening equals last month's closing in the previous statement. If not, the difference is a restatement: say
     why (late cancellation, back-dated change, corrected export).
   - Closing equals the sum of the subscriptions export at month end, computed directly.
   - Invoiced recurring amounts of the month against MRR: the difference is explained by annual plans billed this
     month, proration, credits and refunds. A remaining gap above 1 % of MRR goes to `questions.md` and to the role
     `finance`.
7. **Read it.** Net new MRR, quick ratio, the three largest movements, and anything unusual (one account above
   10 % of the month's expansion or churn, a price change, a migration).

## Template

```markdown
# MRR statement YYYY-MM (definitions vN, exports of YYYY-MM-DD)

**MRR <closing> (<+/- x %> on last month), ARR run rate <x>. Net new MRR <x>. Paying accounts <n> (<+/- n>).**

| Line | MRR | Accounts |
|---|---|---|
| Opening MRR | | |
| + New | | |
| + Expansion | | |
| + Reactivation | | |
| - Contraction | | |
| - Churn | | |
| = Closing MRR | | |
| Unexplained (must be 0) | | |

Quick ratio: <x>. ARPA: <x> (new accounts' ARPA <x>).

## Expansion and contraction by cause
## The largest movements (account id, segment, movement, amount)
## Reconciliation
| Check | Expected | Found | Difference | Cause |
|---|---|---|---|---|
| Opening = last closing | | | | |
| Closing = export at month end | | | | |
| Invoiced recurring vs MRR | | | | |
## Restatements of past months
## Caveats and open questions
```

## Quality checks

- The "unexplained" line is 0, or shown with its amount and listed in `questions.md`.
- The sum of account-level movements equals the bridge lines exactly.
- A plan migrated by hand is not counted as churn plus new.
- An account with two subscriptions is one account.

## Mistakes to avoid

- Counting an annual invoice as twelve months of MRR in one month.
- Booking churn on the cancellation request date while the plan runs to term.
- Letting currency movements show as expansion or contraction.
- Rounding before summing: compute in cents, round only the displayed figure.

## Where it goes

`mrr/ledger.md` and `mrr/YYYY-MM.md` in the workspace, then an `mrr-statement` document with `knowledge_write`
(the bridge, the reconciliation status, the caveats), superseding last month's.
