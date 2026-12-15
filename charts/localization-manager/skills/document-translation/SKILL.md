---
name: document-translation
description: Translates a document placed in the workspace into one or more target locales following the process of a professional translation service (preparation, translation, self-check, then revision by a second person when the setup provides one), with the termbase and the locale style guide applied, formatting and tags kept, source queries logged, and a translator's note listing terms added, doubts and passages for a specialist. Use for "translate this", "German version of the guide", "translate the FAQ", "localize this page", "translate the newsletter". Not for marketing headlines and slogans (skill transcreation) or string files of an interface (skill ui-strings).
---

# Translating a document with the glossary applied

The steps follow the process of the standard for translation services (ISO 17100): preparation, translation, the
translator's own check, then revision by a second linguist and, when wanted, a review by a reader of the field. The
agent does the first three; the revision by a second person is the lead's decision and is never implied.

## Inputs to ask for

- The source file (Markdown, text, a document exported as text), its language and version.
- The target locales, the reader and the use (published page, internal note, customer e-mail, printed leaflet).
- The deadline, and the length constraints if the layout is fixed.
- Whether the text has legal, safety, medical or financial effect: then it is a working translation (see limits).

## Steps

1. **Prepare.** Count the words. Read the whole source once before translating. Mark what is not to be translated
   (code, commands, names in the do-not-translate list, quoted titles of other works) and what must be adapted
   (units, dates, currency, references to one country's laws or holidays, examples).
2. **Terms.** Extract the terms; check each against the termbase. A missing term is proposed with its definition and
   added as `proposed` (skill `termbase`). Never use two renderings for one term in a document.
3. **Queries.** Every unclear passage goes into `queries.md`: location, the problem (ambiguity, missing context,
   apparent source error), the options, the one used for now. Ask the source author through the lead when the answer
   changes the meaning.
4. **Translate** paragraph by paragraph, keeping the structure: same headings, lists, links, tables and inline
   formatting. Follow the style guide of the locale for register, typography and formats.
5. **Self-check** against the checklist below, reading source and target side by side, then the target alone, aloud
   in mind, for fluency.
6. **Translator's note** at the end of the file, then the log line.

## Self-check list

- Completeness: every sentence, heading, caption, alt text, table cell and footnote is translated once.
- Accuracy: no meaning added, lost or shifted; negations, conditions and quantities intact.
- Numbers, prices, dates, product versions and references identical to the source, formatted for the locale.
- Terms: termbase applied everywhere; do-not-translate names untouched.
- Markup: links, anchors, Markdown, placeholders and tags in the same count and order (or a reordering that the
  target grammar needs, noted).
- Locale: register and form of address, quotes, spaces, units, currency as in the style guide.
- Length: within the limits given; any line that cannot fit is listed with a shorter option.

## Translator's note (end of the file)

```markdown
---
Translator's note: <document> v<n>, <source locale> > <target locale>, YYYY-MM-DD, <N> words
- Terms added as proposed: T-0xx <term>, ...
- Adapted: <what and why: units converted, example replaced, date format>
- Open queries: Q-0x (see queries.md), translation used meanwhile: ...
- Source issues found: <typo, contradiction, outdated figure>, reported, not fixed
- Needs a specialist or native reader: <passages and reason>
- Not done: revision by a second linguist (to be arranged by the lead if wanted)
```

## Limits

- A contract, terms, a privacy notice, a warranty, a safety or medical leaflet, or a text sent to an authority: the
  file is headed "Working translation, for review by a qualified translator" and is never presented as final. A
  sworn or certified translation is done by a professional accredited in that country.
- Languages the setup lists as needing a native reader get that mention in the thread, every time.
- A source error is reported, never corrected silently in the translation.

## Mistakes to avoid

- Translating sentence by sentence without reading the whole text: references and terms drift.
- Keeping the source punctuation and number formats.
- Converting units or currency without saying so in the note (and without the rate and its date for currency).
- Translating text inside a link target, a code block or a placeholder.

## Where it goes

`translations/<document>/<locale>.md` in the workspace; new terms to `termbase.md`; queries to `queries.md`; a line
in `log.md`. The file goes to the lead, who brings it to {{owner_display}}.
