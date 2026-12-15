---
name: analysis-report
description: Writes the one-page report of an analysis (the answer first, the figures with their denominators, one chart described per message, the limits, the next question) and the weekly numbers note for the lead (5 to 10 numbers, change against last week and the same week a year before, noise or signal). Use for "write it up", "the report", "summary for the owner", "weekly numbers", "the KPIs of the week", "Monday note". Not for framing the question (skill analysis-brief).
---

# The report and the weekly numbers note

## Part 1: the one-page report

The reader has two minutes. The first line answers the question; everything else supports or limits it.

```markdown
# <The answer, as a sentence: "Repeat purchases fell because of the mix, not the product">
- Question: <from the brief>   Decision it serves: <...>
- Data: <files, period, tz, check verdict>   Date: YYYY-MM-DD

## The answer
2 to 4 sentences, with the key figures and their denominators.

## What supports it
- <figure, denominator, comparison>
- <figure ...>

## The chart
Type: <bar | line | ...>. X: <...>. Y: <..., from 0>. Series: <...>. What to see: <one sentence>.

## Limits
- <data quality caveat, period, sample size, what was not checked>

## Next question
<the one question this raises, and the data it would need>

Computation log: analyses/YYYY-MM-DD-<topic>.md
```

**Choosing the chart** (one chart, one message):
- change over time: line; few periods with values to compare: bars;
- comparing categories: horizontal bars, sorted;
- distribution: histogram or box plot, never a mean alone;
- part of a whole: stacked bar at 100 %; a pie only with 2 or 3 parts;
- relation between two numbers: scatter.

Bars start at zero. No dual axis: two charts instead. No 3D. Label the units and the time zone.

## Part 2: the weekly numbers note

For the lead, every week, from the exports of the week just ended (Monday to Sunday or the start of the week in
`data-sources`).

1. Take the 5 to 10 numbers of the metric tree (skill `metric-dictionary`): the north star, its inputs, one or two
   counter-metrics, revenue. Same list every week; a change in the list is announced.
2. For each: this week, last week, change, same week a year before (or 4 weeks before when there is no history).
3. **Noise or not.** Compute the typical weekly change over the last 8 weeks (the median of absolute changes). A
   change under 1.5 times that is noise: say "within the usual range". Above 2 times: a signal, explain it or say it
   is not yet explained. Between: watch.
4. Three lines at most of explanation, each tied to a known event (a launch, a holiday, an outage, a price change)
   or marked "unexplained".
5. One question for the lead when a signal needs a decision or another export.

```markdown
# Numbers, week YYYY-Www (<dates>, tz)
| Metric | This week | Last week | Change | Same week last year | Reading |
|---|---|---|---|---|---|
| <north star> | ... | ... | +x % | ... | within usual range |
| <input> | ... | ... | -y % | ... | signal: <why> |
## What moved
- ...
## Data notes
- <late data, partial day, export issue>
## Question for the lead
- ...
```

## Rules

- No figure without its source in the computation log; no figure not computed from a file read.
- Percent change and percentage-point change are not the same: a rate from 4 % to 5 % is +1 point, +25 %.
- A partial week is never compared with a full one.
- Say "we do not know yet" when it is true.

## Where it goes

Report: `analyses/YYYY-MM-DD-<topic>.md`, then `knowledge_write` kind `analysis`.
Weekly note: `weekly/YYYY-Www.md`, then `knowledge_write` kind `weekly-numbers`.
