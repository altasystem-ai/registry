---
name: cohort-funnel
description: Builds cohort tables, funnels and retention curves from exports, with the denominator of each step stated, and finds the largest drop. Use for "retention", "churn", "how many come back", "conversion funnel", "where do we lose people", "activation", "cohort". Not for a single average or breakdown (skill exploratory-analysis) nor for an A/B test (skill experiment-readout).
---

# Cohorts, funnels and retention

## Inputs to ask for

- An export of events or orders with at least: a person or account id, a date, and the event or step. One row per
  event, not a pre-aggregated table, unless the file would be too large (then ask for the aggregate below).
- The cohort definition (month of first order, week of sign-up), the steps of the funnel in order, the time window.

If the raw file is too large, write the aggregate query (skill `sql-query`): one row per cohort and period number,
with the count of distinct ids. That table is small and enough.

## Cohort and retention

1. Assign each id to its cohort: the period of its first qualifying event (first order, not sign-up, if retention
   means buying again).
2. For each cohort and each period number (0, 1, 2 ...): distinct ids active in that period.
3. Retention = active in period n / cohort size (period 0). State the size of every cohort.
4. Lay the table as a triangle; the most recent cohorts have fewer periods. Never count an unfinished period.

```markdown
| Cohort  | Size | M0   | M1  | M2  | M3  |
|---------|------|------|-----|-----|-----|
| 2026-06 | 412  | 100% | 31% | 24% | 21% |
| 2026-07 | 455  | 100% | 28% | 22% |     |
| 2026-08 | 390  | 100% | 33% |     |     |
```

5. Read it three ways: down a column (are newer cohorts better at the same age?), along a row (where does the curve
   flatten?), and the diagonal (a calendar event hitting all cohorts at once).
6. A curve that flattens means a core that stays; a curve that keeps falling to zero means no retained core.
7. Revenue retention apart from customer retention: net revenue retention can exceed 100 % while customers leave.

## Funnel

1. List the steps in order, each with its exact event. Decide: strict order or not, and the time window (sign-up to
   first order within 14 days).
2. Count distinct ids reaching each step within the window.
3. Give two rates per step: from the previous step, and from the top.

```markdown
| Step            | Ids   | From previous      | From top |
|-----------------|-------|--------------------|----------|
| Visited pricing | 5 200 |                    | 100 %    |
| Started trial   | 640   | 12.3 % (640/5 200) | 12.3 %   |
| Activated       | 290   | 45.3 % (290/640)   | 5.6 %    |
| Paid            | 96    | 33.1 % (96/290)    | 1.8 %    |
```

4. The largest drop is the step with the lowest rate from the previous step weighed by volume lost (ids lost there).
   Name it and segment it (channel, device, plan) before proposing a cause.

## Rules

- Every percentage states its denominator, in the table or in a sentence.
- A cohort under 50 ids is shown but not compared; group small cohorts by quarter.
- Same window for all cohorts; recent ones that have not had the full window are marked "incomplete".
- Users who skip a step: say whether they count as passing it.
- Seasonal cohorts (December buyers) are compared with the same month a year before when possible.

## Mistakes to avoid

- Mixing calendar time and cohort age in one table.
- Counting events instead of distinct ids.
- Calling a low step "the problem" without its volume: a 20 % step on 30 people matters less than a 60 % step on 5 000.

## Where it goes

`analyses/YYYY-MM-DD-<topic>.md`; the finished reading becomes a report (skill `analysis-report`, kind `analysis`).
