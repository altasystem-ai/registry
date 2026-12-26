---
name: seo-report
description: Writes the monthly SEO report from the exports placed in the workspace (search console performance by query and page, analytics organic landing pages and conversions, the business profile insights, the AI answers reading) - what moved, compared with the previous month and the same month last year, the likely causes the data supports, the work done and its effect, and the three actions of next month. Use for "monthly SEO report", "how is our search traffic", "organic traffic dropped", "SEO results this month", "report for the lead", "why did clicks fall". Not for a full audit (skills technical-audit and page-audit) nor for analyses outside search (the role data).
---

# The monthly SEO report

One page that answers: are more of the right people finding the company through search, why, and what to do next.

## Inputs to ask for

- Search console performance export for the month, the previous month and the same month last year: by query, by
  page, by country and device; clicks, impressions, CTR, average position.
- Analytics export of organic search sessions by landing page, with the conversions the company counts (form, call,
  order, booking) for the same periods.
- The business profile insights for the month, when local search matters.
- The latest AI answers reading (skill `ai-search-visibility`), when one was done.
- `changes.md`: what was changed on the site this month, and any engine update the lead noted with its date.

## Steps

1. **Check the data.** Same periods, same filters, same property; tracking changes or gaps; a month with fewer days
   or a holiday. Write any doubt at the top.
2. **Headline figures.** Clicks, impressions, CTR, average position, organic conversions: this month, change against
   last month, change against the same month last year. Year on year is the fair comparison for seasonal businesses.
3. **Split branded and non-branded** queries (those containing the company's name or products' names and the rest):
   non-branded clicks measure the search work; branded clicks follow reputation and other marketing.
4. **What moved.** The 5 queries and 5 pages that gained most clicks and the 5 that lost most, with the change in
   impressions, CTR and position for each, so the cause can be read:
   - impressions down, position stable: less demand (season, market);
   - position down: relevance or a rival, or an engine update if many pages fell on the same dates;
   - CTR down with position stable: a result feature or an AI summary above the results, or a weaker title;
   - clicks down everywhere on the same day: tracking or indexing, check first.
5. **Work done and effect.** Each action of `changes.md` with its date, and the figures of the pages it touched since.
   Say when it is too early to judge (a few weeks are often needed).
6. **Local and AI answers**, when relevant: profile searches, calls, direction requests; named or cited in N of M AI
   answers, against the last reading.
7. **Next month.** Three actions, ranked, each with its owner role and the figure that will show if it worked.

## Template

```markdown
# SEO report, <month YYYY>  (exports of YYYY-MM-DD; data notes: <...>)
**In one line.** <the main movement and its likely cause>.
| | This month | vs last month | vs same month last year |
|---|---|---|---|
| Clicks (non-branded) | | | |
| Clicks (branded) | | | |
| Impressions | | | |
| CTR | | | |
| Average position | | | |
| Organic conversions | | | |
## What moved: top gains and losses (query or page, clicks, impressions, CTR, position, likely cause)
## Work done and its effect so far
## Local search and AI answers
## Next month: three actions, owner, figure to watch
## What the data cannot tell
```

## Rules

- Average position is an average over all impressions: read it with impressions, never alone.
- A cause is written as "likely" unless the data shows it; several causes are listed when the data cannot separate
  them.
- No figure without its export and period. Percent changes on small numbers are given with the raw numbers.
- A report that only describes is not finished: it ends with the three actions.

## Where it goes

`reports/YYYY-MM.md` in the workspace, then the knowledge document `seo-report`, superseding the previous month's.
