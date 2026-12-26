---
name: search-keywords
description: Builds the keyword groups of a paid search campaign with match types, the negative keyword lists at account and campaign level, and the regular mining of the search terms report to add negatives and new keywords. Use for "keywords for our ads", "negative keywords", "search terms report", "wasted spend on search", "match types", "irrelevant searches", "broad match". Not for organic search and content (role seo) or the account's structure (skill ad-account-plan).
---

# Search keywords and negative lists

In paid search the money is lost in the searches nobody chose. The keyword list says what to show for; the negative
list and the search terms review say what not to pay for.

## Inputs to ask for

- The offer, the products or services, the places served, what the company does not sell (block `offer`).
- The current keyword export: keyword, match type, ad group, status, impressions, clicks, cost, conversions.
- The search terms report of the last 30 to 90 days: search term, matched keyword, impressions, clicks, cost,
  conversions, conversion value.
- The organic search terms the role `seo` already holds, if the space has it (to reuse research, not to duplicate
  its work).
- Brand terms, competitor brands, trademarks and words the company may not use (block `ads-scope`).

## Match types, as platforms describe them (confirm the current definitions)

- **Exact**: searches with the same meaning as the keyword. Tight control, less volume.
- **Phrase**: searches that include the keyword's meaning. Middle ground.
- **Broad**: searches related to the keyword, read with other signals. Most volume and most waste; usually reserved
  for campaigns with automated bidding on a real conversion and enough data, and always with a strong negative list.

## Steps

1. **Group by intent**, not by spelling: one ad group per need, with keywords a single ad and a single page can
   answer. Intent levels: buying ("price", "near me", "buy", "quote"), comparing ("best", "vs", "review"),
   learning ("how to", "what is"). A small budget starts with buying intent.
2. **Choose match types** per group: exact and phrase for the core; broad only on the conditions above.
3. **Build the negative lists before launch**:
   - Account level, shared list: jobs and careers, free, training and courses (unless sold), second hand, do it
     yourself, the products the company does not sell, places it does not serve.
   - Campaign level: brand terms negative in non-brand campaigns, so brand searches stay in the brand campaign.
   - Use the narrowest match that blocks the waste: a broad negative on one word can block good searches.
4. **Mine the search terms report** every week at first, then monthly:
   - Sort by cost. For each term with spend and no conversion: is it the wrong intent (negative), the right intent
     with a poor page (page issue), or too early to judge (keep)?
   - "Too early" has a threshold: a term that has spent more than the target cost per acquisition with no conversion
     is a candidate negative; under that, wait, unless the intent is plainly wrong.
   - Terms that converted and are not keywords: add as exact or phrase in the right group.
5. **Report the waste**: share of spend on terms now negated, over the period.

## Template

```markdown
# Keywords: <campaign>  (YYYY-MM-DD, search terms of <period>)

## Keyword groups
| Ad group | Intent | Keywords (match) | Landing page |
|---|---|---|---|
| plumber-emergency | buying | [emergency plumber], "plumber open now" | /emergency |

## Negative lists
| List | Level | Term | Match | Reason |
|---|---|---|---|---|
| shared-exclusions | account | jobs | broad | careers searches |

## Search terms review
| Search term | Cost | Clicks | Conv. | Decision | Reason |
|---|---|---|---|---|---|
Spend on terms negated this period: <amount> = <x %> of the campaign's spend.

## Changes to apply
| # | Where | Add or remove | Term | Match | Reason |
|---|---|---|---|---|---|
```

## Quality checks

- Every added negative has been checked against the converting terms: it blocks none of them.
- Brand and non-brand do not overlap.
- Each ad group maps to one page and one message.

## Limits

- The search terms report on most platforms hides part of the terms (low volume or privacy thresholds): say what
  share of spend the report covers.
- Search volumes from a planning tool are estimates with wide ranges; they are marked as such.

## Where it goes

`keywords/<campaign>.md`, the change list in `changes.md`; the waste figure feeds the weekly review.
