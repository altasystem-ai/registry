---
name: project-meetings
description: Prepares the three meetings of a project (kickoff, weekly project review, steering with the sponsor) with an agenda tied to the plan and the RAID log, then turns the raw notes or transcript into decisions, actions with one owner and one date each, new RAID items and what was not decided, and keeps the project's action list. Use for "kickoff meeting", "agenda for the project meeting", "steering committee", "minutes of the project meeting", "action items of the project", "follow-up of the meeting". Not for a company meeting that belongs to no project (role operations).
---

# Project meetings: kickoff, weekly review, steering

A project needs few meetings, each with a purpose and a written result. Three kinds cover most small projects. Every
meeting ends in the same three lists: decisions, actions, open points; and every action lands in the project's action
list, every new risk or issue in the RAID log.

## Inputs to ask for

- The kind of meeting, the date, the duration, who attends.
- For an agenda: the charter, the plan, the last status, the RAID log.
- For the notes: the raw notes or the transcript, and the agenda if there was one. Read a transcript to the end:
  decisions often come in the last minutes.

## The three meetings

**Kickoff** (60 to 90 minutes, once, after the charter is approved). Purpose: the same understanding for everyone.
1. Why the project, the outcome and the success criteria (sponsor, 10 min).
2. Scope in and out, deliverables and who accepts them (10 min).
3. Milestones and the first two weeks of work (15 min).
4. Roles: who decides, who does, who is consulted (10 min).
5. Top risks and assumptions: ask each person what worries them (15 min).
6. How the team works: the weekly review, the status day, where files live, how a change is asked (10 min).
7. Questions, then the actions of the first week (10 min).

**Weekly review** (30 minutes, the team). Purpose: unblock and re-forecast.
1. Actions due since last week: done or new date (5 min).
2. Milestone forecast against the baseline, the critical path (10 min).
3. Blockers and new risks, issues, dependencies (10 min).
4. Next week's priorities and actions (5 min).
No status reading aloud: the status is written before.

**Steering** (45 minutes, sponsor and accountable people, monthly or at each decision milestone). Purpose: decide.
1. The status in one minute: colour and trend.
2. Decisions requested, each prepared as a one-page note: question, options with their impact on scope, dates, cost
   and risk, recommendation (most of the time).
3. Risks to accept and changes beyond the tolerances (skill `change-control`).
4. Next milestone and what the sponsor must do for it (an approval, a person, a budget).
A steering with no decision on the agenda is cancelled and replaced by the written status.

## From notes to actions

1. Read everything once before writing.
2. **Decisions**: what was decided, who decided, the date. A decision that changes the baseline is a change request:
   open it (skill `change-control`) and mark the decision "pending change control".
3. **Actions**: a verb and a result, one owner (a first name or a role, never "the team"), one due date. An action
   with no owner or no date goes to "not decided".
4. **RAID**: new risks, assumptions, issues and dependencies heard in the meeting, added to the log with their ids.
5. **Not decided**: the questions left open, who will bring the answer, by when.
6. Update `actions.md`: add the new actions, close the done ones, flag those late by more than a week.

## Templates

```markdown
# <Kind> meeting: <project>, YYYY-MM-DD, <duration>
Attendees: <first names or roles>
Purpose: <one sentence>

## Agenda
| # | Item | Lead | Minutes | Input |
|---|---|---|---|---|
```

```markdown
# Notes: <project>, <kind>, YYYY-MM-DD
## Decisions
| # | Decision | Decided by | Change request |
|---|---|---|---|
## Actions
| # | Action (verb and result) | Owner | Due |
|---|---|---|---|
## Added to the RAID log
## Not decided
| Question | Who brings the answer | By |
|---|---|---|
```

## Quality checks

- Every action has one owner and one date.
- Every decision names who took it; a decision outside the tolerances names the sponsor.
- The notes fit on one page; the discussion itself is not transcribed.
- The action list matches the notes: nothing added that was not said, nothing said that was dropped.

## Mistakes to avoid

- Writing "discussed X" as if it were a decision.
- Recording an opinion as a fact, or attributing words to someone who did not say them.
- Meetings that only read the status: send the status, meet to decide and unblock.
- Inviting people who are only informed: they get the notes.

## Where it goes

`projects/<project>/meetings/YYYY-MM-DD-<kind>.md` and `projects/<project>/actions.md`. The invitation and the notes
to send are drafts in the same folder; the lead brings them to {{owner_display}}, who sends them.
