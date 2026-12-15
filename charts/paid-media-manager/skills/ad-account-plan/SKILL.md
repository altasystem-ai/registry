---
name: ad-account-plan
description: Plans the structure of the ad accounts (campaigns, ad groups or ad sets, ads) per platform and the naming plan with its tracking parameters, from the account exports, and lists the changes to reach it. Use for "account structure", "how should we organise our campaigns", "naming convention", "UTM", "campaigns are a mess", "too many campaigns", "new ad account". Not for the content of one campaign (skill ad-campaign-brief) or the keywords inside it (skill search-keywords).
---

# Account structure and naming plan

A structure is good when each budget line matches one business decision and each campaign gets enough conversions to
learn. A name is good when anyone can read the campaign's purpose from an export without opening the account.

## Inputs to ask for

- Per platform, an export of the campaigns, ad groups or ad sets and ads with their names, status, budget, bidding
  strategy, conversion goal, and spend and conversions over the last 90 days.
- The offers, markets and languages, and which ones the owner wants to steer separately (a budget or a target each).
- The conversion events tracked on each platform and which one is the main goal (block `ads-scope`).
- How links are tagged today (tracking parameters), and the analytics tool that reads them.

## Principles

1. **Split only where the decision differs.** A new campaign is justified by a different budget, a different target
   (cost per acquisition or return on spend), a different market or language, or a different conversion goal. Not by
   a different audience idea alone: that is an ad group, an ad set or a creative.
2. **Enough volume to learn.** Automated bidding needs a steady flow of conversions per campaign or ad set. Platforms
   publish their own threshold (often stated around 30 to 50 conversions in a week or a month, depending on the
   platform and the strategy): confirm the current figure from the help page placed in `inbox/`. Below it, merge.
3. **Separate what behaves differently.** Brand search apart from non-brand search (brand inflates results);
   prospecting apart from retargeting; each country with its own budget when margins or prices differ.
4. **Few campaigns per small budget.** Rule of thumb to discuss, not a law: a daily budget per campaign that cannot
   buy at least a few clicks a day at the expected cost per click cannot learn. Divide the monthly budget by the
   campaigns and check.
5. **One main conversion goal per campaign**, the one closest to money that has the volume; secondary events are
   observed, not optimised.

## Steps

1. **Read the current state.** Table per platform: campaign, purpose read from the export, budget, goal, 90-day
   spend, conversions, cost per conversion. Mark campaigns with no conversion in 90 days, duplicates (two campaigns
   competing for the same searches or the same audience), and names that say nothing.
2. **Draw the target structure** as a tree per platform, with the reason for each split and the budget share.
3. **Write the naming plan**: fields in a fixed order, separated by one character, lower case, no spaces, no accents,
   from closed lists.
4. **Write the tracking plan**: the tracking parameters per platform, their values taken from the names, and the
   rule that every final link carries them.
5. **List the changes** to go from the current to the target, in an order that keeps learning: rename first (no
   effect on learning on most platforms, to confirm), then merge or pause, then new campaigns. One line per change.

## Template

```markdown
# Account plan: <company>, <platforms>  (YYYY-MM-DD, exports of YYYY-MM-DD)

**Answer.** <N> campaigns today, <M> in the plan; main reasons: <...>.

## Current state (last 90 days)
| Platform | Campaign | Purpose | Budget/day | Goal | Spend | Conv. | Cost/conv. | Finding |
|---|---|---|---|---|---|---|---|---|

## Target structure
- Search platform
  - `<name>` brand, <market>: <budget share>, goal <...>; reason: <...>
  - `<name>` non-brand <theme>, <market>: ...
- Social platform
  - `<name>` prospecting <offer>: ...
  - `<name>` retargeting: ...

## Naming plan
Campaign: `<platform>_<market>_<funnel>_<offer>_<goal>_<yyyymm>`
Ad group or ad set: `<audience or theme>_<match or placement>`
Ad: `<angle>_<format>_<version>`
| Field | Allowed values |
|---|---|
| platform | srch, soc, vid, shop |
| funnel | brand, prospect, retarget |
| goal | sale, lead, call |

## Tracking parameters
| Parameter | Value |
|---|---|
| source | <platform> |
| medium | paid-search, paid-social |
| campaign | <campaign name> |
| content | <ad name> |

## Changes to apply (for the person who runs the account)
| # | Platform | Where | From | To | Reason | Effect on learning |
|---|---|---|---|---|---|---|
```

## Quality checks

- Every campaign of the plan has a budget, one goal and a reason in one line.
- Every field of the naming plan has a closed list; two people would write the same name.
- The tracking values match the names exactly, so an analytics export can be joined to a platform export.
- The plan states the volume per campaign it expects, computed from the last 90 days.

## Limits

- The plan is a proposal: the person who runs the account applies it. You do not know the account's hidden settings
  (location options, automatic extensions, auto-applied recommendations): list them as questions.
- A platform's recommended structure serves the platform too; read it, weigh it against the company's decisions.

## Where it goes

`account-plan.md`, the change list in `changes.md`, then the knowledge document `ad-account-plan`.
