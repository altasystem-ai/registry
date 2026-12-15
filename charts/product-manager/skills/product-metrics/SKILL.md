---
name: product-metrics
description: Defines the north star metric and its input metrics, writes an event and a success criterion before anything is built, and reads an experiment or a release honestly (sample size, guardrails, no peeking). Use for "what should we measure", "north star", "define the event", "did it work", "read this A/B test", "is this significant". Not for scoring work (prioritisation).
---

# Metrics and experiments

When the space has the role `data`, it keeps the metric dictionary and reads experiments: this skill sets, with the
owner, the north star, the success criterion and the guardrail of each spec, hands the event and the criterion to
`data` through the lead for its dictionary and its plan, and quotes its readout in section 4. Without `data`, all of
it is done here.

## 1. North star and inputs (`metrics.md`, top)

- **North star**: one number that counts value delivered to customers and leads revenue: "weekly accounts that send
  at least one invoice", not "sign-ups" or "page views".
- Test it: does it go up only when customers get value? Can the team move it within a quarter? Is it counted weekly?
- **Input metrics**, 3 to 5, that the team can act on, typically breadth (how many use), depth (how much), frequency
  (how often), efficiency (how fast they succeed). Each with its owner and its current value.

## 2. Before building: the event and the criterion

For each spec, write before the build:

```markdown
## Event: <object_action>, e.g. invoice_sent
- Fires when: <exact moment, server side if possible>
- Properties: <account id, plan, source>; never a name, an e-mail or free text from the user
- Counted as: unique accounts per week
## Criterion for <spec>
- Metric: <metric> from <baseline, period> to <target> within <n> days
- Guardrail: <metric> must not fall more than <x%>
- Decision: ship to all if met; iterate if between <a> and <b>; roll back if guardrail broken
```

## 3. An experiment

1. Hypothesis: "Because <evidence>, we believe <change> will move <metric> for <segment>."
2. Sample size before the start: baseline rate, minimum detectable effect, 95% confidence, 80% power. Rough rule:
   per variant n ~ 16 x p(1-p) / d^2 (p baseline rate, d absolute effect). If the traffic cannot reach it in 4 weeks,
   do not run an A/B test: run a before and after with a holdout, or qualitative sessions, and say the evidence is
   weaker.
3. Run full weeks (at least one, ideally two) to cover weekday effects. Fix the end date; do not stop at the first
   significant reading.
4. Check sample ratio: a 50/50 split that arrives 52/48 on large numbers means broken assignment; the result is void.

## 4. Reading honestly

```markdown
# Reading: <experiment or release>, <dates>
- Primary metric: control <x%> (n=<>), variant <y%> (n=<>), difference <d> [95% CI <lo>, <hi>]
- Guardrails: ...
- Sample ratio check: ok / failed
- Verdict: win | flat | loss | invalid
- What we learned, what we do next
```

- A confidence interval that crosses zero is "flat", not "trending up".
- Segments looked at after the fact are hypotheses for the next test, not results.
- Novelty effect: a lift that fades in week two is reported as such.
- Report a flat or a loss with the same care as a win.

Write a short summary in the thread; the reading goes in `metrics.md`. The figures come from the lead or the
measurement tool named in the `product` block: never invent a count.

## Mistakes to avoid

- Vanity metrics (total sign-ups ever, page views) as success.
- Ten metrics with no primary one: you will find a winner by chance.
- Changing the criterion after seeing the data.
