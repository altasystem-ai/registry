---
name: conversion-review
description: Reviews the conversion funnel from the traffic export (visits, product views, add to cart, checkout started, paid), gives the rate at each step with its denominator, finds the largest drop, lists the usual causes at that step and the tests to run, with the checkout checklist. Use for "conversion is low", "why do people not buy", "cart abandonment", "funnel review", "checkout problems". Not for the product page text itself (skill product-page).
---

# The conversion review of the funnel

Find the one step where most buyers are lost, then the cause, then a test. Not a list of thirty ideas.

## Inputs to ask for

- The funnel export for the period and the period before: sessions, sessions with a product view, with add to cart,
  with checkout started, with an order paid. By device (phone, computer) and by traffic source when available.
- At least 4 weeks or 2 000 sessions; less is too noisy, say so.
- Changes made in the period (price, shipping, theme, campaign).

## Steps

1. **Rates with denominators**, each step on the step before:
   product views / sessions, add to cart / product views, checkout / add to cart, paid / checkout, and overall
   paid / sessions. Write "38 % (4 712 of 12 400 sessions)".
2. **Compare** to the previous period and the same period last year. A benchmark range for the shop's sector is used
   only when one is placed in the workspace, with its source and date; never quote a range from memory. Ranges are
   not targets; the shop's own trend matters more.
3. **The largest drop**: the step with the biggest gap to last period (or to the placed benchmark), in lost orders
   (sessions x gap).
4. **Split** that step by device and source: a drop on phone only points at layout; on one source only, at traffic
   quality.
5. **The five usual causes at that step**:
   - Sessions to product views: wrong landing page, slow page, poor search or navigation, traffic that does not
     match, home page with no clear path.
   - Product views to cart: price or value unclear, too few or poor photos, size doubt, delivery cost or delay unknown,
     out of stock variants.
   - Cart to checkout: surprise shipping cost, forced account, no reassurance (returns, delivery), coupon field sending
     people away, slow cart.
   - Checkout to paid: extra costs at the end, payment method missing, form too long or broken on phone, delivery
     date too late, errors at payment.
6. **Tests**: two at most, each with the change, the metric, the duration (until 100 conversions per arm or 2 weeks).

## Checkout checklist

Guest checkout | total cost shown before checkout | under 12 fields | address autocomplete | local payment methods
and a wallet | delivery date shown | returns stated | errors shown inline | works on a small phone | no external
redirect without notice.

## Template

```markdown
# Conversion review, <period> vs <previous> (source: <file>)
| Step | Rate | Of | Previous | Change |
Largest drop: <step>, <n> orders lost a week. Device/source split: ...
Likely causes, in order: 1. ... (evidence)
Tests: 1. <change> / <metric> / <duration>
```

## Where it goes

`conversion/YYYY-MM-DD.md` and the `conversion-review` knowledge document.
