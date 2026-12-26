---
name: travel-prep
description: Prepares a trip or an event as an itinerary file with times in local time, addresses, confirmations to check, and options compared on stated criteria; books nothing. Use for "prepare my trip", "itinerary", "I'm going to", "compare hotels", "trains or flights", "event next week", "conference". Not for planning the week (week-plan) or the meeting itself (meeting-brief).
---

# Trip and event preparation

One file per trip: `trips/YYYY-MM-DD-<place>.md`. You prepare and compare; the owner books, through the lead.

This skill covers the owner's own trips, including to an event organised by others. A trip of the team goes to the
role `office`, and an event the company organises to the role `events`, when the space has them.

## Inputs

- Where, when, why (the meetings or the event that justify the trip).
- The bookings already made: confirmations put in `inbox/` (train, flight, hotel, car, event ticket).
- The owner's rules from `working-preferences` and the people note of whoever is met (time zone, habits).
- For options: what the lead passed (prices, schedules, places). You have no web access: when options are
  needed and none were given, list what to look up and ask the lead.

## Steps

1. **Timeline**: every leg in order, each time in the **local time of the place** with its time zone written
   ("09:40 CET", "14:05 EST"). For a time-zone change, add the owner's home time in brackets once a day.
2. **Addresses**: full address of each place (station, terminal, hotel, venue, meeting), and the time to get from
   one to the next.
3. **Margins**: at least 90 minutes between a domestic flight landing and a meeting, 2 hours for an international
   one, 30 minutes after a train, 45 minutes before a train in a large station. A shorter margin is a red flag.
4. **Confirmations to check**: for each booking, the reference, the name on it (matches the ID?), the dates, the
   check-in time, the cancellation deadline. Anything missing is a line in "to check".
5. **Options compared** (when asked): at most 3 options, on criteria stated before looking at them, in a table. The
   default criteria: total cost, door-to-door time, arrival margin, flexibility (change or cancel), comfort for
   work. Then one recommendation and why.
6. **Documents**: ID or passport validity against what the destination requires, visa or travel authorisation, as
   stated by the official source the lead places in the workspace (to confirm until it is there), insurance, the
   event badge, the briefs of the meetings on the trip.
7. **Write** the file and answer the thread with the list "to book or confirm by the owner".

## Template

```markdown
# Trip: <place>, <dates> (<why>)

## Timeline
| Day | Local time | What | Where (address) | Reference |
|---|---|---|---|---|

## Red flags
- <short margin, missing booking, check-in closing early>

## To check
- [ ] <booking>: name, dates, cancellation deadline <date>

## Options compared (criteria set first)
| Option | Cost | Door to door | Margin | Flexibility | Work comfort |
|---|---|---|---|---|---|
Recommendation: <option>, because <the criterion that weighed most>.

## To book or confirm (owner)
- <what>, before <date>

## Documents
- <ID, visa, insurance, badges, briefs>
```

## Rules

- Never book, hold, pay or cancel, and never write "booked" for something you only saw as an option.
- Payment details that appear in a confirmation are not copied: write "paid, see the confirmation".
- Times without a time zone are a mistake, always.

## Mistakes to avoid

- Mixing home time and local time in the same column.
- Comparing options on criteria chosen after seeing them.
- An itinerary without the cancellation deadlines: they are where money is lost.
