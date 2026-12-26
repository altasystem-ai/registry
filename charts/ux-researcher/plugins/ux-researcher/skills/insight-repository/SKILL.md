---
name: insight-repository
description: Keeps the research repository as atomic insight cards (one learning per card, its evidence across studies, its confidence, tags, status and date), links each card to the studies and observations behind it, retires cards that are out of date or contradicted, and answers "what do we already know about" from the cards. Use for "research repository", "insight cards", "what do we know about", "have we studied this before", "research nuggets", "share the learnings". Not for the synthesis of one study (skill affinity-synthesis).
---

# The research repository and its insight cards

A study is read once. A card is found again a year later, when the same question comes back. The repository is a
list of small, traceable learnings, not a folder of reports.

## Inputs to ask for

- The syntheses, usability findings and survey analyses written since the last update.
- The tags the team uses for parts of the product and user groups (proposed once, then kept).

## Steps

1. **One learning per card.** Take each insight of a study and write it as a sentence that stays true outside the
   study: "Accounts that import data in the first week rarely ask for setup help."
2. **Evidence.** List the studies and observation ids behind it, with counts. A card that appears in a second study
   gains that study as evidence instead of a new card.
3. **Confidence.** High: two or more studies or methods agree (for example interviews and a survey). Medium: one study
   with several participants and behaviour seen. Low: one study, few voices, or said more than seen.
4. **Tags.** Product area, user group, job, journey step, method. Few tags, the same words every time.
5. **Status.** Current, challenged (new evidence disagrees, both sides cited), or retired (out of date or
   contradicted, with the date and the reason). Cards are never deleted: history explains decisions.
6. **Review date.** Twelve months by default; sooner when the product area changed.
7. **Answering a question.** When asked "what do we know about X", search the cards by tag and words, answer with
   the cards and their confidence, and name what is not known yet: that list becomes the next research questions.

## The card

```markdown
### I-0042  <the learning, one sentence>
- Status: current | challenged | retired (YYYY-MM-DD, reason)
- Confidence: high | medium | low
- Evidence: <study A> 5 of 8 [ids]; <survey B> <count> of <n>
- Quote: "<...>" (P3, study A)
- Implication: <what it means for product, design or messaging>
- Tags: <area>, <group>, <job>, <method>
- Added YYYY-MM-DD, review by YYYY-MM-DD
```

## The digest

When the cards change, the knowledge document `insight-cards` holds: the cards added, challenged or retired since the
last version, the ten cards with the highest confidence for the current goals, and the open questions.

## Rules

- A card without evidence is not a card: it is a question, listed apart.
- Quotes by code and role only; no name or contact detail.
- Cards say what was learned, not what to build: recommendations belong to the product and design roles.
- Write `repository/insights.md`, then the knowledge document `insight-cards`.

## Mistakes to avoid

- Cards that copy a whole study. Tags invented anew each time. Old cards left current after the product changed.
