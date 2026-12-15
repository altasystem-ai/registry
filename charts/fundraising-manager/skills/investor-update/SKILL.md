---
name: investor-update
description: Drafts the monthly investor update: highlights, lowlights stated plainly, the main numbers against last month, cash and runway, and the asks. Use for "investor update", "monthly update to shareholders", "update for our angels", "board pack summary", "what do we tell investors this month". Not for the board's legal documents nor for sending: the owner sends.
---

# The monthly investor update

Sent every month, at the same date, good month or bad. Short enough to read in three minutes.

## Inputs to ask for

- The month, and the figures of this month and the last, each with its source file (role `finance` for cash, burn
  and runway).
- The news: wins, losses, hires and departures, product releases, customer moves.
- What the owner wants from investors this month: introductions, hires, advice.
- The previous update (`updates/YYYY-MM.md`) for continuity: what was promised last month.

## Steps

1. **Numbers table** first: the same 5 to 8 metrics every month, same definitions, this month, last month, change.
2. **Cash and runway**: cash at month end, net burn (average of the last 3 months), runway in months = cash / net
   burn, and the date it runs out. Never a runway that counts money not yet signed.
3. **Highlights**: 3 at most, each with a figure or a fact.
4. **Lowlights**: 1 to 3, stated as plainly as the highlights, with what is being done. A month with no lowlight
   is rarely true; investors trust a report that names problems early.
5. **Follow-up on last month**: what was announced, what happened.
6. **Asks**: 1 to 3, specific ("an introduction to the head of procurement of a retailer of 200+ shops"), so a
   reader can act in a minute.
7. **Thanks** to the investors who helped, by name, only if the owner agrees.

## Template

```markdown
Subject: <Company> update, <Month YYYY>: <one-line headline>

TL;DR: <two sentences: the main number and the main news>

## Numbers (source and date in figures.md)
| Metric | Last month | This month | Change |
| Revenue / MRR | | | |
| Customers or active users | | | |
| Gross margin | | | |
| Net burn | | | |
| Cash at month end | | | |
| Runway (months) / runs out | | | |

## Highlights
- ...
## Lowlights
- ... What we do about it: ...
## Last month we said
- ... -> done / late / dropped
## Asks
1. ...
```

## Rules and mistakes to avoid

- Stopping updates in a bad month is the most damaging habit: silence reads worse than a lowlight.
- Keep metric definitions stable; when one changes, say so and show both for one month.
- No forward-looking promise ("we will close X next month"): write the plan as a plan.
- Write `updates/YYYY-MM.md` as a draft for the owner, then the knowledge document `investor-update`. The owner sends.
