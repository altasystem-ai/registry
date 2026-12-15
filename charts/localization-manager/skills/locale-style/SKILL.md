---
name: locale-style
description: Writes the style guide of one target locale - register and form of address, tone carried over from the brand voice, inclusive writing choice, punctuation and typography, numbers, units, dates, times, currency, addresses and phone numbers, capitalisation, lists, and how to handle English loanwords - with examples, so every translator and every review applies the same rules. Use for "style guide for German", "tu or vous", "formal or informal", "how do we write dates in Canada", "decimal comma", "locale conventions", "French typography". Not for the brand voice in the source language (the role copy) or the documentation style guide (the role docs).
---

# The style guide of each language

One file per locale (`style/fr-FR.md`, `style/de-CH.md`, `style/es-MX.md`), because a language is not a market:
French in France, in Canada, in Belgium and in Switzerland differ in words, typography and some conventions.

## Inputs to ask for

- The locale (language and country) and who the readers are there.
- The voice block of the space and any existing translation the owner likes or dislikes.
- The decision on the form of address and on inclusive writing, or the people who will take it.
- The formats of the products (interface, documentation, e-mails, invoices), since some rules differ per format.

## Steps

1. **Register and address.** Write the decision and its scope: for example "vous" in every French text, "du" in
   German marketing and interface but "Sie" in contracts and invoices. Give an example sentence for each format.
   When the decision is not taken, show the same paragraph in both forms and ask the lead.
2. **Tone.** Carry each trait of the voice block over to this locale, with what changes (a joke that works in
   English may read as careless in Japanese; directness reads differently in German and in French).
3. **Inclusive writing.** Write the choice of the owner for this language (neutral wording, double forms, a
   typographic form, or none) and one example; never choose it alone.
4. **Typography.** Quotation marks, spaces before punctuation, apostrophe, dashes, capitalisation of titles and
   labels, abbreviations, lists.
5. **Numbers and formats.** Decimal and thousands separators, percentages, currency symbol and position, dates,
   times, units, phone numbers and postal addresses, as written by the reference sources of the country.
6. **Words.** Loanwords accepted or replaced, the trade's usual terms (with a pointer to the termbase), words to
   avoid in this market.
7. **Examples.** Five short before/after pairs taken from real translations of the company.

## Template

```markdown
# Style guide: <locale>  (version N, YYYY-MM-DD)
## Readers and formats
## Register and form of address: <decision>, scope, examples per format
## Tone: trait by trait, what carries over and what changes
## Inclusive writing: <decision>, example
## Typography: quotes, spaces, apostrophe, dashes, capitals, lists
## Numbers, currency, dates, times, units, phone, address
## Words: loanwords, preferred trade words, words to avoid (see termbase)
## Before / after
## Open decisions
```

## Reference points to check, not to assume

These are the usual conventions; the style guide states the one the company adopts, and a native reader confirms it.

| | en-US | en-GB | fr-FR | fr-CA | de-DE |
|---|---|---|---|---|---|
| Number | 1,234.5 | 1,234.5 | 1 234,5 | 1 234,5 | 1.234,5 |
| Date | 12/15/2026 | 15/12/2026 | 15/12/2026 | 2026-12-15 | 15.12.2026 |
| Time | 3:30 PM | 15:30 or 3.30 pm | 15 h 30 or 15:30 | 15 h 30 | 15:30 Uhr |
| Price | $12.50 | £12.50 | 12,50 € | 12,50 $ | 12,50 € |
| Quotes | "..." | '...' or "..." | « ... » | « ... » | „...“ |

Notes: French in France puts a narrow no-break space before `; : ! ?` and inside « »; Canadian usage differs for some
of these signs. Spanish opens questions and exclamations with `¿` and `¡`. Japanese and Chinese have no spaces
between words and use full-width punctuation. A thousands separator that is a space must be a no-break space so a
number never splits across lines.

## Quality checks

- Every rule has one example; no rule is copied from another locale without being checked.
- The form of address has a recorded decision, a scope and a date.
- The guide agrees with the termbase and with the setup's list of names never translated.

## Limits

- Conventions of a country change and some vary by publisher; when in doubt, the guide writes "to confirm with a
  native reader" rather than a rule.
- Legal mentions in a language (consumer information, required wording on labels) belong to the checklist of the
  country (skill `market-readiness`) and to the role `legal`.

## Where it goes

`style/<locale>.md` in the workspace, then the `locale-style` document with `knowledge_write`, one section per
locale, superseding the previous version.
