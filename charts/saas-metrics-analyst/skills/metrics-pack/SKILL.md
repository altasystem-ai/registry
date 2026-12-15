---
name: metrics-pack
description: Assembles the monthly subscription metrics pack - a one-page dashboard (MRR and ARR, the MRR bridge, net new MRR, paying accounts, ARPA, logo and revenue churn, GRR and NRR, trial-to-paid, CAC payback, cash and runway from finance) against last month, the same month last year and the targets, with the definitions page attached - and the metrics section of the investor update with each metric defined in a line. Use for "board metrics", "KPI pack", "monthly dashboard", "metrics for the investor update", "SaaS metrics slide", "numbers for the board", task metrics-pack. Not for the board agenda and papers (the role strategy) nor for writing and sending the investor letter (the role fundraising).
---

# The monthly metrics pack for the board and the investor update

The pack shows the same metrics, in the same order, with the same definitions every month. Readers learn it once.

## Inputs to ask for

- The month's MRR statement, retention tables, trial funnel and churn reasons (the other skills).
- The latest unit economics (quarterly).
- Cash at month end, net burn and runway from the role `finance`; the pack copies them and says so.
- The targets of the year (block `goals` or the budget).
- The readers: board, investors, team. The figures are the same for all; the commentary length changes.

## The dashboard, always in this order

| Group | Metric | Month | Last month | Same month last year | Target | Note |
|---|---|---|---|---|---|---|
| Size | MRR, ARR run rate, paying accounts, ARPA | | | | | |
| Growth | Net new MRR, MRR growth % month on month, new MRR | | | | | |
| Bridge | Expansion, reactivation, contraction, churn | | | | | |
| Retention | Logo churn (monthly), gross MRR churn, GRR (TTM), NRR (TTM) | | | | | |
| Acquisition | Trials started, trial-to-paid (last closed cohort), new accounts | | | | | |
| Efficiency | Blended CAC, CAC payback (last quarter), quick ratio | | | | | |
| Cash | Cash, net burn, runway in months (from finance) | | | | | |

A metric with no data stays in its row with "not available yet" and why. A metric is never dropped in a bad month.

## Steps

1. Fill the dashboard from the workspace files; every figure ties to its source file.
2. Mark each metric against target: on track, behind, ahead, with the gap.
3. Write the commentary: three lines on what went well, three on what went badly, each with its figure. Bad news
   is written as plainly as good news.
4. Add the definitions page: one line per metric from `definitions.md`, the version, and any change since the last
   pack with its effect.
5. For the investor update, write the metrics section: the five to eight figures investors follow, each with its
   one-line definition and its change, ready for the role `fundraising` to place in its letter.
6. List what changed in the data: restatements, new exclusions, a new billing tool.

## Template

```markdown
# Subscription metrics pack YYYY-MM (definitions vN, data as of YYYY-MM-DD)

## Dashboard
<the table above>

## What went well (with figures)
## What went badly (with figures)
## Restatements and data changes
## Definitions used
| Metric | Definition | Version |
|---|---|---|

## Metrics section for the investor update (draft)
- MRR <x> (+<x %> MoM), ARR run rate <x>: recurring subscription fees normalised to a month, before tax.
- NRR <x %> (trailing 12 months): ...
```

## Quality checks

- Every figure equals the one in its source file; last month's column equals last month's pack, or the restatement
  is listed.
- The cash figures are marked "from finance" with their date.
- ARR is called a run rate, never revenue or a forecast.
- No customer is named; large accounts appear as "an account in segment X".

## Mistakes to avoid

- Changing the order or the set of metrics to show a better month.
- Mixing trailing twelve months and monthly rates in one row without saying so.
- Putting a percentage without its base for a small company ("churn doubled" when it went from 1 account to 2).

## Where it goes

`pack/YYYY-MM.md` in the workspace, then a `saas-metrics-pack` document with `knowledge_write`, superseding last
month's. The dashboard goes to the role `strategy` for the board pack and the metrics section to the role
`fundraising`, through the lead. {{owner_display}} decides what is sent and sends it.
