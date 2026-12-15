---
name: editorial-calendar
description: Plans the editorial calendar of a month or a quarter from the hours people can really give - the cost of each format, the backlog scored, a calendar filled to 80 % with a buffer, the workflow states, one owner per piece, and the editorial brief of each planned piece. Use for "editorial calendar", "content calendar", "what do we publish this month", "plan the blog", "backlog of ideas", "brief for a writer", "calendrier éditorial". Not for the video calendar (the role video-script) nor for the send calendar of e-mail campaigns (the role email).
---

# An editorial calendar sized to the team

## Inputs to ask for

- The period, and for each person who writes, reviews, designs or films: the hours they can give in that period.
  Holidays and launches count.
- The dates that matter: launches, events, seasons, deadlines of the company.
- The backlog (`backlog.md`), the strategy, the latest audit (updates and merges to schedule).
- When available: how long past pieces really took. Without it, use the team's own estimate and mark it.

## Steps

1. **Capacity.** Sum the hours per person; keep 80 % for planned work. The other 20 % absorbs reviews that run late,
   urgent requests and sickness. A plan at 100 % slips from the first week.
2. **Cost of each format.** With the team, set the hours per format from idea to ready: brief, draft, review,
   visuals, final checks. Write the table and reuse it; correct it each quarter from what really happened.
3. **Score the backlog.** Each idea: *audience question* with its source, *pillar*, *stage*, *business value* 0 to 3,
   *owned topic* 0 to 3, *effort* in hours. Priority = (value + owned) / effort band. Updates of pieces that already
   bring visits often come first: they cost less than a new piece.
4. **Fill to capacity.** Place the top ideas until 80 % of the hours are used. Balance across pillars and stages over
   the quarter, not every week. One hub piece per quarter per pillar at most when the team is small.
5. **Dates.** Work back from the publication date: brief, draft, review, ready. Leave at least two working days
   between draft and review. Dates tied to an event come first; the rest is flexible.
6. **Owners and states.** One owner per piece. States: *idea*, *briefed*, *drafting*, *in review*, *ready*,
   *published*, *to update*. Publication is done by the person the lead names, after agreement.
7. **Brief each piece.** One editorial brief per planned piece (template below). For a piece meant for search, ask the
   role `seo` for its content brief and attach it; do not duplicate it.
8. **Review monthly.** Planned against done, hours planned against hours spent, what slipped and why. Adjust the cost
   table, not the people.

## Templates

```markdown
# Editorial calendar, <period>  (planned YYYY-MM-DD)
Capacity: <h> hours, planned <h> (80 %), buffer <h>.
| Date | Piece | Pillar | Stage | Format | Owner | Hours | State |
## Not this period (next in the backlog)
## Last period: planned <n>, done <n>, hours planned <h>, spent <h>, what slipped and why
```

```markdown
# Brief: <working title>
- Audience and its question (source):
- Stage and pillar; the hub it links to:
- What the reader can do after reading:
- The angle only we can take (expertise, data, case):
- Points to cover; proof available; people to ask:
- Format, length range, language:
- Call to action:
- Search brief from seo: attached / not a search piece
- Writer, reviewer, due date:
```

## Quality checks

- Hours planned never exceed 80 % of the capacity written in `content-setup` for the period.
- Every piece has an audience question, a pillar and an owner; no piece is "for SEO" only.
- The quarter covers each pillar and at least one piece for the stage "choosing".

## Limits

- The calendar plans; it does not publish or schedule. Write it in `calendar/YYYY-MM.md` and as the knowledge document
  `editorial-calendar`; keep the backlog in `backlog.md` and briefs in `briefs/`.
