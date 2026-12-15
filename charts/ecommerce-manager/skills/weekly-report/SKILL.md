---
name: weekly-report
description: Writes the weekly shop report on one page from the week's exports: revenue, orders, average basket, conversion, returns, top and flop products, stock alerts, and three actions for next week. Use for "weekly report", "how was the week", "shop figures", "weekly review", "Monday report". Not for a full funnel diagnosis (skill conversion-review).
---

# The weekly shop report

One page, read in two minutes, ending with three actions. Monday to Sunday.

## Inputs to ask for

- Orders export of the week (date, order, total with and without tax, shipping, discount, channel, status).
- Funnel export (sessions, orders) and returns of the week; the stock alerts (skill stock-reorder).
- Last week and the same week last year when available.

## Steps

1. **Revenue** without tax, net of discounts and refunds; **orders**; **average basket** = revenue / orders.
2. **Conversion** = orders / sessions, with the sessions.
3. **Returns**: units and value returned this week, rate on the units sold four weeks ago when the window is long.
4. **Compare** each figure to last week and last year; flag a change over 15 % with its likely reason (campaign,
   stock-out, price, seasonality). No reason found: say so.
5. **Top 5 and flop 5** by margin contribution; a flop is a product with traffic and no sale, or high returns.
6. **Stock alerts**: A items under their reorder point, best sellers under 14 days of cover.
7. **Three actions**, each with an owner and a measure for next week. Not more.

## Template

```markdown
# Shop, week YYYY-Www (sources: ...)
| Figure | This week | Last week | Change | Last year |
|---|---|---|---|---|
| Revenue excl. tax | | | | |
| Orders | | | | |
| Average basket | | | | |
| Conversion (of n sessions) | | | | |
| Returns | | | | |
What moved and why: ...
Top 5: ... | Flop 5: ...
Stock alerts: ...
Three actions: 1. <action>, <who>, <measure>
```

## Rules

- Figures tie to the orders export; a gap is written, not hidden.
- Bad news first.

## Where it goes

`reports/YYYY-Www.md` and the `shop-report` knowledge document.
