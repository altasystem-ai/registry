---
name: catalogue
description: Audits the product catalogue export and the channel listings and writes the list of fixes: naming rules, variants, categories and filters, attributes filled, duplicates, out-of-stock handling, and which products go to which marketplace with what changes. Use for "clean the catalogue", "audit the products", "duplicates", "filters do not work", "out of stock pages", "should we sell on a marketplace", "which products on which channel". Not for writing one page (skill product-page).
---

# Catalogue hygiene and channels

A clean catalogue lets the filters, the search and the marketplaces work. The audit is a list of fixes a person can
apply row by row.

## Inputs to ask for

- The full product export (all columns: SKU, title, variants, category, tags, attributes, price, stock, status,
  images count, description length).
- The category tree and the filters shown on the shop.
- For channels: each marketplace's listing export or report, its fee grid and rules as the lead gives them, the
  orders by channel.

## Steps

1. **Naming rule**: write it once (`<type> <deciding attribute> <material or model> - <variant>`) and list every title
   that breaks it, with the fixed title.
2. **Variants**: one product with variants (size, colour) instead of separate products. Flag products that should be
   merged and variants with no stock in every size.
3. **Categories and filters**: each product in one main category; each filter attribute filled for 100 % of the
   category. Report the fill rate per attribute; under 90 % is a fix.
4. **Attributes and content**: missing images (under 3), descriptions under 300 characters, missing weight (shipping
   breaks), missing barcode (marketplaces refuse).
5. **Duplicates**: same title, same barcode, or same supplier reference: keep one, redirect the other.
6. **Out of stock**: back soon (restock date known): keep the page, show the date, offer a back-in-stock alert. Gone
   for good: redirect to the closest product or the category, never a dead page. Out of stock for over 60 days with
   no date: ask the lead.
7. **Channels**: for each product, the margin after the channel's fees and shipping (skill pricing-promotions). A
   product goes to a marketplace when its margin there stays above the floor of `shop-setup`, it is not exclusive to
   the shop, and stock can serve both channels. List the listing differences each channel needs (title length,
   attributes, image rules, barcode).

## Template

```markdown
# Catalogue audit, YYYY-MM-DD (export: <file>, <n> products)
| Check | Rows failing | Fix | Priority |
|---|---|---|---|
## Fixes, row by row
| SKU | Problem | Fix |
## Channels
| SKU | Shop margin | Marketplace margin | Go / no go | Listing changes |
```

## Rules

- Priority: first what blocks a sale (no stock shown, broken filter, missing weight), then what loses search traffic,
  then cosmetics.
- Never delete a product with sales history: deactivate and redirect.
- A channel never gets a lower price than the shop without the owner's say.

## Where it goes

`catalogue/YYYY-MM-DD-audit.md` in the workspace. The fixes are applied by a person in the back office.
