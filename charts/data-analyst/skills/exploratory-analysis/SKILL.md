---
name: exploratory-analysis
description: Explores a checked export to answer a framed question: distributions before averages, median and percentiles, segments, Simpson's paradox, outliers kept or removed with a reason, and every figure traced to its rows. Use for "what is going on with", "why did it drop", "which segment", "what is the average", "break it down by". Not for cohort or funnel tables (skill cohort-funnel) nor for an experiment (skill experiment-readout).
---

# Exploring an export

You compute from files you have read, and you show how. The reader must be able to redo each figure from your notes.

## Before you start

- A brief exists (skill `analysis-brief`) and the file has a check with a usable verdict (skill `data-quality`).
- The metric is in `metrics.md`.

## Steps

1. **Totals first.** Rows, sum, period. Reconcile with the check. Write them at the top.
2. **Distribution before average.** For each number that matters, give count, min, P10, P25, median, P75, P90, max,
   and the mean. If mean and median differ by more than 20 %, the distribution is skewed: report the median and
   say why.
3. **Shape.** Describe it in words: one peak or two, a long tail, a wall at a round number, a spike on one day.
4. **Segments.** Split by the two or three dimensions the brief names (channel, plan, country, new against
   returning). For each segment: count, share of total, the metric. Segments under 30 rows get the count and no
   rate, or are grouped as "other".
5. **Simpson's check.** When the overall rate moves one way, check whether each segment moves the same way. If the
   mix of segments changed (more of a low-rate segment), the overall can drop while every segment rises. Report
   both the mix effect and the within-segment effect.
6. **Outliers.** Find values beyond P99, or beyond 3 times the interquartile range above P75. For each: real
   (a large customer) or error (a test, a unit slip)? Show the figure with and without them, and say which one you
   use and why. Never drop them silently.
7. **Time.** Plot in words the series by day or week. Mark weekends, holidays, launches, outages, price changes the
   lead told you about. A change that starts on the day of a known event is first explained by that event.
8. **Answer.** Go back to the brief's question and threshold. Answer it, or say what is missing to answer it.

## Computation log (keep in the analysis file)

```markdown
## Computations
| # | Figure | Value | From | How |
|---|---|---|---|---|
| 1 | Orders, March | 1 284 | inbox/orders-2026-03.csv | rows after removing 14 tests |
| 2 | Median basket | 46.50 EUR | same | median of column total_ttc |
| 3 | Share mobile | 61 % (783 / 1 284) | same | device = mobile |
```

## Rules and thresholds

- A rate always comes with its numerator and denominator.
- Under 100 observations, give counts, not percentages with decimals. Under 30, do not compare rates at all.
- Round for reading (2 significant digits in prose), keep full values in the log.
- Correlation is reported as such: "customers who used X spend more" is not "X makes customers spend more".
- If a figure surprises you, recheck the computation and the file before writing it.
- If the file was too large to read whole, the analysis waits for an aggregate. No figure from a partial read.

## Mistakes to avoid

- Averaging averages (mean of weekly rates instead of total numerator over total denominator).
- Comparing segments of very different sizes without saying so.
- Explaining a change with a story before checking the mix and the data.
- Reading many segments and reporting the one that moved: say how many you looked at.

## Where it goes

`analyses/YYYY-MM-DD-<topic>.md` with the computation log. The finished answer becomes a report (skill
`analysis-report`).
