---
name: ad-test-plan
description: Plans a creative or ad test before it runs (question, hypothesis, one variable, metric, sample size and duration from the campaign's real volume, decision rule) and reads it at its planned end. Use for "test creatives", "A/B test our ads", "which ad is better", "how long should the test run", "is this winner real", "testing roadmap". Not for page experiments run on the site (role data or the owner's tools), nor for writing the variants (skill ad-variants).
---

# The creative testing plan

Most ad tests in a small account are too small to read. The plan says before launch whether the question can be
answered with the volume at hand, and if not, which bolder test or higher metric can.

## Inputs to ask for

- The question in one line and the decision it will drive.
- The campaign's weekly impressions, clicks and conversions over the last 4 weeks, from the export.
- The variants ready (skill `ad-variants`) and what differs between them.
- Which test method the platform offers: its built-in split test (audiences split, no overlap) or ads rotating in
  the same ad set or ad group (cheaper, not a clean test: the delivery algorithm favours one ad early).

## Steps

1. **Hypothesis.** "If <change>, then <metric> will <rise> because <reason>." One variable: the angle, or the hook,
   or the format, never several at once.
2. **Choose the metric** by the volume available:
   - Conversion rate or cost per acquisition when there are enough conversions.
   - Otherwise a metric higher in the funnel (click-through rate, cost per click, hook rate of a video), said plainly
     as a proxy: an ad can win clicks and lose sales.
3. **Minimum effect worth acting on**, from money: the improvement that would change the budget decision.
4. **Sample size per variant**, for a rate, close enough to plan:
   n = 16 x p x (1 - p) / d squared, where p is the base rate and d the absolute difference to detect
   (about 80 % power at a 5 % significance level, two variants).
   Example: click-through rate 1.5 %, detect 1.5 % to 2.0 % (d = 0.005): 16 x 0.015 x 0.985 / 0.000025 = about
   9,500 impressions per variant. Conversion rate 3 % of clicks, detect 3 % to 4 %: 16 x 0.03 x 0.97 / 0.0001 = about
   4,650 clicks per variant. Show the computation each time.
5. **Duration** = sample needed / weekly volume per variant, rounded up to whole weeks, at least one full week to
   cover weekdays and weekend. Over 4 to 6 weeks: the test is not feasible as designed; propose a bolder change, a
   higher metric, fewer variants or a larger budget share, and say so.
6. **Decision rule**, written now: the winner is kept if the confidence interval of the difference is above zero at
   the planned end and the cost per acquisition is not worse; otherwise no winner, keep the cheaper or the
   control.
7. **Reading at the end**: rates, difference, 95 % interval
   (difference plus or minus 1.96 x square root of p1(1-p1)/n1 + p2(1-p2)/n2), check that delivery was split as
   planned, compare the first and last week. The role `data`, when the space has it, checks a reading the decision
   depends on.

## Template

```markdown
# Test: <name>  (planned YYYY-MM-DD)
- Question and decision: ...
- Hypothesis: If ..., then ... because ...
- Variable: <one>; control: <ad name>; variant: <ad name>
- Method: <platform split test | rotation in the same ad set>, limit: ...
- Metric: <...> (proxy? yes/no); base rate <p> over <period> [export]
- Minimum effect: <d>; sample per variant: <n> (computation shown)
- Weekly volume per variant: <v>; duration: <weeks>; end date: YYYY-MM-DD
- Budget of the test: <amount>
- Decision rule: ...

## Reading (YYYY-MM-DD)
| Variant | Impressions | Clicks | Conv. | Rate | CPA |
|---|---|---|---|---|---|
Difference: <x>, 95 % interval <a to b>. Split as planned: yes/no. Week 1 vs last week: ...
**Decision.** ...

## Testing roadmap (next tests, one line each, ordered by money at stake)
```

## Rules

- No peeking to stop early on a good day; an early look is stated as inflating false winners.
- An unplanned segment that "won" is a hypothesis for the next test, not a result.
- Under about 100 conversions per variant, a test read on conversions is underpowered whatever it shows.
- A platform's "winning ad" label or automatic budget shift is not a test result.

## Where it goes

`tests/<name>.md` holds plan then reading, and the knowledge document `ad-test-plan` is written at each stage.
