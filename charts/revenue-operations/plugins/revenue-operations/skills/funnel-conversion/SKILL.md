---
name: funnel-conversion
description: Analyses the sales funnel from lead to won deal from CRM exports and stage history: stage-to-stage conversion by creation cohort, time in stage, sales velocity (deals x win rate x average deal size / cycle length), the bottleneck stage, and the breakdown by source, segment and owner with sample sizes. Use for "conversion rates", "where do we lose deals", "funnel", "sales cycle", "sales velocity", "how many leads do we need", "pipeline math", task analysis. Not for product or marketing funnels outside sales (a data analyst's work), nor for why deals were won or lost (skill win-loss-analysis).
---

# Funnel conversion and sales velocity

The funnel says how many records reach each step and how long it takes. Read by cohort, it shows the bottleneck,
sizes the pipeline the target needs, and tells which lever (more deals, a better win rate, bigger deals, a shorter
cycle) is worth working on.

## Inputs to ask for

- Leads, with created date, source, segment, status and conversion date when converted.
- Deals, with created date, stage history (date of entry in each stage), amount, outcome, close date, source,
  segment, owner.
- The stage definitions in force and the date of their last change (`process/stages.md`).
- The period to analyse: at least two full sales cycles, ideally 12 months.

## Steps

1. **Check** the exports (skill `crm-hygiene`): stage history present, no duplicate deals, stage names mapped to the
   stages in force.
2. **Define the steps** of the funnel: lead, qualified lead (as defined in `rules/scoring.md`), deal created, each
   open stage, won. A deal that skipped a stage counts as having passed it.
3. **Cohorts**: group records by the month (or quarter) they entered the funnel, not by the month they closed.
   Leave out cohorts too young to have finished: younger than the median cycle plus one month, or mark them
   "still open".
4. **Conversion** per step = records that reached the next step / records that reached this step, per cohort.
   Cumulative win rate = won / deals created. Win rate on decided deals = won / (won + lost) is shown apart.
5. **Time**: median days in each stage and median cycle (created to won), won and lost apart. Medians, not means: a
   few old deals distort a mean.
6. **Velocity** = (open deals x win rate x average won deal size) / median cycle in days, giving revenue per day of
   the current pipeline. Compute it per segment or source to compare, and show which of the four terms explains a
   difference.
7. **Breakdowns**: by source, segment, deal size band and owner. Next to each rate, the counts (n). Below 30
   records in a cell, say "indicative"; for two rates that look different, give the 95 percent interval of each
   (Wilson interval) and say whether they overlap.
8. **Bottleneck**: the step with the lowest conversion against its own history, or the longest time against the
   median, in recent cohorts. One bottleneck, named, with what could explain it and how to check.
9. **Reverse funnel**: from the target, the number of won deals needed (target / average won size), then of deals
   created (/ cumulative win rate), then of qualified leads and leads, with the time it takes (median cycle). Say
   the month when the pipeline for next period must exist.

## Template

```markdown
# Funnel and velocity, cohorts YYYY-MM to YYYY-MM (exports of YYYY-MM-DD)

**Bottleneck: <step>, conversion N% (was N% over the previous period, n = N).** Lever with the most effect: <..>.

## Funnel by cohort
| Cohort | Leads | Qualified | Deals | Stage 2 | Stage 3 | ... | Won | Cum. win rate |
## Conversion and time per step (median days, won and lost apart)
## Velocity: N per day (deals N x win rate N% x size N / cycle N days), by segment
## Breakdowns (rate, n, interval)
## Reverse funnel for the target of <period>
## Method and limits (cohorts left out, stage changes, small samples)
```

## Rules

- Cohorts by entry date; never mix a closed-date view and a created-date view in one table.
- Every rate shows its numerator and denominator, or n beside it.
- Comparisons between owners carry their context (territory, segment, tenure) and never rank on small samples.
- Correlation is not cause: a source that converts better may just bring bigger companies. Say what would test it.

## Mistakes to avoid

- Computing conversion on the deals that closed this month: young cohorts look worse, old deals look better.
- Leaving out lost deals that never had their stage history: they make the funnel look healthier than it is.
- Comparing across a change of stage definitions without mapping the old stages.

## Where it goes

`analyses/YYYY-MM-DD-funnel.md` in the workspace, then a `revenue-analysis` document with `knowledge_write` (the
bottleneck, the conversion and time per step, velocity, the reverse funnel), superseding the previous funnel one.
