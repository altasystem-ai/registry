---
name: forecast
description: Writes the weekly forecast and pipeline review: commit, best case and weighted amount for the period, coverage against the target, what moved, slipped and stalled, and the three actions of the week. Use for "forecast", "pipeline review", "where will we land this month or quarter", "are we on target", each Monday, task forecast. Not for updating one deal (pipeline).
---

# The weekly forecast and pipeline review

The forecast is a number the owner can plan with, and a short list of what to do this week to make it true. It is
written every Monday, or when the lead asks, from `pipeline.md` and the deal files only.

## Inputs to ask for

- The period (month or quarter) and the target, from `goals` or `deal-rules`.
- Any deal news not yet in the files. Update the pipeline first (skill `pipeline`).

## Steps

1. Take every open deal whose close date falls in the period.
2. Sort into categories, by evidence, not by feeling:
   - **Commit**: stage 5, signature date in the period, paper process known.
   - **Best case**: stage 3 or 4 with a close date in the period and an economic buyer engaged.
   - **Pipeline**: the rest of the period's deals.
3. Compute:
   - **Won so far** in the period.
   - **Weighted amount** = sum of amount x stage probability (from `stages.md`).
   - **Forecast** = won + commit (the number the owner plans with); upside = best case.
   - **Coverage** = open pipeline in the period / (target - won). Below 3x for a new-business period: say plainly
     the target is at risk and how much new pipeline is needed.
   - **Gap** = target - (won + commit).
4. List the **changes since last week**: new deals, stage moves, amounts changed, deals won or lost, and every
   **slipped deal** (close date pushed out of the period) with the reason.
5. List the **stalled deals** (the rules of `pipeline`).
6. Write the **three actions of the week** that most change the number, each with an owner and a date.
7. Compare with last week's forecast; if the forecast moved more than 20 percent, say why.
8. Save the file and write a `forecast` document with `knowledge_write`.

## Template

```markdown
# Forecast, week YYYY-Www, period <month | quarter>

| | Amount |
|---|---|
| Target | ... |
| Won | ... |
| Commit | ... |
| Best case | ... |
| Weighted pipeline | ... |
| Coverage (open / remaining) | N.Nx |
| Gap to target | ... |

Forecast: <won + commit>, upside <best case>. Last week: <x> (<why it moved>).

## Changes since last week
- ...

## Slipped
- <deal>: <old date> -> <new date>, because ...

## Stalled
- <deal>: <rule>, proposed: ...

## Actions of the week
1. <what>, <who>, <date>
```

## Rules

- A deal in commit that slips out is named first, never hidden in the totals.
- Amounts in the currency of `deal-rules`; no rounding up.
- The forecast is not the weighted amount: say both, label both.

## Mistakes to avoid

- Counting best case as commit to reach the target.
- Coverage computed on the whole pipeline instead of the period.
- A review that lists deals without a single action.

Written to `forecast/YYYY-Www.md` and as a `forecast` document.
