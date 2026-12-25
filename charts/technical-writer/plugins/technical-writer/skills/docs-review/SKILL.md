---
name: docs-review
description: Reviews existing documentation for accuracy against the given source, untested steps, findability and coverage of the top support questions, and reads the documentation numbers (searches with no result, pages by tickets avoided, freshness dates) into a short report with the fixes in order. Use for "review our docs", "is this page still right", "docs audit", "which pages are stale", "why do customers still ask", "docs metrics", "monthly docs report". Not for a plan from scratch (skill docs-plan) nor for style only (skill style-guide).
---

# Documentation review and numbers

## When to use

After a version ships, each month for the numbers, or when support says the docs are wrong.

## Inputs to ask for

The pages to review, the source of truth for each (spec, API description, release notes, the CTO's notes, the
project's state), the support questions of the period with their counts (from the support role), and the exports
the company has: site search terms, page views, feedback votes, last-updated dates.

## Review checklist, per page

1. **Accuracy.** Every name, value, default, step and output checked against the source and its version. Each
   mismatch: line, page says, source says, fix.
2. **Tested or not.** Steps you could not verify are listed as "untested", with who should run them. Never "works".
3. **Kind.** One kind per page (tutorial, how-to, reference, explanation); mixed pages flagged for a split.
4. **Findability.** The title holds the words readers search for (check the search terms and the tickets' words);
   the page is linked from its section and from at least one related page.
5. **Freshness.** The version described and the last-updated date; a page more than one major version or 12 months
   behind is stale.
6. **Style.** The three most frequent breaks of `style.md`.

## Support coverage

Take the top 10 support questions of the period. For each: the page that answers it, or "none". A question with a
page that still comes back means the page is hard to find or unclear: say which.

## The numbers

| Number | How | Watch when |
|---|---|---|
| Searches with no result | no-result searches / all searches | above 10%, or a term in the top 20 |
| Search exits | searches followed by leaving the docs | rising month on month |
| Pages by tickets avoided | page views of help pages linked from tickets, or tickets closed with a docs link | a top page with falling views |
| Helpfulness | yes / (yes + no) on page votes, pages with 20 votes or more | under 70% |
| Freshness | share of pages updated in the last 12 months or since the last major version | under 80% |
| Coverage | top 10 support questions with a page | under 8 of 10 |

Report a number only with its source and period; a missing export is written "not available" and asked for.

## Template

```markdown
# Docs review: <product> <version>   (<period>, sources)

## The three fixes that matter most
## Accuracy findings
| Page | Line | Page says | Source says | Fix |
## Untested steps
## Support coverage (top 10)
| Question | Count | Page | Verdict |
## Numbers
| Number | This period | Previous | Note |
## Stale pages
```

## Where it goes

`reviews/YYYY-MM-DD-<product>.md`, then a `docs-report` document with `knowledge_write`. Update the plan's inventory
statuses. Factual questions go to the CTO in a thread; missing exports go to the lead.
