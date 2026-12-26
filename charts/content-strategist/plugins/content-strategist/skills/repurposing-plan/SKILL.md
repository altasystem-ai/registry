---
name: repurposing-plan
description: Plans the repurposing of one long piece (a guide, a report, a talk, a webinar or podcast transcript, an interview) into other formats - the core ideas extracted, a matrix of formats by channel, the order of release, the hours each derived piece costs, and the hand-off of each to the role that produces it. Use for "repurpose", "turn this guide into", "content atomization", "what can we make from this webinar", "déclinaison", "recycler un contenu". Not for the cut list of a video (the role video-script) nor for writing each derived piece (the roles copy and email).
---

# One long piece, many formats

## Inputs to ask for

- The long piece as text or transcript, with its date and the right to reuse it (guest, quotes, images).
- The places where the company publishes (block `content-setup`) and the audience of each.
- The hours available over the period, and which roles exist in the space (`copy`, `email`, `video-script`, `seo`).

## Steps

1. **Read for units.** Extract the reusable units, each with its location in the source:
   - *ideas*: a claim the piece defends, in one sentence;
   - *stories*: a case or anecdote with a before and after;
   - *data*: a figure with its source and date;
   - *methods*: a list of steps, a checklist, a framework;
   - *quotes*: a sentence that stands alone, with the speaker's agreement to be quoted.
   Keep the five to ten strongest; a unit that needs the whole piece to make sense is not a unit.
2. **Match to audience and stage.** Each unit serves one audience question of the strategy. Drop units that serve
   none.
3. **Build the matrix.** Rows are units, columns are the company's channels. A cell is filled only when the unit
   suits the channel natively: a method becomes a checklist or a carousel, a story becomes a short video or a
   newsletter lead, data becomes a chart, a claim becomes a short post or an opinion piece. Not every cell.
4. **Cost and pick.** Hours per derived piece from the cost table of the calendar. Keep the set that fits the hours;
   the best units in the channels where the audience is.
5. **Order of release.** The full piece first (it is what every derived piece points to), then the derived pieces
   spread over several weeks, each linking back. The newsletter can carry the first wave.
6. **Hand-offs.** Each derived piece gets a one-paragraph brief and its role: texts and posts to `copy`, newsletter
   sections to `email`, short videos to `video-script` through the lead, an opinion piece to `press` through the lead,
   search angles checked with `seo`.
7. **Into the calendar.** Add the derived pieces to the calendar with their owner and date.

## Template

```markdown
# Repurposing plan: <source piece>  (YYYY-MM-DD)
Source: <title, date, length, rights to reuse>
## Units
| # | Type | Unit in one line | Where in source | Audience question |
## Matrix
| Unit | Site | Newsletter | Social | Video | Press | Sales |
| 1 | checklist page | lead of issue N | carousel | | | one-pager section |
## Picked, in order
| Week | Derived piece | Channel | Role | Hours | Links back to |
## Not used, and why
```

## Quality checks

- Each derived piece stands alone: a reader who never saw the source understands it.
- Every figure keeps its source and date; every quote keeps the speaker's agreement.
- No channel gets the same text pasted: each piece is adapted to how that channel is read.
- The total hours fit the calendar's capacity.

## Limits

- The plan names formats and briefs; it does not write, cut or design them. Write it in `repurpose/<piece>.md`.
