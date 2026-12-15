---
name: week-capacity
description: Plans the week of a solo practice in hours (available time, client commitments, business development, admin, a buffer) and checks the capacity of the coming weeks before a new commitment, with the overload named and the options (move, reduce, decline, later start); ends the week with a short review of planned against logged time. Use for "plan my week", "am I overbooked", "can I take this mission", "capacity", "availability", "when can I start", "weekly review". Not for the owner's whole diary and inbox when the space has the role assistant.
---

# Week plan and capacity check

A solo practice has one resource. The plan counts it in hours, puts the commitments first, protects the time that
finds the next client, and says "this does not fit" before the week starts, not on Thursday night.

## Inputs to ask for

- The agenda of the week as text, the days off.
- Per client: the days or hours committed this week (statement of work, retainer), the deadlines.
- The follow-up list (skill `lead-follow-up`) and the invoices to draft (skill `time-to-invoice`).
- The owner's own rules from the setup: hours in a working day, days worked, focus hours, the buffer share.

## The capacity count

```text
Available hours A = days worked x hours per day - meetings not tied to a client - days off
Buffer           = A x the buffer share the owner set (for overruns and requests)
Business time    = hours reserved for selling and admin (follow-ups, invoices, proposals, the plan)
Client capacity  = A - buffer - business time
Load             = sum of hours committed to clients this week
Load ratio       = load / client capacity
```

Load ratio above 1: overloaded. Write the hours over and the options. Below the owner's target for several weeks:
say how many days are free and send them to the pipeline check.

## The plan, step by step

1. **Fixed first**: meetings, deadlines, days off.
2. **Commitments**: each client's hours, placed in focus blocks of at least two hours where the work allows; the
   deliverable due first goes first.
3. **Business time**: the follow-ups due, the invoices of the period, the proposal promised; at least one block early
   in the week, so that money and leads do not wait for Friday.
4. **Buffer**: kept free, not pre-filled.
5. **Check**: if the load ratio is over 1, list the options with their cost: move a task (which client is affected),
   reduce a scope (which change), decline or postpone a new request (with the earliest date that fits), work extra
   hours (the owner's choice, written as such).
6. **Three outcomes** for the week: the deliverables or decisions that make it a good week.

## Capacity check before a new commitment

For a new mission or request: estimated hours per week x weeks, placed on the coming weeks' free client capacity.
Answer with the earliest start date that fits without overload, and what would have to move to start sooner.

```markdown
# Week YYYY-Www

**Three outcomes:** 1. ... 2. ... 3. ...
## Capacity
A = ... h ; buffer ... h ; business ... h ; client capacity ... h ; load ... h ; ratio ...
## By day
| Day | Fixed | Client blocks | Business | Buffer |
|---|---|---|---|---|
## Overload and options (if any)
## Due this week: invoices ..., follow-ups ..., proposals ...
## Next four weeks: client capacity, load, free days

## End of week (filled on Friday)
| Client or activity | Planned h | Logged h | Gap | Why |
|---|---|---|---|---|
Unbilled hours to log ; what moves to next week ; one change to the way of working
```

## Quality checks

- Every committed hour has a client and a deliverable; "misc" stays under the buffer.
- Business time is in the plan every week, including full weeks.
- The end-of-week review compares with the time log, not with memory.

## Limits

- You plan; {{owner_display}} decides what to decline or move, and tells the client.
- When the space has the role `assistant`, it keeps the diary and the inbox: read its agenda and give it the blocks.
  When it has the role `project`, take the planned hours of its missions.
- Write in `weeks/`, and the plan as the knowledge document `freelance-week`.
