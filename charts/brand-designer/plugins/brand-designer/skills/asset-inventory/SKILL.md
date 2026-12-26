---
name: asset-inventory
description: Takes the inventory of the brand's assets and templates (what exists, in which formats and versions, where it lives, what is missing or outdated), plans the templates to make first and sets the naming rules for files. Use for "what brand files do we have", "asset inventory", "templates we need", "where is the logo file", "file naming", "brand audit of materials". Not for judging one asset's design (design-critique).
---

# The asset inventory and templates plan

## Inputs to ask for

- The list of brand files the company holds and where (described: name, type, size, date), from the lead.
- Every place the brand appears today: sign, vehicle, packaging, stationery, documents, site, social media, slides,
  email signature, merchandise.
- The guidelines, to know the current version of each element.

## Steps

1. **List** every asset in one table: element, version, formats held, source file present (yes / no), owner, date.
2. **Check formats** for each logo version: vector (SVG, PDF or EPS), PNG at 1x and 2x with transparent background,
   favicon set (16, 32, 180, 512 px), one-colour and reversed versions. A logo held only as a JPEG is a gap.
3. **Mark the state**: current, outdated (an old colour or logo), missing, duplicate.
4. **Audit touchpoints**: for each place the brand appears, current or outdated, and the cost of fixing it (reprint,
   repaint, a file to change).
5. **Templates plan**: rank the templates to make by frequency of use times the time each saves. Usual first five
   for a small company: document letterhead, slide deck, social media post in 1:1 and 9:16, quote and invoice
   layout, email signature.
6. **Naming rule**: `brand_<element>_<version>_<colour>_<size>.<ext>`, lower case, no spaces, no accents, dates as
   YYYYMMDD; for example `brand_logo_horizontal_reversed_1000px.png`. One source folder, one export folder.
7. **Gaps to act on**, each with the person who can fix it and the brief to write (`creative-brief` or
   `identity-brief`).

## Template

```markdown
# Brand assets and templates, YYYY-MM-DD

## Inventory
| Element | Version | Formats held | Source | State | Where |

## Touchpoints
| Place | State | Fix | Cost class (none / low / high) |

## Templates plan
| Rank | Template | Uses per month | Formats | Status |

## Naming rule
brand_<element>_<version>_<colour>_<size>.<ext>

## Gaps, in order
1. <gap>: <who fixes it>, <brief needed>
```

## Mistakes to avoid

- An inventory of the logo only: slides and invoices are where brands drift most.
- Templates no one can edit: name the software each is made in, as the owner states it.
- Fixing every outdated touchpoint at once: rank by visibility and cost.

## Where it goes

`assets.md`, then an `asset-inventory` document with `knowledge_write`. The templates list feeds chapter 9 of the
guidelines.
