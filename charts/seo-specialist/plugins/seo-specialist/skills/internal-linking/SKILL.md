---
name: internal-linking
description: Writes the internal linking plan of a site from a crawl export of links (source, target, anchor) and the keyword map - topic hubs and their spokes, orphan and deep pages, money pages with too few links in, anchors that say what the target is about - and gives the list of links to add, change or remove, page by page. Use for "internal linking", "internal links", "orphan pages", "topic clusters", "pillar page", "site structure", "navigation for SEO", "anchor text". Not for links from other sites (the lead decides on outreach) nor for a full technical audit (skill technical-audit).
---

# The internal linking plan

Internal links tell readers and engines which pages matter and what each one is about. A small site can move a page
up by linking to it well, with no new content.

## Inputs to ask for

- The crawl export of internal links: source address, target address, anchor text, link position if available
  (content, navigation, footer), follow or not.
- The crawl export of pages: address, depth, inlinks, status, indexability.
- The keyword map (skill `keyword-map`): clusters and their owner page, and the money pages from the block
  `seo-setup`.
- The search console export by page: impressions and position, to find pages close to the first page of results.

## Steps

1. **Hubs.** For each main topic of the keyword map, a hub page (a category, a service page or a guide) that links to
   every page of the topic, and is linked from each of them. One hub per topic; the owner page of the broadest
   cluster is usually the hub.
2. **Find the weak pages.** Orphans (no internal link in), pages deeper than 3 clicks, money pages with fewer links in
   than average for their template, pages in position 4 to 20 with impressions: they gain most.
3. **Find the waste.** Links to redirects and 404s; links to pages set to `noindex`; hundreds of identical footer or
   tag links that dilute everything; several links from one page to the same target with different anchors.
4. **Anchors.** Each link in the body uses words that describe the target (the cluster's main query or a natural
   variant), varied across sources; never "click here", never the same exact anchor from every page.
5. **Plan the links.** For each page that needs links in: 3 to 5 source pages on the same topic, the sentence where
   the link fits, and the anchor. Links in the body of the text carry more meaning than links in menus.
6. **Navigation.** Propose changes to the menu, breadcrumbs and related-content blocks only when a template change
   solves many pages at once; say who must change the template.
7. **Order.** Money pages and pages in position 4 to 20 first; 20 to 40 links a month is a pace a small team can
   keep and check.

## Template

```markdown
# Internal linking plan  (YYYY-MM-DD; crawl of YYYY-MM-DD)
**State.** Orphans N; pages deeper than 3 clicks N; links to redirects or 404s N; money pages under target N.
## Hubs and spokes
| Topic | Hub page | Spokes (n) | Missing links hub to spoke | Missing links spoke to hub |
|---|---|---|---|---|
## Links to add this month
| # | From (source page) | Sentence or block | Anchor | To (target page) | Why |
|---|---|---|---|---|---|
## Links to fix or remove (from, to, problem, fix)
## Template changes proposed (menu, breadcrumbs, related blocks), and who changes them
```

## Quality checks

- Every link added is useful to a reader at that point of the text.
- Every orphan gets at least two links in, or a decision: merge, redirect or `noindex`.
- No link points to a redirect or a page outside the index.
- The plan can be done in the CMS by a person who does not know SEO: page, sentence, anchor, target.

## Mistakes to avoid

- Linking every page to every page: links lose their meaning.
- Exact-match anchors repeated across the site: they read as forced.
- Fixing depth by stuffing the footer: hubs and in-text links fix it.

## Where it goes

`linking/plan-YYYY-MM-DD.md` in the workspace; the state and the month's list go into the knowledge document
`seo-audit` with the technical audit.
