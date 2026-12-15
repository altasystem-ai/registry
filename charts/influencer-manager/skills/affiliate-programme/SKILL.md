---
name: affiliate-programme
description: Designs the affiliate programme for creators and content publishers: who may join, the commission grid computed from the margin, the attribution rule and its window, returns and the lock period, payment threshold and dates, codes and links, what affiliates must and must not do (disclosure, brand keywords in search ads, coupon sites, self-purchase), tiers, and the terms in plain words. Use for "affiliate programme", "affiliate commission", "creator codes", "commission grid", "affiliate terms", "how much commission". Not for reseller or business referral programmes (role partnerships).
---

# Affiliate terms and commission grid

An affiliate earns only on sales, so the programme must pay enough to motivate, little enough to keep a margin, and
be simple enough to explain in five lines.

## Inputs to ask for

- Products, prices, average order value, gross margin, shipping and payment costs, return rate (block `offer`, role
  `finance`). Without margins, the grid is a draft marked "to confirm".
- The most that may be paid per sale (`creator-setup`), the tracking used (codes, links, an affiliate platform, the
  shop's own tool) and its attribution options.
- The affiliates aimed at: creators already working with the brand, content sites, newsletters, customers.

## Steps

1. **The ceiling per order**: margin left after costs = average order value x gross margin - shipping and payment
   costs. Commission ceiling = that margin - the profit the company wants to keep per order. When repeat purchase is
   known, a higher commission on the first order only can be justified by the second; show the computation and its
   source.
2. **The model**: a percentage of the order net of taxes, shipping, discounts and returns (simplest), a fixed amount
   per sale (when prices vary little), a higher rate on new customers only (when the tracking can tell them apart).
3. **Tiers** (optional, at most three): a base rate, a higher rate above a monthly sales volume, an extra for
   affiliates who also make content for the brand. Every tier has a measurable threshold.
4. **Attribution**: the rule (usually the last click or the code entered at checkout), the window of the link
   (often 7 to 30 days), what happens when a code and a link compete, and that one order pays one commission.
5. **Returns and lock**: commissions are confirmed after the return period plus a margin, then paid; cancelled and
   returned orders pay nothing.
6. **Payment**: a minimum balance, a monthly date, the documents required (invoice or the country's equivalent), in
   which currency. How payment is made is the role `finance`'s decision.
7. **Codes**: one personal code per affiliate, the discount it gives the customer counted in the cost; a code found
   on coupon sites without permission is replaced.
8. **Rules**: disclosure on every post and link page as in skill `creator-brief`; no bidding on the brand's name in
   search ads; no posting codes on coupon sites unless allowed; no self-purchase or purchases by relatives counted;
   no spam, no misleading claims, no fake reviews; the brand may refuse an affiliate and end the programme with notice.
9. **The five-line version**: what an affiliate earns, on what, when paid, what is required, what is forbidden.

## Template

```markdown
# Affiliate programme, version <n>, YYYY-MM-DD (draft until accepted by the owner)

## In five lines
## Ceiling per order
| Product or basket | Avg order | Gross margin | Costs | Margin left | Profit kept | Ceiling |
|---|---|---|---|---|---|---|
## Commission grid
| Tier | Condition | Rate or amount | Paid on |
|---|---|---|---|
## Attribution, window, returns and lock
## Payment
## Codes
## What affiliates must do and must not do
## Points for the lawyer and for finance
```

## Quality checks

- [ ] The grid stays under the ceiling on every product, discounts of codes included.
- [ ] Every rate traces to a margin from `offer` or `finance`, or is marked "to confirm".
- [ ] Attribution and returns are written so that two people would compute the same commission.
- [ ] Disclosure is a condition of the programme, not a suggestion.

## Where it goes

`affiliate/programme.md`, and the knowledge document `affiliate-programme` once the owner accepts a version. Terms
that bind the company go to the role `legal` through a thread.
