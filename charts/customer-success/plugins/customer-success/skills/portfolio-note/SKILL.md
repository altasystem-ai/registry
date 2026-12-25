---
name: portfolio-note
description: Writes the monthly portfolio note for the owner: revenue retention (gross and net), logo churn, the true reasons of departures, accounts at risk with their revenue, renewals of the next 90 days, and the one or two decisions needed. Use for "monthly note", "portfolio", "retention this month", "how is churn", "customer report". Not for the detail of one account (skills account-review, churn-save).
---

# The monthly portfolio note

One page the owner reads in three minutes: are customers staying, why do some leave, what needs a decision.

## Inputs to ask for

The list of customers at the start and the end of the month with their monthly recurring revenue (MRR), the
departures, downgrades and expansions of the month with dates, and this month's health review.

## The figures (on recurring revenue)

- **Gross revenue retention (GRR)** = (start MRR - churned MRR - downgrade MRR) / start MRR. Never above 100%.
- **Net revenue retention (NRR)** = (start MRR - churned - downgrades + expansions) / start MRR.
- **Logo churn** = customers lost / customers at start.
- Monthly figures are noisy with few customers: show the month and the trailing 3 months. Under 20 customers, give
  counts and amounts rather than rates.
- Rough marks for a small B2B company: GRR above 90% a year (about 99% a month) is good; monthly logo churn above
  3% needs a look at onboarding.
- New customers of the month are not in the start figures: they count from next month.

## Steps

1. Compute the figures; show the formula's inputs so the owner can check them.
2. **Churn reasons**: for each departure, the root cause class from skill `churn-save` (value not reached, product
   gap, service, relationship, budget, price), not the reason stated. Count by class over the last 6 months.
3. **At risk**: the red and amber accounts, with revenue and next action.
4. **Renewals** in the next 90 days, with colour.
5. **Decisions** for the owner: at most two, each with options and a recommendation.

## Template

```markdown
# Portfolio YYYY-MM

Customers: start S, end E (+new N, -lost L)   MRR: start ..., end ...
GRR: x% (3 months: y%)   NRR: x% (3 months: y%)   Logo churn: x%

## Departures and why
| Customer | MRR | Stated | Root cause |

Reasons, last 6 months: value not reached 3, budget 1, ...

## At risk
| Account | Colour | MRR | Next action | By |

## Renewals, next 90 days
| Account | Date | Colour | State |

## Decisions for the owner
1. ... Options: ... Recommended: ...
```

## Mistakes to avoid

- Counting a downgrade as retained revenue.
- A churn reason of "price" with no look at value reached.
- A note with no decision: if nothing needs one, say so in one line.

## Where it goes

`portfolio/YYYY-MM.md` and a knowledge document of kind `portfolio-note`; the thread answered with the three
headline figures and the decisions.
