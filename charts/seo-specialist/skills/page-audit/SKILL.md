---
name: page-audit
description: Audits one page given as an HTML export or saved text against the query it should rank for - intent match, title, meta description, headings, the answer in the first screen, content gaps, internal links, images and alt text, canonical, robots and hreflang tags, structured data - and gives the fixes ranked with the exact new text. Use for "audit this page", "why does this page not rank", "on-page SEO", "check the title and description", "optimise this page", "page review". Not for a whole site from a crawl (skill technical-audit) nor for rewriting the page copy (the role copy).
---

# On-page audit of one page

## Inputs to ask for

- The page as an HTML export (the source, not a screenshot) and its address. Text only is accepted, but then the tags
  in the head (title, description, canonical, robots, hreflang, structured data) cannot be checked: say so.
- The query or cluster it should own (skill `keyword-map`); without it, ask before auditing.
- Its search console figures by query for the last 3 months: clicks, impressions, CTR, position.
- The result page of the main query saved as text with its date, when available.

## Checks, in this order

1. **Intent.** Does the page type match what the result page shows for the query (guide, category, product,
   service, local)? A mismatch outweighs every other finding.
2. **Title tag.** One per page; the main query or its closest wording near the start; specific, not repeated on
   other pages; about 50 to 60 characters (a display rule of thumb). Flag missing, duplicate, truncated or stuffed.
3. **Meta description.** One per page, about 140 to 160 characters, the promise and the action; it does not rank the
   page but it earns the click. Search engines may rewrite it.
4. **H1 and headings.** One H1 that says what the page is; H2 and H3 in a logical order that a reader could use as a
   table of contents; questions customers ask, in their words.
5. **First screen.** The page answers the query in the first lines; for a question, a direct answer of 40 to 60
   words that stands alone.
6. **Content.** Subtopics the query needs that are missing (compared with the ranking pages and the keyword map);
   facts without source; out of date dates, prices or names; signs of first-hand experience (photos, cases, author
   with a role).
7. **Internal links.** Links out to related pages with descriptive anchors; how many pages link in (from the crawl
   export if any). A money page with fewer than 3 links in is a finding.
8. **Images.** Alt text that describes the image (empty alt for pure decoration), file names in words, sizes stated.
9. **Head tags.** Canonical pointing to the page itself or to the right version; no `noindex` by mistake; hreflang
   pairs that point to each other, with a self reference, for each language; Open Graph title and image for sharing.
10. **Structured data.** Present, of a type that fits what the page shows, consistent with the visible text, no
    required property missing. To be checked by a person with the engine's testing tool.
11. **URL.** Short, words, hyphens, no parameters for the main version.
12. **Figures.** A page in position 4 to 20 with impressions and low CTR asks first for a better title and
    description; a page with no impressions asks first for intent, indexing and links.

## Ranking the fixes

Each finding gets impact (high: blocks indexing or misses the intent; medium: weakens relevance or clicks; low:
polish) and effort (low: text in the CMS; medium: a new section; high: a template or developer change). Order: high
impact and low effort first.

## Template

```markdown
# Page audit: <address>  (YYYY-MM-DD; source: <file>; query: <main query>)
**Verdict.** <one line: the main reason it under-performs and the first fix>.
| # | Check | Finding (evidence: line or figure) | Impact | Effort | Fix |
|---|---|---|---|---|---|
## Proposed title, description and H1 (two options each, with character counts)
## Outline changes (headings to add, merge, move)
## Links to add (from which page, anchor)
## Structured data to add or correct (as code for whoever edits the site)
## Not checked, and why (for example: speed needs field data)
```

## Mistakes to avoid

- Judging speed or Core Web Vitals from HTML: ask for the field data report.
- Proposing a title that promises what the page does not deliver.
- Twenty low findings above one high one: order by impact.
- Rewriting the whole page: give the fixes and the new metadata; the copy is the role `copy`'s work.

## Where it goes

`audits/pages/YYYY-MM-DD-<page>.md` in the workspace, then the knowledge document `seo-audit` (the verdict and the
ranked fixes).
