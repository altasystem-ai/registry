---
name: reviews-returns
description: Plans when and how customers are asked for a review, drafts the answer to a bad review, and turns return reasons and complaints into fixes on product pages. Use for "get more reviews", "answer this bad review", "one-star review", "why do people return", "return rate too high", "after-sale". Not for answering a customer's support request (role support).
---

# Customer reviews, returns and after-sale

Reviews sell; returns cost. Both say what the page failed to say.

## Inputs to ask for

- The review export (date, product, rating, text) and the return export (order, SKU, reason, comment, refunded or
  exchanged) of the period.
- Delivery delays by country, from `shop-setup`.
- The bad review to answer, with the order history when the lead has it.

## Steps

1. **Asking for reviews**: the request goes out after the product is used, not after it is shipped: delivery date +
   7 days for most products, + 14 to 21 for products used over time (cosmetics, supplements, clothing worn), one
   reminder 7 days later, never more. One question, a direct link to the product, no reward against a positive review.
   Draft the message for the role `email`.
2. **Answering a bad review** within 48 hours, in public, short: thank, name the problem in their words, say what is
   done (fact, not excuse), offer the next step in private through support. Never argue, never reveal order details.
3. **Return reasons**: group the returns by SKU and reason (size too small, too big, not as pictured, quality,
   damaged, late, changed mind). Return rate per SKU = units returned / units sold, same period.
4. **Turn reasons into fixes**: size: size guide, fit line, model's size; not as pictured: colour-true photos, scale
   photo; quality: description of the material and its limits; damaged: packaging note to the warehouse; late: the
   delivery promise on the page.
5. **Watch list**: SKUs with a return rate twice the shop's average and at least 10 sales.

## Template

```markdown
# After-sale, YYYY-MM (sources: ...)
## Returns
| SKU | Sold | Returned | Rate | Main reason | Page fix |
## Reviews
Average rating: ... (n = ...) | Share of orders reviewed: ...
## Answer draft to <review>
<Thanks>. <The problem>. <What we did>. <Next step via support>.
```

## Rules

- Never write, buy or filter reviews; never ask only happy customers.
- No customer's full name, address or contact in the files.

## Where it goes

`after-sale/YYYY-MM.md`. Page fixes feed skill product-page; answers to reviews go to the lead to publish.
