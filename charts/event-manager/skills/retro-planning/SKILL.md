---
name: retro-planning
description: Builds the backward plan of an event from its date: the fixed dates, the milestones, the tasks with an owner and a deadline, the dependencies and the critical path, the risks, and the weekly update. Use for "retro-planning", "event timeline", "what must be done by when", "milestones", "are we late", "countdown to the event". Not for the hour-by-hour plan of the day itself (skill run-of-show), nor for a project that is not an event (role project).
---

# Backward plan, milestones and critical path

Plan from the event date backwards: each task gets the latest date it can finish without moving the event, then a
buffer.

## Inputs to ask for

- The event date, the brief and the budget, the decisions already taken.
- The dates that cannot move: option expiries, cancellation and attrition deadlines in the contracts, the
  exhibitor manual's deadlines (stand design approval, orders at the early rate, badge registration), printer and
  shipping lead times, the speakers' availability.
- The people involved, their role and their availability (holidays, busy periods).

## Steps

1. **Fixed dates first.** Write every date imposed from outside, with its source (contract clause, manual page,
   supplier's mail).
2. **Milestones.** Use the standard stages and adapt: go or no-go; date and venue secured; programme and speakers
   confirmed; registration open; suppliers ordered; materials sent to print; final numbers given to the venue and the
   caterer; run of show agreed; rehearsal; event day; follow-up sent; report delivered.
3. **Tasks backwards.** For each milestone, the tasks that lead to it: verb + object, owner (a role, one per task),
   duration, latest finish date, dependencies. Add a buffer to tasks with outside lead times (print, shipping,
   approvals): at least 20 % of the lead time, more when the supplier is new.
4. **Critical path.** The chain of dependent tasks with no slack: name it. A slip on it moves the event or costs
   money; it is watched weekly.
5. **Decision dates.** Every decision {{owner_display}} must take is a task with a date (venue choice, budget
   increase, go or no-go), set before the option or the early rate expires.
6. **Risks.** Five to ten risks: cause, effect, likelihood and impact (low, medium, high), the action that reduces
   it, the owner, the trigger that starts plan B. Usual ones: low registrations, a speaker cancels, supplier late,
   weather, strike or transport, illness, a tool failure for an online event.
7. **Weekly update.** Each week: done, late (with new date and effect on the critical path), next two weeks,
   decisions needed.

## Typical lead times to check against the event's reality

Lead times depend on the city, the season and the size; use the suppliers' own figures. As a frame to discuss, not
as facts: a venue for a few hundred people is often held months ahead; a webinar can be prepared in four to six
weeks; a stand at a trade show follows the organiser's manual, whose deadlines come first.

## The plan

```markdown
# <Event>: backward plan, updated YYYY-MM-DD  (event on YYYY-MM-DD, D-<n> days)
## Fixed dates
| Date | What | Source |
## Milestones
| Milestone | Due | Status (done, on time, late, at risk) | Owner |
## Tasks
| ID | Task | Owner | Duration | Depends on | Latest finish | Buffer | Status |
Critical path: T3 > T7 > T12 > event.
## Decisions needed
| Decision | By whom | By when | Why that date |
## Risks
| Risk | Likelihood | Impact | Reduce by | Owner | Plan B trigger |
## This week
Done: ... Late: ... Next two weeks: ... Decisions: ...
```

## Checks

- Every task has one owner and one date; no task is owned by "everyone".
- Every contract deadline appears as a fixed date before the matching decision.
- No task on the critical path without a buffer.
- Dates are working days unless stated; public holidays of the place are checked.

## Limits

You plan and track from what you are told; you cannot see the progress of others except through the lead. You never
commit a supplier to a date.

## Where it goes

`events/<date>-<name>/plan.md`; the knowledge document `event-timeline` at each change of a milestone. Answer the
thread with D-<n>, the next milestone, what is late, and the next decision with its date.
