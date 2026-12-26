---
name: pay-levels
description: Prepares a simple levels grid, pay bands per level, the rule by which a raise is decided, and a pay equity check. Use for "salary grid", "levels", "career ladder", "pay bands", "how much should we pay", "raise", "pay equity", "compa-ratio". Not a decision on one person's pay (the owner decides, with the payroll provider for the country's rules).
---

# Levels, pay bands and raises

## When

When the owner wants pay decided by a rule rather than case by case: usually from 8 to 10 people, or before a raise
round. Everything here is a proposal for the owner.

## Ask for

1. The roles and the current pay of each (in the workspace only, in `pay/`, never in a space document with names).
2. The country, the currency, the collective agreement or legal minimums that apply (to check with a professional).
3. Market references the owner trusts (a salary survey, recent offers); you do not invent market figures.
4. The budget for raises this year, as a percentage of total pay.

## Steps

1. **Levels**: 4 to 6 per track. Describe each by scope and autonomy, not by years:
   L1 learns the job with guidance; L2 works alone on defined tasks; L3 owns an area; L4 leads across areas or
   people; L5 sets direction for the company. A separate manager track only if there are managers.
2. **Bands**: one per level, with a minimum, a midpoint and a maximum. Width about 30 to 40% from min to max;
   midpoints 15 to 25% apart; neighbouring bands overlap a little.
3. **Place people**: each person on a level by what they do today, then compute the compa-ratio (pay / midpoint).
   Below 0.85 or above 1.15 is flagged for the owner.
4. **Raise rule**: a raise comes from (a) a change of level (promotion), (b) position in band and review outcome,
   (c) a market correction, decided once a year at a set date. Example matrix: meets and compa below 0.95: 4 to 6%;
   meets and above 1.05: 0 to 2%. Figures are the owner's.
5. **Pay equity check**: compare pay within a level by gender, and by part time versus full time pro rata. A gap
   over 5% within a level with no reason written down is flagged. The country may require a formal report: name it,
   a professional confirms.
6. Write `pay/levels.md`; give the lead a summary without any name.

## Template

```markdown
# Levels and bands (currency, YYYY-MM-DD, status: proposal)
| Level | Scope | Min | Mid | Max |
|---|---|---|---|---|
| L1 | ... | | | |
## Raise rule
When: ... | Budget: ...% | Matrix: ...
## Equity check
Level | n | gap by gender | explanation needed?
## Flags for the owner
- ...
```

## Rules

- Bands are open to the team; individual pay is not. Who sees what is the owner's choice.
- A promotion changes the level first, then the pay moves into the new band.
- Never write a person's salary outside `pay/`, never in a thread summary.

## Mistakes to avoid

- Levels by years of experience. Raises negotiated case by case. Bands built from current pay only.
- Hiring a newcomer above the people already in the role without fixing the gap.
