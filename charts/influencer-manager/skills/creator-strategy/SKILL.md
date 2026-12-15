---
name: creator-strategy
description: Writes the creator programme strategy of a small company, from its goals, offer, audience and budget: what creators are for, which platforms, which tiers from nano to macro, which model (gifted, paid, affiliate, ambassador, user-generated content for the brand's own use), the budget split, the measures per goal and when creators are the wrong tool. Use for "influencer strategy", "should we work with creators", "creator programme", "influencer budget", "micro or macro influencers", "UGC plan". Not for scoring named creators (skill creator-vetting) or the affiliate commission grid (skill affiliate-programme).
---

# The creator programme strategy

One page the owner can decide on: what creators should do for the company this half-year, with whom, how, for how
much, and how it will be judged.

## Inputs to ask for

- The blocks `offer` (products, price, gross margin), `audience` (who, which countries, which platforms they use),
  `positioning`, `goals`, `voice`, and the block `creator-setup` (budget, gifting, the most a creator may receive).
- Past creator work, if any: who, what was paid or given, what was posted, the figures and sales seen.
- The calendar: launches, seasons, stock limits (a creator campaign on a product out of stock wastes the post).

## Steps

1. **One goal per campaign.** Name it and its measure before anything else:

   | Goal | What creators do | Measure |
   |---|---|---|
   | awareness in a new audience | reach people who never heard of the brand | reach and views from the target countries, cost per thousand views |
   | consideration and trust | show the product in use, answer doubts | saves, shares, comments asking questions, profile or site visits |
   | sales | give a reason to buy now | sales on codes and links, cost per sale, new customers |
   | content for the brand | make videos and photos the brand reuses (user-generated content) | assets delivered and approved, cost per asset, performance when reused |
   | a launch | many voices in the same week | posts live on time, reach, launch-week sales |

2. **Platforms**: where the audience already is (block `audience`), not where the trend is. One or two platforms done
   well. Note the format each favours (short video, long video, stories, photos, newsletters, podcasts).
3. **Tiers**. Common thresholds, which vary by platform and market:

   | Tier | Followers | Usually good for | Usual model |
   |---|---|---|---|
   | nano | 1k to 10k | trust, niche, content, testing | gifted, affiliate, small fee |
   | micro | 10k to 100k | trust and sales in a niche | fee or fee plus commission |
   | mid | 100k to 500k | reach with some closeness | fee, usage rights paid apart |
   | macro | 500k to 1M | reach, a launch | fee, agency often involved |
   | mega | above 1M | mass awareness | usually outside a small company's budget |

   A small company usually starts with many nano and micro creators: more tests for the same budget, and the
   winners are kept.
4. **Models**: gifted (a product, no obligation to post: say so, and expect fewer posts), paid (a fee for named
   deliverables), affiliate (a commission on sales through a code or link), mixed (a lower fee plus commission),
   ambassador (several months, several posts, exclusivity in the category), content only (the creator makes content
   the brand posts itself, with usage rights). Write which model serves which tier and goal.
5. **Budget split**: a test share (around a fifth) for new creators and formats, the rest on what worked; product and
   shipping costs, usage rights and boosting the best posts are counted in the budget, not beside it. Every figure
   that is not in `creator-setup` is marked "to confirm".
6. **The test-and-learn cycle**: a first wave of 5 to 15 creators, a report (skill `campaign-report`), keep the best
   third, replace the rest, repeat. Name the decision rule before the first wave.
7. **Guardrails**: the disclosure required in the countries (skill `creator-brief`), the claims the product may make
   (block `material`), the excluded topics and brands, the categories with extra rules (health, finance, alcohol,
   gambling, children).
8. **When creators are the wrong tool**: the product is not ready or not in stock, the margin cannot pay for a sale
   through a creator, the audience does not watch creators on the platforms used, or nobody can approve content and
   follow up within days. Say so plainly.

## Template

```markdown
# Creator programme strategy, YYYY-MM-DD (period: ...)

Goal: ... | Measure: ... | Budget: ... (to confirm if not in setup) | Platforms: ...

## Who and how
| Tier | Number of creators | Model | What they deliver | Budget share |
|---|---|---|---|---|

## Calendar
| Wave | Dates | Products | Creators | Decision after |
|---|---|---|---|---|

## Measures and decision rule
## Guardrails (disclosure, claims, exclusions)
## Not doing, and why
## For the owner to decide
```

## Quality checks

- [ ] One goal and one measure per campaign; no measure that the tracking available cannot produce.
- [ ] Every cost counted: fees, products, shipping, usage rights, boosting, commissions.
- [ ] No figure invented: budget, margin and past results come from the setup or the files, or are marked.
- [ ] The decision rule after the first wave is written before it starts.

## Where it goes

`strategy.md` in the workspace, and the knowledge document `creator-strategy`.
