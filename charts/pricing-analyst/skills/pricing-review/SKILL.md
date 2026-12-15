---
name: pricing-review
description: Prepares the quarterly pricing review - realised price and price realisation of the last change, discount rate and exceptions against the policy, win rate and loss reasons linked to price, churn and downgrades for price, competitor moves, the state of past decisions - and ends with three decisions or fewer, each with an owner. Use for "quarterly pricing review", "how are our prices doing", "did the price increase stick", "pricing dashboard", "pricing committee", task review. Not for the weekly sales pipeline (the role revops) nor for the monthly close (role finance).
---

# The quarterly pricing review

Prices drift between decisions: discounts creep, competitors move, a new tier sells or does not. Once a quarter, a
one-page review shows the drift and asks for at most three decisions. Same measures, same definitions every quarter,
so the trend is readable.

## Inputs to ask for

- The invoice export of the quarter and of the same quarter a year before (same columns as for the diagnosis).
- The discount records with reason, approver and end date (skill `discount-policy`).
- Deals won and lost with their quoted price and loss reason (ask `sales`, or the win-loss analysis of the role
  `revops` through the lead).
- Cancellations and downgrades with their reason (ask the lead for the notes of the role `success` when the space has
  it).
- The competitor price grid (skill `competitor-price-grid`) and the decisions of the last review.

## Measures (definitions fixed in the first review, then kept)

| Measure | Definition |
|---|---|
| Realised price | net revenue / units, per product or tier, against list |
| Average discount | 1 - realised price / list price, on-invoice and off-invoice |
| Discount within policy | share of discounted revenue with an allowed reason and the right approver |
| Expired discounts not removed | count and yearly value |
| Price realisation of the last change | actual revenue gain / gain planned in the simulation |
| Win rate where price was the stated reason for a loss | lost on price / all closed deals |
| Churn and downgrades citing price | count and revenue, against the simulation's assumption |
| Tier mix | share of new customers per tier |
| Price position index | from the competitor grid, per typical customer |

## Steps

1. **Compute** the measures for the quarter, the previous quarter and the same quarter a year before.
2. **Read the drift**: what moved more than a set threshold (for example 2 points of discount, 5 points of tier mix),
   and why, from the deals and notes.
3. **Check the policy**: exceptions, discounts without reason, expired discounts still invoiced.
4. **Check past decisions**: each with its status (done, late, dropped) and its effect where measurable.
5. **Competitor moves**: changes in the grid since the last review, dated.
6. **Propose at most three decisions**, each with the evidence, the option recommended, the owner (a role), the
   date. Larger questions become a task (`margin-sim`, `price-change`, `packaging`).

## Template

```markdown
# Pricing review, YYYY-Qn  (YYYY-MM-DD)
**In one line.** <realised price trend, the main drift, the decision asked>.

## Measures
| Measure | This quarter | Last quarter | Same quarter last year | Note |

## What moved and why
## Policy check
| Finding | Count | Value | Action |
## Past decisions
| Decision | Owner | Due | Status | Effect |
## Competitor moves
## Decisions asked (three at most)
| Decision | Evidence | Recommended option | Owner | Date |
## Figures missing for next quarter
```

## Quality checks

- Definitions unchanged since the last review, or the change written with both values for one quarter.
- Every figure traced to an export and a period; seller names replaced by anonymised labels in the document.
- Small numbers said as such: 3 lost deals on price is an anecdote, not a rate.

## Limits and mistakes

- A review that lists twenty findings and decides nothing.
- Reading a quarter of a seasonal business against the previous quarter only: always add the same quarter a year
  before when the data exists.
- Write in `reviews/YYYY-Qn.md` and as the knowledge document `pricing-review`.
