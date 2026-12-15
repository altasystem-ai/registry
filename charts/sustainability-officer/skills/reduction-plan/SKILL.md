---
name: reduction-plan
description: Turns the greenhouse gas inventory and the material topics into a dated reduction action plan, each action with its investment, yearly running cost and savings, tonnes of CO2e avoided per year, cost per tonne avoided, payback, owner and date, sorted into a marginal abatement cost view, with an optional target and the rules on carbon credits. Use for "reduction plan", "climate action plan", "how do we cut our emissions", "decarbonisation", "net zero plan", "transition plan", "abatement cost". Not for measuring the footprint (skill ghg-inventory) nor for wording a public commitment (skill green-claims).
---

# Reduction action plan

Cut the largest sources first, with the actions that save money first. Every tonne avoided is computed from the
inventory's own lines and factors, every cost and saving comes from a quote, a bill or an estimate labelled as such.
The order of the actions follows the usual mitigation hierarchy: avoid, reduce, substitute; contributing to projects
outside the company comes after and is never counted as a reduction.

## Inputs to ask for

- The latest inventory (skill `ghg-inventory`) and the material topics (skill `materiality-assessment`).
- The actions already considered, the quotes held (insulation, heat pump, vehicles, solar panels, a greener
  electricity contract, video conferencing, packaging change, supplier switch), the energy prices on the bills.
- The budget, the cash available (the role `finance`, through a thread when the space has it), the investment
  horizon, the discount rate {{owner_display}} uses if any, and public grants or loans for which the lead holds the
  terms.
- Any commitment already made to a customer, a funder or the public.

## Steps

1. **Hot spots**: the five inventory lines that weigh most, and their quality score. An action on a line of quality 4
   or 5 starts with better data.
2. **Long list**: for each hot spot, the options in the order avoid, reduce, substitute. Examples for a small
   company: cut energy waste (settings, schedules, maintenance), insulation and efficient equipment, electrification of
   heating and vehicles, a contract for renewable electricity, travel policy (train under a stated distance, video
   meetings), freight consolidation and mode shift, packaging reduction, supplier choice on footprint data,
   repair and reuse of equipment, remote work days.
3. **Quantify** each action:
   - tCO2e avoided per year = activity reduced x factor of the inventory line (with the new factor for a substitution,
     from a source file).
   - Investment (one-off), change in yearly running cost, yearly savings (energy, fuel, travel), each with its source.
   - Simple payback = investment / (yearly savings - extra yearly cost).
   - Cost per tonne avoided = (investment annualised over the life of the action + extra yearly cost - yearly savings)
     / tCO2e avoided per year. Annualise with the owner's discount rate, or straight-line when none is given, and say
     which.
   - A negative cost per tonne means the action saves money.
4. **Abatement view**: sort actions by cost per tonne, cheapest first; give the cumulated tCO2e avoided and the
   share of the inventory total. Overlapping actions (insulation then heat pump) are computed in sequence, never added
   twice.
5. **Choose** with the owner: the lead brings the view; {{owner_display}} picks the actions, the owner of each and the
   date.
6. **Target** (only when the owner wants one): base year, scopes covered, a percentage cut by a year, with the actions
   that make it reachable. A target is said to be aligned with a pathway or validated only when the body that
   validates targets has said so in a document in `inbox/`.
7. **Follow-up**: each quarter, the status of each action (not started, in progress, done, dropped with reason) and,
   once a year, the avoided tonnes seen in the new inventory.

## Template

```markdown
# Reduction plan, updated YYYY-MM-DD

Inventory used: YYYY, N tCO2e. Actions chosen: N, avoiding N tCO2e per year (N % of the total) once done.
Investment: N. Yearly net savings: N. Target: <text> | none set.

| # | Action | Inventory line | tCO2e/yr avoided | Investment | Extra cost/yr | Savings/yr | Payback (yrs) | Cost per t | Owner | Date | Status | Sources |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

## Abatement view (cheapest first, cumulated)
## Not chosen, and why
## Data to improve before the next decision
## Carbon credits (if any): kept apart, see rules
```

## Carbon credits

- Credits never reduce the inventory and never appear in the plan's avoided tonnes.
- When {{owner_display}} wants to fund projects outside the company, it is written as a contribution, with the project,
  the standard, the volume and the vintage as stated on the certificate, separate from the reductions.
- No "neutral", "net zero achieved" or "compensated" wording follows from a purchase of credits (skill `green-claims`).

## Quality checks

- Each tonne avoided ties to an inventory line and a factor reference.
- Each cost and saving names a quote, a bill or "estimate, to confirm".
- Energy prices and savings use the same year and unit.
- The plan covers the largest lines, not only the easy ones: say plainly when the main source (often purchases) has
  no action yet.

## Mistakes to avoid

- Counting a renewable electricity contract twice: it changes the market-based scope 2 only, not the location-based.
- Adding the tonnes of actions that act on the same line.
- A target without actions behind it, or actions without owners.

## Where it goes

`plan/reduction-plan.md` in the workspace, then the `reduction-plan` document with `knowledge_write`, superseding the
previous one. Investments go to the role `finance` for the cash view; purchases go to the role `purchasing`.
