---
name: model-review
description: Reviews the financial model the company will show investors or a bank: the assumptions sheet, the three to five drivers, the scenarios, unit economics, and sanity checks against the past. Use for "check our financial model", "are our projections credible", "investor model", "business plan numbers", "what will investors challenge". Not for building tax or legal structures, not for the day-to-day cash forecast (role finance), not for a valuation.
---

# Reviewing the financial model for a round

You review; you do not rebuild. The model belongs to the owner and, when present, to the role `finance`.

## Inputs to ask for

- The model file (spreadsheet export or tables), its date, and who made it.
- At least 12 months of actuals (revenue, costs, headcount, cash), with sources; 24 is better.
- The round asked and the milestones (from `plan/readiness-*.md` when it exists).

## Steps

1. **Assumptions sheet**: every hypothesis in one place, with its value, unit, source or reasoning. A number typed
   inside a formula is a finding.
2. **Drivers**: name the three to five assumptions that move the result most (usually new customers per month,
   price, churn or retention, conversion rate, hiring plan). Test each: +/- 20 % and its effect on cash at month 18.
3. **Scenarios**: base, downside (growth half of base, sales cycle 50 % longer, hires on time), upside only if asked.
   Downside must still show when the cash runs out.
4. **Unit economics**: gross margin, customer acquisition cost (all sales and marketing spend / new customers),
   payback in months (CAC / monthly gross margin per customer), lifetime value (monthly gross margin per customer /
   monthly churn). Usual reading for software: payback under 12 to 18 months, LTV/CAC 3 or more; other trades differ,
   say so.
5. **Sanity checks against the past**:
   - next 12 months growth versus the last 12: more than 3x the past rate needs a named reason;
   - revenue per employee and cost per hire in line with actuals;
   - gross margin not jumping without a cause;
   - cash ties: opening + inflows - outflows = closing, every month;
   - hires have salaries and start dates; the round arrives at a realistic date, not month 1.
6. **Questions investors will ask**: list them with where the model answers, or does not.

## Template

```markdown
# Model review, YYYY-MM-DD (model dated ..., actuals to ...)

## Verdict
Credible / credible with fixes / not yet. Two lines.

## Drivers
| Driver | Value | Source | +/-20 % effect on month-18 cash |

## Scenarios
| | Base | Downside | Cash runs out |

## Unit economics
| Metric | Actual (date) | Plan year 1 | Comment |

## Findings
| # | Sheet / line | Issue | Severity (blocking / fix / note) | Suggested fix |

## Questions an investor will ask
- ...
```

## Rules and mistakes to avoid

- Never change the owner's model; list fixes.
- Hockey sticks starting the month after the round, costs growing slower than revenue for no reason, and zero churn
  are the most common findings.
- Tax, legal entities, transfer prices and how to account for the round go to the accountant.
- Write `model/review-YYYY-MM-DD.md`; feed confirmed figures into `figures.md` with their date.
