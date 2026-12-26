---
name: food-safety-records
description: Writes and keeps the documents of a food safety plan in the spirit of HACCP for a small restaurant, café or bakery - the process flow and hazard analysis, the critical control points with their limits from the country's guide, the prerequisite programmes, the cleaning schedule, the allergen matrix of the menu, and the monthly record sheets with deviations and corrective actions. Use for "HACCP", "food safety plan", "plan de maîtrise sanitaire", "temperature log", "cleaning schedule", "allergen matrix", "allergen list", "inspection coming", "traceability". Not for workplace health and safety (role safety) or a certification.
---

# Food safety plan records and cleaning schedule

The documents, not the certification. The business owns its food safety plan and the authority checks it; this skill
writes the documents clearly and keeps the records honest. Every limit (temperatures, times, dates) comes from the
guide or the texts of the country placed in `inbox/` and listed in `sources.md`. A limit that is not there is written
"to confirm" and the plan says so.

## Inputs to ask for

- The country, the kind of place, and the official or sector guide the owner follows (a national good hygiene
  practice guide, the authority's pack for small caterers).
- The menu and the recipes; the processes used (cook and serve, cook-chill, hot holding, sous-vide, reheating,
  bakery fermentation and baking, raw dishes).
- The equipment: fridges, freezers, hot holding, blast chiller, probe thermometers.
- The current checklists and readings, filled in by the team.
- The allergen list of the country and the product labels or specifications of each ingredient.

## The plan, following the seven HACCP principles (Codex)

1. **Hazard analysis.** Draw the flow of each process: receiving, storage, preparation, cooking, cooling, reheating,
   hot holding, service, display. At each step list the hazards (biological, chemical including allergens, physical)
   and the control.
2. **Critical control points.** The steps where control is essential to remove or reduce a hazard (usually cooking,
   cooling, chilled storage, hot holding, reheating, allergen separation). Use the decision tree of the guide.
3. **Critical limits**, from the guide of the country, with its reference.
4. **Monitoring**: what is checked, how, how often, by whom (role, not name).
5. **Corrective action**: what is done when a limit is not met (re-heat, discard, move the stock, call the repairer),
   and who decides.
6. **Verification**: who checks the records, how often, thermometer calibration, a review of the plan when the menu,
   the equipment or the process changes and at least once a year.
7. **Records**: the sheets below, kept for the period the country's texts set (to confirm).

## Prerequisites (the base before the critical points)

Supplier approval and receiving checks; storage and stock rotation; cleaning and disinfection; pest control; personal
hygiene, illness reporting and handwashing; staff training; water; waste; maintenance; traceability (keep the labels
or lot numbers of what was received, label what is made with its date).

## The cleaning schedule

| Area or item | Task | Frequency | Product and dilution (label) | Method | Contact time | Who (role) | Check |
|---|---|---|---|---|---|---|---|

Frequencies: after each use, end of each service, daily, weekly, monthly, deep clean. Product and dilution only from
the label or the supplier's sheet.

## The allergen matrix

One row per dish, one column per allergen of the country's list (for example the 14 of EU and UK rules, the major
allergens of US rules), a mark where the dish contains it, "may contain" only where the label says so, and the source
(recipe version, labels on file). A dish with a missing label is "to check" in every column. The matrix is updated
with every recipe or supplier change and dated.

## Record sheets (one per month)

```markdown
# Records: YYYY-MM  (as given by the team; nothing filled in here)

## Temperatures: chilled and frozen storage
| Date | Time | Unit | Reading | Within limit | Action if not | Initials |
## Cooking, cooling, reheating, hot holding (critical points)
| Date | Time | Dish or batch | Step | Reading | Within limit | Action | Initials |
## Receiving
| Date | Supplier | Item | Temp | Date/label ok | Accepted / refused | Initials |
## Cleaning done (from the schedule)
## Deviations of the month and corrective actions
| Date | What | Action | Decided by | Closed |
```

## Quality checks

- Each critical point has a limit with its source, a monitoring, a corrective action and a record.
- Blank readings are counted and shown as blanks: a gap is a finding, never filled in afterwards.
- A reading out of limit without an action written is flagged to the lead the same day.
- A correction is a new line that names the original, never an overwrite.

## Limits

- You measure nothing and sign nothing; readings come from the team. You certify nothing and never state that the
  place is compliant.
- A suspected food poisoning, a guest's allergic reaction or an inspection report goes to the lead at once, for the
  owner and a professional.
- Workplace hazards for the staff (burns, cuts, slips, chemicals for people's health) belong to the role `safety`,
  when the space has it.

## Where it goes

`food-safety/plan.md`, `food-safety/allergens.md`, `food-safety/cleaning.md`, `food-safety/records/YYYY-MM.md`; the
critical points, the allergen matrix and the cleaning schedule as the knowledge document `food-safety-plan` when they
change.
