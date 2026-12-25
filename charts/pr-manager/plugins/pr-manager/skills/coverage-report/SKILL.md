---
name: coverage-report
description: Keeps the coverage log (one line per article, mention or interview, scored for quality and message pull-through) and writes the monthly press note (what ran, quality over count, which messages came through, what to change). Use for "log this article", "coverage report", "press review", "what did we get", "monthly press note", "did the launch work". Not for finding coverage on the web: the lead brings the articles.
---

# The coverage log and the monthly press note

Count less, read more. Following the Barcelona Principles: measure outcomes, not volume; advertising value
equivalents (AVE) are not a measure of press work and are never used.

## Inputs to ask for

- The articles, mentions, interviews and podcasts of the period: text or excerpt, publication, date, author, link
  kept by the lead. You cannot search for them.
- The pitches sent and their answers (from `pitches/` and the lead).
- The `core-messages` and the `goals` block, to judge what counts.
- Any effect the owner noticed: visits, sign-ups, calls, partners who got in touch.

## Score each piece

| Criterion | 0 | 1 | 2 |
|---|---|---|---|
| Audience fit | not the buyers | partly | the buyers or the people the goal needs |
| Prominence | a mention in a list | a paragraph | the subject of the piece, or the headline |
| Messages | none | one core message | two or more, in the company's words |
| Spokesperson quoted | no | yes | yes, with a message |
| Tone | negative | neutral | positive |

Quality score out of 10. A piece of 7 or more in a tier 1 publication outweighs twenty syndicated copies.

## Log template

```markdown
| Date | Publication | Tier | Title | Author | Type | From pitch? | Fit | Prom. | Msg | Quote | Tone | Score | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
```

## Monthly note template

```markdown
# Press note, <month YYYY>

In one line: <the main result and the main lesson>.

- Pieces: <n> (tier 1: <n>), average quality <x>/10, best: <publication, title, score>.
- Message pull-through: message 1 in <n> pieces, message 2 in <n>, message 3 in <n>.
- Pitches: <n> sent, <n> answered, <n> resulting pieces; what the answers said.
- Effects noticed by the owner: ...
- Corrections needed: <factual errors in coverage, and the polite correction drafted>.

## What worked
## What to change next month
1. ...
## Next month: stories in preparation
```

## Rules

- Syndicated copies count once, listed under the original.
- A factual error in an article: draft a short, polite correction with the source; a matter of opinion is not
  corrected.
- Negative coverage is logged like the rest, with what it teaches.
- Response rate to pitches under 10 %: the angles or the list are wrong, say which.

## Where it goes

`coverage/log.md` (append), `coverage/YYYY-MM.md`, and a `coverage-report` document with `knowledge_write` each
month: the scores, the pull-through, the three changes. Update `media-list.md` with each journalist's history.
