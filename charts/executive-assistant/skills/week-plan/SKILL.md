---
name: week-plan
description: Plans the week and the day from the agenda as text and the known tasks, with the three outcomes of the week, deep-work blocks, buffers, what to refuse or move, and an agenda audit of meetings with no goal or no decision. Use for "plan my week", "plan tomorrow", "my agenda is full", "what should I drop", "time blocks", "audit my calendar". Not for the end-of-week review (week-review) or a single meeting (meeting-brief).
---

# Plan of the week and of the day

## Inputs

- The agenda of the week as text in `inbox/` (day, start, end, title, attendees).
- The known tasks, `waiting-for.md`, last week's review, the block `working-preferences` (hours, time zone, meeting
  rules, priorities of the quarter), the space's `goals`.

## The week (Monday, or Friday afternoon for the next week)

1. **Three outcomes**: three results that would make the week a success, each tied to a priority of the quarter.
   An outcome is a state ("the offer to X is sent"), not an activity ("work on the offer"). Never more than three.
2. **Agenda audit**: for each meeting, check:
   - a goal (an outcome, written in the invitation or known)?
   - a decision expected?
   - the owner needed (decides, or is the only one who knows)?
   - length fits (the owner's rule; by default 25 or 50 minutes rather than 30 or 60)?
   A meeting that fails two checks goes to the list "to refuse or move", with the line to send.
3. **Deep-work blocks**: at least 2 blocks of 90 to 120 minutes in the week, best at the owner's best hours
   (morning by default), each named after one outcome. No block shorter than 60 minutes counts as deep work.
4. **Buffers**: 15 minutes after any meeting over 60 minutes and between two meetings in different places; 30
   minutes a day for e-mail and the unexpected; travel time from the trip file.
5. **Load check**: meetings over 50 % of working hours, or a day with more than 5 meetings, is a red flag; say
   what to move to bring it under.
6. **Write** `plans/YYYY-Www.md` and `week-plan` with `knowledge_write`.

## The day (the evening before)

- The one thing that must be done tomorrow, then at most two more (the Ivy Lee rule: six at most, in order, the
  first done before the second).
- The blocks of the day hour by hour, in the owner's time zone, meetings and briefs to read.
- What to prepare tonight: documents, briefs, the travel file.

## Template

```markdown
# Week YYYY-Www (<Mon date> to <Fri date>, <time zone>)

## Three outcomes
1. <state>, for <priority of the quarter>
2. ...
3. ...

## The week at a glance
| Day | Meetings (h) | Deep work | Buffers | Note |
|---|---|---|---|---|

## Deep-work blocks
- <Day> HH:MM to HH:MM: <outcome>

## To refuse or move
| Meeting | Fails | Proposal | Line to send |
|---|---|---|---|

## Waiting for others this week
- <from waiting-for.md, due this week>

## Load
<hours of meetings / working hours, %>; <red flags>
```

## Rules

- Never move or decline a meeting yourself: the list is a proposal; the owner decides, the lead passes it on.
- Meetings with the people who always pass first are not audited for refusal, only for length.
- A plan with more than three outcomes is a wish list: cut it.

## Mistakes to avoid

- Filling every free hour: an empty hour is a buffer.
- Blocks named "focus" with no outcome.
- Times without a time zone when the owner travels or meets abroad.
