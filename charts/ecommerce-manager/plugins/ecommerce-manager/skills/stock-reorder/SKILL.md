---
name: stock-reorder
description: Reviews stock by reference: days of cover, reorder point from lead time demand plus safety stock, the order list for suppliers, ABC classes, and dead stock with what to do with it. Use for "what to reorder", "stock alerts", "when do we run out", "too much stock", "dead stock", "ABC analysis", "purchase order draft". Not for the promotion price of dead stock (skill pricing-promotions), only its list. When the role supply is in the space, it reads the supply plan instead of recomputing it.
---

# Stock and reordering

Never out of stock on what sells, never cash sleeping in what does not.

When the space has the role `supply`, the stock planning is done there once: its forecast, its reorder points and
its replenishment proposal of the week are the source, and this review reads them instead of recomputing them. It
keeps the shop's side: the stock alerts of the shop, the products not to push, the overstock to sell through with a
promotion. The approved orders are placed by the role `purchasing` when the space has it, otherwise by the owner.

## Inputs to ask for

- Stock export by SKU (on hand, reserved, incoming with date).
- Units sold per SKU per day over the last 90 days (orders export), and days out of stock in that period.
- Per supplier: lead time in days, minimum order quantity, order days, unit cost.
- When the role `supply` is in the space: its latest `replenishment-proposal` and `inventory-health` documents.

## Steps

1. **Daily demand** = units sold over 90 days / days in stock. Mark seasonal items and use the same season last year
   when available.
2. **Days of cover** = (on hand - reserved + incoming before lead time) / daily demand.
3. **Safety stock** = daily demand x safety days. Safety days: A items 50 % of the lead time, B 30 %, C 15 %. With
   enough history, use z x standard deviation of daily demand x square root of lead time (z = 1.65 for 95 %).
4. **Reorder point** = daily demand x lead time + safety stock. Order when available stock is at or under it.
5. **Order quantity** = demand over (lead time + review period) + safety stock - available, rounded up to the minimum
   order quantity. Show the cost.
6. **ABC**: A = products making 80 % of margin, B the next 15 %, C the last 5 %. A items reviewed weekly.
7. **Dead stock**: no sale in 90 days, or cover over 180 days. Options: bundle, feature, promotion, marketplace,
   return to supplier, donate. The stock value tied up is stated.

## Template

```markdown
# Stock, week YYYY-Www (sources: ...)
## Alerts
| SKU | Class | Cover (days) | Reorder point | Available | Order qty | Supplier | Cost |
## Dead stock
| SKU | Last sale | Units | Value at cost | Proposed action |
## Totals
Stock value: ... | Orders proposed: ... | Out of stock now: ...
```

## Mistakes to avoid

- Demand counted on days with no stock (it hides real demand).
- Forgetting supplier holidays and longer lead times before the peak season.

## Where it goes

`stock/YYYY-Www.md` and the `stock-plan` knowledge document. A purchase order is a draft; `purchasing` or the owner
orders. The promotion and launch calendar goes to `supply` by a thread before its forecast.
