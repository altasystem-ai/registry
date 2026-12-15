---
name: support-review
description: Writes the weekly support review: volumes by category, first response and resolution times against the targets, backlog, top reasons for contact with the product or help centre change that would remove each, satisfaction, and three actions. Use for "weekly support review", "support report", "how was support this week", "what do customers ask most". Not for a single case nor for the product's roadmap.
---

# The weekly support review

Once a week, one file `reviews/YYYY-Www.md` and a knowledge document of kind `support-review`. It answers: are
customers answered on time, what do they contact us about, and what change would make them need to less.

## Inputs to ask for

- The week's cases: received, first answer, solved, category, priority, reopened. Use `queue.md` and `cases/` when
  the lead gives no export.
- Satisfaction answers (CSAT ratings and comments) if the space collects them.
- The targets in the policy block, and last week's review.

## Measures

| Measure | How it is computed |
|---|---|
| Volume | cases received, by category; change against last week and the 4-week average |
| First response time | median and 90th percentile, in support hours |
| Within target | share of cases answered within the policy target, by priority |
| Resolution time | median time from received to solved |
| One-touch resolution | share solved with a single reply |
| Reopened | share of solved cases the customer reopened |
| Backlog | open cases at the end of the week, and the oldest one's age |
| CSAT | share of 4 and 5 out of 5 among answers; give the number of answers |

Medians, not averages: one stuck case must not hide the week. Fewer than 20 answers: give the count and no percentage.

## Reasons for contact

Group the cases by the reason behind them, not the category ("cannot find the invoice" beats "billing"). For the top
5, name the change that would remove the contact, and who owns it:

- product (a bug, a confusing screen, a missing feature);
- help centre (an article missing, wrong or hard to find);
- policy or offer (a rule customers do not understand);
- communication (an email or a page that causes the question).

## Template

```markdown
# Support review, week YYYY-Www

## In short
<Three lines: the week in numbers, the one thing that went wrong, the one change proposed.>

## Numbers
| | This week | Last week | 4-week average | Target |
|---|---|---|---|---|

## Top reasons for contact
| Reason | Cases | Change that would remove it | Owner |
|---|---|---|---|

## Satisfaction
<CSAT and its count; two or three comments quoted short, without names.>

## Help centre and saved replies
<Written or updated this week; missing ones; saved replies unused for 90 days.>

## Actions for next week
1. <Action, owner, due date>
```

## Rules

- Every figure has its period and its source (export, `queue.md`).
- A trend needs at least 3 weeks; one week is a signal, say so.
- No customer's name or contact in the review: case references only.
- At most 3 actions. An action without an owner is not an action.

## Result

The file in `reviews/`, the knowledge document (kind `support-review`, fresh for 8 days), and a note to the lead with
the three lines of "In short". Product changes go as a thread to the role `product` when present; accounts at risk
to the role `success`.
