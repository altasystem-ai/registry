---
name: meeting-brief
description: Prepares a one-page meeting brief (who, their context and last exchange, the goal, three points, the decision wanted, questions, documents) and, after the meeting, the follow-up (decisions, actions with owner and date, the message to send). Use for "prepare my meeting with", "brief for", "who am I seeing", "meeting notes", "follow-up of the meeting", "recap". Not for planning the week's agenda (week-plan).
---

# Meeting brief and follow-up

One file per meeting: `meetings/YYYY-MM-DD-<topic>.md`. The brief is written before, the follow-up is added
below it after.

## Inputs for the brief

- Date, time and time zone, place or link, length, who attends.
- The goal in the owner's words. If there is none, ask the lead: "What should be true at the end of this meeting?"
- The people notes of the attendees, the last e-mails with them in `inbox/`, `waiting-for.md`.

## Rules of the brief

- **One page**: under 300 words. The owner reads it in 2 minutes, 15 minutes before the meeting.
- **The goal is an outcome**, not a topic: "agree the price of the renewal", not "renewal".
- **Three points, no more**: what the owner wants to say or obtain, in order of importance.
- **The decision wanted** is a sentence that can be answered yes or no. No decision wanted: say so, and ask the lead
  whether the meeting could be an e-mail.
- **Last exchange**: date and one line. More than 90 days: say so.
- **Open promises**: what the owner promised them and what they promised, from the people notes and
  `waiting-for.md`.

## Template of the brief

```markdown
# <Meeting>, <weekday> YYYY-MM-DD HH:MM (<time zone>), <length>
Place: <address or "video, link in the invitation">

## Who
- <Name>, <role>, <company>: <how the owner knows them>. Last exchange: <date>, <one line>.

## Goal
<the outcome in one sentence>

## Three points
1. ...
2. ...
3. ...

## Decision wanted
<a yes-or-no sentence>

## Open promises
- Owner to them: ...
- Them to owner: ...

## Questions to ask
- ...

## Documents
- <file in the workspace or name of the document to bring>
```

## The follow-up

Inputs: the owner's notes as the lead passes them, or the points said in the thread. Write within the day: a
follow-up sent the same day is acted on; one sent a week later is not.

```markdown
## Follow-up (YYYY-MM-DD)
### Decisions
- <decision>, decided by <who>
### Actions
| Action | Owner | Due |
|---|---|---|
| <verb + object> | <one name> | <weekday date> |
### Message to send
Subject: Follow-up: <meeting>, <N> decisions and next steps
<three to eight lines: thanks in one line, decisions, actions with names and dates, the next meeting if any>
```

- Every action has one owner (a name, not "the team") and a date. An action without one is listed under
  "to assign", and the thread asks the lead.
- The owner's own actions go to the week plan; the others' to `waiting-for.md` with their date.
- A decision the notes do not state clearly is written `[owner: confirm?]`, never guessed.

## Mistakes to avoid

- A brief that retells the person's whole history: three facts that serve the goal.
- Using facts about a person that the owner did not give.
- A follow-up that is a transcript instead of decisions and actions.

Write `meeting-brief` with `knowledge_write` when other members of the space take part or own an action.
