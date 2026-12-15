---
name: experiment-readout
description: Reads a finished growth experiment against its design - checks it ran as planned and the sample ratio, gives the effect with a 95 % confidence interval, compares it with the minimum effect, checks guardrails and novelty, takes the decision written in advance and records the learning, win or not. Use for "did the test work", "read the A/B test", "is it significant", "results of the experiment", "should we ship the variant". Not for designing a test (skill experiment-design) nor for a before/after change without a control group, which is read with its limits stated.
---

# The experiment readout with honest statistics

The readout answers three questions in this order: can the result be trusted, how large is the effect and how sure
are we, what do we do and what did we learn. It follows the design document; it does not rewrite it.

## Inputs to ask for

- The design document (`experiments/NNN-<name>.md`).
- An export per group: units, conversions (or for a mean: count, sum and sum of squares), ideally per day.
- The guardrail metrics per group.
- Anything that changed during the test: a release, a campaign, an outage, a price change.

When the space has the role `data` and the decision is costly (a price, a page that brings most sign-ups), ask it for a
second reading before answering.

## Steps

1. **Did it run as planned?** Planned end date reached, no change to the variants, no change of metric. If the test
   was stopped early without a planned rule, say the result is weaker than it looks.
2. **Sample ratio check.** Compare the units per group with the planned split. A chi-square test with p under 0.01
   (for a 50/50 split on thousands of units, a gap of more than about 1 to 2 %) means the assignment broke: stop,
   find the cause, do not read the effect.
3. **Effect.** Rate per group, absolute difference, relative difference.
4. **Interval.** 95 % confidence interval for the absolute difference of two rates: difference plus or minus 1.96 x
   square root of (p1(1-p1)/n1 + p2(1-p2)/n2). Show the computation. Give the interval, then the p-value if asked,
   never a p-value alone.
5. **Compare with the decision rule.** Interval entirely above the minimum effect: ship. Above 0 but reaching below
   the minimum: real but maybe small, the owner decides on cost. Crossing 0: no evidence of an effect, whatever the
   point estimate. Entirely below 0: the variant hurts.
6. **Guardrails.** Same computation; a guardrail worse beyond its threshold blocks shipping.
7. **Novelty and time.** Compare the effect in the first week and the last. A fading effect suggests novelty; read the
   later weeks as the likely long-term effect.
8. **Segments**, only those planned in the design. An unplanned segment that "won" is a hypothesis for the backlog.
9. **Learning.** One line for `learnings.md`: what we now believe about customers, and how sure. Then rescore the
   close ideas in the backlog.

## Honesty rules

- **No peeking.** A result looked at daily and stopped when it looked good is not a result; say how many looks there
  were.
- **One success metric.** Twenty metrics compared at 0.05 give about one false win by chance.
- **Underpowered is said.** If the sample planned was not reached, or there are fewer than about 100 conversions per
  group, the readout says the test could not detect the effect it was built for.
- **"Not significant" is not "no effect".** It means the test did not show one; the interval says which effects remain
  possible.
- **Winner's curse.** Among tests that win, the measured effect tends to overstate the true one; forecast with the
  lower half of the interval.
- **Revenue is noisy.** A mean of revenue per visitor needs far more people than a conversion rate; say so before
  drawing a conclusion from it.

## Template

```markdown
## Readout  (YYYY-MM-DD)
**Decision.** <ship | iterate | drop | rerun>, because <one sentence with the interval>.
### Did it run as planned?
<dates, changes during the test, sample ratio: n control / n variant, p = ..>
### Result
| Group | Units | Conversions | Rate |
| Control | | | |
| Variant | | | |
Difference: <+x points> (<+y %> relative), 95 % interval <a to b> points. Minimum effect planned: <d>.
### Guardrails
| Metric | Control | Variant | Interval | Threshold | OK? |
### Over time
<week 1 effect vs last week effect>
### Learning
<what we now believe, confidence, what to test next>
```

## Where it goes

Below the design in `experiments/NNN-<name>.md`, one line in `learnings.md`, and the readout with its decision as the
knowledge document `growth-experiment`. Shipping the variant is the owner's decision; you say what the data supports.
