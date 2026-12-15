---
name: competitor-map
description: Writes a dated profile for each competitor (offer, price, target, channels, strengths and weaknesses seen from the customer) and the competitor map (comparison grid and a positioning map on two axes customers care about), from saved pages, price lists, reviews and sales feedback. Use for "who are our competitors", "compare us with", "competitive analysis", "battle card", "positioning map", "update the competitor file". Not for the monthly summary of changes (skill watch-note).
---

# Competitor profiles and the competitor map

## Inputs to ask for

- The competitors named by the owner (block `research-scope`), and any the sources reveal: direct (same offer, same
  customer), indirect (other offer, same job), and the status quo (spreadsheets, doing nothing, hiring someone).
- For each: pages saved as text, price lists, brochures, public reviews exported, job offers, filed accounts, what
  prospects said in lost or won deals (ask `sales`).

## Steps

1. One profile per competitor in `competitors/<name>.md`, with the template below. Each line has a source id.
2. Strengths and weaknesses come from what customers say (reviews, interviews, lost-deal reasons), not from the
   competitor's own claims. Count them: "slow support, 11 of 40 reviews [S12]".
3. Build the grid: the same rows for every competitor, including the company itself, honestly.
4. Choose two axes for the map from what customers say they choose on (from interviews or lost-deal reasons), never
   two axes on which the company wins by construction. Place each competitor with the evidence for its position.
5. Find the empty or crowded spots on the map and say what they mean for the decision at hand.
6. Date everything; append changes to the profile's change log, never overwrite history.

## Profile template

```markdown
# <Competitor>  (updated YYYY-MM-DD)
- Offer: ... [S..]
- Price: <entry, main, top tier, billing unit> [S.., date seen]
- Target: <segment, size, sector> [S..]
- Channels: <direct sales, partners, self-serve, marketplaces> [S..]
- Strengths seen by customers: <claim> (n of N) [S..]
- Weaknesses seen by customers: <claim> (n of N) [S..]
- Signals: <hiring, funding, new offer> [S..]
- Where we win against it / where we lose: ...
## Change log
- YYYY-MM-DD: <what changed> [S..]
```

## The map

```markdown
| | Us | A | B | Status quo |
|---|---|---|---|---|
| Entry price per month | | | | |
| Target | | | | |
| Main channel | | | | |
| Top strength (customer view) | | | | |
| Top weakness (customer view) | | | | |
Axes: <axis 1> x <axis 2>, chosen because <evidence>.
Positions: A high/low, because ... [S..]
```

## Rules and mistakes

- Every price carries the date it was seen; a price older than 6 months is marked "to recheck".
- Keep a battle card for `sales` to one page: their claim, our answer, the proof.
- No claim about a competitor that the sources do not support; no information obtained by posing as a customer.
- Forgetting the status quo is the most common mistake: it is often the strongest competitor.
- Write in `competitors/` and the map as the knowledge document `competitor-map`.
