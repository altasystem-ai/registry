---
name: capacity-plan
description: Builds the weekly resourcing plan across all clients from the team's contract hours, absences and billable targets against the demand of each engagement, shows each person's load in percent, finds clashes and bottleneck roles, and proposes options (move, split, delay, freelance, decline). Use for "who is available", "resourcing", "capacity", "can we take this on", "the team is overloaded", "planning for next weeks", "utilisation". Not for the detailed plan of one large project (role project) nor for the margin of a client (skill retainer-profitability).
---

# Resourcing and capacity across clients

The plan answers three questions each week: who does what for which client, who is above or below their hours, and
can the agency take on the next piece of work. It works in hours per person per week over a rolling four to six
weeks.

## Inputs to ask for

- The team: role, contract hours per week, days off and holidays in the period, billable target (from
  `agency-setup`; commonly 60 to 80 % of contract hours for production roles, lower for leads and account roles).
- The demand: for each client, the hours per role per week from the signed scopes and retainers, the deadlines, and
  the work waiting to start (signed or likely, marked as such).
- Last weeks' actual hours from the timesheet export, to see how far plans and reality drift.

## Steps

1. **Supply.** Per person and week: contract hours minus absences minus fixed internal time (meetings, admin,
   training) = available hours. Billable capacity = available hours x billable target.
2. **Demand.** Spread each engagement's hours over its weeks, by role then by person. Retainers first (they recur),
   then projects with fixed dates, then flexible work. Unconfirmed work is a separate line, "tentative".
3. **Load.** Demand / available hours per person and week. Colour: under 70 % (room), 70 to 90 % (healthy), 90 to
   100 % (full), above 100 % (overbooked).
4. **Clashes and bottlenecks.** Every person above 100 %, every role where demand exceeds the whole team's capacity
   (the bottleneck), every deadline that two clients share.
5. **Options for each clash**, in this order: move work to someone with the skill and room; split the task; move a
   flexible date with the client's agreement; bring in a freelancer (cost against margin); delay or decline new work.
   Never resolve a clash by planning overtime.
6. **Can we take it on?** For new work: the first week it can start without overbooking anyone, and the role that
   limits it.
7. **Drift.** Compare last week's plan with the actual hours: a person or client off by more than 20 % twice in a row
   means the estimates or the plan need fixing.

## Template

```markdown
# Capacity plan, weeks <Www> to <Www>  (YYYY-MM-DD, timesheet export of <date>)
**State.** 2 people overbooked in week <n>; bottleneck role: <role>; new work <name> can start week <n>.
## Load per person (hours planned / available, %)
| Person (role) | Wk1 | Wk2 | Wk3 | Wk4 |
|---|---|---|---|---|
| <role A> | 34/30 113 % | ... | | |
## Demand per client (hours per week)
| Client | Type | Wk1 | Wk2 | Wk3 | Wk4 | Deadline |
|---|---|---|---|---|---|---|
## Clashes and options
| Week | Clash | Option proposed | Effect on client and margin | Decision by |
|---|---|---|---|---|
## Tentative work
## Drift last week (plan against actual)
```

## Quality checks

- Absences are in; nobody is planned at 100 % of contract hours on billable work.
- Totals per client match the signed scope or retainer for the period.
- Every overbooked cell has an option and a decision owner.

## Limits

The plan proposes; {{owner_display}} or the lead assigns people and agrees freelance costs. The plan names people by
role in knowledge documents when the lead asks for it. Written in `capacity/YYYY-Www.md` and as the knowledge
document `capacity-plan`.
