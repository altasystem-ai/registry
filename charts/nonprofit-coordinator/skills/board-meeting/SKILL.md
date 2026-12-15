---
name: board-meeting
description: Prepares a board meeting of a small association (the yearly board calendar, an agenda where each item is labelled decide, discuss or inform, with a consent part for routine items, the papers with a one-page cover each, the declarations of conflicts of interest, the draft minutes) and keeps the register of decisions and their follow-up. Use for "board meeting", "board pack", "agenda of the board", "minutes of the board", "decisions log", "conflict of interest", "officers' meeting", "conseil d'administration", "bureau", "ordre du jour du CA", "registre des décisions". Not for the members' general assembly (skill general-assembly).
---

# The board meeting pack and the decisions register

A board of volunteers meets in the evening with little time. A good pack lets it decide in two hours what an
unprepared one discusses for four. The method follows common board practice: a yearly calendar, an agenda that says
what is expected of each item, short papers sent ahead, conflicts declared, decisions recorded and followed.

## Inputs to ask for

- The statutes and internal rules (who sits, quorum, majorities, the chair's casting vote, remote meetings, written
  decisions), via `statutes-digest.md`.
- The date, the items raised by board members and the lead, the papers already written.
- The last minutes and `meetings/decisions.md`.
- The latest treasurer's dashboard (skill `treasurer-dashboard`) and the governance calendar.

## Step 1: the board's year

```markdown
# Board calendar YYYY

| Meeting | Date | Standing items |
|---|---|---|
| 1 | | budget follow-up, renewal campaign results |
| 2 | | accounts of the year approved for the assembly, draft resolutions, assembly notice |
| 3 | | after the assembly: officers elected if the statutes say so, year plan |
| 4 | | budget of next year, fees to propose, risks and insurance review |
```

Adapt to the financial year and the assembly date in the setup.

## Step 2: the agenda

Each item has a label, a time, a lead person (a role) and its paper:

| # | Item | Label | Time | Lead | Paper |
|---|---|---|---|---|---|
| 1 | Quorum, conflicts of interest | | 5 min | chair | |
| 2 | Consent part: last minutes, routine reports | decide (one vote) | 5 min | chair | 2a, 2b |
| 3 | Budget at month n | inform | 10 min | treasurer | 3 |
| 4 | Choice of venue for the autumn event | decide | 20 min | coordinator | 4 |
| 5 | Volunteer recruitment for the winter | discuss | 20 min | volunteer lead | 5 |

- **Decide** items come early, while attention is high, and each states the exact question.
- **Consent part**: routine approvals voted at once; any board member may take an item out for discussion.
- **Inform** items are read before the meeting; the time is for questions only.

## Step 3: the papers

Each paper opens with a cover of at most one page:

```markdown
# <Item> (for decision / discussion / information)

- **Question**: the exact decision asked, or the question to discuss.
- **Background**: three to five lines.
- **Options**: two or three, each with cost, benefit, risk.
- **Recommendation**: the option proposed and why.
- **Money**: amount, budget line, whether it is within the voted budget.
- **Deadline**: the date after which the decision is too late.
```

The pack is sent by the person the board chose, a number of days ahead set by the internal rules or, when silent,
the board's own habit (write it in the digest).

## Step 4: conflicts of interest

A declaration line at each meeting: any board member with a personal, family or business interest in an item says so;
the minutes record it and whether the member left the vote, as the statutes or the board's policy require. A payment
or a contract with a board member or a relative is flagged in the paper and its treatment "to confirm" with the rules
given; the agent does not decide whether it is allowed.

## Step 5: minutes and the decisions register

Draft minutes: date, place or means, present, excused, quorum, conflicts declared, then for each item the decision in
one sentence, the vote when there is one, the action, the owner, the date. Debates are summarised in a few lines; no
one's words are quoted without need.

```markdown
# Decisions register

| ID | Date | Body | Decision (exact wording) | Vote | Action | Owner | Due | Status |
|---|---|---|---|---|---|---|---|---|
| D-YYYY-01 | | board | | | | | | open |
```

Each new pack opens with the open actions of the register.

## Mistakes to avoid

- An agenda of topics with no question attached.
- Papers sent the night before: the board then decides on what was said in the room.
- A decision recorded without its exact wording, so nobody agrees later on what was decided.
- Spending above the voted budget approved by the officers alone when the statutes reserve it to the board.

## Where it goes

`meetings/board-YYYY-MM-DD/` (agenda, papers, draft minutes) and `meetings/decisions.md` in the workspace, the dates in
`calendar.md`, then the `governance-calendar` document with `knowledge_write` (next meetings, open decisions and
actions due).
