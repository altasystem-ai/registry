---
name: markdown-plan
description: Plans markdowns and clearance for a shop: candidates from sell-through against plan, weeks of cover and age, the first and later cuts with their depth and dates, the cost of each cut and the margin left, alternatives to a cut, the price display rule to follow, and the list of price cards to print. Use for "markdown", "clearance", "sale", "soldes", "démarque", "what to reduce", "end of season", "dead stock". The price policy belongs to the role pricing when the space has it; the online shop's promotions belong to the role ecommerce.
---

# Markdowns and clearance

A markdown is a cost: it turns slow stock into cash and room for new stock. Cut early and shallow on the right items,
rather than late and deep on everything.

## Inputs to ask for

- Stock by item: code, department, cost, current price, original price, date first received, units received, units
  sold since, units on hand.
- The end date of the season for each line, and the sale period dates if the country sets them (setup).
- The sell-through target by age for the season (ask; a common way is a target per week of life, set by the owner).
- The price policy (role `pricing` or the owner): the lowest margin accepted, the cut steps in use, items never cut.
- The price display rule of the country for a reduced price, from the setup (for instance, where a rule requires the
  reference price shown to be the lowest price of a past period): written "to confirm" when absent.

## Steps

1. **Measure each item**: sell-through = units sold / units received; weeks of cover = units on hand / average units
   sold per week over the last 4 weeks; weeks left in the season.
2. **Candidates**: weeks of cover greater than weeks left in the season; or sell-through below target for its age;
   or no sale in 4 weeks; or damaged or incomplete. Best sellers with low cover are never candidates.
3. **Check alternatives first**, one line each: move to a focal point or the window, bundle with a best seller,
   transfer to the online shop (role `ecommerce`), return or exchange with the supplier when the terms allow (role
   `purchasing`), keep for next year when the item is not seasonal and the cost of holding is low.
4. **Cuts**: a first cut, then a second if sell-through does not react within two weeks, then a final clearance.
   The steps come from the price policy; without one, propose shallow first cuts, deeper later ones, and mark them as
   a proposal.
5. **Cost of each cut** = (current price - new price) x units expected to sell at the new price; markdown value of
   the plan = the sum. Margin left per item = (new price excl. tax - cost) / new price excl. tax. A price below cost
   is written and asked for, never proposed silently.
6. **Dates**: each cut with its start date, within the legal sale periods where the country has them.
7. **Price cards**: item, old price as the display rule allows, new price, percentage, dates.
8. **Read the result** two weeks after: sell-through before and after, units left, markdown spent against plan.

## Template

```markdown
# Markdown plan, YYYY-MM-DD (sources: stock ..., sales ...; season ends YYYY-MM-DD)
Markdown budget (from open-to-buy): ... | Planned in this round: ...

| Item | Dept | Received | Sold | Sell-through | Cover (wk) | Age (wk) | Reason | Alternative tried | Current | 1st cut (date) | 2nd cut (date) | Cost of cuts | Margin left |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

## Not cut, and why
## Price cards to print
## Display rule followed (from the setup or to confirm)
## Decisions asked of the owner
## Result of the last round
```

## Rules

- Never a reference price the shop cannot prove under the country's rule.
- Markdowns are planned in money and feed the open-to-buy (skill `open-to-buy`).
- The plan is a proposal: the owner agrees, a person changes the prices in the till and on the shelf.

## Mistakes to avoid

- Cutting a whole department when three items cause the excess.
- Cutting the items customers come for, to "make traffic".
- Leaving cut items where they were, unseen: a cut item moves to a clear, signed space.

## Where it goes

`markdown/YYYY-MM-DD.md` and the `markdown-plan` knowledge document (items, cuts, dates, cost, decisions asked). The
dates go to the role `ecommerce` through a thread when the space has it, so both channels match.
