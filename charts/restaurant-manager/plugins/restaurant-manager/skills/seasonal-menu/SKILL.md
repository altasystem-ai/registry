---
name: seasonal-menu
description: Plans a seasonal menu change for a restaurant, café or bakery as a dated plan - what leaves from the last menu analysis, the products in season from the suppliers, new dishes tested and costed, prices, the allergen matrix, menu wording, the order guide, staff tasting and training, the launch and the review four weeks after. Use for "new menu", "seasonal menu", "change the menu", "autumn menu", "carte de saison", "menu launch plan". Not for the analysis of the current menu alone (skill menu-engineering).
---

# The seasonal menu change plan

A menu change touches every sheet the place keeps: costing, ordering, allergens, rota, till. The plan makes sure each
one is ready on the launch day, and that the new menu earns at least what the old one did.

## Inputs to ask for

- The season, the launch date, the number of dishes per category the chef wants.
- The last menu analysis (skill `menu-engineering`) and the review themes of the season.
- The dishes proposed by the chef, with their draft recipes.
- The products in season and their prices from the suppliers' lists in `inbox/`.
- The target food cost and the price range per category.

## Steps (dated backwards from the launch, about 6 to 8 weeks)

| When | Step | Output |
|---|---|---|
| L-8 weeks | Decide what leaves and stays: dogs out, stars kept, plowhorses and puzzles reworked; the dietary choices to keep | keep/drop list |
| L-7 | Seasonal product list with suppliers and price; cross-use of ingredients across dishes (fewer items, less waste) | product list |
| L-6 to L-4 | Chef tests the dishes; each tested dish gets a costed sheet (skill `recipe-costing`) and a target price | costed sheets |
| L-4 | Balance check: price spread, food cost % per category, workload by station, prep time, dietary needs | balance table |
| L-3 | Allergen matrix updated from recipes and labels (skill `food-safety-records`); critical points of any new process | matrix, plan update |
| L-3 | Menu wording: accurate names and descriptions (origin, "homemade", "fresh" only when true), prices with tax | menu text draft |
| L-2 | Order guide and pars for the new items, items to run down from the old menu | order guide update |
| L-2 | Rota for the launch weeks and the tasting session; recipe cards at the stations | rota draft, cards |
| L-1 | Staff tasting and briefing: each dish, allergens, the story to tell, the upsell | briefing sheet |
| L-1 | Till and printed menu updated by the owner; old stock used or listed | checklist |
| L | Launch | |
| L+4 weeks | First menu analysis of the new menu; actions | analysis |

## Template

```markdown
# Seasonal menu plan: <season YYYY>, launch YYYY-MM-DD

**Answer.** <n> dishes out, <n> in, <n> kept. Expected category CM: <amount>/week vs <amount> now (assumption: <...>).

## Keep, rework, drop (from <analysis file>)
| Dish | Class | Decision | Reason |
## New dishes
| Dish | Category | Portion cost | Target price | Food cost % | Allergens | Station | Status |
## Balance check
## Plan by week (step, owner by role, due, status)
## Open decisions for the owner and the chef
```

## Quality checks

- No new dish goes on the menu text without a costed sheet and an allergen line.
- Each dropped dish has its ingredients run down or used elsewhere.
- The expected margin is computed with the same method as the menu analysis, and the assumption is written.

## Limits

- The chef decides on the food and the owner on the prices and the launch; you plan and check.
- Menu wording is a draft; claims about origin, labels or health are kept only when the supplier documents say so.

## Where it goes

`menu/<season>-plan.md` in the workspace; at launch the new costs update `recipe-costs` and the new allergen matrix
updates `food-safety-plan`.
