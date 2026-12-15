---
name: partner-programme
description: Designs the referral, affiliate or reseller programme, its commission or margin grid, the attribution rule and its window, payment terms, what a partner must not do, and tiers with benefits, simple enough to explain in five lines. Use for "partner programme", "referral programme", "affiliate commission", "reseller margin", "partner tiers". Not for one partnership's terms (skill term-sheet).
---

# The partner programme

## Inputs to ask for

- The offer, its price and gross margin, the average deal size, the customer lifetime when known.
- The cost to acquire a customer today through other channels.
- The block `partner-limits`: the most a partner can get. Until known, every rate is marked "to confirm".

## Steps

1. **Choose the model**: referral (the partner introduces, the company sells), affiliate (a link or a code, many
   small partners), reseller (the partner buys and sells, owns the customer). One model per programme. An affiliate
   programme for creators and publishers of content is the work of the role `creators`.
2. **Price the share against the margin.** Rule of thumb: the partner's share stays under half of the gross margin
   and under the current cost to acquire a customer. Common ranges: referral 10 to 20 % of first-year revenue,
   affiliate 10 to 30 % of the first sale or a fixed fee, reseller margin 20 to 40 %.
3. **Attribution**: first registered lead wins; a lead is registered before the deal starts; the window is 60 to 90
   days for a referral, 30 days for an affiliate link; a lead already in the sales pipeline is not a partner lead.
   Agree it with the role `sales`.
4. **Payment**: paid after the customer pays, monthly or quarterly, net 30 days, a minimum payout, a clawback if the
   customer is refunded within 60 days.
5. **Rules**: no bidding on the company's brand in ads, no discounts beyond the grid, no claims the company does not
   make, disclosure of the partnership, no spam, the brand guide respected.
6. **Tiers**, at most three, by results not by promises: e.g. Registered, Silver (3 deals a year), Gold (10 deals
   a year). Each tier adds one benefit: a higher rate, leads passed on, co-marketing funds, a named contact.
7. **Five-line test**: write the programme in five lines. If it does not fit, cut.

## Template

```markdown
# Partner programme v<n>, YYYY-MM-DD (status: proposed | accepted by the owner on YYYY-MM-DD)

## In five lines
1. Who can join: ...
2. What they earn: ...
3. How a lead counts: ...
4. When they are paid: ...
5. What they must not do: ...

## Grid
| Tier | Condition | Rate or margin | Benefits |
|---|---|---|---|

## Check against the margin
Average deal ... | gross margin ... | partner share ... | share / margin ... % (under 50 %) | vs current acquisition cost ...

## Attribution, payment, rules
...
```

## Rules

- A change of rate applies to new deals only, with 30 days' notice to partners.
- Write the accepted version to the knowledge document `partner-programme`; ask for a check by the role `finance`,
  through the lead, when the space has it, and by `legal` for the partner agreement.

## Mistakes to avoid

- Tiers based on signed partners rather than results.
- An attribution rule written after the first dispute.
