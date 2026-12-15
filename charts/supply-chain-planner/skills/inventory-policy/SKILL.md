---
name: inventory-policy
description: Builds the stock policy worksheet of each item with every formula shown: demand during lead time, safety stock (demand and lead time variability, service level), reorder point, economic order quantity rounded to minimums and packs, periodic review order-up-to level, maximum stock and target cover. Use for "safety stock", "reorder point", "EOQ", "how much to order", "min max", "service level", "stock de sécurité", "point de commande". Not for this week's orders (skill replenishment-proposal).
---

# Safety stock, reorder point and order quantity worksheet

The worksheet sets the parameters; the weekly proposal applies them. Every figure shows its formula, its inputs and
the file each input comes from, so that a person can redo the line on paper.

## Inputs to ask for

- Per item: forecast demand per period and its error (skill `demand-forecast`), class and cell (skill `abc-xyz`),
  unit cost, unit, pack size, minimum order quantity, price breaks, shelf life if any.
- Per supplier: lead time average and standard deviation from actual receipts (skill `lead-time-tracking`), order
  days, closures.
- Costs: holding cost rate per year (cost of money, storage, insurance, loss and obsolescence; without data, 20 to
  25 % a year, marked as a default and to confirm with `finance`), cost of placing and receiving one order (without
  data, an estimate in time spent, marked).
- Review mode: continuous (order when the reorder point is reached) or periodic (order every R days).

## Formulas (write them once at the top of the worksheet)

- d = average demand per day; sigma_d = standard deviation of daily demand, or better the standard deviation of the
  forecast error scaled to a day (sigma_week / square root of 7 for a 7-day week, or of the selling days).
- L = average lead time in days; sigma_L = its standard deviation.
- Demand during lead time = d x L.
- Safety stock, demand variability only: SS = z x sigma_d x square root of L.
- Safety stock, demand and lead time variability: SS = z x square root of (L x sigma_d^2 + d^2 x sigma_L^2).
  Use it when sigma_L is known: for many small companies the lead time is the larger source of uncertainty.
- z from the cycle service level of the cell: 85 % 1.04, 90 % 1.28, 95 % 1.65, 97 % 1.88, 98 % 2.05, 99 % 2.33.
- Reorder point (continuous review): ROP = d x L + SS. Order when stock on hand + on order - reserved <= ROP.
- Periodic review every R days: order-up-to level S = d x (R + L) + z x sigma_d x square root of (R + L);
  quantity = S - (on hand + on order - reserved).
- EOQ = square root of (2 x D x S_o / (h x C)), with D annual demand, S_o cost per order, h holding rate, C unit cost.
  Then round up to the minimum order and to the pack size; check the price breaks (total annual cost = purchase +
  ordering + holding, compared at each break); check the shelf life (no more than the demand of the usable life).
- Maximum stock = ROP + order quantity (or S for periodic review). Target average stock = SS + Q / 2.
- Cover in days = stock / d.

## Steps

1. Fill the inputs per item, each with its source file; mark every default.
2. Compute demand during lead time, safety stock, reorder point or order-up-to level, order quantity, maximum.
3. Check the sense of each line: safety stock larger than a month of demand for an X item, a reorder point under the
   demand during lead time, an order quantity of several years for a C item. Explain or correct.
4. Compute the totals: safety stock value, target average stock value, compared with today's stock value.
5. Show the cost of service: for the A items, the safety stock value at 95 %, 97 % and 99 %, so that
   {{owner_display}} can choose the service level knowing its price.

## Template

```markdown
# Stock policy, YYYY-MM (forecast YYYY-MM, lead times to YYYY-MM-DD)

Safety stock value: ... | Target average stock: ... | Stock today: ... | Defaults used: ...

## Formulas used
(the list above, as applied)

## Per item
| Item | Cell | z | d/day | sigma_d | L days | sigma_L | DDLT | SS | ROP or S | EOQ | Q after MOQ/pack | Max | Target cover days | Sources |

## Example worked in full (one A item, every step written out)

## Cost of service (A items)
| Service | 95 % | 97 % | 99 % |
| Safety stock value | ... | ... | ... |

## Lines to discuss (out of sense, defaults, price breaks, shelf life)
```

## Mistakes to avoid

- Using the lead time quoted by the supplier instead of the one measured on receipts.
- Mixing units (boxes and pieces, weeks and days) inside one formula: write the unit next to each input.
- Taking the standard deviation of sales when a forecast exists: the uncertainty to cover is the forecast error.
- Treating EOQ as exact: the total cost curve is flat near the optimum, so a rounded, practical quantity costs little.
- A 99 % service level for everything: the last points of service cost the most stock.

## Limits

- The formulas assume demand roughly normal per lead time; for intermittent items (Z class) they understate the need:
  use a minimum stock agreed with the lead and say so.
- The fill rate (share of units served) is not the cycle service level used here; say which one is meant when a
  target is quoted.

## Where it goes

`policy/YYYY-MM.md` and the parameter columns of `items.md`. The weekly proposal (skill `replenishment-proposal`)
reads them. The service level choice is a decision of {{owner_display}}, brought by the lead.
