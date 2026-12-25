---
name: growth-review
description: Writes the quarterly growth review for the owner - the north star and its inputs against the goal, the funnel by stage compared with the previous quarter, the experiments run with their win rate and learnings, what changed in the growth model and the constraint, and the bets and decisions for next quarter. Use for "quarterly review", "growth review", "QBR for growth", "how did growth go this quarter", "plan next quarter's growth", "growth report". Not for one experiment (skill experiment-readout) nor for the weekly figures (the data role).
---

# The quarterly growth review

The review tells the owner, in two pages, whether the company grew the way the model said it would, what the
experiments taught, and what to bet on next. It reports learnings as plainly as wins.

## Inputs to ask for

- The north star and input metrics for the quarter and the previous one, by week or month.
- The funnel export by stage and channel for both quarters.
- The experiment files of the quarter (`experiments/`) and `learnings.md`.
- The goal of the year (block `goals`) and any target set for the quarter.
- What happened outside the tests: launches, price changes, seasonality, outages, campaigns.

## Steps

1. **Headline.** North star value at the end of the quarter, change against the previous quarter and the same quarter
   last year if available, and against the target. One sentence on why.
2. **Inputs.** Each input metric of the tree: value, change, and which one explains most of the north star's move.
3. **Funnel.** Each AARRR stage, rate and volume, this quarter and last, by channel when it matters. Same cohort
   definitions as the growth model.
4. **Separate causes.** For each large move, say what is known to explain it: a shipped experiment (with its measured
   effect), a launch, a season, a change of definition or tracking. What has no known cause is said to have none.
5. **Experiments.** Number run, number read, wins, losses, flat results, tests stopped or broken; win rate stated
   without judgement (a low win rate is normal in experimentation). The three most useful learnings.
6. **The model.** Is the constraint still the same stage? What changed in the loops? Update `model.md` if needed.
7. **Next quarter.** The constraint, 2 or 3 bets with their expected effect on an input metric, the experiments
   planned for the capacity, what stops.
8. **Decisions for the owner**: budget, a price or reward, a product change to ask for, with options and a
   recommendation.

## Template

```markdown
# Growth review: YYYY-QN
**In one paragraph.** North star <value> (<+x %> vs last quarter, target <t>). <Main cause>. Constraint: <stage>.
Next quarter: <bets>. Decisions needed: <n>.
## North star and inputs
| Metric | Last quarter | This quarter | Change | Target | Main cause |
## Funnel
| Stage | Last quarter | This quarter | Change | Note |
## What explains the moves
## Experiments
| # | Name | Stage | Result | Effect (interval) | Decision | Learning |
Run: <n>, read: <n>, win: <n>, flat: <n>, loss: <n>, broken: <n>
## The model and the constraint
## Next quarter
| Bet | Input metric | Expected effect | Experiments | Owner to build |
## Decisions for the owner
| Decision | Options | Recommendation | By when |
## Data gaps
```

## Rules and mistakes

- Never claim a move as the effect of the growth work unless an experiment measured it; correlation in time is not
  cause.
- Keep the same definitions as last quarter, or show both when a definition changed.
- No individual customer in the review; counts, rates and segments only.
- Write in `reviews/YYYY-QN.md` and as the knowledge document `growth-review`.
