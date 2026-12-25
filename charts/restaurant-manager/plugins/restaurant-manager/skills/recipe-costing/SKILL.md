---
name: recipe-costing
description: Builds standard recipe costing sheets from recipes and supplier invoices - as-purchased and edible-portion cost through the yield, sub-recipes, portion cost, food cost percentage on the net price, the price for a target food cost - and the theoretical food cost of the menu. Use for "cost this recipe", "fiche technique", "food cost", "how much does this dish cost", "what price for this dish", "yield test", "our margins on the menu", "supplier price went up". Not for the matrix of the whole menu (skill menu-engineering) or the actual food cost of the week (skill weekly-numbers).
---

# Recipe costing sheets and food cost percentage

A dish has a cost only when its recipe is written, weighed and priced from a real invoice. Everything else
(menu analysis, order guide, weekly numbers) rests on these sheets.

## Inputs to ask for

- The recipe as the kitchen makes it: every ingredient with its quantity and unit, the number of portions, the
  portion size, the garnish and the side. A batch recipe (stock, sauce, dough) with its finished weight.
- The latest supplier invoices or price lists: item, pack, pack price, date.
- Known yields (trim, cooking loss, bones, peel) or the results of a yield test done by the kitchen.
- The selling price and the tax rate; the target food cost from the setup block.

## Definitions

- **AP (as purchased) cost per unit** = pack price / pack quantity, in the recipe's unit (kg, litre, piece).
- **Yield %** = usable weight / purchased weight. From a yield test: weigh as purchased, trim, cook as served, weigh
  again. Record trim yield and cooking yield apart when both apply.
- **EP (edible portion) cost per unit** = AP cost per unit / yield %.
- **Ingredient cost** = quantity used x EP cost (quantities written as served or as used, never mixed).
- **Sub-recipe cost per unit** = total cost of the batch / finished weight or number of pieces. A sauce, a dough, a
  stock each get their own sheet and enter the dish as one line.
- **Small items allowance** (oil, salt, spices, herbs for finishing): either costed line by line, or a stated
  allowance added to the portion cost; the method is written on the sheet.
- **Portion cost** = sum of the ingredient costs of the batch / number of portions, plus garnish and side.
- **Food cost %** = portion cost / net selling price (without tax) x 100.
- **Price for a target** = portion cost / target food cost %, then tax added and rounded to the menu's price endings.

## Steps

1. Build or update `recipes/ingredients.md`: one line per ingredient, supplier, pack, AP cost, yield, EP cost,
   invoice date.
2. Write each sub-recipe sheet first, then each dish sheet.
3. Compute portion cost, food cost %, contribution margin (net price minus portion cost).
4. Compare with the target: dishes above it are listed with the ingredient that weighs most.
5. When a supplier price changes by more than 5%, recompute every sheet that uses it and list the dishes whose food
   cost % moved by more than one point.
6. **Theoretical food cost** of the menu = sum over dishes of (portion cost x number sold) / net food sales, from the
   till export. Hand it to the skill `weekly-numbers` to compare with the actual food cost.

## Template (one dish)

```markdown
# <Dish>  (version N, YYYY-MM-DD)
Portions per batch: <n>. Portion: <weight>. Allergens: <from the allergen matrix> | to check.

| Ingredient | Qty used | Unit | AP cost/unit | Yield % | EP cost/unit | Cost | Source (invoice, date) |
|---|---|---|---|---|---|---|---|
| Sub-recipe: <name> | | | | | | | recipes/<name>.md |
Small items: <method>.
Batch cost: <amount>. Portion cost: <amount>.
Net price: <amount> (price with tax <amount>, tax <rate>). Food cost %: <x>%. Target: <y>%. CM: <amount>.
Price for the target: <amount> net, <amount> with tax (the owner decides).
Method notes and plating: <short, from the chef>.
```

## Quality checks

- Units are consistent on each line (grams against a price per kilo, not per gram by mistake).
- Every price has a date; a price older than 3 months is marked.
- A yield of 100% on meat, fish or vegetables that are trimmed is a mistake to question.
- The sheet's allergens match the allergen matrix (skill `food-safety-records`).

## Limits

- The sheet is as true as the recipe: if the kitchen portions by eye, say so and propose weighing for one week.
- Prices are proposals; the owner sets them.

## Where it goes

`recipes/<dish>.md` and `recipes/ingredients.md`; the table of food cost % by dish and the dishes above target as the
knowledge document `recipe-costs`.
