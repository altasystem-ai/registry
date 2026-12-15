---
name: demand-forecast
description: Forecasts the demand of each item and family from the sales history with simple, explainable methods (naive, moving average, seasonal naive, seasonal indices, simple exponential smoothing), measures the error and the bias on past periods, and keeps the method that beats the naive forecast. Use for "forecast", "how much will we sell", "demand plan", "seasonality", "forecast accuracy", "prévision des ventes". Not for the stock levels drawn from it (skill inventory-policy) nor for revenue targets.
---

# Demand forecast per item, with its error

A forecast is useful when it is explained in one line and its error is known. The method follows the usual practice
of demand planning: clean the history, start from a naive forecast, keep a more elaborate method only when it is
measurably better (forecast value added), and report error and bias every period.

## Inputs to ask for

- Sales by item and by week (or month for slow items) over 12 to 36 months: date, item, quantity, channel. Orders
  rather than invoices when possible, since an order is the demand and an invoice is the supply.
- Days or weeks out of stock per item in that period (from stock exports or the `stock-health` reports).
- Past and planned promotions, price changes, launches and end of life (role `ecommerce`, the lead).
- Returns, large one-off orders, and the horizon wanted (usually the lead time plus the review period, and 3 to 12
  months by family for the `sop-pack`).

## Steps

1. **Clean the history.** Remove or mark: weeks out of stock (sales there understate demand: replace by the average
   of the neighbouring weeks, marked), one-off large orders (kept apart as known orders), returns (net or not, say
   which), promotion weeks (keep the uplift apart: baseline plus uplift). Never delete a line: keep a column "cleaned"
   next to "actual".
2. **Profile each item.** Weeks with zero sales, average, standard deviation, coefficient of variation. An item with
   more than half of its periods at zero is intermittent: forecast it monthly, or by family, or as an average rate
   with a minimum stock, and say so.
3. **Hold out the last periods.** Keep the last 8 to 13 weeks (or 3 to 6 months) aside to test the methods.
4. **Run the candidates**, each explainable in one line:
   - Naive: next period = last period.
   - Seasonal naive: next period = same period last year (for items with a clear yearly pattern).
   - Moving average over n periods (n = 4, 8, 13 weeks or 3, 6 months): smooth but late on a trend.
   - Seasonal indices: index of a month = average of that month / average of all months, over at least two years;
     forecast = deseasonalised level x index. Show the twelve indices.
   - Simple exponential smoothing: F(t+1) = alpha x A(t) + (1 - alpha) x F(t), alpha between 0.1 and 0.3; with a
     trend, Holt's method (level and trend), only with at least two years of data.
5. **Measure the error on the held-out periods**:
   - MAE = average of |actual - forecast|, in units.
   - WAPE = sum of |actual - forecast| / sum of actual, in %. Preferred to MAPE, which breaks on small or zero
     actuals; give MAPE only for items that never sell zero.
   - Bias = sum of (forecast - actual) / sum of actual, in %. Positive: over-forecasting (overstock); negative:
     under-forecasting (stock-outs). A bias beyond plus or minus 10 % over several periods is a finding in itself.
   - Tracking signal = cumulative error / MAE: outside plus or minus 4, the method no longer fits the item.
   - Forecast value added = error of the naive forecast - error of the method chosen.
6. **Choose per item**: the method with the lowest WAPE that also beats the naive forecast and has an acceptable bias.
   When none beats the naive forecast, keep the naive one and say so.
7. **Forecast** the horizon, add known orders and planned promotion uplift as separate lines, and give the range:
   forecast plus or minus 1.25 x MAE (about one standard deviation of the error).
8. **Aggregate by family** for the `sop-pack`: a family forecast is more accurate than the sum of item errors suggests;
   check that the sum of items equals the family figure, or explain the gap.
9. **Next month, measure again** on the periods now closed, before changing anything.

## Template

```markdown
# Demand forecast, YYYY-MM (history to YYYY-MM-DD, horizon to YYYY-MM-DD)

Total forecast next 13 weeks: ... units (... last year same period). Error last quarter: WAPE ...%, bias ...%.
Items to watch: ...

## Per item
| Item | Class | Method | Parameters | Wk 1 | Wk 2 | ... | Total horizon | Range +/- | WAPE | Bias | FVA vs naive |

## Seasonal indices (families with a pattern)
| Family | Jan | Feb | ... | Dec | Years used |

## Cleaning applied
| Item | Period | Actual | Cleaned | Reason (stock-out, one-off order, promotion) |

## Known orders and promotion uplift (apart from the baseline)

## Error since last month
| Family | Forecast | Actual | Error | Bias | Comment |

## Assumptions and gaps
```

## Mistakes to avoid

- Forecasting sales instead of demand: weeks out of stock pull the forecast down and create the next stock-out.
- One method for every item: a seasonal family and an intermittent spare part need different treatment.
- Judging a method on the periods it was fitted on: test on held-out periods only.
- A promotion mixed into the baseline: next year's forecast inherits a spike that will not come back.
- Reporting accuracy without bias: a forecast 10 % too high every month has a small error and a growing overstock.

## Limits

- A new item has no history: forecast it from a similar item (named) or from the launch plan, marked "analogy", and
  review it after four weeks.
- No method foresees a market shock; the forecast says which assumption would change it.

## Where it goes

`forecast/YYYY-MM.md`, then a knowledge document of kind `demand-forecast` (the forecast by family, the top items,
WAPE and bias, the items whose method changed), superseding the previous one.
