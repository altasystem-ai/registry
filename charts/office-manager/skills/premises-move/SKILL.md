---
name: premises-move
description: Plans a move to new premises or a fit-out of the current ones as a dated plan in phases (need, search criteria, compare, decide, prepare, move, settle), with the checklist of contracts to transfer or end, the budget, the floor plan needs and the communication to the team. Use for "we are moving", "new office", "fit-out", "réaménagement", "déménagement", "how many desks do we need", "compare office spaces". Not for signing a lease or reading its legal meaning (a lawyer, through the lead), nor for a building's technical works.
---

# Premises move or fit-out plan

A move touches every contract, every person and the company's address on every document. The plan is a dated list
counted back from the move date, with one owner per line.

## Inputs to ask for

- Why: growth, cost, location, end of lease, hybrid work. The date wanted and the date imposed (lease end).
- The headcount now and in 24 months, the share of remote work, how people work (calls, focus, meetings, storage).
- The offers or listings placed in `inbox/`, the quotes for works, movers and furniture, the budget.
- The contracts register (skill `premises-contracts`) for the notice dates of the current premises.

## Steps

1. **Need**: desks (people on site on the busiest day, not headcount), meeting rooms (one small room per 8 to 10
   people as a starting point, to adjust to how many calls people take), quiet spaces, storage, kitchen, access for
   people with reduced mobility, transport, parking, bike storage. Write the need as must-have and nice-to-have.
2. **Compare** the options given on criteria agreed before looking: total yearly cost (rent, charges, taxes,
   energy, cleaning, fit-out spread over the term), commute time of the team, term and flexibility, state and works
   needed, services included. At most four options in one table; one recommendation and why.
3. **Plan backward** from the move date, in phases:
   - D-6 to D-4 months: notice of the current lease and its date, decision, works planned.
   - D-3 months: quotes for movers, furniture and works; telecom and internet ordered early (lines can take weeks);
     insurance for the new premises.
   - D-2 months: floor plan and seating, IT and network plan with the role `it` (or the person in charge of IT), change of address list.
   - D-1 month: packing plan by team, labels, what is thrown away or given, keys and badges.
   - Move week: day plan hour by hour, who is on site, what is reachable.
   - D+1 month: snag list, return of the old premises (inventory, keys, deposit), address changes done.
4. **Change of address list**: the company registry, tax and social bodies, bank, insurers, suppliers, customers,
   website, signatures, letterhead. Each line has a role, not a name, and the form to use as given by the country.
5. **Budget**: one line per item, quote or estimate (marked as such), and a contingency of 10 to 15 %.
6. **Team communication**: a short note at decision, one at D-1 month with the practical changes, one on move day.

## Template

```markdown
# <Move | Fit-out>: <project>, plan updated YYYY-MM-DD

Move date: YYYY-MM-DD. Status: <phase>. Next deadline: <item>, YYYY-MM-DD.

## Need (must have / nice to have)
## Options compared
| Option | Yearly total cost | Commute | Term | Works | Score | Notes |
## Plan
| Phase | Task | Owner (role) | Due | Status |
## Contracts to end, transfer or open
## Change of address list
## Budget (quote / estimate, contingency)
## Risks and fallbacks
```

## Quality checks

- The lease notice date of the current premises is the first line of the plan, from the register.
- Every cost says quote or estimate; no figure is invented when no quote was given.
- The plan works for the busiest day, not the average one.

## Limits

The lease is read by a lawyer before signing; works that touch the structure, the electricity or fire safety are
designed by professionals. Gabin plans, compares and reminds.

## Where it goes

`premises/<project>-plan.md`. The new contracts join the register (skill `premises-contracts`).
