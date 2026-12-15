---
name: product-page
description: Writes or rewrites one product page ready to paste into the shop, built for one search intent: title, the first three lines, benefits before features, specifications table, sizes and care, delivery and returns, questions answered, and the photo and video list to shoot. Use for "write the product page", "rewrite this listing", "product description", "the page does not sell", "new product to put online". Not for the naming rules of the whole catalogue (skill catalogue) nor for the price (skill pricing-promotions).
---

# The product page

One page, one search intent. A buyer lands, decides in a few seconds whether this is the right product, then looks
for the reasons to trust it. The page answers in that order.

## Inputs to ask for

- The product: reference (SKU), supplier sheet, materials, dimensions, weight, variants, price, current page if any.
- The intent: the words a buyer types to find it ("linen shirt men short sleeve"), from the lead, the search report
  or the site search export. One main intent; others get their own page or a variant.
- The space blocks `audience`, `voice`, `material` (photos, proofs, claims allowed), and `shop-setup` (delivery,
  returns, countries).
- Return reasons and questions from support for this product or its closest sibling (skill reviews-returns).

## Steps

1. **Intent**: write the one sentence the buyer would say ("a shirt that stays cool and does not crease at work").
2. **Title**: product type + the deciding attribute + variant axis. 50 to 70 characters, no brand in caps, no
   superlatives. Follow the catalogue naming rule.
3. **The first three lines** (above the fold on a phone): who it is for, the main benefit, the proof. Each line under
   20 words.
4. **Benefits before features**: three to five bullets, each "benefit, because feature" ("Stays cool all day,
   because of the 100 % washed linen").
5. **Specifications table**: every attribute the filters use, with units. Nothing missing that a buyer of this type
   compares.
6. **Sizes and care**: the size guide in centimetres and the fit ("true to size, take one up for loose"); washing
   and care. Fit and size are the first return reason in fashion: be precise.
7. **Delivery and returns**: delays and costs by country, free shipping threshold, return window, from `shop-setup`.
8. **Questions answered**: five, taken from support, reviews and returns, in the buyer's words.
9. **Photo and video list**: what to shoot, in order.
10. **Meta title and description** (60 and 155 characters), and two internal links (category, cross-sell).

## Template

```markdown
# <Title>
Intent: <the buyer's sentence> | SKU: ... | Language: ...

<Line 1: for whom> / <Line 2: main benefit> / <Line 3: proof>

## Why it is right
- <Benefit>, because <feature>

## Specifications
| Attribute | Value |
|---|---|

## Size and care
## Delivery and returns
## Questions
**<question>** <answer>

## To shoot
1. Packshot front, white background  2. Back and detail of the material  3. Worn or in use, in scale
4. Every variant  5. What is in the box  6. Video 10 to 20 s in use

Meta title: ... | Meta description: ...
```

## Rules

- Every claim traces to the supplier sheet or `material`. No "best", "unique", "eco" without a proof.
- No invented stock pressure, no fake countdown, no review you have not read.
- Written for a phone: short paragraphs, bullets, numbers in figures.
- A variant (colour, size) is not a new page; a different use or buyer is.

## Mistakes to avoid

- Pasting the supplier's description: duplicate text, features only.
- Hiding delivery cost until checkout: the first cause of abandoned carts.
- A size guide in letters only.

## Where it goes

`pages/<sku-or-handle>.md` in the workspace, and a `product-page` knowledge document with `knowledge_write` (title,
intent, the five answers, delivery and returns) so support and email quote the same facts.
