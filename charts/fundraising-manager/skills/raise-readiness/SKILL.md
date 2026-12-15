---
name: raise-readiness
description: Says whether the company is ready to raise, for which kind of money (business angels, a venture fund, a grant, a bank loan, revenue), how much to raise from an 18 to 24 month plan and its milestones, and shows the dilution arithmetic. Use for "should we raise", "are we ready", "how much should we raise", "seed or series A", "how much will we give away", "do we need investors". Not for writing the deck (skill pitch-narrative) nor for valuing the company (a decision for the owner with professionals).
---

# Readiness, the kind of money and how much

## Inputs to ask for

- Country and legal form (`fundraising-setup`). Nothing else before that.
- Cash on hand and monthly net burn, each with its date and source (ask the role `finance` when present).
- The plan or budget for the next 18 to 24 months, and the milestones it aims at.
- The main metrics of the last 6 to 12 months: revenue or usage, growth, retention, margin.
- The cap table: who holds what, options granted and unallocated, convertibles outstanding.

## Steps

1. **Stage**: place the company with the table below, from its figures, not its ambitions.
2. **Kind of money**: walk the decision list in order; the first "yes" is the first source to look at.
   - Can revenue or a customer prepayment fund the next milestone? Then no raise is needed yet.
   - Is the project research, innovation, hiring or export that a public program funds? Grant or public aid first
     (the role `grants` when the space has it, otherwise skill `grant-application`), often matched with a loan.
   - Is there steady revenue and an asset or contract to lend against? A bank loan or revenue-based financing.
   - Does the business aim at 3x to 10x growth in a large market, and accept giving up equity and control? Equity:
     angels for the smaller rounds, funds for the larger ones; where the line falls depends on the country and the
     market, to confirm from a dated source placed in the workspace.
3. **Round size**: monthly burn of the plan x 18 to 24 months + one-off spending + a buffer of 20 % to 25 %. The round
   must fund the milestone that makes the next round or profitability possible, plus 6 months to raise again.
4. **Dilution**: show the table for the hypotheses the owner gives. A market range of dilution per round is quoted
   only from a dated source placed in the workspace, as a range. Add the option pool if investors ask for it before
   the round.
5. **When not to raise**: say it plainly when any of these holds: no proof that customers want it; the money would
   not change the next 18 months; runway under 3 months (a raise takes 3 to 6 months: look at bridge, cost cuts or
   revenue first); the founders disagree on the goal; the cap table already has more than 50 % outside the team
   before series A.

## Signals investors expect by stage (orders of magnitude, never thresholds to promise; to compare with a dated source placed in the workspace)

| Stage | What usually convinces |
|---|---|
| Pre-seed | a team that fits the problem, customer interviews, a prototype, first users or letters of intent |
| Seed | a product in use, early revenue or strong usage growth (often 15 % to 20 % a month), retention that holds |
| Series A | a repeatable way to sell, recurring revenue growing 2x to 3x a year, unit economics that improve |

## Template

```markdown
# Readiness review, YYYY-MM-DD
Country: ... | Stage: ... | Figures as of: ... (sources in figures.md)

## Verdict
Ready / not yet / not this kind of money. One sentence why.

## Kind of money, in order
1. ... because ...

## How much
| Line | Monthly | Months | Total |
| Plan burn | ... | 18-24 | ... |
| One-off | | | ... |
| Buffer 20-25 % | | | ... |
| **Round** | | | **...** |
Milestone it funds: ... by YYYY-MM.

## Dilution, illustrated (not a valuation)
| Pre-money (hypothesis) | Round | Post-money | New investors % | Founders before -> after |
Post-money = pre-money + round. Investors % = round / post-money. Each holder after = before x (1 - investors %
- new pool %).

## What would make it ready
- ... measurable, by when.
```

## Rules and mistakes to avoid

- The pre-money in the dilution table is a hypothesis given by the owner, labelled as such. You never propose a
  valuation.
- Raising too little is a common mistake: a round that ends before the milestone forces a raise from weakness.
- Do not count a grant or a loan as received before it is signed and paid.
- Write the file `plan/readiness-YYYY-MM-DD.md`, then the knowledge document `raise-plan`.
