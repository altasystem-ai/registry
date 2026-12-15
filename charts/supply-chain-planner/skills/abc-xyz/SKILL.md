---
name: abc-xyz
description: Classifies items by value (ABC, Pareto on annual consumption value or margin) and by demand variability (XYZ, coefficient of variation), and gives each of the nine cells its forecasting method, service level, review frequency and count frequency. Use for "ABC analysis", "XYZ", "which items matter", "segment the catalogue", "service level by item", "classification des articles". Not for the order quantities themselves (skill inventory-policy).
---

# ABC/XYZ classification and the policy of each class

Not every item deserves the same attention. ABC says how much an item weighs; XYZ says how predictable it is. The
nine cells decide the method, the service level, the review and the count of each item.

## Inputs to ask for

- Sales by item over the last 12 months, by week or by month (quantity), and unit cost; unit margin if known.
- The item master: family, status (active, new, end of life), critical items named in `supply-setup`.

## Steps

1. **ABC on value.** Annual consumption value = annual quantity x unit cost (or annual margin, when the goal is
   profit; say which). Sort descending, compute the cumulative share. A = items up to about 80 % of the value, B = the
   next 15 %, C = the last 5 %. Usual result: A is 10 to 20 % of items. Give the actual cut-offs found.
2. **XYZ on variability.** For each item, coefficient of variation CV = standard deviation / average of demand per
   period (monthly for most small catalogues, weekly for fast movers; the same period for all). X: CV under 0.5
   (stable), Y: 0.5 to 1.0 (variable or seasonal), Z: over 1.0 (erratic or intermittent). Use cleaned demand (skill
   `demand-forecast`); for a seasonal item, compute CV on the deseasonalised series and note it.
3. **Exceptions.** New items (under 6 months of history): class "N", reviewed monthly. End of life: class "E",
   no safety stock. Critical items: treated as A whatever their value.
4. **Policy per cell** (defaults, to adjust with the lead):

| Cell | Forecast | Service level (cycle) | z | Review | Count per year |
|---|---|---|---|---|---|
| AX | statistical, item level | 98 % | 2.05 | weekly | 4 to 6 |
| AY | statistical with seasonal indices | 97 % | 1.88 | weekly | 4 to 6 |
| AZ | judgement and known orders, close watch | 95 % | 1.65 | weekly | 4 to 6 |
| BX | statistical | 95 % | 1.65 | every two weeks | 2 to 3 |
| BY | statistical, seasonal | 95 % | 1.65 | every two weeks | 2 to 3 |
| BZ | family forecast, safety stock capped | 90 % | 1.28 | every two weeks | 2 to 3 |
| CX | simple average, larger orders | 92 % | 1.41 | monthly | 1 |
| CY | simple average | 90 % | 1.28 | monthly | 1 |
| CZ | make to order or minimal stock, candidate to delist | 85 % or none | 1.04 | monthly | 1 |

5. **Check the result**: the share of stock value per class, the number of items per cell, the items that changed
   class since last time and why.

## Template

```markdown
# ABC/XYZ classification, YYYY-MM (12 months to YYYY-MM-DD, basis: cost value | margin)

Cut-offs: A up to ...% of value (n items), B ..., C .... Items per cell below.

## Matrix
|   | X | Y | Z | Total |
| A | n items, ...% value | ... | ... | ... |
| B | ... |
| C | ... |

## Per item
| Item | Family | Annual qty | Unit cost | Annual value | Cum. % | ABC | Avg/period | Std dev | CV | XYZ | Cell | Changed from |

## Policy per cell (as agreed)
## Items to discuss (AZ, CZ, items that changed class, critical items)
```

## Mistakes to avoid

- ABC on sales count instead of value: a cheap item sold often hides an expensive one that ties up cash.
- CV computed on weeks out of stock: zero sales from an empty shelf looks like erratic demand.
- Reclassifying every week: classes are reviewed monthly or quarterly, otherwise policies swing.
- Treating C as unimportant: a C item missing from a customer's order can block the whole order. Ask which C items
  are sold together with A items.

## Where it goes

`classes/YYYY-MM.md`, and the class column of `items.md`. The cell policy feeds `inventory-policy`, the count plan of
`cycle-count` and the review frequency of `replenishment-proposal`.
