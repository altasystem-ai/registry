---
name: unit-economics
description: Computes gross margin, contribution margin, break-even, CAC payback and LTV where they apply, and burn and runway, from the accounting export and the offer, and checks whether a price covers its costs. Use for "is this price right", "margin", "break-even", "how long can we last", "runway", "burn", "CAC", "LTV", "is this customer profitable". Not for the week-by-week cash (skill cash-forecast).
---

# Unit economics and pricing checks

## Inputs to ask for

- The offer and its prices (space block `offer`), and the unit sold: a product, an hour, a project, a subscription.
- Revenue and costs of the last 3 to 12 months from the accounting export, split into variable costs (they grow with
  each unit) and fixed costs.
- For a subscription or repeat business: customers at start and end of each month, new customers, lost customers.
- Sales and marketing spend of the same months, for the cost of acquiring a customer.
- Cash at the last month end.

## The measures

| Measure | Formula | Read it |
|---|---|---|
| Gross margin | (revenue - cost of sales) / revenue | against the company's own past, and a sector benchmark only when one is placed in the workspace, with its source and date |
| Contribution margin per unit | price - variable cost per unit | must be positive, or each sale loses money |
| Contribution margin ratio | contribution / price | |
| Break-even revenue | fixed costs / contribution margin ratio | per month |
| Break-even units | fixed costs / contribution per unit | |
| CAC | sales and marketing spend / new customers, same period | |
| Monthly churn | customers lost / customers at start of month | |
| LTV | contribution per customer per month / monthly churn | only with 6 months of history or more |
| LTV / CAC | | under 1 loses money on growth; 3 or more is a common rule of thumb, not a target |
| CAC payback | CAC / contribution per customer per month | the shorter, the less cash growth needs; compare with the runway |
| Net burn | cash out - cash in, monthly average of the last 3 months | |
| Runway | cash / net burn, in months | under 6 months: an alarm to the lead |

## Steps

1. Classify each cost line as variable or fixed; write the classification, since it drives every result.
2. Compute the measures that apply. Skip LTV and CAC for a business without repeat customers, and say why.
3. **Price check** for each main offer: price, variable cost, contribution, contribution ratio, and the volume needed to
   break even at that price. Compare with the volume of the last 3 months.
4. **What if**: price +10 %, volume -10 %, variable cost +10 %: the effect on monthly result and break-even.
5. Write the three findings that matter and one recommendation for each.

## Template

```markdown
# Unit economics, YYYY-MM (currency, months used)

Gross margin 0 %. Contribution per unit 0 (0 %). Fixed costs 0 / month. Break-even 0 / month (now 0).
Net burn 0 / month. Runway 0 months.
[CAC 0, payback 0 months, LTV 0, LTV/CAC 0]

## Per offer
| Offer | Price | Variable cost | Contribution | Ratio | Break-even volume | Actual volume |

## What if
| Change | Monthly result | Break-even |

## Three findings
1. ...

## Assumptions and classification of costs
```

## Mistakes to avoid

- Counting the owner's unpaid time as free: name it as a hidden cost when it is.
- LTV on three months of churn data: the number is noise.
- A price check that forgets payment fees, refunds and sales tax.

## Where it goes

`economics.md` in the workspace, and a `unit-economics` document with `knowledge_write` (the summary lines and the
three findings). A price change is the owner's decision: you show the effect, the lead brings it.
