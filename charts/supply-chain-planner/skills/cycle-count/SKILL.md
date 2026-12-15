---
name: cycle-count
description: Plans the stock counts (cycle counting by ABC class, or a full count) with the calendar, the count sheets and the rules of a blind count, then analyses the variances against the book stock: inventory record accuracy with tolerances by class, value of the variances, causes and the adjustments to propose. Use for "inventory count", "stock take", "cycle count", "count plan", "stock variance", "inventory accuracy", "inventaire tournant", "écarts d'inventaire". It changes no stock figure: adjustments are proposed and booked by a person.
---

# Inventory count plan and variance analysis

Every plan rests on the stock figure. Counting a few items often, by class, keeps it right without stopping the
company; a variance is a symptom whose cause is found and fixed.

## Inputs to ask for

- The item master with class, location (bin or shelf), unit and unit cost.
- People and hours available for counting, the days when stock does not move (or the cut-off rule), the number of
  locations.
- For an analysis: the count sheets (item, location, counted quantity, counter, time) and the book stock at the
  count time, with the movements not yet booked (receipts, shipments, returns).
- Whether a year-end count for the accounts is required: its rules come from the accountant.

## Plan

1. **Frequency by class** (from `abc-xyz`): A 4 to 6 times a year (or monthly for small catalogues), B 2 to 3
   times, C once. Add counts triggered by events: a negative stock, a stock-out the books did not foresee, a large
   variance last time, an item at zero in the books (quick to check).
2. **Calendar**: number of counts per year = sum over items of their frequency; divided by working days, the items
   per day. Spread the items so that each day mixes classes and stays within the hours available (a timed sample
   gives the minutes per location).
3. **Rules of the count**: blind count (the sheet shows no book quantity), cut-off (no receipt or shipment on the
   counted locations during the count, or noted with time), unit of count written, a second count by another person
   when the variance is outside the tolerance.
4. **Sheets**: per day, a list by location in walking order: location, item, description, unit, counted, counter,
   time, remark.

## Variance analysis

1. **Reconcile the cut-off** first: movements booked after the count but done before it, and the reverse.
2. **Tolerance by class** (defaults): A plus or minus 0 to 1 %, B plus or minus 2 %, C plus or minus 5 %, or a unit
   tolerance for items counted in units.
3. **Inventory record accuracy (IRA)** = items whose count is within tolerance / items counted. Targets: 95 % or more
   overall, 98 % or more on A items. Give it per class and its trend.
4. **Variance value** = (counted - book) x unit cost; gross (sum of absolute values) and net. A small net variance
   can hide a large gross one.
5. **Causes**, for each variance beyond tolerance after the recount: receipt not booked or booked twice, unit
   confusion (box and piece), wrong item picked, wrong location, damage or loss not recorded, returns not booked,
   suspected theft (handed to the lead, never named on a person). Group by cause and propose one fix per cause.
6. **Adjustments to propose**: item, location, book, counted, adjustment, value, cause. A person books them; large
   ones (threshold of `supply-setup`) are approved by {{owner_display}} first and checked with the role
   `bookkeeping` when the space has it, else with the accountant.

## Template

```markdown
# Count plan, YYYY (or YYYY-MM)
| Class | Items | Counts per year | Counts in total |
Items per working day: ... | Minutes per location (sample): ... | Rules: blind, cut-off ..., recount beyond tolerance

## Calendar
| Date | Locations | Items | Classes | Counter |

# Count results, YYYY-MM-DD
IRA: ...% (A ...%, B ...%, C ...%). Gross variance: ... Net variance: ...

## Variances beyond tolerance (after recount)
| Item | Location | Class | Book | Counted | Variance | Value | Cause | Fix |

## Adjustments proposed (to be booked by a person)
## Causes and fixes
## Trend of IRA
```

## Mistakes to avoid

- Showing the book quantity on the sheet: people find what they expect.
- Adjusting without a recount: a counting error becomes a stock error.
- Judging accuracy on the net value only.
- Counting while goods move without a cut-off rule.

## Where it goes

`counts/YYYY-MM-DD.md`, the count column of `items.md`, and the IRA in the next `stock-health` report and the
`sop-pack`. A year-end count for the accounts follows the accountant's instructions.
