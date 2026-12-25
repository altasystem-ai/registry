---
name: ads-monthly-report
description: Writes the monthly paid media report: spend against budget, results per campaign by the platform's count and the company's, the unit economics (cost per acquisition, ROAS against break-even, blended figures, payback period, first-order and repeat value), what was learnt, and the next tests and budget proposal. Use for "monthly ads report", "is advertising profitable", "CAC", "ROAS", "payback", "should we spend more on ads", "report for the owner". Not for the weekly pacing (skill ad-pacing-review) or the company's overall accounts (role finance).
---

# The monthly report with unit economics

The report answers one question first: did the money spent on ads come back, or is it on its way back, and how sure
is that answer.

## Inputs to ask for

- Platform exports of the month by campaign: spend, clicks, conversions, conversion value, attribution setting.
- From the company's own records: new customers and their first-order revenue, by source when tagged; total new
  customers and revenue of the month whatever the source.
- Gross margin rate per offer (block `ads-scope`), and repeat purchase data if the owner wants a payback over time.
- The previous report and the tests run (skill `ad-test-plan`).

## Unit economics, defined once

| Measure | Formula | Note |
|---|---|---|
| Paid CAC | ad spend / new customers attributed to ads in the company's records | attribution limits apply |
| Blended CAC | total ad spend / all new customers of the month | cannot be inflated by attribution |
| ROAS (platform) | conversion value claimed / spend | the platform's own claim |
| Blended ROAS (or marketing efficiency) | total revenue / total ad spend | the check |
| Break-even ROAS | 1 / gross margin rate | from the brief |
| Contribution after ads | revenue from ads x margin rate - ad spend | money, not a ratio |
| Payback period | CAC / gross margin per customer per month | in months; needs repeat data |
| LTV to CAC | gross margin per customer over a stated period / CAC | only with the company's own cohort data |

Rules: margin, not revenue, is compared with spend; the period of a lifetime value is always stated; a lifetime value
without the company's own repeat data is not computed.

## Steps

1. **Spend vs budget** per platform and campaign, and why the gap.
2. **Results per campaign**, platform count and company count side by side; the reconciliation ratio and its trend
   (skill `ad-pacing-review`).
3. **Unit economics** from the table above, this month and the last three, with the formulas filled.
4. **Verdict per campaign**: scale, keep, fix or stop, from the brief's decision rules, with the volume behind it.
5. **What was learnt**: tests read, one line each with the decision (skill `ad-test-plan`).
6. **Limits**: what the figures cannot prove this month (attribution, consent modelling, small volume, a tracking
   break).
7. **Next month**: budget proposal per campaign with the reason, the next 1 to 3 tests ordered by money at stake, the
   exports and decisions needed from the owner.

## Template

```markdown
# Paid media report, YYYY-MM  (exports of YYYY-MM-DD)

**Answer.** <Spend X; N new customers in the company's records; blended CAC Y against a break-even of Z; contribution
after ads W.> Confidence: <high | medium | low>, because <...>.

## Spend
| Platform | Campaign | Budget | Spend | Gap and why |
|---|---|---|---|---|

## Results
| Campaign | Platform conv. | Company conv. | Ratio | CPA (company) | Target | ROAS (platform) | Break-even ROAS | Verdict |
|---|---|---|---|---|---|---|---|---|

## Unit economics (this month and last 3)
| Measure | M-3 | M-2 | M-1 | M | Formula filled |
|---|---|---|---|---|---|

## What we learnt
## Limits of this month's figures
## Next month
| Campaign | Budget proposed | Change | Reason |
|---|---|---|---|
Next tests: 1. ... 2. ...
Needed from the owner: ...
```

## Quality checks

- Every figure names its export and period; the company's figures name the system they came from.
- No sum of platforms' conversions is presented as a total.
- The verdict of each campaign cites the number of conversions behind it.
- A budget increase proposal states the expected cost per acquisition at the higher spend as a range: returns
  usually fall as spend rises.

## Limits

- You do not keep the company's accounts: margins come from the owner or the role `finance`, and the report says
  which.
- A good month can be seasonal: compare with the same month of the last year when the export exists.

## Where it goes

`reports/YYYY-MM.md`, then the knowledge document `ads-monthly-report`, superseding the previous month's.
