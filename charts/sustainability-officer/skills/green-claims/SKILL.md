---
name: green-claims
description: Checks the environmental and sustainability claims of a marketing text, a product page, packaging wording, a proposal or a report against greenwashing rules (generic claims, whole-product claims for one aspect, neutrality claims based on carbon credits, labels, legal requirements presented as a feature, future claims without a plan, comparisons, hidden trade-offs), lists the evidence each claim needs, and gives a verdict and a safer wording. Use for "green claims", "greenwashing", "can we say eco-friendly", "carbon neutral claim", "is this sustainable wording OK", "environmental claim on packaging", "eco label". Not for writing the marketing text itself, which belongs to the copy role, nor for a legal opinion.
---

# Green claims check

A claim is acceptable when it is specific, true, backed by evidence held today, about the part of the product or
the activity it names, and does not leave out what would change the reader's view. The check follows the principles
common to the rules on unfair commercial practices and environmental claims: in the European Union the directive on
empowering consumers for the green transition (Directive (EU) 2024/825, which amends the unfair commercial practices
rules; its national text and date of application to confirm from the source placed in the workspace), in the United
Kingdom the competition authority's Green Claims Code, and the international standard for self-declared
environmental claims (ISO 14021). National rules add to these (in France, for example, limits on some words on
products and packaging and on carbon neutrality claims). The country and the market are asked first; every rule
quoted is "to confirm with a professional".

## Inputs to ask for

- The text, where it will appear (site, packaging, advertising, proposal, social media, report), the country and the
  audience (consumers or businesses).
- The evidence behind each claim: the inventory, a life cycle assessment, test reports, certificates of a label,
  supplier documents, the plan behind a future target.

## Steps

1. **List** every claim, explicit or implied: words, numbers, images described in the brief, colours and symbols
   when named, the product name itself.
2. **Type** each claim:

| Type | Example | Usual verdict without strong evidence |
|---|---|---|
| Generic | "eco-friendly", "green", "sustainable", "natural", "planet-friendly" | remove or replace with a specific claim; under the EU rules a generic claim to consumers is allowed only with recognised excellent environmental performance |
| Whole for a part | "sustainable bag" when only the fabric is recycled | name the part: "fabric made with N % recycled polyester" |
| Neutrality by credits | "carbon neutral delivery", "climate positive company" | remove: under the EU rules a claim that a product has a neutral, reduced or positive impact based on offsetting is banned to consumers |
| Label | a logo or a seal | keep only a label based on a certification scheme or set up by a public authority, with its scope |
| Legal requirement as a feature | "free of a substance that is banned anyway" | remove |
| Future performance | "net zero by 2035" | keep only with a public, detailed and dated plan and the conditions the rules set (for example independent monitoring in the EU); otherwise remove |
| Comparative | "50 % less CO2" | state the reference, the method, the scope and the year; same method on both sides |
| Specific and measured | "made with 80 % recycled aluminium, by weight" | keep if the evidence holds |

3. **Evidence**: for each claim to keep, the file that supports it, its date, and whether it covers the full life
   cycle or one stage. A claim with no evidence held today is rewritten or removed.
4. **Omissions**: name what the text leaves out that would change the view (a large impact elsewhere in the life
   cycle, a claim valid for one product line only).
5. **Verdict** per claim: keep, keep with change, needs evidence, remove; and a safer wording, as specific and
   modest as the evidence.
6. **Escalate** to the role `legal` (or the lead when the space has none): any claim on packaging or advertising to
   consumers in a country whose rules are not confirmed, any neutrality or future claim, any comparison with a
   competitor.

## Template of the note

```markdown
# Claims check: <text>, YYYY-MM-DD

Claims found: N. Keep: N. Keep with change: N. Needs evidence: N. Remove: N.
Country and audience: <country>, consumers | businesses. Rules to confirm with a professional: list.

| # | Claim (as written) | Type | Evidence held | Verdict | Safer wording | Reason |
|---|---|---|---|---|---|---|

## Omissions to fix
## For the role legal
```

## Rules

- Never propose a claim stronger than the evidence, nor "neutral", "climate positive", "eco-friendly" or "zero
  impact" for the company or a product.
- A figure in a claim matches the inventory or the source file exactly, with its scope and year.
- A rewording is a draft: the text's author and {{owner_display}} decide.

## Mistakes to avoid

- Reading only the words: a green leaf, a picture of a forest or a product name can make the claim too.
- Checking the slogan and missing the footnote that contradicts it, or the reverse.
- Treating business-to-business texts as free of rules: proposals and tenders are read by buyers who check.

## Where it goes

`claims/YYYY-MM-DD-<text>.md` in the workspace and a short note in the thread: the count of claims by verdict and the
ones to remove first.
