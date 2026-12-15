---
name: treasurer-dashboard
description: Builds the treasurer's simple dashboard of a small association from a ledger export (checks the export, maps accounts to a few income and spending lines, budget against actual with variances, cash and reserves in months of spending, restricted funds and their balance, money awaited and bills due, three alerts) for the board and the treasurer. Use for "treasurer's dashboard", "budget vs actual", "where are we on the budget", "how many months of reserves", "restricted funds", "cash position", "tableau de bord du trésorier", "suivi budgétaire", "fonds dédiés", "trésorerie de l'association". Not for keeping the books or closing the accounts (roles bookkeeping and finance).
---

# The treasurer's simple dashboard

A board needs one page each month or quarter: is the association within its budget, how long can it pay its bills,
which money is promised to a purpose. The dashboard reads the ledger as given; it keeps no books and changes no entry.

## Inputs to ask for

- The ledger export for the year to date: date, account number and name, label, debit, credit, and any analytic code
  (activity, project, restricted fund).
- The bank and cash balances at the period end, as statements show them.
- The budget voted by the assembly or the board, by line.
- The list of restricted funds (grants or gifts given for a purpose) with their amount and conditions.
- Grants and fees awaited, and bills due, if the treasurer keeps them.

## Step 1: check the export

1. Total debits equal total credits; if not, stop and report the gap.
2. The period covered is the one asked; no month missing.
3. The bank accounts' balances in the ledger match the statements at the period end; differences are listed, not
   corrected.
4. Lines with no account or an unknown account are listed.

## Step 2: the mapping

Map each account to a short list of lines, once, with the treasurer's agreement, and keep it in the dashboard file:

- **Income**: membership fees, gifts, grants, sales and services, events, other.
- **Spending**: by nature (staff, premises, activities and supplies, communication, insurance and fees, other) and, if
  the ledger has analytic codes, by activity.

The chart of accounts and its rules belong to the country and to the accountant: the mapping groups accounts as they
are and never reclassifies an entry.

## Step 3: the dashboard

```markdown
# Treasurer's dashboard, period to YYYY-MM-DD (ledger export of YYYY-MM-DD)

## Headline
- Result to date: income x, spending y, surplus or deficit z.
- Cash at period end: x (bank statements of YYYY-MM-DD).
- Reserves: n months of spending (free cash / average monthly spending over the last 12 months or year to date).
- Restricted funds unspent: x, held within the cash above.

## Budget against actual
| Line | Budget year | Budget to date (pro rata or as phased) | Actual to date | Variance | Variance % | Note |
|---|---|---|---|---|---|---|

## Restricted funds
| Fund | Purpose | Received | Spent on purpose | Balance | End date | Report due |
|---|---|---|---|---|---|---|

## Money awaited and bills due (next 3 months)
## Three alerts
## Checks: totals balanced yes / no; bank reconciled yes / differences listed; lines unmapped n
```

- **Free cash** = cash minus unspent restricted funds minus bills due. A positive cash balance that is all
  restricted is shown as such.
- **Budget to date**: pro rata by months unless the treasurer gives a phasing (fees received at renewal, an event in
  one month); say which.
- **Variances** worth a note: above a threshold the treasurer sets (for example a share of the line or an amount),
  written once in the file.

## Step 4: the alerts

At most three, in order: a restricted fund spent on something else or near its end date with money unspent; free cash
below the reserve level the board set (or below three months of spending when none is set, labelled as a common
rule of prudence, not a norm); a line above its budget with months still to run; a grant or fee awaited late. Each
alert names the figure, its source and the decision the board may need.

## Rules

- The dashboard never edits the ledger, never moves money between funds, never decides the use of a restricted gift.
- Figures are rounded the same way throughout; totals are computed from the lines shown.
- The annual accounts, their presentation rules and any audit stay with the treasurer, the role `finance` and the
  accountant; differences found here go to them.

## Mistakes to avoid

- Counting a grant promised but not received as cash.
- Comparing the year to date with the full-year budget.
- A page of thirty lines: the board reads six to ten.

## Where it goes

`treasury/dashboard-YYYY-MM.md` in the workspace, a short note in the thread, then a `treasurer-dashboard` document
with `knowledge_write` (headline, budget used, reserves in months, restricted funds balance, alerts), superseding the
previous one.
