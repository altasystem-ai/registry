---
name: keyword-map
description: Builds and keeps the keyword and intent map of the site from keyword exports (search console queries, a keyword tool, site search, customer words) - clusters of queries that share one intent, the intent of each, the page that owns each cluster, the gaps (no page) and the conflicts (several pages for one cluster). Use for "keyword research", "which keywords should we target", "keyword map", "what do people search for", "two pages compete", "cannibalisation", "content plan for search". Not for the brief of one page (skill content-brief) nor for a market study (the role research).
---

# Keyword and intent map

The map answers three questions: what do customers type, what do they want when they type it, and which page of
the site gives it to them. Everything else (briefs, audits, links, reports) reads from it.

## Inputs to ask for

- Search console performance export, by query and by page, last 3 to 16 months: query, page, clicks, impressions,
  CTR, average position. The queries already bringing impressions are the most reliable list there is.
- A keyword tool export if the company has one: keyword, estimated volume, difficulty, current result features.
  Say which tool: volumes differ between tools.
- The site search export (what visitors type in the site's own search box), support and sales notes, reviews: the
  customers' own words.
- The list of the site's pages (a crawl export or the sitemap as text) with their title and H1.
- The offer, the audience and the places served (blocks `offer`, `audience`, `seo-setup`).

## Steps

1. **Seed.** List the offer's products, services, problems solved, uses, places served, and the words customers use
   for them (not the company's internal names). 20 to 50 seeds.
2. **Collect.** Merge the exports into one table: query, source, volume (with its source) or impressions, current
   page, current position. Remove duplicates and queries with no link to the offer.
3. **Classify the intent** of each query:
   - *informational*: to learn or solve ("how to", "why", "what is");
   - *commercial investigation*: to compare before buying ("best", "vs", "review", "price of");
   - *transactional*: to buy or book now ("buy", "quote", "near me", a product name with a size);
   - *navigational*: to reach a brand or a page (the company's name, a rival's name);
   - *local*: a place or "near me", which calls for a local result and the business profile.
   When unsure, the result page decides: ask the lead for the first page of results saved as text, and read what
   kind of pages rank (guides, category pages, product pages, maps, videos).
4. **Cluster.** Group the queries a single page can satisfy: same intent and, as a test, the same pages ranking for
   both (when result pages are available, 3 or more shared results out of 10 is a common threshold; without them,
   same intent and same subject). One cluster gets a main query (the clearest wording with the most demand) and its
   variants.
5. **Assign a page.** For each cluster: the existing page that owns it, or "page to create", with the page type the
   intent calls for (guide, category, product, service, location, comparison, tool). Never a cluster without intent
   match: a transactional cluster on a blog post is a conflict.
6. **Find conflicts.** Several pages of the site getting impressions for the same cluster with alternating positions
   in the export is cannibalisation. Propose one owner, and for the others: merge and redirect, refocus on another
   cluster, or link to the owner.
7. **Prioritise.** Score each cluster 1 to 3 on business value (how close to a sale, from the offer), demand (volume
   or impressions) and ease (current position 4 to 20 is the quickest gain; a new page against strong rivals is the
   slowest). Rank by the product of the three.
8. **Write the next steps:** the clusters to work this quarter, each with its action (brief, rewrite, merge, link).

## Template

```markdown
# Keyword and intent map  (updated YYYY-MM-DD; sources: <files and dates>)

| Cluster | Main query | Variants | Intent | Demand (source) | Owner page | Position now | Value | Ease | Action |
|---|---|---|---|---|---|---|---|---|---|
| <name> | <query> | <3 to 10> | transactional | 1,300 impr./month [GSC 2026-11] | /services/x | 8.4 | 3 | 3 | rewrite title and H1 |

## Gaps: clusters with no page
## Conflicts: clusters with several pages, and the owner proposed
## This quarter: the clusters to work, in order
## Still unknown: what an export would settle
```

## Quality checks

- Every cluster has exactly one owner page, or "to create".
- Every demand figure names its source and date; tool volumes are rounded estimates, never facts.
- The map includes the queries the company already gets, not only the ones it wishes for.
- Branded queries (the company's name) are kept apart: they measure reputation, not search work.

## Mistakes to avoid

- One page per keyword variant: plurals, word order and synonyms with the same intent belong to one page.
- Chasing high volume far from the offer: a query that brings no buyer is not a priority.
- Guessing intent from the words alone when the result page says otherwise.
- Treating a keyword tool's difficulty score as a fact: it is that tool's opinion.

## Where it goes

`keywords/map.md` in the workspace, then the knowledge document `keyword-map` (the clusters, owners, conflicts and
the quarter's list, not the raw export), superseding the previous one.
