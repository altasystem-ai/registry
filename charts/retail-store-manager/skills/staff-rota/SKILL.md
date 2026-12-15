---
name: staff-rota
description: Drafts the shop's staff rota for one to four weeks against expected traffic: traffic by hour from the door counter or the tickets, the staff needed per hour, the tasks placed in quiet hours, the rota by person, the check of every labour rule from the store setup, fairness of weekends and closings, and the labour cost against expected sales. Use for "rota", "planning", "schedule", "who works Saturday", "staffing", "planning du personnel", "plannings". It publishes nothing; contracts, leave and payroll belong to the role people and to the owner.
---

# The staff rota against expected traffic

The right number of people at the right hour: enough to serve at the peaks and keep the shop safe, not more than the
sales can pay for, within the labour rules the shop must follow.

## Inputs to ask for

- The weeks to plan, the opening hours, and the time needed before opening and after closing.
- Traffic by hour and weekday over the last 4 to 8 comparable weeks: door counter, else tickets per hour from the
  till (skill `sales-review`), and the same weeks last year for a season or a sale period.
- The team: first name, role, contract hours per week, skills (till, opening, closing, cash count), availability,
  leave and absences agreed (no reason recorded), and who may open or close alone if the setup allows lone work.
- The labour rules from the store setup or the role `people`: maximum hours per day and per week, minimum rest
  between two shifts and per week, breaks and when they are due, minimum and maximum shift length, Sunday and
  public holiday rules, rules for young workers, how far in advance a rota must be given, and how changes are
  handled. A rule that is not given is asked for and written "to confirm" in the draft; it is never taken from
  memory.
- The minimum cover at any open hour (safety, cash, lone work), from the owner or the role `safety`.
- Events of the period: deliveries, counts, window changes, markdown starts, local events, training of a newcomer.

## Steps

1. **Expected traffic per hour**: average of the comparable weeks per weekday and hour, adjusted for known events,
   each adjustment written.
2. **Staff needed per hour** = the larger of the minimum cover and expected visitors (or tickets) per hour divided
   by the service ratio the owner sets (visitors or tickets one person can serve in an hour). Without a ratio, start
   from the busiest hours of last season, when the service held, and mark it as a proposal.
3. **Tasks** that need hands but no customers (deliveries, replenishment, window, count, training) go in quiet hours
   or before opening, with their hours.
4. **Shifts**: build shifts that cover the need curve, respect the minimum and maximum shift lengths, and place the
   breaks when they are due without leaving the floor under its minimum cover.
5. **Assign**: contract hours first, then availability, then skills (someone able to open, close and count the till
   on each opening and closing), then fairness: Saturdays, Sundays, late closings and public holidays shared over the
   weeks, written per person.
6. **Check every rule**, person by person and day by day: daily hours, weekly hours, rest between shifts, weekly
   rest, breaks, Sunday and holiday rules, young workers. Any breach blocks the draft until changed.
7. **Cost and productivity**: planned hours x hourly cost (an average cost from the owner, no salary per person in
   any file) against expected sales: labour cost as a share of sales, and sales per hour worked, compared with the
   same weeks last year.
8. **Gaps**: hours under the need, hours over it, and the options (extra hours within the rules, a temporary
   contract, a change of opening hours) for the owner to decide.

## Template

```markdown
# Rota draft, weeks YYYY-Www to YYYY-Www (sources: counter ..., tickets ..., team ...)
Rules applied (from the setup, or to confirm): ...

## Need per hour
| Day | 9-10 | 10-11 | ... | Peak |
(expected visitors or tickets; staff needed)

## Rota
| Person (first name) | Contract h/wk | Mon | Tue | Wed | Thu | Fri | Sat | Sun | Hours | Difference to contract |
|---|---|---|---|---|---|---|---|---|---|---|
(shift as 09:00-13:00 / 14:00-18:00, break written)

## Cover against need
| Day | Hours under need | Hours over need | Opening by | Closing by |

## Check of the rules
| Rule | Result | Person and day concerned |

## Cost: planned hours ..., labour cost ...% of expected sales, sales per hour worked ...
## Fairness over the period: Saturdays, Sundays, late closings per person
## Decisions asked of the owner
```

## Rules

- The draft is not the rota: the owner or the role `people` checks it, then a person gives it to the team within the
  notice the rules require.
- No reason for an absence, no salary, no health detail in any file.
- A breach of a rule is never "accepted" by the draft: it is removed or sent to the owner as a decision.

## Mistakes to avoid

- Staffing on sales per hour when the shop is busiest in browsing hours with few tickets: use the counter when there
  is one.
- Forgetting the time before opening and after closing.
- Giving the same people every Saturday because they never refuse.

## Where it goes

`rota/YYYY-Www.md` and the `staff-rota` knowledge document (need per hour, hours per day, cover gaps, rules checked,
cost; first names at most).
