---
name: weekly-numbers
description: Writes the weekly numbers of a restaurant, café or bakery from the till report, the purchases, the stock counts and the hours worked - covers, net sales, average ticket, seat turnover, actual food and beverage cost percentage, labour cost percentage, prime cost, and the gap with the targets, last week and the theoretical food cost - on one page with the three things to look at. Use for "weekly numbers", "flash report", "how was the week", "food cost this week", "labour cost", "average ticket", "covers", "prime cost". Not for the cost of one dish (skill recipe-costing) or the books and tax (role bookkeeping).
---

# The weekly numbers of a restaurant

One page, every week, the same lines, so that a drift shows within days and not at the accountant's year end.

## Inputs to ask for

- The till report of the week: net sales (without tax) by category (food, drinks, takeaway, retail), covers or
  tickets, by day and service if possible, comps, voids, discounts.
- The purchases of the week by category (food, drinks), from invoices or from the role `bookkeeping`.
- The stock counts at the start and the end of the week (at least for food and drinks of class A).
- The hours worked by role and the rates (or the labour cost the payroll gives), staff meals, transfers between
  kitchen and bar.
- The targets of the setup block and the theoretical food cost (skill `recipe-costing`).

## Definitions

- **Covers**: guests served (a bakery or a café counts tickets; say which).
- **Average ticket** (spend per head) = net sales / covers; or per ticket for counter service.
- **Seat turnover** = covers / seats, per service.
- **Actual food cost** = opening food stock + food purchases - closing food stock - staff meals and transfers out +
  transfers in. **Food cost %** = actual food cost / net food sales. Same for drinks.
- **Labour cost %** = labour cost (wages plus employer charges as the owner gives them) / net sales.
- **Prime cost** = food and drink cost + labour cost; **prime cost %** = prime cost / net sales.
- **Variance** = actual food cost % - theoretical food cost %. A gap of more than one or two points points to waste,
  portioning, theft, missed invoices or recipe sheets out of date.

## Steps

1. Check the inputs are for the same dates; a count taken on a different day is noted.
2. Compute the lines; compare with the target, last week and the average of the last four weeks.
3. Explain the largest gap with what the files show (a delivery counted twice, a price rise, an event week, a closed
   day). What the files cannot show is a question for the team.
4. Pick three things to look at next week, each with who acts.

## Template

```markdown
# Week YYYY-Www: numbers  (YYYY-MM-DD)

**Answer.** Net sales <amount> (<+/-x>% vs last week), prime cost <x>% (target <y>%). Look at: <one line>.

| Line | This week | Last week | 4-week avg | Target |
|---|---|---|---|---|
| Covers (or tickets) |
| Net sales: food / drinks / other |
| Average ticket |
| Seat turnover, lunch / dinner |
| Food cost % (actual) / theoretical / variance |
| Drinks cost % |
| Labour hours, labour cost % |
| Prime cost % |
| Comps, voids, discounts |

## What explains the gaps (from the files)
## Three things to look at next week (who)
## Data missing or uncertain
```

## Quality checks

- Sales without tax everywhere; the same definitions every week (a change of method is written at the top).
- Food cost uses counts, not purchases alone; when no count exists, the line says "purchases only, not a food cost".
- Every figure names its file.

## Limits

- These are management numbers, not the books: the role `bookkeeping` and the accountant keep the accounts and tax.
- Pay comes from the payroll; the planned labour of the rota is only a forecast.

## Where it goes

`numbers/YYYY-Www.md`, and the table and the three points as the knowledge document `weekly-numbers`.
