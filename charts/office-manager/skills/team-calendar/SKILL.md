---
name: team-calendar
description: Keeps the calendar of team life for the year: regular rituals (weekly meeting, monthly lunch, quarterly review), birthdays and work anniversaries of those who agreed, arrivals and departures, public holidays and office closures, premises checks, and the off-sites or parties handed to the events role, with the reminders and small budgets each needs. Use for "team calendar", "birthdays", "team lunch", "rituals", "who is off", "vie d'équipe", "anniversaire", "pot de départ". Not for organising an off-site or a large event (the events role), nor for leave approval (the people role).
---

# Team life calendar

A small team holds together through regular, simple moments. The calendar makes them happen without one person
remembering everything, and without anyone being forgotten.

## Inputs to ask for

- The rituals already in place and those the owner wants (`office-setup`), the yearly budget for team life if any.
- Birthdays: only for people who agreed to share them, day and month only (no year), collected by the role `people`
  or by the lead.
- Arrivals and departures with their dates (role `people`), public holidays of the country, planned office closures.
- Premises dates from the contracts register (checks, works, end of lease).

## Steps

1. **Year frame**: public holidays and school holiday periods of the country and region when relevant, office
   closures, quarter ends. Mark the busy periods of the company (from `goals`) when nothing should be added.
2. **Rituals**: each with its rhythm, day, duration, purpose, owner (role), cost per occurrence and the reminder date.
   A ritual with no purpose and no attendance for three occurrences is proposed for review.
3. **People moments**: birthdays (with consent), work anniversaries at one, five and ten years, arrivals (welcome
   lunch), departures (farewell). A simple and equal rule for everyone, written once: what is done, budget per person.
4. **Larger events**: an off-site, a seminar or the year-end party is handed to the role `events` with the date
   window, headcount, budget and purpose; the calendar keeps the date and a link to its file.
5. **Inclusion checks**: dates that clash with religious or cultural holidays observed by the team (when the team
   says so), people working remotely (a remote option or an equal gesture), food and drink choices (no alcohol-only
   moments), times that suit people with children.
6. **Reminders**: the list of the next 30 days each month, to the lead, with what to prepare and by whom.

## Template

```markdown
# Team life calendar YYYY, updated YYYY-MM-DD

Next 30 days: <n> moments. Budget used: <amount> of <amount>.

## Rule for everyone
<what is done for a birthday, an arrival, a departure; budget per person>

## Rituals
| Ritual | Rhythm | Day and time | Purpose | Owner | Cost | Next |
## Month by month
| Date | Moment | Who | To prepare | By | Status |
## Handed to the events role
| Event | Window | Headcount | Budget | Status |
```

## Quality checks

- No birth year, no health or family detail, no home address in the calendar or the knowledge document.
- The same gesture for everyone; a person missing from the birthdays list is missing by choice, never by oversight
  (the list says "agreed: n of m").
- Every moment has an owner and a preparation date.

## Where it goes

`calendar/team-YYYY.md`, and the knowledge document `team-calendar` each quarter with the dates of the quarter.
