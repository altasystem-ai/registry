---
name: turnover-schedule
description: Builds the cleaning and turnover schedule of the week from the bookings export (departures, arrivals, same-day turnovers, stay-overs, deep cleans), the cleaning checklist per unit type with the inspection points, and the linen and supplies par levels. Use for "cleaning schedule", "turnover plan", "who cleans what this week", "housekeeping checklist", "same-day turnover", "how much linen do I need", "deep clean". Not for repairs found during cleaning (skill maintenance-log), which it only records and passes on.
---

# Cleaning and turnover schedule with checklists

A stay starts with the state the last turnover left the unit in, and a guest judges cleanliness in the first
minute. The method plans the week from the bookings, fixes one checklist per unit type, checks the result before the
guest arrives, and keeps enough linen and supplies for the busiest day.

## Inputs to ask for

- The bookings export for the coming 7 to 14 days: unit, arrival date and time when known, departure date, number of
  guests, stay length, notes (cot, extra bed, early arrival).
- From `lodging-setup`: check-out and check-in times, who cleans (staff, a contractor, the owner), their days and
  hours.
- The time a turnover takes per unit type, as measured by the person who cleans; without it, ask, and mark the plan
  as provisional.
- Linen sets and supplies held (count), and the laundry turnaround (in-house or service, days).

## Steps

1. **Classify each unit and day**: departure only, arrival only, turnover (departure and arrival the same day),
   stay-over (guest in place: towel change or light clean per the house rule), vacant, blocked.
2. **Same-day turnovers first.** The window between check-out and check-in is the constraint. Flag every turnover
   whose window is shorter than the measured time plus a buffer, and propose the fix: ask the departing guest about
   their time, offer a late departure only where no turnover follows, or move the cleaner's order.
3. **Order the day** per cleaner: same-day turnovers first, then departures with an arrival the next day, then
   stay-overs, then vacant units; group units by building or floor.
4. **Deep cleans**: plan them on vacant days, by a cycle the owner sets (for example every so many turnovers or every
   month), with the tasks a turnover does not cover (under beds, inside appliances, windows, mattress turn, curtains).
5. **Linen and supplies.** Par level per bed and bathroom = the sets in use + the sets in the laundry + a spare set;
   the common practice of three sets per bed is the starting point, adjusted to the laundry turnaround and the busiest
   day of the week. Supplies (toilet paper, soap, coffee, cleaning products) get a minimum and a reorder quantity, from
   the quantities used.
6. **Inspection**: the person who inspects (the owner, a lead cleaner) checks the points marked on the checklist and
   writes "ready" with the time; a unit is not marked ready without it.
7. **Found during cleaning**: damage, a missing item, a repair needed, a lost item. Damage and repairs go to
   `maintenance/log.md` (skill `maintenance-log`); a lost item gets a line with date, unit and description, and the
   owner decides how to return it.

## The turnover checklist (adapt per unit type)

```markdown
# Turnover checklist: <unit type>  (version YYYY-MM-DD)
Arrive: air the rooms, note anything broken or missing before cleaning (in words)
Strip: beds, towels, bath mat; count linen out
Kitchen: dishes, inside microwave and fridge (empty food left), hob, oven if used, sink, bins
Bathroom: toilet, shower or bath, glass, sink, mirror, floor, drain hair, ventilation
Rooms: dust surfaces from top to bottom, under beds, wardrobes and drawers emptied, mirrors, switches and handles
Beds: made to the house standard, pillows, throw, cot or extra bed if booked
Restock to the list: toilet paper (n), soap, shampoo, coffee and tea, dish soap, sponge, bin bags, salt and oil
Floors: vacuum, then mop, from the far end to the door
Check: heating or cooling set for arrival, lights work, remote batteries, network router on, windows shut
Leave: welcome card and manual in place, keys or key box ready, photo of each room described in the report
Inspection (by <role>): <points> | Ready at <time>
```

## Template of the week

```markdown
# Turnovers, week of YYYY-MM-DD  (bookings export of <date>)
## Alerts
- <date> <unit>: same-day turnover, window 3h00, measured time 2h30: tight, ask departing guest
## Plan
| Date | Cleaner | Order | Unit | Type | Out | In | Guests | Notes |
## Deep cleans planned
## Linen and supplies
| Item | Par level | Held | Needed this week | To order |
```

## Quality checks

- Every departure and arrival of the export appears once in the plan; totals of the plan match the export.
- No arrival without a turnover or an inspection before it.
- The checklist and the house manual describe the same unit (same equipment, same supplies).

## Limits

- It plans and lists; the cleaner and the owner do the work and change the plan on the day.
- Cleaning products, their storage and the work of the cleaning staff are covered by the risk assessment of the role
  `safety` when the space has it; working hours and pay of staff are the owner's or the payroll's.
- It has no access to the booking tool or the locks: an early arrival or a late departure is a proposal for the owner.

## Where it goes

`turnover/YYYY-MM-DD-week.md` and `turnover/checklists.md` in the workspace. The quantities to order go to the role
`purchasing` through the lead when the space has it.
