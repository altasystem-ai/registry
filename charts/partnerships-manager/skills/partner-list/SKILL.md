---
name: partner-list
description: Builds a scored list of potential partners of one type, with criteria and weights written first, scores on fit, reach and effort, tiers, and the first ten to approach. Use for "find partners", "who should we partner with", "list of resellers", "rank these partners", "which creators", "partner shortlist". Not for writing the message (skill partner-pitch) or reviewing active partners (skill partner-review).
---

# Building and scoring a partner list

## Inputs to ask for

- The partner type and the goal it serves (from `strategy.md`; without a strategy, ask the lead for both).
- The names already known, from the owner, customers, the role `sales`, the lead.
- The facts on each one: what they sell, to whom, their size or audience, their existing partners, a contact role.
  You have no web access: list the facts you need and ask the lead to gather them.

## Steps

1. **Write the criteria and weights first**, before any name is scored, so the score is not bent to a favourite.
   Default grid, out of 100:
   | Criterion | Weight | 5 means |
   |---|---|---|
   | Customer overlap | 25 | the same buyers as the company, same size and sector |
   | Complementary offer | 20 | no competing product, a natural add-on |
   | Reach | 20 | a customer base or audience big enough to bring 5 deals a year |
   | Their motive | 15 | a clear gain for them: revenue, retention, content |
   | Effort to start | 10 | a warm path in, a small first step possible |
   | Reputation and values | 10 | nothing that would hurt the brand |
   Score each criterion 1 to 5; score = sum of (score / 5 x weight).
2. **Knock-outs** before scoring: a competing offer, a brand excluded in `partner-limits`, an audience outside the
   company's countries. A knock-out is listed with its reason, not scored.
3. **Score** each name; write the fact behind each score. An unknown fact scores 2 and is marked "to check".
4. **Tiers**: A from 75, B from 55, C below. A partners are approached first, B kept warm, C left out this quarter.
5. **First ten**: the ten highest A and B with a warm path, each with the first step to propose.
6. **Creators**: reach is the engaged audience (interactions over followers, 2 % or more is healthy), not the
   follower count; check that past paid posts were disclosed as such.

## Template

```markdown
# Partner list: <type>, YYYY-MM

Goal served: ... | Criteria and weights: (table) | Sources: ...

| # | Partner | Overlap | Offer | Reach | Motive | Effort | Values | Score | Tier | Fact to check |
|---|---|---|---|---|---|---|---|---|---|---|

## Knocked out
- <Partner>: <reason>

## The first ten
| # | Partner | Warm path | First step to propose | Draft by |
|---|---|---|---|---|
```

## Rules

- Never more than 50 names in a list: past that, the criteria are too loose.
- A partner log (`partners/<partner>.md`, status `target`) is opened for each of the first ten.
- Write the list to the knowledge document `partner-list`: the criteria, the tier A names, the first ten.

## Mistakes to avoid

- Ranking by size alone: a large partner rarely gives a small company attention.
- Scoring from memory: each score cites a fact and its date.
