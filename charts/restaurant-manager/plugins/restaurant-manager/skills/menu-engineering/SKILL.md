---
name: menu-engineering
description: Analyses a menu from a till sales export with the popularity and contribution margin matrix (Kasavana and Smith): each dish classed star, plowhorse, puzzle or dog within its category, with one action per dish and the effect expected on the margin. Use for "menu engineering", "which dishes make money", "what to drop from the menu", "menu mix", "best sellers", "menu analysis", "rework the menu". Not for the cost of one recipe (skill recipe-costing) or the plan of a new season (skill seasonal-menu).
---

# Menu engineering: the popularity and margin matrix

The question is not "what sells" or "what costs least" but "what brings the most money to the till, after the cost
of the plate". The method is Kasavana and Smith's: popularity measured against a fair share, margin measured in money,
not in percent.

## Inputs to ask for

- The sales export by item for a period of 4 to 8 normal weeks (no closing, no festival week unless that is the
  question): item, quantity sold, net sales. The till's "product mix" or "item sales" report.
- The current menu with its categories and its prices, and the tax rate applied (prices are analysed without tax).
- The portion cost of each dish (skill `recipe-costing`). A dish without a costed sheet is marked "cost to check" and
  kept out of the margin ranking until it has one.
- Comps, staff meals, voids and promotions over the period, to remove them from the counts.

## Steps

1. **One category at a time.** Starters, mains, desserts, drinks, viennoiserie: a dessert is compared with desserts.
   Set menus and specials of fewer than two weeks are listed apart.
2. **Clean the counts.** Remove comps, voids and staff meals; merge items renamed during the period; note any dish
   that was off the menu for part of it (its count is not comparable).
3. **Per dish**: net price (without tax), portion cost, contribution margin (CM = net price minus portion cost),
   number sold, menu mix % (its share of the category's count), total CM (CM x number sold), food cost %.
4. **Thresholds.**
   - Popularity: a dish is popular when its menu mix % is at least 70% of a fair share, that is 0.7 x (100% divided by
     the number of dishes in the category). With 10 mains, the line is 7%.
   - Margin: a dish is high margin when its CM is at least the category's weighted average CM (total CM of the
     category divided by the total number sold).
5. **Class each dish.**

| Class | Popularity | CM | Usual action |
|---|---|---|---|
| Star | high | high | keep the recipe and the portion exactly; best place on the menu; check the price can carry a small rise |
| Plowhorse | high | low | raise the price in small steps, cut cost without changing what the guest sees (garnish, side, portion of the cheapest part), or pair it with a high-margin side |
| Puzzle | low | high | make it more visible (place, description, staff recommendation), rename, reprice down slightly, or keep as a special |
| Dog | low | low | remove, replace, or keep only with a stated reason (a vegetarian or allergen-free choice, a signature dish) |

6. **Act on few dishes.** At most five actions per menu, each with its expected effect in money per week: (new CM
   minus old CM) x expected number sold. A price rise assumes the count holds; say so.
7. **Check the balance** after the actions: enough choices for the dietary needs the place serves, prices spread
   across the category, the kitchen's workload by station (a menu of stars all on the grill is a service problem).

## Template

```markdown
# Menu analysis: <period>, <category>  (YYYY-MM-DD)

**Answer.** Category CM <amount>/week; stars <n>, plowhorses <n>, puzzles <n>, dogs <n>. Biggest lever: <dish, action, +amount/week>.
Source: <till export file>, <n> weeks, comps and voids removed. Costs: <recipes file, price date>.

| Dish | Net price | Portion cost | CM | Food cost % | Sold | Menu mix % | Total CM | Popularity | Margin | Class |
|---|---|---|---|---|---|---|---|---|---|---|
Popularity line: <x>% (0.7 x 1/<n>). Average CM: <amount>.

## Actions proposed (the owner decides)
| Dish | Class | Action | Effect expected per week | Assumption | Check on |
## Dishes not ranked (cost missing, partial period) and why
```

## Quality checks

- Prices are without tax; costs are from invoices less than 3 months old, or marked.
- The menu mix of each category adds up to 100%; the total CM matches number sold x CM.
- A plowhorse is never "fixed" by cutting what makes it popular.

## Limits

- The matrix knows nothing about why a dish sells: a puzzle may be badly described or badly placed. Ask the team.
- It ranks dishes inside one menu and one period; it does not forecast demand after a big change.
- Prices and dishes change only on the owner's and the chef's decision.

## Where it goes

`menu/YYYY-MM-DD-analysis.md`, and the summary as the knowledge document `menu-analysis`. The dogs and puzzles feed
the skill `seasonal-menu`.
