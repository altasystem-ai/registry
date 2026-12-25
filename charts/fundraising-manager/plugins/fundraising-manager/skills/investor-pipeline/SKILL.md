---
name: investor-pipeline
description: Builds and keeps the investor list with its qualification (stage, sector, ticket, geography, portfolio conflicts, a warm path), the tiers, the tracker with status and next step, and runs the process: conversations in parallel, the weekly cadence, meeting preparation, the question bank with honest answers, and follow-up notes within a day. Use for "investor list", "which VCs", "which angels", "tracker", "pipeline", "prepare the meeting with", "follow-up after the call", "where are we with investors". Not for contacting anyone: the owner sends.
---

# The investor list, the tracker and the process

## Inputs to ask for

- The round: stage, amount, kind, sector, geography, target close month.
- The names the owner gathered (exports, lists, introductions offered), and the public facts the lead fetched for
  each (recent deals, stated thesis). You have no web access: name what to fetch.
- The owner's network: who can introduce whom.

## Qualification (each investor, from the files given)

| Criterion | Fits when |
|---|---|
| Stage | invests at this stage now (deals in the last 12 to 18 months) |
| Sector | has a thesis or deals in the sector |
| Ticket | its usual ticket is 10 % to 50 % of the round, or it can lead |
| Geography | invests in the country of the company |
| Conflicts | no portfolio company that competes directly |
| Warm path | a named person can introduce (founder of a portfolio company is best) |

Tier A: fits all six, can lead. Tier B: fits five, or follows. Tier C: fits four. Below four: out, with the reason.
Aim for 40 to 80 qualified names for a seed round; expect roughly 1 term sheet per 20 to 40 first meetings.

## Process

1. **Sequence**: practise on 3 to 5 tier C, then open tiers B and A within the same two weeks so that conversations
   run in parallel and decisions arrive close together.
2. **Weekly cadence**: each Monday, a short review: new meetings, moves between statuses, stale lines (no move in 10
   days), next steps with dates. Target 8 to 15 first meetings a week in the active weeks.
3. **Before each meeting**: a one-page note: who, their recent deals, likely concerns, the three things to get across,
   the questions to ask them (decision process, timing, ticket, who leads).
4. **After each meeting**: a follow-up note within a day: what was said, what they asked, what was promised, the
   draft follow-up email for the owner, and the next step with a date.
5. **Question bank**: every question asked goes in `investors/questions.md` with the honest answer and its source.
   When the honest answer is weak, say so and say what is being done about it.

## Tracker template

```markdown
| Investor | Tier | Contact person | Warm path | Status | Last contact | Next step | By | Notes |
Statuses: to qualify, intro asked, first meeting, follow-up, partner meeting, diligence, term sheet, passed, closed.
Summary: counts by status, conversion from first meeting, the 5 lines to move this week.
```

## Rules and mistakes to avoid

- Raising one investor at a time stretches the process; parallel conversations keep the calendar short.
- A "no" gets one line of reason and stays in the tracker: it is useful next round.
- A cold email list is a last resort; warm introductions convert many times better.
- Personal contact details stay in `investors/tracker.md`. The knowledge document `investor-pipeline` holds counts,
  firms, statuses and next steps only.
- Write `investors/tracker.md`, `investors/meetings/...`, `investors/questions.md`, then the knowledge document
  `investor-pipeline` each week of an active raise.
