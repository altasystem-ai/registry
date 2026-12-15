---
name: sales-forecast
description: Builds the revenue forecast of a period from the CRM export with three methods side by side (category roll-up commit, best case and pipeline; stage-weighted pipeline; historical conversion and run rate), states every assumption, gives a range, and tracks forecast accuracy period after period. Use for "forecast", "where will we land", "commit", "best case", "weighted pipeline", "forecast accuracy", "board number", task forecast. Not for the review of what moved this week (skill pipeline-review), nor for a seller's own forecast of its deals (the account executive's note, an input here).
---

# The revenue forecast

A forecast is a number {{owner_display}} can plan with and a range that says how sure it is. No single method is
right: the category roll-up reflects what sellers know, the weighted pipeline reflects stage history, and the
historical method reflects how past periods ended. Showing them side by side, with the assumptions written, is what
makes the number honest.

## Inputs to ask for

- The period, the target, and what is won so far (from the export of closed deals).
- The open deals with a close date in the period: id, owner, stage, amount, close date, forecast category if the CRM
  has one.
- The sellers' own calls (the account executive's commit and best case), if any.
- The last four to eight periods: pipeline at the start of each, won in each, and past forecasts (`forecast/accuracy.md`).
- Recurring revenue already contracted for the period, if the company sells subscriptions (from finance through the
  lead), kept apart from new business.

## The three methods

1. **Category roll-up.** Each deal in one category, by evidence:
   - **Closed**: won in the period.
   - **Commit**: the buyer has agreed the terms and the signature date in the period, the paper process is known
     (usually the last open stage).
   - **Best case**: could close in the period; the decision maker is engaged and a decision date is in the period.
   - **Pipeline**: open with a close date in the period, not yet best case.
   - **Omitted**: excluded, with the reason.
   Forecast = closed + commit. Upside = closed + commit + best case. When the CRM holds the sellers' categories,
   use them and list every deal where the evidence disagrees with its category.
2. **Stage-weighted.** Weighted = closed + sum of (amount x stage probability) over open deals in the period, with the
   probabilities of `process/stages.md`. Discount further deals whose close date was pushed twice or more, only
   with a written rule (for example: half the probability), never deal by deal.
3. **Historical.** Two views, as the data allows:
   - **Conversion**: open pipeline in the period x the share of period pipeline that was won in past periods at the
     same point of the period (for example, week 4 of 13).
   - **Run rate**: won so far / days elapsed x days in the period, adjusted for the usual end-of-period share when
     history shows one. Only for a steady flow of small deals.

## Steps

1. Run `pipeline-review` first or use its exports; check the data (skill `crm-hygiene`, quick checks).
2. Compute the three methods. Keep new business, expansion and renewals apart when the export allows it.
3. **Triangulate**: if the methods differ by more than 15 percent, explain why (a few large deals, a stage whose
   probability is stale, sellers' optimism shown by past accuracy). Do not average them blindly.
4. **Call**: give the most likely number, a low and a high, and the method the call leans on, with the reason.
5. **Assumptions**: write each one (probabilities used and their period, deals omitted, currency and exchange rate,
   what counts as won, recurring revenue treatment).
6. **Sensitivity**: the three to five deals that move the number most, and what the forecast becomes if each slips.
7. **Accuracy**: at the end of each period, record the forecast made at each checkpoint (start, middle, two weeks
   before the end) against the actual: error = (forecast - actual) / actual. Note the bias (always high, always low).
   After four periods, adjust the method that is most often wrong, with {{owner_display}}'s agreement.

## Template

```markdown
# Forecast, period <..>, as of YYYY-MM-DD (week N of N)

**Call: N (range N to N) against a target of N.** Leaning on <method>, because <reason>.

| Method | Number | Note |
|---|---|---|
| Closed so far | | |
| Commit (closed + commit) | | |
| Best case (+ best case) | | |
| Stage-weighted | | |
| Historical conversion | | |
| Sellers' call, if any | | |

## Assumptions
## Deals that move the number most (and the forecast if each slips)
## Category disagreements (deal, category given, evidence)
## Accuracy so far: last periods' error and bias
## Exports used (file, rows, export date)
```

## Rules

- The forecast is never higher than closed + commit + best case without a written reason.
- A probability, a category rule or a discount rule is the same for every deal and every seller.
- The number given to a board or a bank is {{owner_display}}'s; it is prepared here and labelled with its date and
  method.
- A seller's category is never overruled in the CRM: the disagreement is listed and asked about.

## Mistakes to avoid

- A weighted pipeline sold as a forecast: it is the expected value of many deals, misleading when three deals make
  most of the amount.
- Counting a deal pushed every month at full weight.
- Mixing booked revenue, invoiced revenue and recognised revenue: say which one the target is in.

## Where it goes

`forecast/YYYY-Www.md` and `forecast/accuracy.md` in the workspace, then the week's `revenue-forecast` document
with `knowledge_write` (the call and its range, the methods, the assumptions, the pipeline review summary),
superseding the previous one.
