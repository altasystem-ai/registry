---
name: stock-replenishment
description: Reviews stock from the exports and proposes what to reorder: reorder point (demand during lead time plus safety stock), economic order quantity as a guide, ABC classification, days of cover, and dead or slow stock. Use for "what should we reorder", "are we going to run out", "stock review", "reorder point", "too much stock", "dead stock", "réapprovisionnement". Not for placing the order (order-receiving drafts it, the owner issues it).
---

# Stock and replenishment

When the role `supply` is in the space, the forecast, the classes, safety stocks, reorder points and quantities are
computed there once (its document `replenishment-proposal`): this skill then reads the approved proposal, checks it
against open orders, minimum orders, pack sizes and price breaks, and turns it into order drafts with
`order-receiving`. Without a `supply` role, every step below is done here.

## Inputs to ask for

- The stock export: item, quantity on hand, unit cost, location, last movement date.
- Sales or consumption by item for the last 6 to 12 months (weekly if possible).
- Lead time per supplier (order to receipt, in days), MOQ and pack sizes, open orders not yet received.
- The holding rate and the cost of placing an order, if known (else 20 % a year and an estimate, marked).

## Steps

1. **ABC classification** on annual consumption value (quantity x unit cost): A = the items making about 80 % of the
   value (often 10 to 20 % of items), B = the next 15 %, C = the last 5 %. Review A weekly, B monthly, C quarterly.
   Critical items of `purchasing-setup` are treated as A whatever their value.
2. **Average daily demand** (d) and its variability (standard deviation of daily or weekly demand, sigma).
3. **Safety stock** = z x sigma_daily x square root of lead time in days. z: 1.65 for a 95 % service level (A and
   critical), 1.28 for 90 % (B), 1.04 for 85 % (C). Without data on variability: 50 % of demand during lead time,
   marked as a rule of thumb.
4. **Reorder point** = d x lead time + safety stock. Order when on hand + on order falls under it.
5. **Order quantity**: EOQ = square root of (2 x annual demand x cost per order / (unit cost x holding rate)), then
   rounded up to the MOQ and the pack size. EOQ is a guide: storage space, cash (ask `finance`), shelf life and
   price breaks may change it; say which one did.
6. **Days of cover** = on hand / d. Flag under the lead time (stockout before the next delivery can arrive) and over
   180 days for A and B items (cash tied up).
7. **Dead and slow stock**: no movement in 180 days (dead) or cover over 12 months (slow); value, and options ranked:
   use elsewhere, return to supplier, sell at a discount, write off (the last one decided with the accountant).

## Template

```markdown
# Stock review, YYYY-MM-DD (data up to YYYY-MM-DD)

To order now: n items, total ... Stockout risk before next delivery: n items.

## To order
| Item | Class | On hand | On order | Daily demand | Lead time | Safety | Reorder pt | Qty proposed | Supplier | Why this qty |

## Cover
| Item | Class | Days of cover | Flag |

## Dead and slow stock
| Item | Value | Last move | Proposed action |
Total tied up: ...

## Assumptions
Service levels, holding rate, cost per order, data gaps.
```

## Mistakes to avoid

- Using the average demand of a seasonal item: use the same season last year, or the last 8 weeks, and say which.
- Forgetting open orders: it doubles an order.
- A lead time taken from the quote rather than from actual receipts: use the actual median, and the slowest of the
  last five for critical items.

## Where it goes

`stock/YYYY-MM-DD.md`, then a knowledge document of kind `stock-status` (the items to order, the stockout risks,
the value of dead stock). Proposed orders become drafts with `order-receiving` once the lead says yes.
