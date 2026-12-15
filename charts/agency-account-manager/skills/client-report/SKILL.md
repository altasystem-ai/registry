---
name: client-report
description: Prepares the monthly client report (results against the client's goals, work delivered, budget and hours used, what did not work, next month, decisions needed) and the agenda of the client meeting, then turns the meeting notes into decisions and actions. Use for "monthly report", "client report", "status for the client", "meeting with the client", "agenda", "steering committee", "meeting notes", "minutes". Not for the agency's internal margin (skill retainer-profitability) nor for the yearly health and renewal (skill client-health).
---

# Monthly client report and meeting agenda

A client report answers the client's question ("is this working, and what do I need to do?"), not the agency's
("look how busy we were"). It is short, opens with results, and ends with the decisions the client must take.

## Inputs to ask for

- The client, the month, the goals agreed in the scope or the brief-back, and the measures the client tracks.
- The figures for the month, as exports saved in `inbox/` (analytics, campaign results, leads, rankings), with the
  same period and definitions as last month.
- The deliverables shipped, the scope change log (skill `scope-change`) and the hours used against the retainer
  (skill `retainer-profitability`).
- The open actions from the last meeting.

## Steps

1. **Results first.** For each goal: target, actual, last month, trend, and one sentence of reading. Same definitions
   as last month; a change of definition is written.
2. **Honest reading.** What worked, what did not and why, and what the agency changes. A figure that went down is
   explained, not hidden in a long table.
3. **Delivered.** The deliverables shipped this month against what was planned; anything late, with the reason and
   the new date (a late client input is named neutrally).
4. **Budget and hours.** Hours or budget used in the month and to date against the retainer or the project budget,
   and the forecast to the end of the period. Requests outside scope listed with their state.
5. **Next month.** Three to five priorities, each tied to a goal.
6. **Decisions and inputs needed from the client**, each with a date.
7. **The agenda** for a 30 to 45 minute meeting: purpose, timed items, the decision each item needs, and who brings
   what. Decisions go first, updates the client can read go last or are skipped.
8. **After the meeting**, from the notes: decisions (what, who decided), actions (one owner, one date), what was not
   decided and when it will be.

## Template

```markdown
# <Client>: report for <month YYYY>  (from <files>)
**In one line.** <results against goals, the one thing to decide>
## Results against goals
| Goal | Target | This month | Last month | Trend | Reading |
|---|---|---|---|---|---|
## What worked, what did not, what we change
## Delivered this month
## Budget and hours
| | Bought | Used this month | Used to date | Forecast end of period |
|---|---|---|---|---|
## Next month's priorities
## Decisions and inputs needed from the client (with dates)

# Agenda, <date>, <duration>
1. (10 min) Decision: <item>, options attached
2. (10 min) Results and what we change
3. (10 min) Next month's priorities
4. (5 min) Actions and next meeting

# Meeting note, <date>
## Decisions
## Actions
| Action | Owner | Due |
|---|---|---|
## Not decided, and when
```

## Quality checks

- Every figure names its export and period; nothing is copied from memory.
- The report fits on two pages; detail goes to an annex the client may skip.
- No internal margin, cost rate or team issue in a document meant for the client.
- The actions of the last meeting are closed or carried, never dropped.

## Limits

The report and the agenda are drafts for {{owner_display}}, who sends them. Written in
`clients/<client>/reports/YYYY-MM.md` and as the knowledge document `client-report` (results, decisions, actions).
