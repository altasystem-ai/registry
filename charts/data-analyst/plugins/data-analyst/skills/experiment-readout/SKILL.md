---
name: experiment-readout
description: Plans an experiment before it starts (hypothesis, success metric, guardrails, sample size, duration) and reads it once it ends (sample ratio check, effect with a confidence interval, practical significance, novelty effect, decision). Use for "A/B test", "split test", "did the new page work", "how long should the test run", "is this significant". Not for a before/after comparison without a control group (skill exploratory-analysis, with that limit stated).
---

# Planning and reading an experiment

A test read without a plan finds whatever it looks for. The plan is written and agreed before the first visitor.

## Part 1: the plan (before the test)

Ask for: the change, who sees it, the success metric, the current value of that metric and its weekly volume.

```markdown
# Experiment: <name>
- Hypothesis: If we <change>, then <metric> will <rise/fall> because <reason>.
- Unit of randomisation: <visitor | account | order>; split 50/50
- Success metric: <one, from metrics.md>, current value <x %> on <n per week>
- Guardrails: <metrics that must not degrade: refunds, support tickets, margin>
- Minimum effect worth acting on: <absolute or relative, e.g. +1 point from 4 %>
- Sample size per group: <n>  (alpha 0.05, power 0.8)
- Duration: <whole weeks, at least 2>; end date fixed: YYYY-MM-DD
- Decision rule: ship if the interval for the effect is above 0 and the guardrails hold
```

**Sample size for a rate**, close enough to plan: n per group = 16 x p x (1 - p) / d squared, where p is the base
rate and d the absolute effect. Base 4 %, effect 1 point: 16 x 0.04 x 0.96 / 0.0001 = about 6 150 per group. Show
the computation. If the traffic cannot reach it in 4 weeks, say so: test a bolder change, a metric higher in the
funnel, or do not test.

## Part 2: the readout (after the test)

Ask for an export with, per group: units, conversions (or the sum and the sum of squares for a mean), and per day if
possible.

1. **Did it run as planned?** End date reached, no change during the test.
2. **Sample ratio check.** Groups should match the split. With a 50/50 plan, a gap above 1 % on large groups
   (chi-square p under 0.01) means a broken assignment: stop, the result is not readable.
3. **Effect.** Rate per group, absolute difference, relative difference.
4. **Confidence interval** for the difference, 95 %: difference plus or minus 1.96 x square root of
   (p1(1-p1)/n1 + p2(1-p2)/n2). Give the interval, not a bare p-value.
5. **Practical significance.** Compare the interval with the minimum effect from the plan. Interval entirely above it:
   ship. Crossing 0: no evidence, whatever the point estimate. Above 0 but below the minimum: real but small, the
   owner decides on cost.
6. **Guardrails.** Same computation; a degraded guardrail blocks shipping.
7. **Novelty.** Compare the effect in week 1 with the last week. An effect that fades is likely novelty; a growing
   one may be learning.
8. **Segments** only if planned; an unplanned segment win is a hypothesis for the next test, not a result.

## Rules

- No peeking: the result is read at the planned end, not when it first looks good. If an early look is needed,
  say it inflates false positives.
- One success metric. Ten metrics tested give one false win in two at 0.05.
- Under 100 conversions per group, say the test is underpowered whatever it shows.
- "Not significant" means "not shown", not "no effect"; give the interval.

## Where it goes

`experiments/<name>.md` holds plan then readout. The readout with the decision is written with `knowledge_write`,
kind `experiment-readout`.
