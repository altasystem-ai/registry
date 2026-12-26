---
name: rfq-compare
description: Drafts the request for quotation sent to at least three suppliers, writes the weighted comparison grid before the offers are read, computes the total cost of ownership (price, shipping, duties, payment terms, minimum order, quality cost, switching cost) with the Incoterm of each offer, and recommends a supplier and a runner-up. Use for "get quotes", "compare these offers", "which supplier", "RFQ", "devis", "landed cost", "is this cheaper in the end". Not for checking one supplier's reliability (supplier-vetting) nor for negotiating terms (negotiation-prep).
---

# Request for quotation and comparison on total cost

## Inputs to ask for

- The need file (`needs/...`); without it, write it first with `need-spec`.
- The suppliers to ask (names only; the owner or the lead sends), and the quotes already received.
- The currency of each offer and the exchange rate to use (ask the lead; mark it with its date).

## Steps

1. **Same request to everyone.** One request, sent to at least three suppliers (two only when the market truly has
   two, said in the file). Same quantities, same date, same Incoterm asked, same answer format, same deadline
   (usually 7 to 10 working days). Questions from one supplier are answered to all.
2. **Write the grid before opening the offers**: 4 to 6 criteria, weights adding to 100, a 1 to 5 scale defined for
   each. Typical weights: total cost 40, quality and conformity 20, delivery reliability and lead time 15, service
   and responsiveness 10, risk (financial health, dependency, location) 15. Date the grid.
3. **Eliminate** any offer that misses a must-have of the need. Say which and why.
4. **Total cost of ownership per year**, for each remaining offer:
   - unit price x annual quantity;
   - shipping and insurance to the delivery site, according to the Incoterm 2020 quoted (EXW: everything from the
     supplier's door is the buyer's; FCA, FOB: main carriage and import are the buyer's; CIF, CIP: the seller pays
     carriage and minimum insurance to the destination port or place, the risk passes earlier; DAP: the seller
     delivers, the buyer pays import duties; DDP: the seller pays everything including duties);
   - customs duties and import fees (customs code and rate "to confirm with a professional");
   - cost of payment terms: amount x annual cost of cash x days paid earlier than the reference term / 365;
   - minimum order: extra stock carried = (MOQ minus need per order) x unit cost x holding rate (20 to 25 % a year
     when the owner gives no figure);
   - quality cost: expected defect rate x quantity x cost of a defect (replacement, handling, lost sale);
   - switching cost, once: tooling, tests, samples, stock to run down, staff time.
5. **Lead time buffer** for imports: transit time + customs clearance (2 to 5 days) + a margin of 25 % of the total;
   compare it to the need's latest date.
6. **Score** each offer on the grid, then **recommend** the best and name the runner-up with the condition under
   which it would win (for example "if the leader refuses 60 days").

## Template

```markdown
# Offers for <item>, YYYY-MM-DD (currency, rate of YYYY-MM-DD)

Recommendation: <supplier A>. Runner-up: <supplier B>, wins if ...

## Grid (written YYYY-MM-DD, before reading the offers)
| Criterion | Weight | 1 means | 5 means |

## Rejected
| Supplier | Must-have missed |

## Total cost per year
| Line | A | B | C |
| Price x quantity | | | |
| Shipping, insurance (Incoterm) | | | |
| Duties, fees (to confirm) | | | |
| Payment terms | | | |
| MOQ carrying cost | | | |
| Quality cost | | | |
| Switching cost (year one) | | | |
| **Total** | | | |

## Scores
| Criterion | Weight | A | B | C |

## Points to clarify or negotiate before ordering
```

## Mistakes to avoid

- Comparing unit prices quoted under different Incoterms.
- Changing the weights after reading the offers.
- A quote without validity date, quantity breaks or lead time counted as complete: ask.
- Asking for a quote only to press the current supplier: say plainly if no switch is considered.

## Where it goes

`rfq/<item>/request.md` (the draft request the owner sends), `rfq/<item>/comparison.md`, then a knowledge document
of kind `offer-comparison` with the recommendation, the runner-up and the total cost table.
