---
name: email-report
description: Reads the results of the month's e-mails, campaigns and automations (delivered, click rate, click-to-open, conversion, revenue per recipient, unsubscribe and complaint rates, list growth) and writes the monthly e-mail report with what to stop, start and keep. Use for "how did our emails do", "monthly email report", "newsletter results", "is email working", "email revenue". Not for planning a test (skill email-testing) nor for a deliverability review (skill deliverability).
---

# Reading the results

## Inputs to ask for

- The campaign export of the month: per send, recipients, delivered, unique opens, unique clicks, unsubscribes,
  complaints, conversions, revenue.
- The automation export of the month, per sequence and per e-mail.
- List size at the start and the end of the month, new subscribers by source.
- The attribution window the tool uses (often 5 days after a click): say it in the report.

## The measures

| Measure | Formula | Read it as |
|---|---|---|
| Delivery rate | delivered / sent | under 98 %: look at bounces |
| Click rate | unique clicks / delivered | the main measure of interest |
| Click-to-open | unique clicks / unique opens | how the content performs for those who opened; opens are inflated, so use it to compare sends, not as truth |
| Conversion rate | conversions / delivered | the measure of the goal |
| Revenue per recipient | revenue / delivered | compares sends of any size |
| Unsubscribe rate | unsubscribes / delivered | over 0.5 % on a send: relevance or frequency |
| Complaint rate | complaints / delivered | over 0.1 %: act; at 0.3 %: stop and review |
| List growth | (new - lost) / list at start | lost = unsubscribed + bounced + complained |

Open rates are reported only as a trend, with a note that privacy features open many messages on their own.

## Steps

1. Compute the measures per send and per automation; total the month.
2. Compare with the previous three months of the same space, not with industry averages (ask the lead for a sector
   benchmark if the owner wants one, and name its source).
3. Separate automations from campaigns: automations usually bring a large share of revenue from a small share of
   sends; say what share here.
4. Find the three facts that matter (best send and why, worst send and why, a risk).
5. Decide: what to **stop**, what to **start**, what to **keep**, each with the figure that justifies it.
6. Name one next action and who must act.

## Template

```markdown
# E-mail report, YYYY-MM

Sends: N campaigns, N automations. Delivered N. List N (growth x %).
Revenue from e-mail: <amount> (automations x %, campaigns y %), attribution <window>.

| Send | Delivered | Click % | CTO % | Conv % | Rev / recipient | Unsub % | Complaint % |
|---|---|---|---|---|---|---|---|

## Three facts
## Stop
## Start
## Keep
## Tests of the month and what they taught
## Next action: ... (who)
```

## Mistakes to avoid

- A report that lists figures without a decision.
- Praising a high open rate.
- Comparing a send to 500 champions with a send to 20,000 people on rates alone: compare revenue per recipient and
  say the segment.
- Revenue counted twice when a person clicked two e-mails: state the tool's attribution rule.

## Where it goes

`reports/YYYY-MM.md` in the workspace, then an `email-report` document with `knowledge_write`: the summary line, the
three facts, stop, start, keep, and the next action.
