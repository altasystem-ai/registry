---
name: pipeline-review
description: Prepares the weekly pipeline review pack from two dated CRM exports: pipeline created, the waterfall of what moved, slipped, was pushed, won and lost, coverage against the target, aging and stalled deals, deals failing their stage's criteria, and the questions for each seller. Use for "pipeline review", "weekly sales meeting", "what changed in the pipeline", "pipeline coverage", "which deals slipped", each Monday, task weekly-review. Not for the forecast number itself (skill sales-forecast), nor for one deal (the account executive's work).
---

# The weekly pipeline review pack

The pack makes the weekly sales meeting about decisions, not about reading the CRM aloud. It compares this week's
export with last week's, shows what changed and why it matters for the target, and lists the questions to ask, deal
by deal, by exception.

## Inputs to ask for

- This week's export of open deals and deals closed in the period, and last week's (or the stage history). Same
  columns both weeks: id, account, owner, stage, amount, close date, created date, last activity, next step.
- The period (month or quarter), the target and what is already won, from `goals` or `revops-setup`.
- The stage definitions in force (`process/stages.md`).

## Steps

1. **Check** both exports (skill `crm-hygiene`, quick checks only): same objects, same filters, no truncation.
2. **Match** deals by id between the two weeks and classify each:
   - **New**: created this week. **Won** or **lost** this week.
   - **Advanced** or **moved back**: stage changed up or down.
   - **Pulled in** or **pushed**: close date moved earlier or later; **slipped out**: pushed out of the period.
   - **Amount up** or **down**: amount changed.
   - **Unchanged**: nothing changed, and how many weeks in a row.
3. **Waterfall** of the period's pipeline: opening amount, plus new, plus pulled in, plus amount increases, minus
   won, minus lost, minus slipped out, minus amount decreases, equals closing amount. It must add up; if it does
   not, a deal is missing from one export: find it before going on.
4. **Coverage** = open pipeline with a close date in the period / (target - won). Give it for the whole pipeline and
   for stage 3 and later. Compare with the coverage the company's win rate needs: needed coverage = 1 / win rate of
   period pipeline (from `funnel-conversion`); 3x is only a rule of thumb when no history exists.
5. **Pipeline created** this week and period to date, against the creation needed: needed = (target of the next
   period / win rate) spread over the weeks of a typical sales cycle.
6. **Exceptions** (deal by deal, the list for the meeting):
   - close date in the past or in the next 14 days with no next step;
   - stalled past the stage threshold;
   - pushed twice or more;
   - large deals (the top 10 by amount, or above twice the median) that changed;
   - deals at a stage whose required fields are empty.
7. **Questions per seller**: for each exception, one question to ask, phrased on the buyer's next action ("what
   has the buyer agreed to do next, and when?"). No blame, no ranking.
8. **Three points for the owner**: the change that matters most for the target, the biggest risk, the action of the
   week.

## Template

```markdown
# Pipeline review, week YYYY-Www (exports of YYYY-MM-DD and YYYY-MM-DD)

**Period <..>: target N, won N, gap N. Coverage N.Nx (stage 3+: N.Nx), needed N.Nx.**
Biggest change: <one line>. Biggest risk: <one line>. Action of the week: <one line, who>.

## Waterfall of the period's pipeline
| Opening | + New | + Pulled in | + Increases | - Won | - Lost | - Slipped out | - Decreases | Closing |

## Pipeline created: this week N, period to date N, needed N
## By stage: count, amount, average age, stalled
## By owner: open amount in period, created, won, exceptions count
## Exceptions and questions
| Deal | Owner | Stage | Amount | Close date | Exception | Question |
## Data notes (what could not be matched, export differences)
```

## Rules

- Use the stages and probabilities in force; never re-stage a deal yourself. A deal that fails its stage's criteria
  is a question for its owner.
- Same export filters every week, or the waterfall is meaningless: write the filter in the pack.
- The pack in the workspace may name deals and owners; the knowledge document gives totals and counts.

## Mistakes to avoid

- Reporting only the total: a stable total can hide a large slip offset by a large new deal.
- Coverage on pipeline that closes after the period.
- Forty exceptions: keep the ten that matter most for the period's target, list the rest in an annex.

## Where it goes

`reviews/YYYY-Www.md` in the workspace; its summary goes into the week's `revenue-forecast` document together with
the forecast (skill `sales-forecast`).
