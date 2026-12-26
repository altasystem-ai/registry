---
name: negotiation-prep
description: Prepares a negotiation with a supplier (the objective, the walk-away point, the best alternative, the levers beyond price, the concessions to trade and their order, the opening) and records what was agreed the same day. Use for "prepare the negotiation", "get a better price", "renegotiate", "the supplier raises its prices", "BATNA", "what can we ask for". Not for choosing between offers (rfq-compare); the owner, not the agent, negotiates.
---

# Negotiation preparation

The owner negotiates; this file is the one page read just before the call or the meeting.

## Inputs to ask for

- The supplier, the current terms or the offer, the volumes of the last 12 months and the next 12.
- The alternatives known: other offers, a second source, doing without, making it.
- What the owner wants, and what the supplier wants (volume, cash, visibility, a reference).
- For a price increase: the supplier's stated reason and the date it applies.

## Steps

1. **Best alternative** (BATNA): what the company does if no agreement is reached, priced in total cost from
   `rfq-compare`. Without a real alternative, say so: the plan is then about terms and timing, not about walking away.
2. **Walk-away point**: the worst total cost the company accepts, derived from the alternative. Above it, no deal.
3. **Target and opening**: the target (realistic, backed by a fact: a competing total cost, an index, a volume) and
   the opening, a little beyond the target, justified by the same fact.
4. **Supplier's likely limits**: its alternative to the company (how much it needs this volume), its costs if known
   (raw material index, energy, wages), its season.
5. **Levers beyond price**, each with its value in money for both sides:
   volume and commitment, contract term, payment delay (or early payment against a discount), delivery frequency and
   lead time, consignment or stock held by the supplier, packaging and shipping, MOQ, warranty and returns, price
   review clause tied to an index, exclusivity (rarely: it removes the company's own alternative).
6. **Concessions traded, never given**: list what the company can give, cheapest to it first, and what each one must
   obtain in return ("if we commit 12 months, then ..."). Never two concessions in a row without one back.
7. **For a price increase**: ask the cost breakdown, the share of the cost that actually rose, and an index-linked
   clause instead of a flat rise; accept only the justified share, from a later date.
8. **After**: what was agreed is written the same day and sent as a confirmation draft for the owner to send.

## Template

```markdown
# Negotiation: <supplier>, YYYY-MM-DD

- Objective in one line: ...
- Best alternative: ... (total cost ...)
- Walk-away point: ...    Target: ...    Opening: ... (fact: ...)

## The supplier
What it needs from us, its alternative, its cost pressures, its timing.

## Levers
| Lever | Value to us | Cost to them | Ask / give |

## Concessions to trade (in this order)
| We give | Only if we get |

## Questions to ask
## Phrases to avoid (commitments not authorised)

## Agreed (filled the same day)
| Point | Agreed | Date in force | Confirmed in writing (yes/no) |
```

## Mistakes to avoid

- Negotiating the unit price alone while the supplier adds shipping, shorter payment terms or a higher MOQ.
- Revealing the budget or the walk-away point.
- A bluff about a competing offer that does not exist: it is untrue and it fails when checked.
- An oral agreement not confirmed in writing within 24 hours.

## Where it goes

`negotiations/YYYY-MM-DD-<supplier>.md`. The agreed terms update `suppliers/<supplier>.md` and `contracts.md`.
