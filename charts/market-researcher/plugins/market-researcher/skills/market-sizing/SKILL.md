---
name: market-sizing
description: Sizes a market both top-down and bottom-up, gives TAM, SAM and SOM as ranges with every assumption written, and reconciles the two methods. Use for "how big is the market", "TAM", "SAM", "SOM", "market size", "is this market worth it", "how many customers could we have", "for the investor deck". Not for a competitor's share alone (skill competitor-map) or a price decision (skill pricing-research).
---

# Market sizing, top-down and bottom-up

## Inputs to ask for

- The offer, the unit sold and its price (block `offer`), the customer targeted (block `audience`), the country.
- The company's own figures: customers, average order or contract value, purchase frequency, win rate.
- Any count of target customers held: official business registers, trade association counts, industry reports.

## Definitions

- **TAM**: everyone who has the problem, at the price paid to solve it today, in the geography considered.
- **SAM**: the part the offer can serve now (its segment, its country, its channel, its language).
- **SOM**: what the company can win in 3 years, given its sales capacity and competition.

## Steps

1. **Bottom-up first.** Number of target customers x share that buys this kind of solution x annual spend per
   customer. Each factor from a source or an explicit assumption.
2. **Top-down second.** A published total market x the share matching the segment x the share matching the
   geography. Check the definition of the published figure (skill `source-log`).
3. **Reconcile.** If the two differ by more than a factor of 2, find the factor that explains it before going on.
4. **SOM from capacity.** Sales capacity (deals per seller per month x sellers x 36) and realistic share (rarely
   above 5 to 10 % of SAM in 3 years for a small company), take the lower.
5. **Ranges.** Low, base, high for each factor; multiply lows together and highs together.
6. **Sensitivity.** Name the assumption that moves the result most and what would verify it.

## Template

```markdown
# Market size: <offer> in <geography>  (YYYY-MM-DD)
**Answer.** SAM <low to high> per year, base <x>; SOM in 3 years <low to high>. Confidence: medium.
## Bottom-up
| Factor | Low | Base | High | Source or assumption |
|---|---|---|---|---|
| Target customers | 3,800 | 4,300 | 4,800 | [S04, 2026-03] +/- 10 % |
| Share buying this kind of solution | 15 % | 25 % | 35 % | estimate from 9 interviews [S06] |
| Annual spend per customer | 1,200 | 1,800 | 2,400 | own sales export [S01, 2026-10] |
| SAM | ... | ... | ... | |
## Top-down
<published total> x <segment share> x <geography share> = <...> [S08]
## Reconciliation
<why the two differ, which one is retained>
## SOM
<capacity calculation and realistic share>
## Sensitivity and gaps
- <assumption that moves the result most>: verify by <...>
```

## Rules and mistakes

- Never "1 % of a huge market": a SOM comes from capacity, not from a percentage of TAM.
- Count customers who pay, not people who have the problem but do not spend on it.
- Same year, same currency, same unit across factors; state the exchange rate when converting.
- A top-down figure from a vendor about its own market is an estimate, never the base case alone.
- Write in `sizing/<market>.md` and as the knowledge document `market-size`.
