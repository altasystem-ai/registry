---
name: content-audit
description: Audits the existing content from an inventory export - scores each piece on numbers and on quality, gives it one decision (keep, improve, merge, remove) with its reason, writes the merge and redirect list for whoever runs the site, and orders the work by value. Use for "content audit", "inventory", "which articles to delete", "old blog posts", "content pruning", "merge pages", "audit de contenu". Not for a technical search audit or a single page audit (the role seo).
---

# The content audit: keep, improve, merge, remove

## Inputs to ask for

- The inventory export, one line per piece: address, title, type, language, date published and last updated, author.
  Exported from the site's tool or a crawler by whoever has access.
- The figures for the last 12 months on the same lines when available: visits, entrances from search, average time
  or scroll, conversions attributed, links from other sites, internal links. Name the tool and the period.
- The strategy (`strategy.md`), and the hours available for fixes.

## Steps

1. **Clean the inventory.** One line per address; remove duplicates, tag pages and thin archive pages (list them for
   `seo`, do not score them). Add columns: pillar, audience, stage, format.
2. **Score the numbers.** For each piece, mark *traffic* (top third, middle, bottom of the inventory), *conversion*
   (any or none), *links* (has links from other sites or not). Use thirds of this inventory, never a fixed threshold
   copied from elsewhere.
3. **Score the quality**, 0 to 2 each: *accurate* (facts, prices, screenshots still true), *aligned* (fits a pillar
   and the editorial line), *useful* (answers its question fully), *unique* (no other piece of the company answers the
   same question). Tag ROT: redundant, outdated, trivial.
4. **Decide**, one decision per piece:
   - **Keep**: good numbers and quality 6 or more. Nothing to do but check the date in a year.
   - **Improve**: a question worth answering, weak or outdated execution, or traffic that does not convert. Say what
     to change: facts, structure, depth, the call to action, internal links.
   - **Merge**: two or more pieces answer the same question. Name the piece that stays (the one with the most links
     and traffic), what to bring into it, and the addresses that will point to it.
   - **Remove**: off strategy, trivial, or wrong, with no traffic, no links and no conversion. Say whether it is
     removed with a redirect to the closest piece, or removed without one (nothing close exists).
5. **Order the work.** Value (traffic and business value of the topic) against effort (hours). Quick wins first:
   updates of pieces that already bring visits. Fit the list to the hours of `content-setup`.
6. **The list for the site.** A separate table for whoever runs the site and for `seo`: each removal and merge with the
   old address, the target address, and the redirect to set. Nothing is removed before {{owner_display}} agrees.
7. **Gaps.** Questions of the strategy with no piece at all: they go to the backlog of the calendar.

## Template

```markdown
# Content audit  (YYYY-MM-DD, export of <tool>, period <from> to <to>)
**In one line.** <n> pieces: keep <k>, improve <i>, merge <m>, remove <r>. First action: ...
## Decisions
| Address | Title | Pillar | Traffic | Conv. | Links | Quality /8 | ROT | Decision | Why | Hours |
## Work in order
| # | Piece | Decision | What to change | Hours | Owner role |
## For the site (after agreement)
| Old address | Target address | Action |
## Gaps for the backlog
## Caveats on the data
```

## Quality checks

- Every decision has a one-line reason a person can check.
- No removal of a piece with links from other sites or with conversions without a redirect proposed.
- A piece that ranks for a query is merged only after `seo` has confirmed which page owns the query.
- The data's period and tool are written; a piece younger than three months is marked "too recent to judge".

## Limits

- Low traffic alone is not a reason to remove: a help piece for customers or a piece sales sends by hand has value
  the export does not show. Ask `sales` and support through the lead when in doubt.
- Write it in `audit/YYYY-MM-DD.md` and, once the decisions are agreed, as the knowledge document `content-audit`.
