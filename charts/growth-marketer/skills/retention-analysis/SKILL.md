---
name: retention-analysis
description: Analyses retention and churn by cohort - the retention curve and whether it flattens, logo and revenue churn, voluntary versus involuntary churn, the reasons behind departures, the segments that keep best - and turns the findings into re-engagement and churn-prevention ideas as testable hypotheses. Use for "retention", "churn", "why do customers leave", "cohort analysis", "people stop using it", "win-back", "re-engage inactive users", "payment failures". Not for one named account at risk (the success role) nor for writing the win-back e-mails (the email role).
---

# Retention and churn analysis with re-engagement ideas

Retention is the base of every growth loop: a product that keeps no one cannot grow by acquisition. The analysis
says whether some customers stay for good, who they are, why the others leave, and what to try.

## Inputs to ask for

- A cohort export: one row per customer or user, first date (sign-up or first purchase), and activity or billing per
  month (active yes or no, revenue), over at least 6 months.
- For subscriptions: cancellations with date and reason, failed payments and their recovery, plan changes.
- For shops: orders per customer with dates, to measure repeat purchase.
- The natural frequency of use or purchase: daily, weekly, monthly, seasonal.

## Steps

1. **Define "retained"** at the product's natural frequency: active in the week, in the month, or a repeat purchase
   within the usual cycle. Write it in `metrics.md`.
2. **Cohort table.** Rows: monthly cohorts. Columns: month 0, 1, 2, ... Cells: share of the cohort still retained.
   Show the cohort size in its own column.
3. **Read the curve.** Does it flatten (a share stays) or keep falling towards zero? Where does it flatten, after which
   month? Are newer cohorts better or worse than older ones at the same age?
4. **Churn measures** for subscriptions, each with its formula:
   - logo churn = customers lost in the month / customers at the start of the month;
   - gross revenue churn = recurring revenue lost (cancellations and downgrades) / recurring revenue at the start;
   - net revenue retention = (start revenue - churn - downgrades + expansion) / start revenue, for a cohort over 12
     months.
5. **Voluntary or involuntary.** Separate cancellations from failed payments. Involuntary churn has its own fixes
   (card update reminders, retries, a grace period) and is often the cheapest to reduce.
6. **Reasons.** Group cancellation reasons and comments into 5 to 8 themes with counts. Mark what customers say
   ("too expensive") apart from what the data shows (never activated, used once).
7. **Segments.** Retention by channel, plan, activation status, company size or first product bought. The best
   segment says who to acquire more of; the worst, who to stop attracting.
8. **Re-engagement and prevention ideas**, as hypotheses for the backlog, by the moment they act:

| Moment | Signal | Idea type |
|---|---|---|
| Before activation | no key action after N days | onboarding help, a done-for-you step |
| Early warning | usage dropping below the habit threshold | in-product prompt, a useful reminder |
| At cancellation | cancellation started | ask the reason, offer a pause or a smaller plan, never block the exit |
| Payment failure | card declined | reminder before expiry, retries, grace period |
| After departure | inactive or cancelled for N weeks | win-back with what changed since they left |

## Template

```markdown
# Retention and churn  (YYYY-MM-DD, cohorts YYYY-MM to YYYY-MM, export E..)
**Answer.** The curve <flattens at x % after month m | does not flatten>. Monthly logo churn <a %>, of which
involuntary <b %>. Main reason: <theme> (n = ..). Best segment: <...>.
## Definition of retained
## Cohort table
| Cohort | Size | M0 | M1 | M2 | M3 | ... |
## Churn measures (formulas shown)
## Voluntary and involuntary
## Reasons
| Theme | Count | Said or shown | Example (paraphrased, no name) |
## Retention by segment
## Ideas
| Moment | Hypothesis | Expected effect | Testable? | Goes to (product, email, owner) |
## Limits
```

## Rules and mistakes

- Never average churn across cohorts of very different sizes without showing the cohorts.
- A cancellation path stays easy: no hidden button, no forced call. Ideas that trap customers are not proposed.
- A win-back or a discount offer is the owner's decision; the e-mail itself is briefed to `email`.
- Accounts at risk by name belong to `success`; this analysis stays at cohort and segment level.
- Write in `analyses/YYYY-MM-DD-retention.md`; the ideas go to `backlog.md`; the main finding goes into the growth
  model.
