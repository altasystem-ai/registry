---
name: strategy-choices
description: Turns a SWOT into choices with the TOWS crossing (strengths with opportunities, weaknesses with threats), and uses Porter's five forces only when they change a decision. Use for "SWOT", "strategy", "should we go after this market", "where do we play", "how attractive is this market", "five forces", "strategic options", "offsite preparation". Not for a single competitor (skill competitor-map) or a price (skill pricing-research).
---

# SWOT and five forces that lead to choices

## When to use

When a decision about where to play or how to win is on the table: a new market, a new segment, a response to a
competitor, the plan for next year. A SWOT with no decision behind it is not written.

## Inputs to ask for

- The decision and its options; the goals (block `goals`) and the positioning (block `positioning`).
- The latest competitor map, segments and sizing in the workspace; what is missing becomes a fetch request.

## Steps

1. **Evidence-based SWOT.** Strengths and weaknesses are internal and relative to competitors, as customers see them;
   opportunities and threats are external and dated. Each item cites a source id. Five items per box at most.
2. **TOWS crossing.** Write one possible move per crossing:
   - S x O: attack (use a strength to take an opportunity)
   - W x O: fix (repair a weakness that blocks an opportunity)
   - S x T: defend (use a strength against a threat)
   - W x T: avoid (exit or reduce exposure)
3. **Five forces, only if useful.** For a decision to enter or stay in a market, rate each force low, medium or high
   with one line of evidence: rivalry, threat of new entrants, threat of substitutes, buyer power, supplier power.
   Keep only the forces rated high and what they imply. Skip the analysis when the decision is about execution.
4. **Options.** Reduce the moves to two or three real options, each with what it costs, what it needs to be true,
   and the first signal that would show it working or failing within 90 days.
5. **Recommend** one option and say what is given up. The choice is the owner's: the lead brings it.

## Template

```markdown
# <Decision>: options and recommendation  (YYYY-MM-DD)
**Recommendation.** <option>, because <the reason that weighs most>. Given up: <...>
## SWOT (sources in brackets)
| Strengths | Weaknesses |
| Opportunities | Threats |
## Moves (TOWS)
- Attack: ...  - Fix: ...  - Defend: ...  - Avoid: ...
## Five forces (only those rated high)
- Buyer power high: <evidence> -> <implication>
## Options
| Option | Cost | Must be true | 90-day signal |
## What is not known
```

## Rules and mistakes

- "Strong team" or "good quality" is not a strength unless customers say it, with a count.
- An opportunity is outside the company and has a date; "launch a new product" is a move, not an opportunity.
- Every SWOT ends in options and a recommendation; a grid alone is a failure.
- Write in `strategy/` and as the knowledge document `research-report`.
