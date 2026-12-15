---
name: risk-assessment
description: Builds and updates the occupational risk assessment of a small company by work unit (hazard families, real exposure, severity and likelihood scored 1 to 4, existing measures with evidence, residual priority), the single risk assessment document in France, as one dated version per update. Use for "risk assessment", "DUERP", "document unique", "evaluate the risks of the workshop", "update the assessment", "new equipment", "after an accident". Not for the action plan itself (skill prevention-plan) nor for information security risks (role security).
---

# Risk assessment by work unit

The assessment is the base of everything else: the plan, the induction, the training and the checks all come from it.
The method follows the usual steps of a workplace risk assessment (identify the hazards, decide who may be harmed and
how, evaluate and decide on precautions, record, review), applied work unit by work unit.

## Inputs to ask for

- The setup block `safety-setup`: country, headcount, sites, work units already named.
- For each place: what is done there, by which roles, how often, at what hours; the equipment, vehicles and products
  (with their safety data sheets when there are chemicals); the layout described or a plan.
- The previous assessment, the accident and near-miss log, the reports of checks, the remarks of the occupational
  health service or of staff representatives, and what the people doing the work say about it.
- The texts of the country placed in `inbox/` (what must be assessed, how it is recorded, how often it is updated, who
  must have access to it). Without them, write the form and the update rule "to confirm".

## Step 1: cut the company into work units

A work unit groups people exposed to the same hazards: by place (office, workshop, warehouse, shop floor), by job
(delivery driver, technician on customers' premises), or by situation (remote work, travel, lone work). A ten-person
company usually has 2 to 5 units. Write `units.md`: name, place, activities, roles and counts, equipment, products.

## Step 2: list the hazards, family by family

Go through each family for each unit and keep only what is real there:

| Family | Typical hazards in a small company |
|---|---|
| Falls and movement | same-level slips and trips, stairs, ladders, work at height, falling objects |
| Road and vehicles | driving for work, deliveries, forklifts, loading bays |
| Manual handling and postures | lifting, carrying, repetitive gestures, prolonged standing or sitting, screen work |
| Machines and tools | moving parts, cutting, projections, maintenance work |
| Electricity | installations, extension leads, work on equipment |
| Fire and explosion | storage of flammables, heat sources, charging of batteries |
| Chemical and biological agents | cleaning products, solvents, dusts, contact with the public or with waste |
| Physical environment | noise, vibration, heat and cold, lighting, air quality |
| Psychosocial | workload, autonomy, relations, violence from the public, isolation, change (skill psychosocial-risks) |
| Organisation | lone work, night or shift work, co-activity with outside companies, emergencies |

## Step 3: describe the real exposure

For each hazard: the situation (what is done, where), who is exposed (roles and counts, including temporary staff,
interns, outside contractors), how often and how long. Assess the work as it is done, not as the procedure says.

## Step 4: score

- **Severity (S)**: 1 minor (first aid, no lost time), 2 lost time (days), 3 serious (long absence, lasting harm),
  4 very serious (permanent disability or death).
- **Likelihood (L)**, combining frequency of exposure and probability of harm: 1 unlikely, 2 possible, 3 likely,
  4 very likely or already happened here.
- **Gross score** = S x L, before the existing measures.
- **Existing measures**, each with its evidence (a report, a photo described, a date, a training certificate) or
  "no evidence". A measure without evidence does not lower the score.
- **Residual score** = S x L after the measures. Priority: 1 to 3 low, 4 to 6 medium, 8 to 9 high, 12 to 16 urgent.

A score is a way to rank, not a measure of truth: write in one sentence why each high or urgent score is what it is.
When the setup names another grid (the one of the occupational health service, of the branch), use it instead.

## Step 5: record

```markdown
# Occupational risk assessment, version N, YYYY-MM-DD

Company: <name>, headcount <n>, sites <list>. Prepared from: <sources in inbox/>. Validated by: <role>, on <date>.
Sources of the country used: <reference and date, or "none placed: rules to confirm">.

## Work unit: <name> (<place>, <roles and counts>)

| # | Hazard family | Situation and exposure | Who, how often | S | L | Gross | Existing measures (evidence) | Residual | Priority | Measure proposed |
|---|---|---|---|---|---|---|---|---|---|---|
| U1-01 | Manual handling | Unloading parcels by hand, up to 25 kg | 2 storekeepers, daily | 3 | 3 | 9 | Trolley available (seen in photo, YYYY-MM-DD) | 6 | medium | Height-adjustable table at the bay |

## Summary
- Urgent and high residual risks, by unit.
- Changes since the previous version (new unit, new equipment, accidents, measures done).
- Gaps: units not visited by anyone, documents missing.
```

## Step 6: keep it alive

Update after an accident or a near miss of high severity, a new equipment, product, site or way of working, a change
of the law placed in the workspace, and at the frequency the text of the country sets (to confirm). Each update is a
new dated file; older versions are kept, as their keeping may be required (to confirm).

## Quality checks

- Every unit has at least the families walked through; an empty family says "not present" once.
- Every high and urgent line has a measure proposed and appears in the prevention plan.
- Exposures include temporary staff, interns and outside contractors, and differences that matter (pregnancy, young
  workers, a person with a restriction) are flagged for the occupational physician without naming anyone.
- No line quotes a legal limit value or a duty without its source.

## Limits

You assess from descriptions. A measurement (noise, dust, lighting), the conformity of a machine and the reading of a
safety data sheet for a dangerous product are done or confirmed by a competent person or an approved body. The
employer stays responsible for the assessment; you prepare it and say what is uncertain.

## Where it goes

`assessment/YYYY-MM-DD.md` and `units.md` in the workspace, then a `risk-assessment` document with `knowledge_write`
(units, top residual risks, version date, next review), superseding the previous one.
