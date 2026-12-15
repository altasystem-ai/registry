---
name: willingness-to-pay
description: Designs a willingness-to-pay study fitted to the decision (Van Westendorp price sensitivity meter with its purchase-likelihood questions, Gabor-Granger price ladder, or a simple choice-based conjoint) for the owner to run, then reads the raw answers - acceptable price range, demand and revenue curve, value of each feature - with the sample, the biases and what the result cannot say. Use for "what would customers pay", "willingness to pay", "Van Westendorp", "Gabor-Granger", "conjoint", "price survey", "read the survey results", task wtp-study. Not for the competitors' prices (skill competitor-price-grid).
---

# Willingness-to-pay studies, designed and read

A stated willingness to pay is an opinion about a hypothetical purchase. It is useful to find a range and to compare
options, never to forecast revenue on its own. Choose the lightest method that answers the decision, and say what it
cannot say.

## Inputs to ask for

- The decision the study serves (launch price of a new offer, a price rise, which tier to add) and the deadline.
- The offer as the respondent will see it: a short, neutral description with what is included.
- The segment to ask and how the owner can reach them (customers, a prospect list with consent, a panel).
- The current price and the competitor grid (skill `competitor-price-grid`), to set realistic price points.

## Choosing the method

| Decision | Method | Sample floor per segment |
|---|---|---|
| A range for a new or poorly known offer | Van Westendorp, with the two purchase-likelihood questions | 50, 100 or more to compare segments |
| Which price among 4 to 7 points for a known offer | Gabor-Granger | 100 |
| Which features justify a higher tier, and what each is worth | Simple choice-based conjoint | 150 to 300, 3 to 4 attributes |
| Too little time or reach for a survey | 8 to 12 structured interviews: the price ladder by voice, the alternatives, the budget holder | gives quotes and a direction, not a figure |

## Van Westendorp price sensitivity meter

Questions, after the offer description, prices asked as open numbers in the company's currency:

```markdown
At what price would <offer> be...
1. so expensive that it would not be considered? (too expensive)
2. starting to get expensive, but still worth considering? (expensive)
3. a bargain, a great buy for the money? (cheap)
4. so cheap that its quality would be doubtful? (too cheap)
Then, at the "expensive" and the "cheap" prices given:
5. How likely would a purchase be at <expensive price>? (5-point scale)
6. How likely would a purchase be at <cheap price>? (5-point scale)
```

Reading:
1. Drop answers that are not in order (too cheap <= cheap <= expensive <= too expensive) and say how many.
2. Plot cumulative curves: "too cheap" and "cheap" decreasing, "expensive" and "too expensive" increasing.
3. Point of marginal cheapness: "too cheap" crosses "expensive". Point of marginal expensiveness: "too expensive"
   crosses "cheap". The range between them is the acceptable range.
4. Optimal price point ("too cheap" crosses "too expensive") and indifference point ("cheap" crosses "expensive")
   are reported but not treated as the answer.
5. With questions 5 and 6 (Newton, Miller and Smith extension), calibrate each person's purchase likelihood (for
   example 5 = 70 %, 4 = 50 %, 3 = 30 %, 2 = 10 %, 1 = 0 %, written as an assumption), interpolate each person's
   likelihood at each price, and compute expected demand and revenue per price: the revenue-maximising price within
   the range.

## Gabor-Granger

1. Choose 4 to 7 price points around the current or expected price, evenly spaced.
2. Ask each respondent "would <offer> be bought at <price>?" (yes / no or 5-point scale), starting at a random or
   middle point, going up after a yes and down after a no.
3. Reading: for each price, the share who would buy; revenue index = price x share; with unit cost from `finance`,
   contribution index = (price - unit cost) x share. Report the price that maximises each, and the price elasticity
   between neighbouring points.

## Simple choice-based conjoint

1. Three or four attributes, price always one of them, 2 to 4 levels each (for example support level, a leader
   feature, the limit of the value metric, price).
2. Each respondent sees 8 to 12 choice screens of 3 options plus "none", built from a balanced design (each level
   shown about equally, no dominated option).
3. Reading without a statistics tool: count, for each level, how often an option with it was chosen when shown (the
   counting method); with a tool the owner provides, a logit estimate. Express each feature's worth in money as its
   utility difference divided by the utility of one unit of price. Run share-of-preference simulations for the tiers
   under study.
4. Say plainly when the counting method is used: it gives a ranking and a rough value, not a precise one.

## Template

```markdown
# Willingness to pay: <offer>, <method>  (YYYY-MM-DD)
**Answer.** Acceptable range <a to b>; revenue-maximising price <c> under the stated assumptions. Confidence: <...>.

## The decision and the method chosen, why
## Sample
<who, how reached, n invited, n answered, n kept, dates; how close it is to the target segment>
## Results
<curves as tables of price vs share; the points; demand and revenue per price; feature values>
## What this can and cannot say
- Stated, not observed: real purchase rates are usually lower than stated ones.
- <sample biases: existing customers only, one country, one channel>
## Recommendation and the real-world test to confirm it
```

## Design rules

- The offer description is neutral: no "only", no reference price, no "best value" before the price questions.
- Ask only people of the target segment who understood the offer; a screening question checks that they buy or
  influence this kind of purchase.
- Never mix currencies or tax bases in one study; state whether prices are with or without tax.
- Respondents' answers stay in the raw file; the reading reports counts and shares, never a person's identity.
- The survey is a draft: {{owner_display}} decides whether and to whom it is sent.

## Limits and mistakes

- Treating the Van Westendorp optimal point as "the price": it is the middle of a range of opinions.
- Reading 30 answers as a market: below the floor, give quotes and a direction only.
- Forgetting that customers answer strategically when they expect a price rise: compare with prospects or with a
  real test (a new price for new customers only, for a set period).
- Write the design in `wtp/YYYY-MM-DD-<study>.md` and the reading in `-results.md` beside it; the conclusion goes into
  the `price-structure` document when it changes a proposal.
