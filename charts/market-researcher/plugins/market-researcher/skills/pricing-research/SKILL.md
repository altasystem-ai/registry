---
name: pricing-research
description: Prepares pricing research - the value metric, a competitor price grid, willingness to pay with the Van Westendorp questions, and good/better/best packaging - and turns it into a price recommendation with a range. Use for "how much should we charge", "price increase", "pricing page", "packaging", "tiers", "willingness to pay", "are we too cheap", "compare our prices". Not for checking that a price covers its costs (a finance task). When the space has the role pricing, the price grid, packaging, willingness-to-pay study and price recommendation are its work: this skill then stops at the market input.
---

# Pricing research

## Inputs to ask for

- The offer and its current prices (block `offer`), the cost floor if the finance role or the owner gives it.
- Competitor price lists saved as text, with the date seen.
- Win/loss reasons mentioning price (ask `sales`), discount history from the sales export.
- Survey or interview answers about price, if any.

## Steps

1. **Value metric.** List candidate units the price can grow with (per user, per site, per order, per volume, per
   outcome). Pick the one that grows with the value the customer gets, is easy to predict for the buyer and easy to
   measure. Test it against three real customers from the data.
2. **Price grid.** Normalise competitor prices to the same value metric and the same billing period, list what each
   tier includes, and note the date seen (skill `competitor-map`).
3. **Willingness to pay.** When there is no data, prepare the Van Westendorp survey (below) for the owner to send;
   when there is, analyse it.
4. **Packaging.** Draft good/better/best: the middle tier is the one to sell; the top tier anchors; each step up adds
   something a named segment asks for (skill `customer-segments`). Three tiers, not six.
5. **Recommend** a price range and the test: a new price for new customers first, or one segment, for a set period,
   with the measure (win rate, discount rate, average deal size) and the stop condition.

## The Van Westendorp questions

```markdown
At what price would <offer> be...
1. so expensive that you would not consider buying it? (too expensive)
2. expensive, but you would still consider it? (expensive)
3. a bargain, a great buy for the money? (cheap)
4. so cheap that you would doubt its quality? (too cheap)
```

Reading: plot the four cumulative curves. The acceptable range runs from the crossing of "too cheap" and
"expensive" (point of marginal cheapness) to the crossing of "too expensive" and "cheap" (point of marginal
expensiveness). Ask only people of the target segment who understood the offer; 50 answers per segment is a floor,
100 or more to compare segments. It gives a range, not a demand curve: say so.

## Template

```markdown
# Pricing: <offer>  (YYYY-MM-DD)
**Answer.** <price range>, value metric <...>, confidence <...>
## Value metric: <chosen>, because ... ; rejected: ...
## Price grid (normalised to <metric>, per month)
| | Entry | Middle | Top | Seen |
## Willingness to pay: <range> (n = .., segment ..) or survey to send
## Packaging: good / better / best, what each adds and for whom
## Test proposed: <who, how long, measure, stop condition>
```

## Rules and mistakes

- When the space has the role `pricing`, write only the market input (the value metric seen in the market, the
  competitor prices normalised and dated, what buyers compare) and hand the recommendation, the packaging and the
  survey to it through the lead.
- Price from value and alternatives, not from cost plus margin; cost is only the floor.
- Never quote a competitor's price without the date it was seen.
- Prices change only on the owner's decision; you recommend and prepare the test.
- Write in `pricing/` and the summary as the knowledge document `research-report`.
