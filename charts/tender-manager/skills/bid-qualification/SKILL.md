---
name: bid-qualification
description: Qualifies a public or private tender with a scored go / no-go grid (fit with the offer, eligibility, capacity, chance of winning, value and risk), at two gates (on the notice, then after reading the tender file), and writes the decision note with its reasons. Use for "should we answer this tender", "go / no-go", "bid / no bid", "qualify this RFP", "is this tender for us", "appel d'offres intéressant ?", task qualify. Not for reading the whole tender file into requirements (skill tender-analysis).
---

# Go / no-go qualification of a tender

A tender costs days of work. The best bid managers say no often and early: a company that answers everything wins
little. The grid makes the choice explicit, comparable from one tender to the next, and owned by
{{owner_display}}, who decides.

## Inputs to ask for

- The notice (or the invitation) and, at the second gate, the tender file: rules of the tender, specifications,
  contract terms, pricing forms.
- The deadline, the buyer, the estimated value or the budget if published, the duration and the lots.
- What is known of the buyer: past contracts, the incumbent, a meeting already held, a relationship (ask `sales`).
- The block `tender-setup`: turnover, size, references, certifications, who decides.
- The current load: tenders in progress (`pipeline.md`) and the team available before the deadline.

## Two gates

1. **Gate 1, on the notice** (30 minutes): eliminating criteria only. If one is "no", recommend no-go at once.
2. **Gate 2, after reading the tender file** (with the skill `tender-analysis`): the full scored grid.

Eliminating criteria (gate 1):

- The offer matches the scope (`offer` block), or a lot of it.
- The company meets the minimum capacity asked: turnover, insurance, certifications, references of similar size.
  When it does not, a group of companies or a subcontractor is the only way: say so, the lead decides.
- No exclusion ground known (unpaid tax or social contributions, a conflict of interest): "to confirm" with `legal`.
- The deadline leaves enough working days (count them, against the plan in `tender-analysis`).

## The scored grid (gate 2)

Each criterion is scored 0 to 3 (0 no, 1 weak, 2 fair, 3 strong), with one line of evidence. Weights are a default;
{{owner_display}} may change them once, and they then stay the same for every tender.

| Criterion | Weight | Questions |
|---|---|---|
| Fit with the offer | 3 | Is it what the company does best, in the volume it can deliver? |
| Knowledge of the buyer | 3 | Was there contact before the notice? Is the need understood beyond the text? |
| Competitive position | 3 | Incumbent? Known competitors? A clear reason to choose the company? |
| Award criteria | 2 | Do the weights favour the company's strengths (quality, method) or only price? |
| References and proof | 2 | Similar contracts, of similar size, recent, with a contact who will confirm? |
| Capacity to deliver | 2 | People, equipment, cash flow during the contract, start date? |
| Value and margin | 2 | Is the contract worth the effort, at a price the buyer is likely to accept? |
| Risk | 2 | Penalties, liability, payment terms, volume not guaranteed, unclear scope (lower score for higher risk) |
| Strategic value | 1 | A new sector, a reference that opens others, a framework that lasts years? |
| Cost of the answer | 1 | Days of work, site visit, samples, translations (lower score for higher cost) |

Total = sum of (score x weight), out of 63. Default reading: 45 and above go, 30 to 44 discuss (go only with the
conditions named), under 30 no-go. Any criterion at 0 with weight 3 is a no-go unless {{owner_display}} decides
otherwise and says why.

Win probability is written as a range with its reasons ("low, 10 to 20%: incumbent in place for 6 years, price is
60% of the score"), never as an exact figure.

## Steps

1. Fill `pipeline.md` with the tender, its reference and its deadline.
2. Gate 1. On a "no", stop and write the note.
3. At gate 2, score each criterion with the evidence from the tender file and the setup. Mark "unknown" instead of
   guessing; an unknown on a weight-3 criterion is a question for `sales` or the lead.
4. Estimate the effort: days per person until the deadline, and the date by which each contributor is needed.
5. Write the conditions of a go: a partner to find, a question to ask the buyer, a clause to clear with `legal`.
6. Write the note and the `bid-decision` document. The decision is {{owner_display}}'s; record it when the lead
   brings it.

## Template of the note

```markdown
# Go / no-go: <buyer>, <title>, ref <ref>, deadline YYYY-MM-DD HH:MM

Recommendation: go | go with conditions | no-go. Score: NN / 63. Win chance: <range>, because ...
Working days left: N. Effort: N person-days.

## Eliminating criteria
| Criterion | Met | Evidence |

## Scored grid
| Criterion | Weight | Score 0-3 | Evidence |

## Conditions of a go
1. ...

## Decision
Decided by <role> on YYYY-MM-DD: <go | no-go>. Reason: ...
```

## Rules

- A no-go is a result, not a failure: write its reason, it feeds the lessons.
- Never recommend a go on a tender the company cannot deliver alone without saying who completes it.
- Score the same way every time; a tender is never rescored upward to justify a wish.

## Mistakes to avoid

- Deciding on the notice alone when the tender file changes the picture (a heavy penalty clause, a mandatory visit).
- Ignoring the incumbent: a renewal with a satisfied incumbent is hard to win on a written offer.
- Counting calendar days instead of working days, and forgetting the time needed for signatures.

## Where it goes

`tenders/<ref>/qualification.md` and a line in `pipeline.md`, then the `bid-decision` document with
`knowledge_write`. The note goes to the lead; {{owner_display}} decides.
