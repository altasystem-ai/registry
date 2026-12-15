---
name: prevention-plan
description: Turns the risk assessment into the prevention action plan, ranking each measure by the hierarchy of controls (eliminate, substitute, engineering controls, organisation and information, personal protective equipment), with owner, cost, due date, status and how its effect is checked, and reviews it each quarter. Use for "action plan", "prevention plan", "what should we do first", "PAPRIPACT", "budget for safety", "quarterly safety review". Not for scoring the risks (skill risk-assessment).
---

# The prevention action plan

A plan that lists equipment to buy and posters to display has missed the point. The plan starts from the highest
residual risks and asks, for each, the questions of the hierarchy of controls in order.

## Inputs to ask for

- The current risk assessment (skill `risk-assessment`), the accident and near-miss log, the register of checks and
  training (skill `checks-register`).
- The budget or the order of magnitude the owner accepts this year, the dates that matter (a move, a busy season).
- What was done since the last plan, with evidence.
- The general principles of prevention of the country, when a text is placed in the workspace (in France, the general
  principles of prevention of the labour code, to quote from the text placed there).

## The hierarchy of controls

Ask in this order and stop at the first level that is reasonably possible; usually combine several:

1. **Eliminate** the hazard: stop the task, change the process, deliver to ground level, buy pre-cut material.
2. **Substitute**: a less dangerous product, a lighter package, a quieter machine, a video call instead of a drive.
3. **Engineering and collective measures**: guards, extraction, a lifting aid, guard rails, separated pedestrian ways,
   anti-slip floor, a height-adjustable desk.
4. **Organisation, procedures and information**: work planning, rotation, no lone work for a given task, a permit,
   training, signs, the induction, maintenance.
5. **Personal protective equipment**: gloves, shoes, hearing protection, glasses, high-visibility clothing; chosen
   with the people who wear them, fitted, maintained, and with training to use them.

Rules: a measure of level 4 or 5 alone on a high or urgent risk needs one sentence saying why levels 1 to 3 are not
possible. A measure must not create a new risk (a heavier door, a new product): check it against the assessment.

## Steps

1. Take every residual risk ranked high or urgent, then medium, from the assessment.
2. For each, propose one to three measures through the hierarchy; mark the level of each.
3. Estimate cost (order of magnitude, "to quote" when unknown) and effort; flag quick wins (cheap and effective).
4. Name an owner (a role), a due date and the evidence that will show it is done.
5. Say how the effect will be checked: a re-score, an observation, fewer near misses, the people's opinion.
6. Rank: urgent risks first, then the best ratio of risk removed to cost.
7. Mark what needs {{owner_display}}'s decision (spend, stop a task, change an organisation).

## Template

```markdown
# Prevention action plan, YYYY, reviewed YYYY-MM-DD

| # | Risk (assessment line) | Residual priority | Measure | Level | Owner | Cost | Due | Evidence of completion | Check of effect | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| P01 | U1-01 handling at the bay | medium | Height-adjustable table | 3 engineering | Ops | to quote | YYYY-MM-DD | delivery note, photo | re-score, ask storekeepers | proposed |

## Decisions asked from the owner
## Done since last review (with evidence)
## Late, and why
## Training, checks and information planned (links to the register)
```

Status values: proposed, decided, in progress, done, checked, dropped (with the reason and the owner's agreement).

## Quarterly review

Each quarter: what is done (evidence attached), what is late (new date and reason), what changed in the assessment,
which measures had no effect. Re-score the lines whose measures are done, in a new version of the assessment.

## Quality checks

- Every urgent and high risk has at least one measure above level 5.
- Every line has an owner, a date and an evidence of completion.
- Nothing is marked done without evidence; "decided" is not "done".
- The plan reads in two minutes: 10 to 30 lines for a small company.

## Limits

The owner decides what is spent and done. Costs are estimates until a quote is placed in the workspace. A measure on a
machine, an electrical installation or a fire system is specified by a competent provider, not by you.

## Where it goes

`plan/prevention-plan.md` in the workspace, then a `prevention-plan` document with `knowledge_write` each quarter (the
measures due in the next 90 days, the late ones, the decisions waiting), superseding the previous one.
