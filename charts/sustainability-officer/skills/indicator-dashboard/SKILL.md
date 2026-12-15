---
name: indicator-dashboard
description: Builds and keeps the sustainability indicator dashboard of a small company (a short set of indicators tied to the material topics, each with its definition, unit, formula, source file, owner, frequency, baseline, target and status), updates it each quarter from the files placed in the workspace and writes the one-page summary. Use for "ESG dashboard", "sustainability KPIs", "CSR indicators", "track our footprint", "quarterly sustainability update", "what should we measure". Not for the yearly inventory itself (skill ghg-inventory) nor for general business metrics, which belong to the data role.
---

# The sustainability indicator dashboard

Few indicators, each defined once and computed the same way every period. An indicator with no source file and no
owner is not on the dashboard yet: it is on the list of indicators to set up.

## Inputs to ask for

- The material topics (skill `materiality-assessment`) and what customers and funders ask for most (skill
  `esg-questionnaire`).
- The files for each period: energy and fuel bills, travel and freight exports, waste records, water bills, purchase
  ledger, workforce figures as held by whoever keeps them, the status of the plan's actions.
- The targets {{owner_display}} has set, if any.

## Choosing indicators

Eight to fifteen, at least one per material topic, mixing results and actions:

| Area | Indicator | Unit | Frequency |
|---|---|---|---|
| Energy | energy used, by type | MWh | quarter |
| Energy | share of electricity under a renewable contract or certificate | % | year |
| Climate | scope 1 and 2 emissions (location-based and market-based) | tCO2e | quarter or year |
| Climate | total emissions per unit of activity (per person, per unit of turnover, per unit sold) | tCO2e per unit | year |
| Travel | business travel by mode | km | quarter |
| Resources | waste by treatment, share recycled or reused | t, % | quarter |
| Water | water withdrawn | m3 | year |
| Purchasing | share of spend with suppliers who signed the code | % | quarter |
| Workforce | recordable accidents, training hours per person, turnover | count, h, % | quarter |
| Conduct | questionnaires answered, claims checked, incidents of non-compliance | count | quarter |
| Plan | reduction actions done of those chosen | count | quarter |

## Indicator sheet (one per indicator)

```markdown
| Field | Value |
|---|---|
| Name and code | |
| Material topic | |
| Definition | what is counted, what is not |
| Formula and unit | |
| Scope | sites, entities, period |
| Source file and column | |
| Factor reference (for tCO2e) | from ghg/factors.md |
| Owner | a role |
| Frequency | |
| Baseline (year, value) | |
| Target (year, value), if set by the owner | |
| Quality | measured, calculated, estimated |
```

## Steps

1. **Select** the indicators with the lead; write one sheet each.
2. **Collect** each period's files; list what is missing in `requests.md` before computing.
3. **Compute** with the formula of the sheet; tCO2e use the factors of the inventory's register, same version all
   year (a factor update is applied from the next year, or to both years).
4. **Status**: on track, watch, off track, against the target or the trend; no status without a target or a baseline.
5. **Explain** every change over 10 % from the same period last year in one line (activity, method, data).
6. **Summarise** on one page: three things that improved, three that need a decision, and the data gaps.

## Template of the dashboard

```markdown
# Sustainability dashboard, <period>

Indicators: N. On track: N. Watch: N. Off track: N. Missing data: N.

| Code | Indicator | Unit | This period | Same period last year | Change | Target | Status | Quality | Source |
|---|---|---|---|---|---|---|---|---|---|

## What changed and why
## Decisions for the owner
## Data gaps and requests
```

## Mistakes to avoid

- Intensity without the absolute figure: emissions per person can fall while total emissions rise.
- Changing a definition mid-year without restating earlier periods.
- A dashboard that shows only good news: an off-track indicator stays visible.

## Where it goes

`dashboard.md` in the workspace, then the `sustainability-dashboard` document with `knowledge_write` each quarter,
superseding the previous one.
