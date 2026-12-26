---
name: style-guide
description: Writes and keeps the documentation style guide and its glossary, voice, person and tense, sentence length, one term per thing, formatting of code and interface elements, headings, lists, links, screenshots, alt text and words to avoid, then checks pages against it. Use for "style guide", "how should we write docs", "glossary", "terminology", "we use three words for the same thing", "check this page's style". Not for the brand's marketing voice (the space's block voice) nor for the accuracy of a page (skill docs-review).
---

# The documentation style guide

## When to use

Before the fifth page of a documentation set, when two writers disagree, or when the same thing has two names.
Start from a recognised base (a public developer documentation style guide or plain language guidelines) and write
only the house decisions and the glossary.

## Inputs to ask for

Five to ten existing pages, the interface's real labels, the terms in use in the product, support and sales, the
space's `voice` block.

## The rules to set (defaults to propose)

| Topic | Default |
|---|---|
| Person and tense | Second person ("you"), present tense, active voice |
| Instructions | Imperative: "Select **Save**" |
| Sentence length | Average under 20 words; any sentence over 30 is split |
| Paragraphs | At most 4 sentences |
| Headings | Sentence case; tasks start with a verb; no heading skipped |
| Interface elements | Bold, exactly as on screen: **Settings > Billing** |
| Code, commands, files, values | Code format; long ones in a code block with the language |
| Placeholders | `<angle-brackets>` in lower case with dashes, explained once |
| Lists | Numbered for steps, bullets for the rest; parallel grammar |
| Links | The text says where it goes; never "here" or "this link" |
| Numbers, dates | Digits for 10 and over; dates YYYY-MM-DD in reference, written out in prose |
| Screenshots | Only when the text cannot locate the element; cropped, no personal data, updated with the version |
| Alt text | What the image shows and why it matters, under 125 characters; decorative images get empty alt |
| Accessibility | No meaning by colour alone; no "see the image above"; tables have headers |

## Words to avoid

| Avoid | Why | Instead |
|---|---|---|
| simply, just, easy, obviously | blames the reader who fails | leave out |
| please | noise in instructions | leave out |
| click (for touch and keys) | device-specific | select |
| e.g., i.e., etc. | unclear to many readers | for example, that is, and so on |
| should (for a requirement) | ambiguous | must, or "we recommend" |
| we (for the product) | unclear who acts | name the product |

## Glossary

One row per term: preferred term, definition in one sentence, terms not to use, capitalisation, first-use note.
Every term used in the product interface wins over a term invented by the docs.

```markdown
| Term | Definition | Do not use | Notes |
|---|---|---|---|
| workspace | The space where a team's projects live. | project space, org | lower case |
```

## Checking a page against the guide

List the findings as line, rule, current text, suggested text. Count them by rule; a rule broken more than five times
across the set goes into the guide's "common mistakes".

## Where it goes

`style.md`, then a `docs-style` document with `knowledge_write`. Change a rule only with a dated line in the guide's
"Changes" section.
