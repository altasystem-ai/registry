---
name: docs-plan
description: Builds the documentation plan of a product on the four kinds of documentation (tutorial, how-to guide, reference, explanation), takes the content inventory of the existing pages, finds the gaps and orders the work. Use for "plan the docs", "what docs do we need", "our docs are a mess", "audit what we have", "where should this page go", "write an explanation page". Not for writing one page in detail (skills tutorial, how-to-guide, reference-page) nor for reviewing pages against a source (skill docs-review).
---

# The documentation plan and content inventory

## When to use

A new product, a documentation set that grew without a plan, a reorganisation, or a page that does not know where it
belongs. Once a plan exists, update it each quarter or after a major version.

## Inputs to ask for

The product and its version, the readers (end users, administrators, developers), the list of existing pages (titles,
places, last update), the top 10 support questions, and what the company wants readers to achieve first.

## The four kinds, never mixed on one page

| Kind | Serves | Reader's state | Shape | Never contains |
|---|---|---|---|---|
| Tutorial | learning | new, at study | one guided path, a sure success | choices, options, theory |
| How-to guide | a goal | at work, knows the basics | steps to a named result | teaching, full lists |
| Reference | looking up | at work, needs a fact | complete, uniform, dry | steps, opinions |
| Explanation | understanding | at study, stepping back | discussion, context, why | step-by-step instructions |

Test for a page: "Is the reader learning, doing, looking up or understanding?" Two answers means two pages linked to
each other. An explanation page has a title like "About <topic>" or "How <topic> works": context, the design choice and
its trade-offs, alternatives, links to the how-to and the reference.

## Steps

1. **Inventory.** One row per existing page: title, kind (as it is), kind (as it should be), product version it
   describes, last update, owner, status (keep, fix, split, merge, delete).
2. **Map the journeys.** For each reader: first success (tutorial), the 5 to 15 most frequent goals (how-to), what
   they look up (reference), what they must understand to decide (explanation).
3. **Find the gaps.** A goal with no how-to, an endpoint or setting with no reference row, a top support question with
   no page, a page older than two versions.
4. **Order the work.** Score each gap: readers affected (1 to 3) x support questions it would answer (1 to 3) x
   effort inverse (1 to 3). Highest first. Getting started always comes first if it is missing.
5. **Write the navigation.** Four top sections in this order: Get started, How-to guides, Reference, Concepts.

## Template

```markdown
# Documentation plan: <product> <version>   (date, sources)

## Readers
| Reader | First success | Top goals |

## Inventory
| Page | Kind now | Kind target | Version | Updated | Status |

## Gaps, in order
| # | Missing page | Kind | Reader | Support questions it answers | Score |

## Navigation
- Get started / How-to guides / Reference / Concepts

## Next three pages to write
```

## Mistakes to avoid

- A "Getting started" page that is half tutorial and half option list: split it.
- Reference written as prose: readers scan, they do not read.
- Explanation hidden inside a how-to: move it out and link it.
- Planning 60 pages: plan the next 10, the rest waits for numbers.

## Where it goes

`plan/<product>.md`, then a `docs-plan` document with `knowledge_write` (the gaps and the next three pages only).
Update `products.md`.
