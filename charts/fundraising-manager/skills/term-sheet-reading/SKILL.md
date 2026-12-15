---
name: term-sheet-reading
description: Reads a term sheet in plain words, clause by clause (valuation pre and post money, option pool, liquidation preference, anti-dilution, board, vesting, pro rata, information rights and the rest), says what each means and what is usual, shows its effect on the cap table, and lists the questions for the lawyer. Use for "we received a term sheet", "what does this clause mean", "explain the liquidation preference", "is this standard", "questions for our lawyer". Not advice: never says to accept, refuse or what to negotiate.
---

# Reading a term sheet in plain words

This is an explanation to prepare the meeting with the lawyer. It is never advice and never says whether to sign.
Start the note with: "Plain reading to prepare questions for the lawyer; not legal or financial advice."

## Inputs to ask for

- The term sheet as a file, its date and the investor; the fully diluted cap table.
- The country whose law applies (terms and usual practice differ by country).

## Steps

1. **Numbers first**: pre-money, round amount, post-money = pre + round, price per share = pre-money / fully diluted
   shares before the round (check whether the new option pool is counted in the pre-money).
2. **Cap table after**: a table before and after, per holder, with the pool. Show the arithmetic.
3. **Clause by clause**: what it says, what it means in plain words, what is commonly seen at this stage, and the
   question for the lawyer. Mark a clause "unusual" only against the reference ranges below, never as a verdict.
4. **Exit illustration**: what each holder receives at three exit values (low, at post-money, high) with the
   preference as written.

## Reference: what is commonly seen at seed and series A (market practice that changes with the country and over time: to confirm with the lawyer or from a dated source placed in the workspace)

| Clause | Plain meaning | Commonly seen |
|---|---|---|
| Pre/post-money | value before / after the new money | stated clearly, pool counted explicitly |
| Option pool | shares set aside for future hires | 10 % to 15 % post-money, sized from a hiring plan |
| Liquidation preference | investors get their money back first in a sale | 1x non-participating |
| Participation | investors take their money back and then share the rest | uncommon at early stage |
| Anti-dilution | protection if a later round is priced lower | broad-based weighted average; full ratchet is rare |
| Board | who sits on the board | founders keep a majority at seed; often 2 founders + 1 investor at series A |
| Founder vesting | founders' shares earned over time | 4 years, 1-year cliff, credit for time served |
| Pro rata | right to invest in later rounds to keep the stake | common for lead investors |
| Information rights | what the company must report | quarterly figures, yearly accounts and budget |
| Protective provisions | decisions needing investor approval | limited to changes of rights, new shares, sale |
| Exclusivity | no talks with others for a period | 30 to 45 days |
| Drag-along | majority can force others to sell | with a threshold and a minimum price |

## Template

```markdown
# Term sheet, <investor>, dated YYYY-MM-DD: plain reading
Plain reading to prepare questions for the lawyer; not legal or financial advice. Country: ...

## The numbers
| Pre-money | Round | Post-money | Price per share | Pool in pre? |

## Cap table before and after
| Holder | Before % | After % |

## Clause by clause
| Clause | What it says | Plain words | Commonly seen | Question for the lawyer |

## Exit illustration
| Exit value | Investors | Founders | Pool |

## Questions for the lawyer, most important first
1. ...
```

## Rules and mistakes to avoid

- The headline valuation alone misleads: a large pool in the pre-money or a participating preference changes what
  founders keep. Show both.
- Never write "accept", "refuse", "push back" or "good deal". Write the question.
- Send to the role `legal` and the lawyer through the lead; write `terms/YYYY-MM-DD-<investor>.md` and answer the
  thread with a short note.
