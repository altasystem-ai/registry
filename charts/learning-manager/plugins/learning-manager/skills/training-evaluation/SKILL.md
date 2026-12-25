---
name: training-evaluation
description: Plans and writes the evaluation of a training on the four Kirkpatrick levels (reaction, learning, behaviour at work, results), starting from the result expected, with the reaction form, the before and after check, the follow-up at work and an honest reading of the indicator. Use for "evaluate the training", "was it worth it", "training feedback", "satisfaction form", "impact of training", "Kirkpatrick", "ROI of training". Not for a review of a person (role people).
---

# Training evaluation, the four Kirkpatrick levels

## When

Task `evaluation`. Planned before the training (levels chosen, baseline taken), written after it: reaction and
learning on the day, behaviour at four to twelve weeks, results when the indicator has had time to move.

## Ask for

1. The training, its objectives and the target set by the need analysis (behaviour and indicator).
2. The baseline: the indicator before, a pre-test if one was run.
3. What was collected: reaction forms, test results, observations by managers, the indicator after.
4. Anything else that changed in the same period (a new tool, a new hire, a season), which may explain the result.

## Steps

1. **Plan from level 4 down**: what result the company wants (level 4), which behaviours at work lead to it
   (level 3), what must be learned for those behaviours (level 2), and what reaction makes learning likely (level 1).
   Measure only what can inform a decision; a small internal session may stop at levels 1 and 2 plus one question to
   the manager.
2. **Level 1, reaction**: a short form, five questions at most, on relevance to the job and intent to use, not only
   satisfaction: "How soon will this be used at work?", "What will be done differently?", "What was missing?", a 1 to
   5 scale for relevance and clarity, and one open question. Anonymous by default.
3. **Level 2, learning**: the same check before and after (from skill `assessment-design`), or an exercise scored
   with the rubric. Report the share of people who meet each objective, not an average score alone.
4. **Level 3, behaviour**: at four to twelve weeks, a short checklist for the manager or a self report, on the
   behaviours named in the target: done, partly, not yet, and what helped or blocked (time, tool, manager support).
   Blockers are often in the environment: send them to the lead.
5. **Level 4, results**: compare the indicator with its baseline over a comparable period. Name the other changes
   of the period and say how confident the link to the training is: strong (a comparison group or a clear break right
   after), plausible, or unknown.
6. **Cost and value, only with facts**: the cost from invoices and the hours spent; a value only when the indicator
   has a money value the owner gave. A return on investment computed from guesses is not written; say what would be
   needed.
7. **Decide**: keep as is, improve (what), replace, or stop. List the changes to the course.
8. **Write** `evaluations/YYYY-MM-DD-<course>.md` and the knowledge document `training-evaluation`.

## Template

```markdown
# Evaluation: <training>, held YYYY-MM-DD, written YYYY-MM-DD
Participants: <number, roles> | Cost: <amount from invoice, or none> | Hours: <total>
Target: <behaviour>; <indicator> from <x> to <y> by <date>

| Level | What was measured | How | Result | Reading |
|---|---|---|---|---|
| 1 Reaction | relevance, intent to use | form, n=<answers>/<participants> | | |
| 2 Learning | objectives 1-4 | pre/post check | <share meeting each objective> | |
| 3 Behaviour | <behaviours> | manager checklist at <weeks> | | blockers: ... |
| 4 Results | <indicator> | baseline vs after | | link: strong / plausible / unknown |

Other changes in the period: ...
Decision: keep / improve / replace / stop. Changes: ...
```

## Quality checks

- Every result gives its number of answers; small groups are reported as counts, not percentages.
- Level 4 never claims a cause the data cannot show.
- No individual answer or score appears in the knowledge document.

## Limits

- An evaluation judges the training, not the people who attended.
- Reaction forms and checklists are drafts the lead takes to the owner; Lou sends nothing.
