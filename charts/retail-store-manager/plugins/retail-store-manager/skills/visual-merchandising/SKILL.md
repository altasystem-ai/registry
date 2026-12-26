---
name: visual-merchandising
description: Plans the shop floor and the windows for a season: the zone plan (entrance, focal points, power walls, cold spots, till area), department adjacencies, display rules, each window brief with the stock depth behind it, and the seasonal calendar of themes, windows, events and sale periods. Use for "window", "vitrine", "merchandising plan", "floor layout", "what goes where", "seasonal calendar", "display", "implantation". Not for the online shop's pages (role ecommerce).
---

# Merchandising, windows and the seasonal calendar

The window makes people come in; the floor makes them walk and buy. Every display is backed by stock: a product shown
and missing is a lost sale and a disappointed customer.

## Inputs to ask for

- The floor plan, or a description in text: entrance, walls, tables, fixtures, till, fitting rooms, stockroom door,
  the floor area of each department.
- The season's themes and the products to feature, with stock on hand and on order (skill `sales-review` gives the
  best and slow sellers).
- The window dimensions, props and lighting available, and who builds the windows and when.
- The store setup: season dates, legal sale periods, local events; the `positioning` and `voice` blocks.

## The zone plan

1. **Entrance (decompression zone)**: the first metres after the door, where people slow down and look up. No key
   offer and no clutter here; a clear view into the shop.
2. **First focal point**: just past the entrance, often on the side where most visitors turn first. Watch the shop
   for a day to know which side; do not assume. The season's hero offer goes here.
3. **Power walls and the back wall**: the back wall is seen from the door and pulls people through; it holds a
   strong category or a destination product.
4. **Hot and cold spots**: from the sales by fixture if the till export allows, else from observation. A cold spot
   gets a destination product or a change of fixture, not more stock.
5. **Adjacencies**: products bought together sit together (from the basket analysis: items often on the same
   ticket). A rule per pair, written.
6. **Till area**: small, cheap, impulse items, and the loyalty offer. Nothing that slows the queue.
7. **Capacity**: the space of each department follows its share of sales and margin; a department with 10 % of the
   space and 25 % of the margin is a finding.

## Display rules

- Eye level holds what should sell most; lower and higher shelves hold depth and the cheaper or bulkier lines.
- One idea per display: a colour, a use, a price point or a story. Group in odd numbers or in a triangle so the eye
  lands on the top item.
- Every displayed item has a visible price that meets the price display rule of the country (setup).
- Full facings: a gap on the shelf is filled or the fixture is reduced. A display is checked each morning (skill
  `store-routines`).

## The window brief

```markdown
# Window <name>, from YYYY-MM-DD to YYYY-MM-DD
Aim: <draw people in for X / sell Y / announce Z>
Message in one line (readable from the pavement in three seconds): ...
Hero products: | Item | Price | Stock on hand | On order | Weeks of cover at expected rate |
Supporting products: ...
Composition: focal point, levels, colour, props, light (day and night)
Price and legal mentions: ...
Matching display inside: <where>, so the window leads to it
Build: who, when, time needed | Take down: date
Measure: sales of the hero products and footfall, two weeks before and during
```

- A hero product with less cover than the window's duration is replaced or reordered first (through the lead).
- A window changes every two to four weeks, and always at a season change or a sale period.

## The seasonal calendar

One table for 12 months: season starts and ends, sale periods (from the setup, legal dates where they exist),
public holidays, local events, gift moments that matter for what the shop sells, and for each: the theme, the window
dates, the floor change, the stock needed by when (sent to the open-to-buy, skill `open-to-buy`), the markdown dates
(skill `markdown-plan`) and the local actions (skill `local-marketing`).

```markdown
| Month | Moments and events | Window (dates, theme) | Floor change | Stock needed by | Markdown | Local action |
|---|---|---|---|---|---|---|
```

## Mistakes to avoid

- A window with no stock depth behind it.
- Moving everything every week: regular customers lose their way; change one zone at a time.
- Inventing an event date: dates come from the setup or the lead.

## Where it goes

`merch/zones.md`, `merch/window-YYYY-MM-DD.md` and `merch/calendar-YYYY.md` in the workspace. The calendar is shared
with the roles `ecommerce` and `supply` through a thread when the space has them.
