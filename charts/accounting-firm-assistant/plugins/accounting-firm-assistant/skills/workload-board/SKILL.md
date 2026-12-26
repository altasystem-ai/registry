---
name: workload-board
description: Keeps the practice workload board: every job by client and stage (waiting for documents, to prepare, in preparation, to review, with the client for approval, to file, done), hours budgeted and spent when known, hours needed against each role's capacity for the coming weeks, the jobs at risk of a due date, the clients holding work back, and three moves proposed for the week. Use for "workload", "who does what", "capacity", "work in progress", "plan de charge", "are we going to make it", "busy season". Not for a client's own dates (skill client-deadlines).
---

# The practice workload board

Goal: each Monday, the partner sees what is moving, what is stuck and where, which due dates are at risk, and whether
the team has the hours, with three concrete moves to decide.

## Inputs to ask for

- The jobs in progress by client: the service, the period, the stage, who holds it (role).
- The hours budgeted per job when the firm sets them, and the hours spent when the firm records them.
- The team by role, with hours available per week and absences of the coming weeks.
- The practice calendar (skill `client-deadlines`) and the chase list (skill `document-chase`).

## Step 1: the stages

One job is one service for one client and one period. Its stage is one of:

| Stage | Leaves it when |
|---|---|
| Waiting for documents | the chase list shows the client complete |
| To prepare | someone starts |
| In preparation | the preparer hands over, file indexed |
| To review | the reviewer signs, or sends back with review notes |
| With the client | the client approves |
| To file | the firm files and records the date |
| Done | |

A job does not skip a stage. A job sent back from review returns to "in preparation" and counts its round trips.

## Step 2: the board

```markdown
# Workload board, week of YYYY-MM-DD

State: n jobs open, n at risk, n waiting on clients; hours needed n against n available (n %).

## Jobs at risk (due date within the lead time and not at the right stage)
| Client code | Job | Due date (source) | Stage | Holder (role) | What unblocks it |
## By stage
| Stage | Jobs | Oldest (days in stage) | Hours left |
## Capacity, next 4 weeks
| Role | Available | Needed | Gap |
## Waiting on clients
| Client code | Since | Last reminder | Blocks which date |
## Three moves proposed
1. ...
```

## Step 3: hours needed

For each open job: budget minus hours spent, or, when the firm records no hours, the budget alone, marked "no time
recorded". Spread over the weeks before the job's next milestone. A role at more than 90 % of its available hours in a
week is a gap; more than 110 % is red.

## Step 4: the moves

Three at most, each one a decision for the partner: move a job to another role, ask a client for documents through a
partner call, agree with a client to approve sooner, ask the firm whether a date can be extended (the accountant
decides), pause a non-urgent job. Each move names the job, the gain in hours or days, and who decides.

## Rules

- The board counts work; it rates no one. Hours are by role; a person's own time records stay in the firm's tool.
- A job past its milestone is said first, without softening it.
- The `practice-workload` knowledge document holds the state line, the jobs at risk by client code and the three
  moves, each week.

## Mistakes to avoid

- A board with every job "in progress": the stages are the value.
- Planning at 100 % of the hours available: reviews and client calls always take more.
- Counting a job waiting on the client as the team's delay.
