---
name: account-review
description: Prepares an account review (a business review, quarterly or yearly) for one customer, results against the customer's stated goal, next goals, risks and asks on both sides, as a short document and a meeting agenda. Use for "QBR", "business review", "account review", "prepare the meeting with", "annual review". Not for a first plan (skill onboarding-plan) nor a renewal negotiation (skill renewal-prep).
---

# An account review

A review is about the customer's business, not about the product. The customer should leave with a result they can
show their own boss, and a goal for the next period.

## When

Quarterly for the accounts that matter most (the `accounts` block names them), yearly for the others, and always
about 120 days before a yearly renewal, so the review feeds the renewal.

## Inputs to ask for

1. The customer's goal and success criterion (from the onboarding plan or `accounts.md`).
2. Figures for the period: usage, the results the product helped produce, tickets, and the same figures a period
   earlier.
3. What the customer wants from the meeting, and who attends.
4. What changed at the customer: new people, new priorities, budget.

## Steps

1. **Results against the goal**: two or three figures, before and after, in the customer's units (hours saved, sales,
   errors avoided), not in feature counts. If a figure is an estimate, say how it was estimated.
2. **What worked and what did not**, with one fact each; own the problems the support history shows.
3. **Next goals**: propose one to three for the next period, each with a figure and a date; the customer chooses.
4. **Risks**: anything in the health score below 20 on a signal, and what will be done.
5. **Asks**: what the company asks of the customer (a champion's time, data, a referral, a testimonial if green)
   and what the customer may ask of the company. A commercial ask is noted for the owner, never answered here.
6. Draft the agenda and the invitation in `drafts/`.

## Template

```markdown
# Account review: <customer>   (period, meeting YYYY-MM-DD)

Goal set: "..."   Success criterion: ...

## Results
| Measure | Before | Now | Source |
|---|---|---|---|

## What worked / what did not
- ...

## Proposed goals for next period
1. <figure> by <date>

## Risks and what we do
- ...

## Asks
- From us: ...
- Expected from them: ...   (commercial asks: for the owner)

## Agenda (45 min)
5 goal recap / 15 results / 10 next goals / 10 risks and asks / 5 next steps
```

## Mistakes to avoid

- A slide of product updates as the main dish.
- Presenting only good news: the customer knows the bad news already.
- Leaving without a dated next goal and a named owner on each side.

## Where it goes

`reviews/YYYY-MM-DD-<customer>.md`, `accounts.md` updated, and a knowledge document of kind `account-review`.
