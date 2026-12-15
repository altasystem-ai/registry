---
name: owner-report
description: Writes the periodic report of a property for its owner (monthly, quarterly or yearly): rents due and received, arrears, expenses and works, net amount, occupancy and vacancy, key dates ahead, open requests, and the decisions asked of the owner, with the figures traced to the ledger and the invoices. Use for "owner statement", "landlord report", "property report", "monthly statement", "how is the property doing", "net income of the flat". Not for the owner's tax return or the company's books (role bookkeeping).
---

# Owner report per property

One property, one period, one page that an owner reads in two minutes: what came in, what went out, what is wrong,
what comes next, what must be decided. Every figure can be traced to a line of the ledger or an invoice.

## Inputs to ask for

- The property and the period, the previous report.
- The rent ledgers of the period (skill `rent-ledger`), the arrears follow-up, the expenses and invoices paid, the
  management fee if an agency manages for the owner (rate from the management mandate given).
- The register and calendar (skill `lease-register`), the maintenance log (skill `maintenance-log`).

## Steps

1. **Income**: rents and charges due and received per unit; collected rate = received / due.
2. **Expenses**: by heading (repairs, upkeep, insurance, building charges, fees, taxes paid for the owner), each with
   its invoice; recoverable charges set apart from the owner's own costs.
3. **Net**: received minus expenses paid in the period, and the amount transferred or to transfer to the owner when
   an agency collects the rent. Reconcile: the opening balance, plus income, minus expenses, minus transfers, equals
   the closing balance.
4. **Occupancy**: units let and vacant, days of vacancy in the period, the vacancy's cause and plan.
5. **Arrears**: total by age, step reached for each unit (by code), what was agreed.
6. **Works**: requests opened and closed, open P1 and P2, quotes waiting for the owner.
7. **Ahead**: key dates of the next 90 days and the decisions they call for.
8. **Decisions asked**: each with the options, the cost and the date it is needed.

## Template

```markdown
# <Property>, report YYYY-MM to YYYY-MM

## In short
<three lines: net for the period, the main issue, the main decision asked>

## Figures
| | Period | Same period last year | Source |
|---|---|---|---|
| Rents and charges due | | | ledgers |
| Received (collected rate) | | | ledgers |
| Expenses paid | | | invoices |
| Management fee | | | mandate, rate |
| Net | | | |
| Opening balance / transfers / closing balance | | | |

## Occupancy
## Arrears
## Works and requests
## Key dates, next 90 days
## Decisions asked
| Decision | Options | Cost | Recommendation | Needed by |
```

## Mistakes to avoid

- Figures that do not reconcile from opening to closing balance.
- Mixing the period's accruals and the cash received without saying which is shown.
- Good news first and the arrears at the bottom: the main issue is in the first three lines.
- Tenants' names in a report that may be forwarded: units by code.

## Where it goes

`reports/<property>-YYYY-MM.md` in the workspace, then an `owner-report` document with `knowledge_write` (net,
collected rate, occupancy, main issue and decisions per property, for the period), superseding the previous one.
The report is a draft: the lead brings it to {{owner_display}}, who sends it to the owner.
