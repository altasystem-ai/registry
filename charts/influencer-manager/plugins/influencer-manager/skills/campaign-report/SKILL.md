---
name: campaign-report
description: Writes the report of a creator or affiliate campaign from the tracker, the costs and the exported figures: results against the goal, cost per thousand views, per interaction, per click and per sale, by creator and by tier, the limits of attribution, what to keep, stop and try, and the creators to work with again. Use for "influencer campaign results", "creator report", "ROI of influencers", "cost per sale of creators", "which creators worked", "affiliate results". Not for the live tracking (skill campaign-tracker).
---

# Campaign report: cost per result and lessons

The report answers one question: for the goal set, which creators and formats were worth what they cost, and what
changes for the next wave.

## Inputs to ask for

- The strategy's goal and measure, the decision rule written before the wave.
- The tracker; every cost: fees, product cost (not retail price), shipping, usage rights, boosting, commissions,
  agency fees, tools; time spent when known.
- Figures by creator and post: screenshots of statistics at day 7 and 30 (reach, views, interactions, clicks),
  sales and new customers on each code and link (shop or affiliate exports), the brand's own sales over the period
  and the same period before.

## Steps

1. **Total cost per creator**, every line above; a gifted product counts at its cost to the company.
2. **Results per creator** from the sources, each figure tagged: platform screenshot, shop export, creator's
   statement.
3. **Cost per result**, only for the measures the goal needs:
   - cost per thousand views = cost / views x 1000;
   - cost per interaction = cost / (likes + comments + shares + saves);
   - cost per click = cost / link clicks;
   - cost per sale = cost / sales on code and link; cost per new customer when the export tells them apart;
   - return on spend = revenue on code and link / cost, and the margin left once the margin of `offer` is applied;
   - cost per approved asset for content campaigns.
4. **Compare** by creator, by tier, by format and by model (gifted, paid, affiliate). Show the median, not only the
   best.
5. **Attribution limits**, written plainly: codes and links miss people who buy later, elsewhere or without the code;
   codes leak to coupon sites; views from outside the target countries count for little. When the brand's own sales
   rose in the period, show it beside the attributed sales without claiming it all. No "earned media value" presented
   as revenue.
6. **Apply the decision rule**: keep (work again, maybe more), adjust (other format or offer), stop; with the reason.
7. **Lessons**: three at most, each with the evidence and the change it brings to the strategy or the brief.

## Template

```markdown
# Campaign report: <name>, YYYY-MM-DD

Goal: ... | Result: ... against target ... | Total cost: ... | Cost per <main result>: ...
Verdict in one line: ...

## By creator
| Creator | Tier | Model | Cost | Views | Interactions | Clicks | Sales | New customers | Cost per main result | Source | Keep / adjust / stop |
|---|---|---|---|---|---|---|---|---|---|---|---|

## By tier, format and model
## What the figures do not show (attribution limits)
## Lessons (three at most) and changes for the next wave
## Creators to work with again, and with what offer
## For the owner to decide
```

## Quality checks

- [ ] Every cost included; product counted at cost; nothing left out to flatter the result.
- [ ] Every figure tagged with its source; a creator's statement is not a platform figure.
- [ ] Cost per result computed only where the result was measured; "not measured" otherwise.
- [ ] A campaign that missed its goal says so in the first line.

## Where it goes

`reports/YYYY-MM-<campaign>.md`, the creator logs (one line of history each), and the knowledge document
`creator-report`. Spending figures may be shared with the role `finance` through a thread.
