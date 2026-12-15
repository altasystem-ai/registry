---
name: post-mortem
description: Writes the blameless review of an incident (a late delivery, a lost order, a site down, a wrong invoice sent): timeline, impact, root cause with five whys, what went well, what went badly, where luck helped, and actions with owners and dates. Use for "what went wrong", "post-mortem", "incident report", "retrospective of the problem", "make sure it does not happen again". Not for the retrospective of a project (role `project`, when the space has it) nor for an incident of a software service (role `reliability`, when the space has it). An incident during a project is reviewed here; the role `project` logs its impact on the plan.
---

# An incident and its blameless review

## When to write one

Any incident a customer noticed, that cost money or more than half a day of someone's work, or that happened twice.
Write it within 5 working days, while memory is fresh.

## Ask for

What happened, when it started, when it was noticed and by whom, what was done, when it ended, the messages and notes
of the moment, and the numbers of the impact (orders, customers, hours, money).

## Steps

1. **Timeline** first, in local time with the zone, from facts only: first sign, detection, each action, recovery,
   end. Time to detect and time to recover are computed from it.
2. **Impact**: who was affected, how many, for how long, what it cost. "Unknown" is allowed; vague is not.
3. **Root cause with five whys.** Start from the visible problem and ask "why" until the answer is a process, a
   missing check or a design choice, not a person. Usually 3 to 5 steps. When two causes combine, follow both
   branches. If a why ends in "someone made a mistake", ask "what made that mistake easy?"
4. **What went well, what went badly, where we were lucky.** Luck is a risk not yet covered.
5. **Actions**: each one prevents recurrence, speeds detection, or reduces impact. One owner, one date, a type. Three
   to five strong actions beat fifteen weak ones. "Be more careful" is not an action; "add a check at step 4 of the
   procedure" is.
6. **Review** the draft with the people involved before it is final; they correct facts, not conclusions.

## Template

```markdown
# Incident review: <short title>

- Date: YYYY-MM-DD   - Severity: 1 (customers stopped) | 2 (customers affected) | 3 (internal only)
- Detected by: <role, system, customer>   - Time to detect: ...   - Time to recover: ...
- Status: draft | final

## Summary
Three lines: what happened, the impact, the main cause.

## Timeline
| Time | Event |
|---|---|

## Impact
...

## Root cause (five whys)
1. Why ...? Because ...
2. Why ...? Because ...

## What went well / badly / where we were lucky
...

## Actions
| Action | Type (prevent / detect / reduce) | Owner | Due |
|---|---|---|---|
```

## Rules

- **Blameless**: name roles and systems, never a person as the cause. People acted reasonably with what they knew at
  the time; the review asks why the system let it happen.
- No customer's personal data in the review: count them, do not list them.
- The actions go to `actions.md` and are followed in the weekly note until done.
- A procedure the review changes is updated (skill `sop-writing`).
- A problem that comes back after its actions are done goes to the role `quality`, when the space has it, for a
  nonconformity file.

## Where it goes

`incidents/YYYY-MM-DD-<slug>.md`. Once final, `knowledge_write` with kind `incident-review`.
