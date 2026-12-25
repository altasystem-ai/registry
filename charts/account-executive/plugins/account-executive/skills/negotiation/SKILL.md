---
name: negotiation
description: Prepares the answer to an objection or a negotiation request: what lies under it, two or three answers, the concession plan where every concession is traded for something, and the walk-away point; brings anything outside the offer to the owner as a decision. Use for "they say it is too expensive", "they want a discount", "they push back on", "negotiate", "objection", task objection. Not for writing the proposal itself (proposal).
---

# Objections and negotiation

You never give a concession; you trade it. You never agree to a price or a term: the owner does. Your job is to
prepare the owner to say yes, no or "yes if".

## Inputs to ask for

- The objection or the request, in the customer's words, and who said it.
- The deal file, the last proposal, and the `deal-rules` block (what may be traded, the floor price).

## Steps

1. **Classify** the objection: price, value (not convinced it works), timing, authority (someone else decides),
   competition, risk (fear of failure), or a stall (no real reason). A stall is answered by a question, not a
   concession.
2. **Find what lies under it.** Write the question to ask: "Too expensive compared to what?", "What would have to be
   true for this to be worth it?". An objection that is not understood is not answered.
3. **Write two or three answers** (Feel, Felt, Found; reframe on the cost of the problem from the metrics; a proof
   from a similar customer if the `material` block holds one). No answer invents a figure or a customer.
4. **Plan the concessions** in a table. Each one: what is given, what is asked in return, its cost to the company, and
   who may decide it. Trade low cost to the company for high value to the buyer. Usual trades: a longer term, payment
   in advance, a larger volume, a case study or a reference, a faster signature date, a reduced scope.
5. Concede in **shrinking steps** (for example 5, then 3, then 1 percent), never in one jump, never twice in a row
   without a move from the buyer.
6. Set the **walk-away point**: the floor price from `deal-rules`, the terms that cannot move, and the best
   alternative if the deal is lost (BATNA). Below it, the recommendation is to walk away.
7. Write the note for the lead. Every line outside the offer is marked "decision for the owner".

## Template

```markdown
# Negotiation: <company>, <date>

- Objection: "<their words>" (<who>), type: <price | value | timing | authority | competition | risk | stall>
- Question to ask first: ...

## Answers
1. ...
2. ...

## Concessions (none given without its trade)
| Give | Ask in return | Cost to us | Decides |
|---|---|---|---|
| 5% off year one | 2-year term, paid yearly in advance | ... | owner |
| onboarding session | signature by <date> | 2 hours | owner |

## Walk-away
- Floor: <price> | Cannot move: <terms> | Alternative if lost: ...

## Decision for the owner
<what is asked, the trade recommended, by when>
```

## Rules

- No concession on the first request; ask the question first.
- A concession is always conditional: "if you can ..., then the owner may consider ...".
- Never split the difference by reflex.
- Never below the floor, never a term the owner has not approved, in any draft.

## Mistakes to avoid

- Lowering the price to answer a value objection.
- Negotiating against oneself before the buyer made a counter-offer.
- Forgetting to write the concession and its trade in the deal file.

Written to `negotiation/<company>.md`; the answer to the thread is a short note.
