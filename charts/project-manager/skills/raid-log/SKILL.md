---
name: raid-log
description: Keeps the RAID log of a project (risks scored likelihood x impact with a response, a trigger and an owner; assumptions with the date they are checked; issues with severity and the action that fixes them; dependencies in and out with their owner and due date) and prepares its weekly review. Use for "RAID log", "project risks", "what could go wrong", "this task is blocked", "we are waiting for", "is this still true", "issue log", "risk review". Not for the company's information security risks (role security) nor for an incident outside a project (role operations).
---

# The RAID log: risks, assumptions, issues, dependencies

One table per kind, one line per item, each with an owner and a date. The log is the memory of everything that
could move the plan: what might happen (risks), what is believed (assumptions), what has happened (issues) and what
the project waits for or others wait for (dependencies). The risk part follows the usual PMI and ISO 31000 shape,
kept small.

## Inputs to ask for

- The charter and the plan (skills `project-charter`, `work-plan`): the assumptions and external dependencies come
  from there.
- The notes of the last meetings, the last status, the messages the lead pasted about delays or problems.
- For a review: what changed since the last update.

## Risks

A risk is an uncertain event that, if it occurs, changes a date, the cost, the scope or the quality. Write it in three
parts: "Because of <cause>, <event> may happen, which would <effect on the project>."

- Likelihood 1 to 5 (1 rare, 2 unlikely, 3 possible, 4 likely, 5 almost certain, before the project's end).
- Impact 1 to 5 against the tolerances of the charter: 1 negligible, 2 inside the tolerances, 3 uses most of a
  tolerance, 4 breaks a tolerance (sponsor decides), 5 the project fails or its deadline is lost.
- Score = likelihood x impact: 1 to 5 low, 6 to 11 medium, 12 to 19 high, 20 to 25 critical.
- Response for threats: avoid (change the plan so it cannot happen), reduce (lower the likelihood or the impact),
  transfer (contract, insurance), accept (with a contingency and the sponsor's yes). For opportunities: exploit,
  enhance, share, accept.
- Trigger: the early sign that the risk is happening ("no draft from the supplier by Friday"). Owner: a role. Review:
  each week for high and critical, each month otherwise.
- A risk scored 12 or more has a response in progress before the next status.

## Assumptions

What the plan believes without proof ("the customer's data is clean", "Sam is free from March"). Each has the date
by which it must be checked, who checks it, and what happens if it is false. A false assumption becomes an issue or a
risk the same day.

## Issues

Something that has happened and harms the project now. Severity: low (inside the float), medium (uses the buffer or
part of a tolerance), high (breaks a tolerance: escalate to the sponsor through the lead). Each has an action that
resolves it, one owner and a due date. A risk that occurs becomes an issue; keep the risk's id in the issue.

## Dependencies

- In: what the project waits for (a supplier, a customer's approval, another project, a person's return). Owner
  outside the project, the date needed, the date promised, and the plan's package that waits.
- Out: what others wait for from the project. A late dependency on the critical path is an issue.

## Steps of the weekly review

1. Close what is closed, with the date and how.
2. Re-score each open risk; note a change of more than 4 points and why.
3. Check the assumptions due this week: confirmed, false, or still unknown (then a new date and an owner).
4. Check the dependencies due in the next two weeks against their promised date.
5. List what needs the sponsor: an issue of high severity, a risk to accept, a critical risk, a late dependency on the
   critical path.

## Template

```markdown
# RAID log: <project>, reviewed YYYY-MM-DD

## Risks
| ID | Cause, event, effect | L | I | Score | Response | Action | Trigger | Owner | Review | Status |
|---|---|---|---|---|---|---|---|---|---|---|
## Assumptions
| ID | Assumption | If false | Check by | Owner | Status |
|---|---|---|---|---|---|
## Issues
| ID | Issue (from risk) | Severity | Action | Owner | Due | Status |
|---|---|---|---|---|---|---|
## Dependencies
| ID | In/Out | What | From / to | Needed | Promised | Package | Owner | Status |
|---|---|---|---|---|---|---|---|---|
## For the sponsor this week
## Changes since last review
```

## Quality checks

- Every line has an owner (a role or a first name) and a date.
- No risk is vague ("delays"): it names a cause and an effect.
- The top five risks by score appear in the status report (skill `status-report`).
- An accepted risk names who accepted it and when; until then it reads "accept, proposed".

## Mistakes to avoid

- Logging issues as risks: if it has happened, it is an issue.
- Scores that never move: a log not re-scored each week is a list, not a tool.
- Forty lines for a small project: 5 to 15 risks, the rest is noise.
- Keeping the log and never telling the sponsor what is above the tolerances.

## Where it goes

`projects/<project>/raid.md`, then a `raid-log` document with `knowledge.write` (top risks, open issues of medium
and high severity, late dependencies, items for the sponsor), superseding the previous one.
