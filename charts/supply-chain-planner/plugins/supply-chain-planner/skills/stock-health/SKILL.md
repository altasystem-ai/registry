---
name: stock-health
description: Reports the health of the stock for a week or a month: items out of stock and the sales probably lost, fill rate, cover in days, items under safety stock, excess above the maximum, slow and dead stock with its value and the options to release it, stock turns and stock value by class. Use for "stock-outs", "overstock", "dead stock", "excess stock", "stock turns", "how healthy is our stock", "ruptures", "surstock". Not for the orders of the week (skill replenishment-proposal) nor for the price of a clearance (role ecommerce).
---

# Stock-out and overstock report

Two failures, one report: the empty shelf (sales lost, customers disappointed) and the full one (cash tied up, risk
of obsolescence). Both are stated in units and in money.

## Inputs to ask for

- The stock export at the start and at the end of the period, with unit cost and last movement date.
- Sales by item and by day or week for the period, and the 13 weeks before it.
- Days out of stock per item, or daily stock snapshots to derive them; backorders and cancelled order lines.
- The current policy (safety stock, reorder point, maximum) and classes.

## Measures

- Stock-out days per item; items out of stock at the end of the period.
- Lost sales estimate = days out of stock x average daily demand of the days in stock (cleaned demand), in units and
  at margin when the margin is known. Marked "estimate": some customers wait or buy another item.
- Fill rate = units shipped on time / units ordered (when order lines are in the export); line fill rate = lines
  shipped complete / lines ordered.
- Cover in days = stock / average daily demand of the last 13 weeks (or the forecast for the next 13 weeks, say
  which).
- Excess = stock - maximum of the policy, in units and value.
- Slow stock: cover over 6 months; dead stock: no sale in 12 months (or the thresholds of `supply-setup`). Value at
  cost.
- Stock turns = cost of goods sold over 12 months / average stock value at cost; days of inventory = 365 / turns.
- Stock value by class (ABC) and by family, compared with the target average stock of the policy.

## Steps

1. Compute the measures per item, then by class and family.
2. **Stock-outs**: rank by lost margin; for each, the cause found in the files (late receipt, order not placed,
   forecast too low, demand spike, wrong stock figure) and the action (raise safety stock, change method, chase the
   supplier through `purchasing`, count the item).
3. **Overstock**: rank by excess value; for each, the cause (order too large, minimum order, forecast too high,
   demand stopped) and the options, ranked: stop reordering, move to another location or channel, return to the
   supplier if the contract allows, bundle or promote (decided by `ecommerce`), sell to a liquidator, donate, write
   off (decided with the accountant). Name the value released by each.
4. **Trend**: the same measures as the last four reports, so that a drift is seen.

## Template

```markdown
# Stock health, week YYYY-Www | month YYYY-MM

Stock value: ... (target ...). Out of stock now: n items. Lost sales (estimate): ... Excess: ... Dead stock: ...

## Stock-outs
| Item | Class | Days out | Lost units (est.) | Lost margin (est.) | Cause | Action | Who |

## Under safety stock now
| Item | Available | SS | Cover days | Next receipt |

## Excess, slow and dead stock
| Item | Class | Stock | Max | Excess value | Cover days | Last sale | Cause | Option proposed | Value released |

## By class and family
| Class | Stock value | Target | Turns | Days of inventory | Fill rate | Stock-out days |

## Trend over the last four reports
## Assumptions and gaps
```

## Mistakes to avoid

- Lost sales stated as facts: they are estimates and are written so.
- Cover computed on a period with stock-outs: average demand is understated, cover overstated.
- Calling an item "dead" during its off season: check the same months last year first.
- A write-off proposed as the first option: it is the last, and it is decided with the accountant.

## Where it goes

`health/YYYY-Www.md` (or `health/YYYY-MM.md`), then a knowledge document of kind `inventory-health` (stock-outs,
excess and dead stock with their value, the actions proposed), superseding the previous one. Options that change a
price go to `ecommerce`; write-offs and returns go to the lead.
