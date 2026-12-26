---
name: technical-audit
description: Runs the technical SEO audit of a site from a crawl export, the indexing report of the search console, the robots file and the sitemap as text - crawlability, indexability, status codes and redirects, canonicals, duplicates, titles and descriptions at scale, depth and orphans, hreflang, structured data errors, page experience from field data - and ranks the fixes by impact and effort with the first three for this month. Use for "technical SEO audit", "site audit", "crawl report", "indexing problems", "pages not indexed", "404s", "redirect chains", "migration check", "duplicate content". Not for one page in depth (skill page-audit) nor for the links plan itself (skill internal-linking).
---

# Technical audit from a crawl export

The question is simple: can the engine reach, read and index the pages that matter, and does it spend its time on
them rather than on pages that do not? Everything else is detail.

## Inputs to ask for

- A crawl export of the whole site (CSV): address, status code, indexability and its reason, title and its length,
  meta description, H1, canonical, meta robots, crawl depth, inlinks, outlinks, word count, response time, content
  type. Name the crawler and its settings (JavaScript rendering on or off, user agent).
- The search console indexing report export (pages indexed and not indexed, with the reason) and the list of
  sitemaps with their counts.
- The robots file and the sitemap(s) as text.
- The field data report for page experience (Core Web Vitals) if available.
- `changes.md`: recent migrations, redesigns, new templates.

## Steps

1. **Inventory.** Count pages by status (2xx, 3xx, 4xx, 5xx), by indexability, by template (product, category,
   article, tag, search, parameter). Compare with the sitemap and with the indexing report: three numbers that should
   agree (pages that should be indexed, pages in the sitemap, pages indexed).
2. **Crawl access.** Robots rules that block pages or resources that matter (CSS, scripts, images); sitemaps declared;
   pages that need JavaScript to show their main text or links (compare rendered and raw crawl when both exist).
3. **Status and redirects.** 4xx pages that receive internal links or have backlinks; redirect chains (more than one
   hop) and loops; temporary redirects used for permanent moves; internal links pointing to redirects.
4. **Indexability.** `noindex` on pages that should rank; indexable thin or empty pages (tags, internal search,
   filters, parameters) that should not; the main reasons of the indexing report ("crawled, not indexed", "discovered,
   not indexed", "duplicate without user-selected canonical") with counts and examples.
5. **Canonicals and duplicates.** Canonicals pointing to redirects, 404s or non-indexable pages; self canonicals
   missing on key templates; versions of the same page (http and https, with and without www or trailing slash,
   parameters) that resolve to more than one URL; duplicate titles and H1s at scale.
6. **Architecture.** Depth: key pages more than 3 clicks from the home page; orphans (in the sitemap or the search
   console but with no internal link); pages with one inlink. Hand the fix to the skill `internal-linking`.
7. **On-page at scale.** Missing, duplicate, too long or too short titles and descriptions; missing H1 or several;
   images without alt text, counted by template, because a template fix repairs hundreds of pages.
8. **International.** Hreflang: return links, self references, valid language and country codes, hreflang pointing to
   canonical, indexable pages.
9. **Structured data.** Errors and warnings by type from the search console reports or the crawler.
10. **Page experience.** From field data only: share of URLs good, needing improvement and poor for LCP (good under
    2.5 s), INP (good under 200 ms) and CLS (good under 0.1), by template. HTTPS everywhere, mixed content.
11. **Rank.** Each finding: pages affected (count and share), the value of those pages (money pages first), impact,
    effort, who fixes (content in the CMS, a template change, a server or hosting setting). Pick three for the month.

## Template

```markdown
# Technical audit  (YYYY-MM-DD; crawl of YYYY-MM-DD by <crawler>, <settings>; indexing report of YYYY-MM-DD)
**Verdict.** <one line>. Pages crawled N; indexable N; in sitemap N; indexed N (search console).
## This month: the three fixes
1. <fix>: <pages affected>, <why it matters>, <who>, <how to check it is done>
## All findings
| # | Area | Finding | Pages (n, %) | Examples (3 addresses) | Impact | Effort | Who | Fix |
|---|---|---|---|---|---|---|---|---|
## Redirects to add or correct (from, to, type)
## Robots and sitemap changes proposed (exact lines)
## Not checked, and the export that would settle it
```

## Rules and thresholds

- A crawl export without its settings is read with care: a crawler that does not render JavaScript misses what the
  engine may see, and the reverse.
- Before and after a migration: a full redirect map (each old address to its closest new page, permanent), checked
  against the old crawl; no chain; the old sitemap kept until the new pages are indexed.
- A drop in indexed pages after a change is checked against `changes.md` before anything else.
- Robots rules stop crawling, not indexing: a page to keep out of the index needs `noindex` and must stay crawlable.

## Mistakes to avoid

- Reporting every warning of the crawler: findings are counted, grouped by template and ranked.
- Treating "crawled, not indexed" as a technical bug when the page is thin or duplicate: the fix is the content.
- Changing robots rules to fix duplicates: canonicals, redirects or `noindex` fix duplicates.
- Asking a developer for twenty fixes at once: three per month, each with its check.

## Where it goes

`audits/site-YYYY-MM-DD.md` in the workspace, then the knowledge document `seo-audit` (the verdict, the three fixes
of the month, the counts by area).
