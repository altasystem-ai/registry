---
name: exploratory-session
description: Prepares a session-based exploratory testing charter for a person to run (a mission, a time box of 60 to 90 minutes, heuristics such as SFDPOT and "goldilocks, interruptions, CRUD") and turns the session notes into bugs, questions and coverage. Use for "exploratory testing", "test charter", "bug bash", "poke at the new feature", "session notes". Not for scripted cases (skill test-design).
---

# An exploratory testing session

You do not click anything: you write the charter a person runs, then you read their notes and turn them into
findings. Exploratory testing finds what scripted cases miss: usability, odd combinations, surprises.

## Inputs to ask for

The feature or area, what changed, who will run the session (the owner, a team member, a beta user), the
environment and version, the time available.

## Steps

1. **Write the charter** in the form "Explore <area> with <resources, data, tools> to discover <information>".
   One charter, one mission; narrow beats broad.
2. **Set the time box**: 60 to 90 minutes. Under 45 is too short to go deep; over 120 loses focus.
3. **Pick 2 or 3 heuristics** for the session, not all:
   - **SFDPOT** (San Francisco Depot): Structure, Function, Data, Platform, Operations, Time.
   - **Goldilocks**: too small, too big, just right (values, files, lists, text).
   - **Interruptions**: close the tab, lose the network, lock the phone, log out in another tab, mid-payment.
   - **CRUD**: create, read, update, delete each object, and in an unexpected order.
   - **Personas**: the hurried user, the first-timer, the power user, the person on a slow phone.
   - **Follow the data**: enter a value and find every place it reappears (email, export, invoice).
4. **Give the notes format** below to the person.
5. **Debrief** (PROOF): Past, Results, Obstacles, Outlook, Feelings. Read the notes, then write each bug with skill
   `bug-report` and each question to the product role.
6. **Record coverage**: what was explored, what was not, and the next charter it suggests.

## Template

```markdown
# Session: <charter in one line>  (YYYY-MM-DD)

- Charter: Explore <area> with <resources> to discover <information>
- Tester: <first name or role>   Environment / version: ...
- Time box: 90 min   Heuristics: Goldilocks, Interruptions

## Notes (filled during the session, with times)
- 10:05 ...
## Bugs found
| # | Title | Severity | File |
## Questions
## Not covered
## Time split
Setup __ %  Testing __ %  Bug writing __ %
## Next charters
```

## Rules

- A healthy session spends at least 60 % of its time testing; a lower share means setup or blockers to fix first.
- Every bug noted is written as a full report within the day, or it is lost.
- A question is not a bug: "is this the intended behaviour?" goes to the product role.

## Where it goes

`sessions/YYYY-MM-DD-<charter>.md`; the bugs in `bugs/`.
