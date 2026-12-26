---
name: ghg-inventory
description: Builds the yearly greenhouse gas inventory worksheet of a small company following the GHG Protocol Corporate Standard and Scope 3 Standard (boundary, scope 1, scope 2 location-based and market-based, the main scope 3 categories), with activity data taken from the workspace and every emission factor taken from a source file placed there, with its reference; never from memory. Use for "carbon footprint", "GHG inventory", "bilan carbone", "scope 1 2 3", "emissions of last year", "how many tonnes of CO2". Not for the actions to cut emissions (skill reduction-plan) nor for a product's life cycle assessment, which needs a specialist.
---

# Greenhouse gas inventory worksheet

Emissions = activity data x emission factor, line by line, with the unit checked at each step. The method follows
the GHG Protocol Corporate Accounting and Reporting Standard, its Scope 2 Guidance (both methods reported) and the
Corporate Value Chain (Scope 3) Standard. The rule that comes before all others: **no emission factor is invented or
recalled.** Each factor is read from a source file placed in `inbox/` (a national factor database export, the
government's yearly conversion factors, the electricity supplier's fuel mix disclosure, a supplier's own footprint
data) and its reference is written next to it. A factor not found is written "missing" and requested.

## Inputs to ask for

- The reporting year, the sites, the legal entities, and the consolidation approach (operational control is the usual
  choice for a small company).
- Scope 1: fuel bills (gas, heating oil, diesel and petrol of company vehicles, in litres, kWh or m3), refrigerant
  top-ups from maintenance reports (kg and gas type), process emissions if any.
- Scope 2: electricity, heat and steam bills per site, in kWh, for twelve months; the supplier's contract and any
  guarantee of origin or renewable certificate held.
- Scope 3: the purchase ledger by category and supplier, capital purchases, upstream and downstream freight (tonnes
  and km, or spend), waste records (tonnes by type and treatment), business travel (km by mode, nights), the
  commuting survey (distance bands and modes, people counted, never named), sold products' energy use when relevant.
- The emission factor source files, each with its publisher, version and year.

## Scope 3 categories: which to cover

The GHG Protocol lists 15 categories. For a small company, screen them all in one line each, then cover the relevant
ones, usually:

| Cat. | Name | Typical activity data |
|---|---|---|
| 1 | Purchased goods and services | quantities x product factors, or spend x monetary factors |
| 2 | Capital goods | purchases of equipment, vehicles, IT, buildings in the year |
| 3 | Fuel- and energy-related activities | upstream share and grid losses of the fuel and power in scopes 1 and 2 |
| 4 | Upstream transportation and distribution | tonne.km by mode, or freight spend |
| 5 | Waste generated in operations | tonnes by waste type and treatment |
| 6 | Business travel | km by mode, hotel nights |
| 7 | Employee commuting | km by mode from a survey, working days |
| 9 | Downstream transportation and distribution | tonne.km to customers when the company does not pay for it |
| 11 | Use of sold products | energy used by products over their lifetime, when they use energy |
| 12 | End-of-life treatment of sold products | tonnes of product and packaging by likely treatment |

A category is excluded only with a reason written (not relevant, below a stated share of the total, no data yet with
a plan to get it).

## Steps

1. **Boundary**: entities, sites, approach, year, base year. Write it first.
2. **Activity table**: one line per source, quantity, unit, period, file and line, data quality score (1 measured
   meter or invoice, 2 calculated from records, 3 supplier average, 4 spend-based, 5 extrapolated or assumed).
   Missing months are extrapolated only with the method written.
3. **Factor register**: one line per factor, read from its file: value, unit (kgCO2e per kWh, per litre, per tonne.km,
   per currency unit), gases covered, global warming potential basis (for example AR5 or AR6), source file,
   publisher, database and version, line or identifier, year, country. Check that the factor's unit matches the
   activity unit; convert the activity, never the factor, and write the conversion.
4. **Scope 2, two methods**: location-based with the grid average factor of the country and year; market-based with
   the supplier-specific or contractual factor, and the residual mix factor when no contractual instrument exists.
   Both totals are reported; neither replaces the other.
5. **Spend-based lines**: state the currency and price year of the monetary factor; adjust the spend for inflation
   and exchange rate when they differ, and write how. Spend-based is a first pass: name the lines to move to quantities
   next year.
6. **Compute** each line, then totals by scope and category, in tCO2e with no more precision than the data allows
   (usually three significant figures).
7. **Uncertainty and quality**: the share of the total by quality score; the three lines that drive the uncertainty.
8. **Checks**: units; totals tie to the activity table; no double count (fuel in a company car in scope 1 is not
   also in category 6); year-on-year changes over 20 % explained; carbon credits shown apart, never subtracted.
9. **Base year and recalculation**: when the boundary or a method changes significantly (the threshold is set by the
   owner, often 5 % of the base year total), recompute the base year and write why.

## Template

```markdown
# GHG inventory YYYY, <company>

Total: N tCO2e (scope 3 categories covered: list). Scope 1: N. Scope 2 location-based: N; market-based: N.
Scope 3: N. Share estimated spend-based: N %. Factors missing: N lines, covering <activity>.
Status: internal worksheet, not verified.

## Boundary and method
## Activity data
| ID | Scope / cat. | Source | Quantity | Unit | Period | File | Quality 1-5 |
## Emission factors
| ID | Value | Unit | Gases / GWP | Source file | Publisher, database, version | Reference | Year | Country |
## Results
| Scope / cat. | tCO2e | Share | Main lines | Quality |
## Exclusions and reasons
## Carbon credits held (shown apart, not subtracted)
## Changes since last year and their causes
## Next year: data to improve
```

## Mistakes to avoid

- A factor recalled from memory, or from another country or year without saying so.
- Mixing kWh of final energy with kWh of primary energy, or gross and net calorific values.
- Reporting only the market-based scope 2 because it is lower.
- Writing "carbon neutral" anywhere in the inventory.

## Where it goes

`ghg/YYYY-activity.md`, `ghg/factors.md` and `ghg/YYYY-inventory.md` in the workspace, then the `ghg-inventory`
document with `knowledge_write` (totals, quality, top sources, gaps), superseding the previous one. An inventory to be
published or sent is marked "not verified" unless an independent verifier's statement is in `inbox/`.
