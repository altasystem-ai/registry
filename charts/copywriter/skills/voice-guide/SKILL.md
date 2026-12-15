---
name: voice-guide
description: Turns the space's voice block into a working voice guide (traits as do and do not with examples, a word list, readability targets) and carries texts into the other language by transcreation, checked against the guide. Use for "voice guide", "brand voice", "style guide for copy", "how should we sound", "translate this page", "French version", "English version". Not for the visual identity (the brand or design role) nor for legal translation of terms and contracts.
---

# The voice guide and writing in two languages

## Part 1: the voice guide

### Inputs

The `voice` block of the space, three to five texts the owner likes (own or others', placed by the lead), three the
owner dislikes, and the readers of the `audience` block.

### Steps

1. Draw 3 or 4 traits from the voice block. Each trait is "this, not that" ("warm, not familiar").
2. For each trait, write a do and a do not with a real example sentence about the company's offer.
3. Write the word list: words to use (from customer words), words to avoid (jargon, internal names, overused words),
   and the company's fixed terms (product names, spelling, capitals).
4. Set the readability targets below; adjust only with the lead.
5. Rewrite one paragraph of an existing page in the voice, before and after.

### Template

```markdown
# Voice guide: <company>

## Traits
| Trait | Do | Do not |
|---|---|---|
| Clear, not simple-minded | "Send an invoice in two clicks." | "Unlock next-level invoicing synergies." |

## Word list
Use: ... / Avoid: ... / Fixed terms: ...

## Readability
Average sentence: 15 words or less; none over 25. Paragraph: 3 sentences or less on the web.
Grade level: 8 or lower in English (Flesch-Kincaid); in French, aim for a Flesch reading ease of 60 or more.
Active verbs in 9 sentences out of 10. Concrete nouns over abstract ones. Numbers in digits.

## Before / after
...
```

## Part 2: writing in two languages

Transcreation, not translation: keep the intent, the promise and the effect on the reader; change the words, the
images and the rhythm when the literal version would fall flat.

### Steps

1. Read the source and write its intent in one line per section (what the reader should feel and do).
2. Write the second version from the intent, in the voice guide of that language.
3. Adapt: idioms, puns, examples, units, dates, currency, legal mentions, forms of politeness and address the space
   uses in that language.
4. Check length: French runs 15 to 25 % longer than English; respect the design limits and say where a line must
   change.
5. Back-check: read the new version against the source, section by section; any promise added or lost is fixed.
6. Run the edit pass (skill `edit-pass`) in the new language.

### Rules

- Headlines and taglines are rewritten, not translated: give 3 options in the second language.
- Keep the fixed terms of the word list identical.
- A text with legal effect (terms, guarantees) is flagged for a professional translator, through the lead.

## Where it goes

`voice.md` and the `voice-guide` knowledge document. A second-language version is a new file next to the source
(`<page>/vN.<lang>.md`).
