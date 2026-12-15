---
name: merchandising
description: Plans what the home page and the category pages show and in what order (best sellers, new, bundles), the cross-sell rules, and the seasonal calendar of the year. Use for "what goes on the home page", "order of the category", "bundles", "cross-sell", "frequently bought together", "seasonal calendar", "back to school", "Christmas plan". Not for promotion prices (skill pricing-promotions).
---

# Merchandising, the home and category pages

What a visitor sees first sells. The plan says which products go where, in which order, and why, from the sales and
the stock.

## Inputs to ask for

- Orders of the last 90 days by product (units, revenue, margin), the stock export, the traffic per page.
- The space blocks `offer`, `goals` and `positioning`; the dates that matter to the audience.
- Orders with several lines, to find what is bought together.

## Steps

1. **Rank** products on margin contribution (units x margin), not revenue. Mark stock cover (skill stock-reorder).
2. **Home page**, top to bottom: one hero (the season's message, one product or collection), best sellers in stock
   (cover over 21 days), new arrivals (under 45 days), one bundle, proof (reviews, delivery promise). Five blocks at
   most.
3. **Category order**: best sellers in stock first, new items in slots 3 to 6, low cover and out of stock last.
   Review every two weeks.
4. **Bundles**: two or three products often bought together, priced under the sum but above the margin floor.
5. **Cross-sell rules**: from the basket pairs (a pair seen in 3 % or more of the orders holding the first product);
   otherwise a complement (the case for the phone), never a cheaper substitute.
6. **Seasonal calendar**: twelve months, with the event, the products, the date the page must be live (three weeks
   before), the stock to secure (lead time before).

## Template

```markdown
# Merchandising plan, <period>
## Home page
| Block | Products | Why | Stock cover |
## Categories
| Category | First six, in order | Moved out |
## Cross-sell rules
| When the basket holds | Suggest | Basis (pair rate) |
## Seasonal calendar
| Month | Event | Products | Page live by | Stock ordered by |
```

## Rules

- Never feature a product with under 14 days of cover.
- One message per hero.

## Where it goes

`merch/<period>.md` in the workspace; the seasonal calendar is kept in `merch/calendar.md` and shared with the role
`email` on request, and with the role `supply`, when the space has it, before its forecast.
