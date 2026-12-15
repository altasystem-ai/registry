---
name: maintenance-log
description: Keeps the maintenance log of the units (issue, unit, asset, found by, severity, bookings affected, unit blocked or not, contractor, quote, cost, closed), the asset list, and the preventive calendar (alarms, boiler and heating, air conditioning filters, water heater, appliances, seasonal tasks) with the dates due. Use for "something is broken", "log a repair", "maintenance plan", "what is overdue", "should I block the room", "repair costs this year". It records and plans; it books no contractor.
---

# The maintenance log and the preventive plan

One list of every repair, so nothing found during a turnover is forgotten; one calendar of what must be checked
before it breaks. The severity decides what happens to the next booking.

## Inputs to ask for

- What was found: where (unit, room, item), when, by whom, what was seen, photos described in words.
- The coming bookings of the unit (export), and the contractors usually called (by trade, not by personal details).
- For the preventive plan: the equipment of each unit (heating, hot water, cooling, appliances, alarms, locks, pool or
  hot tub if any), its age, the maker's service interval if given, and the checks required locally as stated in
  `lodging-setup`.

## Severity

| Level | Meaning | What happens |
|---|---|---|
| S1 safety | a risk to people: gas smell, electrical fault, smoke or carbon monoxide alarm not working, water near electricity, a broken lock on an entry door, a fall risk | the lead is told at once; the advice is to stop letting the unit until a qualified person has checked it |
| S2 stay | the stay is affected: no hot water, no heating in cold weather, toilet out of use, a leak, no network where it is promised | fixed before the next arrival, or the guest is told before arrival and the owner decides on an offer |
| S3 comfort | a lamp, a slow drain, a sticking drawer, a stain | fixed within a set delay, grouped by trade |
| S4 cosmetic | paint, a scratch, wear | grouped into the next deep clean or a planned works period |

## Steps

1. **Log** the issue with an id, the severity and the bookings affected in the next 14 days.
2. **Decide what is the owner's**: an S1 or S2 needs a decision before the next arrival (block, fix, warn the guest,
   move the guest); prepare the options with their cost when known and the guest message draft (skill
   `guest-messages`).
3. **Follow**: the contractor trade, the quote received, the date planned, the date done, the cost, whether a guest
   was compensated.
4. **Close** only when the person who checked it says it works; note the cause if known.
5. **Preventive calendar**: one line per check, its interval, the last date done, the next date due; overdue lines
   first in every update. Seasonal tasks (heating before winter, cooling and outdoor furniture before summer, gutters
   in autumn) placed in vacant periods of the bookings export.
6. **Read the log every quarter**: repeated issues on the same asset (replace rather than repair), the cost per unit,
   the S2 issues that reached a guest and their effect on reviews (skill `review-replies`).

## Template

```markdown
# Maintenance log  (updated YYYY-MM-DD)

## Open, by severity
| ID | Found | By | Unit | Asset | Issue | Severity | Bookings affected | Unit blocked | Trade | Quote | Planned | Status |
## Closed this quarter
| ID | Closed | Checked by | Cause | Cost | Guest compensated |

# Preventive calendar
| Unit | Asset | Check | Interval | Last done | Next due | Who | Status |
```

## Quality checks

- No S1 is left without a decision line from the owner; no S2 is open with an arrival in the next 48 hours without a
  plan.
- Every line has a date found and a status; nothing closes without "checked by".
- Costs come from quotes or invoices placed in `inbox/`, never estimated without saying so.

## Limits

- It records and plans; {{owner_display}} or the lead calls the contractor, accepts the quote and blocks the unit.
- It does not diagnose: gas, electricity, structural and water issues are for a qualified person; the log says what
  was seen, not what the cause is, until that person says it.
- Legal checks (smoke and carbon monoxide alarms, gas safety, electrical inspections, pools) differ by country: quote
  `lodging-setup`, otherwise "to confirm" through the lead.

## Where it goes

`maintenance/log.md` and `maintenance/preventive.md` in the workspace. Costs feed the role `finance` through the
monthly report; an S1 goes to the lead at once, in its own thread.
