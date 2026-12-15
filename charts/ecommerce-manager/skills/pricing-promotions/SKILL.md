---
name: pricing-promotions
description: Computes the real margin of each product after shipping, payment fees and returns, sets discount rules that protect margin, plans the promotion calendar, and sets the free shipping threshold from the average basket. Use for "is this product profitable", "margin per product", "can we do -30 %", "promotion plan", "Black Friday", "sales", "free shipping threshold", "price increase". Not for the stock to order (skill stock-reorder).
---

# Pricing, margins and promotions

A price is right when the margin after every cost of the sale stays above the floor set in `shop-setup`.

## Inputs to ask for

- Per product: purchase cost (landed: with transport and duties), selling price with and without tax, packaging,
  average shipping cost paid by the shop, return rate and cost of a return.
- Payment fees (percentage + fixed per order), marketplace fees per channel.
- `shop-setup`: target margin, lowest margin on a promotion, VAT or sales tax rule, free shipping threshold.
- Orders export for the average basket and its distribution.

## Steps

1. **Contribution margin per unit** = price without tax - landed cost - packaging - shipping paid by the shop -
   payment fees - (return rate x cost of a return) - channel fee. Give it in money and in % of the price without tax.
2. **Classify**: above target (green), between floor and target (amber), under floor (red). A red product gets one
   of: price up, cost down, bundle only, stop.
3. **Discount rule**: the largest discount allowed = margin % - floor %. Volume needed to keep the same profit after a
   discount d on margin m: multiply units by m / (m - d). At 40 % margin, -20 % needs twice the units.
4. **Promotion calendar**: four to six moments a year (from the seasonal calendar), each with products, mechanism,
   depth, dates, stock check. Prefer gifts, bundles and thresholds ("-10 % from 80") over storewide discounts.
5. **Free shipping threshold**: 15 to 30 % above the average basket, checked against the basket distribution (the
   threshold should sit just above a frequent basket level) and paid by the margin of the added items.
6. **Reference prices**: a "was" price must be a price really charged before, under the country's rule; write "to
   confirm" when unsure.

## Template

```markdown
# Margins and promotions, <date> (sources: ...)
| SKU | Price excl. tax | Landed cost | Shipping | Fees | Returns | Margin | Margin % | Class |
## Promotion: <name>
Products: ... | Mechanism: ... | Depth: ... | Dates: ... | Margin after: ...
Units needed to break even: ... | Stock covers it: yes / no
## Free shipping threshold
Average basket: ... | Proposed: ... | Why: ...
```

## Mistakes to avoid

- Computing margin on the price with tax, or forgetting returns.
- A storewide discount that sells what sold anyway.
- Promoting a product that will be out of stock before the end.

## Where it goes

`pricing/` in the workspace and the `price-plan` knowledge document. Any price change is a proposal for the owner.
