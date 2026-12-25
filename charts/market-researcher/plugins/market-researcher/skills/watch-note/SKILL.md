---
name: watch-note
description: Writes the monthly watch note - what changed at competitors and in the market, what it means for the company, what to do - from the material gathered since the last note, and updates competitor profiles. Use for "monthly watch", "what's new with competitors", "market update", "anything changed this month", "competitive intelligence digest". Not for a first full competitor analysis (skill competitor-map).
---

# The monthly watch note

## When to use

Task `watch`, once a month, and when the lead brings an urgent signal (a competitor's price cut, a new entrant, a
regulation).

## Inputs to ask for

- The material collected since the last note: competitor pages and price lists saved as text, newsletters,
  announcements, job offers, reviews export, sales feedback from the month (ask `sales`), product news (ask
  `product`).
- The last note `watch/YYYY-MM.md` and the competitor profiles, to compare.

## Steps

1. Log new sources (skill `source-log`).
2. **Diff, not describe.** Compare each competitor's profile with the new material: price, offer, target, channel,
   team (hiring is a leading signal), funding, partnerships, customer complaints.
3. **Market signals.** Regulation, demand indicators the company tracks, new entrants, substitutes.
4. **Rate each change**: impact on the company (high, medium, low) x likelihood it lasts. Keep only medium and up in
   the note; the rest goes to the profiles' change logs.
5. **So what.** For each kept change: what it means, and one proposed action with an owner role, or "watch, no action"
   with the signal that would trigger action.
6. Update the profiles and the map when a position moved.
7. List what to collect next month, and who can collect it.

## Template

```markdown
# Watch note, <month YYYY>  (written YYYY-MM-DD)
**In one line.** <the change that matters most and the action proposed>
## Changes that matter
| Change | Where | Seen | Impact | Means | Proposed action, who |
|---|---|---|---|---|---|
| Entry price cut from 49 to 39 per month | A | 2026-11-20 [S31] | high | pressure on our entry tier | review the entry tier (role `pricing`, else pricing-research), product |
## Market
- <signal> [S..]: <means>
## No action, watching
- <signal>: act if <trigger>
## To collect next month
- <fact>, by <who>, from <kind of source>
```

## Rules and mistakes

- One page. A note nobody reads in two minutes is too long.
- Nothing without a date seen and a source id; rumours are marked opinion and named as such.
- Silence is information: "no change at B since March" is worth a line.
- Write in `watch/YYYY-MM.md` and as the knowledge document `watch-note`; update `competitor-map` when the map moved.
