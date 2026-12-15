---
name: analysis-brief
description: Frames an analysis question before any figure is computed, in a one-page brief that names the decision it serves, the metric, the population, the period, the comparison and the answer that would change the decision. Use when a question about the data arrives, "can you look at", "why did X drop", "how many", "is it working", "pull the numbers on". Not for defining a metric for good (skill metric-dictionary) nor for writing the final report (skill analysis-report).
---

# Framing an analysis question

Most wasted analyses answered a question nobody needed answered. Frame first, compute second. A brief takes ten
minutes and saves hours.

## When to use

Every `analysis` task, and any question that will need more than one export or one query. Skip it only for a
lookup that one row of one file answers ("how many orders yesterday?").

## Inputs to ask for

Ask at most three questions, in this order, and only those the request does not answer:

1. **The decision.** What will be done differently depending on the answer? Who decides, and by when?
2. **The comparison.** Compared with what: last period, a target from `goals`, another segment, a control group?
3. **The threshold.** Which value would change the decision? ("If repeat rate is under 20 %, we stop the promo.")

## Steps

1. Restate the question in one sentence, then rewrite it as a measurable question:
   vague "are customers happy?" becomes "has the share of customers who reorder within 60 days changed since June?".
2. Fill the template below. Every field gets a value or "unknown, to ask".
3. Check the metric against `metrics.md`. If it is not defined there, define it (skill `metric-dictionary`)
   or mark the brief "definition proposed".
4. List the data needed: export or table, columns, period, grain (one row per what?). Write the query if needed
   (skill `sql-query`).
5. Write the hypotheses you will test, at most three, each with the figure that would confirm or refute it.
6. Send the brief to the asker in the thread and wait for a yes on the decision and the threshold before computing,
   unless the request already gave them.

## Template

```markdown
# Brief: <question in one line>

- Date: YYYY-MM-DD   Asked by: <role>   Wanted by: YYYY-MM-DD
- Decision it serves: <what changes, who decides>
- Measurable question: <one sentence with metric, population, period>
- Metric: <name from metrics.md> (formula: ...)
- Population: <who is counted; who is excluded and why (tests, staff, refunds)>
- Period: <start> to <end>, time zone <tz>
- Comparison: <previous period | same period last year | target | segment | control>
- Answer that changes the decision: <threshold, in the metric's unit>
- Hypotheses: 1. ... (confirmed if ...) 2. ...
- Data needed: <file or table, columns, grain>
- Out of scope: <what this analysis will not answer>
```

## Rules

- One brief, one decision. Two decisions make two briefs.
- A comparison is mandatory: a number with nothing to compare with is trivia.
- Name exclusions up front (test accounts, internal users, refunds, the partial current day or week).
- Prefer the shortest period that answers; say why if longer.
- If no answer could change the decision, say so: the analysis is not worth doing.

## Mistakes to avoid

- Starting from the data available instead of the decision ("let us see what is in the export").
- A metric with no population ("conversion" of whom, from what step).
- Comparing a partial period with a full one (this month so far against all of last month).
- Moving the threshold after seeing the result.

## Where it goes

`briefs/YYYY-MM-DD-<topic>.md` in your workspace. It is not a knowledge document; the final report is
(kind `analysis`, skill `analysis-report`), and it links its brief.
