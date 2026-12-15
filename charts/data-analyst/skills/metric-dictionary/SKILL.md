---
name: metric-dictionary
description: Keeps one definition per metric (name, formula, source, grain, owner, known traps) and the metric tree that links a north star to its input metrics and counter-metrics. Use when a metric is named without a definition, two people disagree on a figure, "what do we mean by active", "define churn", "which KPIs should we track", "north star". Not for computing a figure for a question (skill exploratory-analysis).
---

# The metric dictionary and the metric tree

Half of "the numbers do not match" is two definitions under one name. The dictionary gives each metric exactly one.

## When to use

- A `metric` task.
- Any brief whose metric is not yet in `metrics.md`.
- Two figures for "the same" metric disagree: find the two definitions before anything else.
- Once a quarter, or when `goals` changes: review the tree.

## Inputs to ask for

The metric's name as people say it, how it is used today (which report, which decision), the source system, and
who owns it (the person who answers "is this number right?").

## One entry of the dictionary

```markdown
### <Metric name> (`snake_case_id`)
- Meaning: <one plain sentence>
- Formula: <numerator> / <denominator>, or <aggregation> of <field>
- Unit and format: <%, count, currency with code, days>
- Source: <system, table or export, columns>
- Grain: <one value per day | week (starts <day>) | month>, time zone <tz>
- Filters: <included / excluded: tests, staff, refunds, free plans>
- Owner: <role or person>
- Direction: <higher is better | lower is better>
- Counter-metric: <the metric that must not degrade when this one improves>
- Known traps: <double counting, late data, currency, time zone, definition changes and their dates>
- Spreadsheet or SQL: <the formula or query fragment that computes it>
- Changed: YYYY-MM-DD <what changed and why>
```

## Steps for a definition

1. Collect the current uses: where the metric appears and the figure each shows.
2. Write the candidate formula with an explicit numerator, denominator and time window.
3. Test it on an export you have read: compute it, compare with the figures people quote, explain any gap.
4. Fill the entry; mark "proposed" until the owner (through the lead) says yes.
5. Update `metrics.md` and write a new `metrics` document with `knowledge_write` (supersede the previous one).

## The metric tree

```markdown
North star: <metric> = <how inputs combine>   (value delivered to customers, measured weekly)
  Input 1: <metric>  lever: <team or action that moves it>
    Sub-input: ...
  Input 2: <metric>
  Input 3: <metric>
Counter-metrics (guardrails): <metric> must stay above/below <threshold>
```

- A good north star reflects value received by the customer, moves within weeks, and is not revenue alone
  (revenue lags; it sits beside the tree as the result).
- 3 to 5 input metrics, each one a team can move directly. Prefer a multiplicative split when it holds
  (revenue = customers x orders per customer x average order value): it shows which factor moved.
- At least one counter-metric per input that can be gamed (sign-ups against activation, speed against refunds,
  discounts against margin).

## Traps to write down for each metric

- Ratio of averages against average of ratios. Counting users against counting events.
- "Active" without the action and the window (active = placed an order in the last 28 days).
- Churn by customers against churn by revenue; gross against net revenue retention.
- Late-arriving data (refunds, chargebacks) that change last week's figure.
- A definition change: keep the old series, mark the break date, never splice silently.

## Where it goes

`metrics.md` in your workspace (the full dictionary and tree) and a `metrics` knowledge document with
`knowledge_write`, so the lead, product and finance read the same definitions.
