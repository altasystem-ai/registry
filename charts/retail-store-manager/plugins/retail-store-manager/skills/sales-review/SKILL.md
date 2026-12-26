---
name: sales-review
description: Writes the weekly sales review of a physical shop from the till export, on one page: sales, tickets, average basket, units per ticket, conversion when the door counter is given, sales by hour, day and department, best and slow sellers by margin and sell-through, and three actions for next week. Use for "weekly sales", "how was the week in the shop", "till figures", "best sellers", "slow sellers", "basket", "conversion rate of the shop", "revue des ventes". Not for the online shop's report (role ecommerce) nor a stock forecast (role supply).
---

# The weekly sales review

One page, read in three minutes, ending with three actions. The week runs as the store setup says (Monday to Sunday
by default) and is compared to the same weekdays one year earlier (52 weeks back, 364 days, so Mondays face Mondays).

## Inputs to ask for

- The till export of the week **by line**: date, time, ticket number, item code, description, department, quantity,
  unit price, discount, line total, tax rate, payment type, refund or sale. A summary export is enough for totals but
  not for basket or hour analysis: say what is lost.
- The closing reports of each day (the till's end-of-day totals): they are the reference the review ties to.
- The stock on hand by item at the end of the week, with cost and price, and the units received during the week.
- The door counter by hour if the shop has one, and how it counts (in only, or in and out).
- Last week's review and, when available, the same week last year. The events of the week (weather, local event,
  closure, staff shortage, window change, markdown start).

## Steps

1. **Tie the totals.** Sum the lines per day and compare to the closing reports. A gap over 0.5 % is written at the
   top with the day; the review goes on, flagged.
2. **Sales excluding tax**, net of discounts and refunds. Keep gross sales, discounts and refunds visible on their own
   lines: a discount habit hides here.
3. **Tickets** = distinct sale tickets (refund-only tickets excluded). **Average basket** (average transaction value)
   = net sales / tickets. **Units per ticket** = units sold / tickets. **Average unit price** = net sales / units.
   The three explain each other: basket = units per ticket x average unit price.
4. **Conversion**, only when footfall is given: tickets / visitors. A counter that counts in and out is halved
   first; staff movements are removed when the setup says how. No counter: no conversion, never an estimate of it.
5. **By day and by hour**: sales and tickets per hour per weekday. Mark the three busiest hours and the quietest
   ones; they feed the rota (skill `staff-rota`).
6. **By department**: sales, share of total, gross margin (sales - cost of goods sold) and margin rate, change on
   last year. Sales per square metre per week when the floor area by department is known.
7. **Best sellers**: top 10 items by gross margin contribution, not by units, with units, sales, margin, stock left
   and **weeks of cover** = stock on hand / average units sold per week over the last 4 weeks. A best seller under 2
   weeks of cover goes to the lead for the role `purchasing` or `supply`.
8. **Slow sellers**: items with stock and no sale in 4 weeks, and items whose **sell-through** = units sold since
   receipt / units received is below the season's target for their age (from the setup, else ask). They feed the
   skill `markdown-plan`; this review only lists them.
9. **Compare** each headline figure to last week and the same week last year; flag a change over 10 % with its likely
   reason (event, weather, stock-out, markdown, window, staff). No reason found: say so.
10. **Three actions**, each with who does it and the figure that will show it worked next week.

## Template

```markdown
# Store, week YYYY-Www (sources: till lines ..., closing reports ..., stock ..., counter ...)
Ties to closing reports: yes / gap of ... on <day>

| Figure | This week | Last week | Change | Same week last year | Change |
|---|---|---|---|---|---|
| Net sales excl. tax | | | | | |
| Discounts / refunds | | | | | |
| Tickets | | | | | |
| Average basket | | | | | |
| Units per ticket | | | | | |
| Conversion (tickets / n visitors) | | | | | |
| Gross margin rate | | | | | |

What moved and why: ...
Busiest hours: ... | Quietest hours: ...

| Department | Sales | Share | Margin rate | Change on last year |
|---|---|---|---|---|

Best sellers (margin): | Item | Units | Sales | Margin | Stock | Weeks of cover |
Slow sellers: | Item | Received | Sold | Sell-through | Age (weeks) | Stock value at cost |

Three actions: 1. <action>, <who>, <measure>
```

## Rules

- Figures tie to the closing reports; a gap is written, never hidden.
- Tax included or excluded is stated once at the top and never mixed.
- Bad news first.
- A best or slow seller is judged on margin and stock, not on units alone.

## Mistakes to avoid

- Reading conversion from a counter that counts both directions without halving it.
- Comparing a week with a public holiday to a week without one, without saying so.
- Calling an item slow when it arrived three days ago.

## Where it goes

`sales/YYYY-Www.md` and the `store-sales-review` knowledge document (the headline table, what moved, three actions).
