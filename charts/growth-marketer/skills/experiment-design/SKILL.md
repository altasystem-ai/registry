---
name: experiment-design
description: Writes the design document of a growth experiment before it starts - hypothesis, one success metric and its guardrails, unit and split, minimum effect worth acting on, sample size computed and shown, duration in whole weeks, stop rule and decision rule - and says when a test cannot answer and what to do instead. Use for "design a test", "A/B test plan", "how long should it run", "how many visitors do we need", "can we test this", "experiment doc". Not for reading results (skill experiment-readout) nor for choosing which idea to test (skill experiment-backlog).
---

# The experiment design document

A test read without a written design finds whatever it looks for. The design is written, agreed by the lead and the
owner, and frozen before the first person enters the test.

## Inputs to ask for

- The idea and its hypothesis from the backlog (skill `experiment-backlog`).
- What changes exactly (page, message, offer, step), and who builds and launches it.
- The current value of the success metric and its weekly volume, from an export of the last 4 to 8 weeks.
- The testing tool or method available (a split in the site builder, alternating weeks, a holdout list): you do not
  operate it, you need to know what it can do.

## Steps

1. **Hypothesis.** "If we <change> for <who>, then <metric> will <rise or fall> by at least <d>, because <evidence>."
2. **One success metric**, defined in `metrics.md`, as close to value as the volume allows (a paid conversion beats a
   click, if there are enough of them).
3. **Guardrails**: 1 to 3 metrics that must not get worse (refunds, cancellations, support tickets, margin, unsubscribe
   rate).
4. **Unit and split.** Randomise by the unit that experiences the change (visitor, account, order), 50/50 unless the
   risk calls for a smaller exposed group. The same unit stays in the same group for the whole test.
5. **Minimum effect worth acting on (d).** The smallest change that would justify the cost of shipping it. Agreed with
   the lead before computing anything.
6. **Sample size**, shown, for a rate, two-sided, alpha 0.05, power 0.8: n per group = 16 x p x (1 - p) / d squared,
   p the base rate, d the absolute effect. Example: base 5 %, d = 1 point: 16 x 0.05 x 0.95 / 0.0001 = 7 600 per
   group. For a mean (revenue per visitor): n per group = 16 x variance / d squared, the variance from the export.
7. **Duration** = sample size / weekly volume per group, rounded up to whole weeks, at least 2 weeks so that every
   weekday is seen twice, and longer when the buying cycle is longer than a week. Fix the end date.
8. **Feasibility.** If the duration exceeds 6 to 8 weeks: test a bolder change (a larger d), move the metric up the
   funnel, pool similar pages, or do not run a split test. Say which, and what can still be learnt without one (a
   before/after with its limits stated, five user sessions, a fake-door test with the owner's agreement).
9. **Stop rule.** Default is a fixed horizon: the test is read once, at the end date. Early stop only for harm (a
   guardrail beyond its threshold, a broken variant, a sample ratio mismatch). If the team needs interim looks,
   plan them now: their number and dates, and a stricter threshold for each (for example a group-sequential design
   with O'Brien-Fleming bounds, or an always-valid method the testing tool offers), written in the design.
10. **Decision rule**, written now: ship, iterate or drop, for each possible result (see skill `experiment-readout`).

## Template

```markdown
# Experiment NNN: <name>
Status: design | agreed YYYY-MM-DD | running from YYYY-MM-DD | ended | read
## Hypothesis
If we <change> for <who>, then <metric> will <move> by at least <d>, because <evidence, with source>.
## Setup
- Change: <control> vs <variant>, built by <who>
- Unit: <visitor | account | order>; split <50/50>; exposure: <who enters the test>
- Success metric: <name> (definition in metrics.md), current <p> on <n> per week [E..]
- Guardrails: <metric, threshold that stops the test>
- Minimum effect worth acting on: <d absolute> (<relative %>)
## Sample size and duration
<computation shown> = <n> per group; <weekly volume> per group per week -> <weeks> weeks; end date YYYY-MM-DD
## Stop rule
<fixed horizon | planned interim looks with thresholds>; stop early only if <harm conditions>
## Decision rule
- Interval entirely above d: ship
- Interval above 0 but includes values below d: <owner decides on cost | iterate>
- Interval includes 0: no evidence of an effect; <drop | iterate with a bolder change>
- A guardrail worse beyond its threshold: do not ship
## What will be learnt whatever the result
```

## Rules and mistakes

- One change per variant, or accept that a win cannot say which part worked.
- No test on so few people that only a huge effect could show: say "not testable" and propose the alternative.
- Do not run two tests on the same people and the same metric at once unless the design accounts for it.
- Seasonal weeks (sales, holidays) are avoided or stated.
- A test that touches price, a promise or personal data needs the owner's agreement, written in the status line.
- Write in `experiments/NNN-<name>.md`; once agreed, write the design as the knowledge document `growth-experiment`.
