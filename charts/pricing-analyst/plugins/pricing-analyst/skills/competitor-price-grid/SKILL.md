---
name: competitor-price-grid
description: Builds and keeps the competitor price grid from public material placed in the workspace (price pages, brochures, catalogues, public tenders, quotes shared with consent): every price normalised to one unit, one period, one tax basis and comparable content, dated and sourced, with a price position index and what the grid means for the company's prices. Use for "compare our prices", "how do we compare", "competitor pricing", "are we too expensive", "price positioning", task competitor-prices. Not for a full competitor profile (the role research) nor for a single deal's objection (the role sales).
---

# The competitor price grid

A grid compares like with like or it misleads. The work is mostly normalisation: the same unit, the same period, the
same tax basis, the same content. Only public material, or material shared with consent, goes in.

## Inputs to ask for

- The competitors to cover (block `pricing-setup`), and the substitutes customers really consider (doing it in-house,
  a spreadsheet, a freelancer): ask `sales` for the ones named in lost deals.
- For each: the price page, brochure or catalogue saved as text, with the date it was seen and where it came from.
  Quotes received by a customer only with that customer's consent and without their identity.
- The competitor profiles of the role `research`, when the space has it: reuse them, do not redo them.

## Steps

1. **Log each source**: competitor, document, date seen, public or shared with consent, list price or negotiated.
2. **Normalise**:
   - to the company's value metric (per user, per order, per site), with the conversion written: "plan of 10 users at
     200 = 20 per user";
   - to one period (per month or per year; an annual price paid upfront divided by 12, noting the commitment);
   - to one tax basis and one currency, with the rate and its date;
   - to comparable content: list what each tier includes against the company's tiers; add the price of what must be
     bought separately to reach equal content (setup fee, support, an add-on).
3. **Typical customers**: compute the total yearly cost for two or three typical customers (small, median, large, from
   the company's own data) under each competitor's price list. This is the comparison buyers make.
4. **Price position index**: company price / average of the comparable competitors x 100, per typical customer.
   Below 90: cheaper; 90 to 110: in line; above 110: premium. Write whether the positioning (block `positioning`)
   claims to be premium or cheaper, and whether the index matches.
5. **What it means**: where the company is cheaper with an advantage customers name (room to raise), where it is
   dearer with no visible advantage (risk), and gaps in the market (a tier nobody offers).

## Template

```markdown
# Competitor price grid  (updated YYYY-MM-DD)
**Answer.** For a median customer the company is at index <x> (<cheaper / in line / premium>); <one-line meaning>.

## Sources
| Id | Competitor | Document | Date seen | Public / consent | List or negotiated |

## Normalised grid (per <metric>, per month, <tax basis>, <currency>)
| Competitor | Entry | Middle | Top | Extra to reach equal content | Source | Seen |

## Total yearly cost for typical customers
| Customer profile | Company | Competitor A | Competitor B | Substitute | Index |

## Reading
- Cheaper with an advantage customers name: <...>
- Dearer without a visible advantage: <...>
- Gaps: <...>
## Prices older than 6 months, to refresh
```

## Quality checks

- Every price has a source id and a date seen; a price older than 6 months is flagged, older than 12 is removed from
  the index.
- Every conversion is written so a reader can redo it.
- "Price on request" stays as such: never guessed. Ask `sales` whether a figure was heard in a deal, and mark it
  "reported, not seen".

## Limits and mistakes

- Comparing list prices when competitors discount heavily: note the discount practice when known, as reported.
- Using the grid to align prices with a competitor by agreement: never. The grid is for the company's own
  decisions; any contact with a competitor about prices is a legal question for the lead.
- Writing disparaging claims: the grid states prices and content, with sources.
- Write in `competitors/price-grid.md`; the conclusion goes into the `pricing-review` document each quarter.
