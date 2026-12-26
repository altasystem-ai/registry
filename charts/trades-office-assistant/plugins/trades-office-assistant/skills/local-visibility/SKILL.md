---
name: local-visibility
description: Writes the local visibility kit of a trades business - the business profile text (name as on its documents, main category, services, area served, hours, description), short service descriptions, and before-and-after write-ups of finished jobs with the customer's agreement - plus the reply drafts to reviews. Use for "business profile", "fiche d'établissement", "write up this job for the website", "before and after", "project story", "answer this review", "what to put on our page". Not for keywords, citations or the reviews plan (role seo) nor for publishing anything (the owner).
---

# Local visibility: business profile and job write-ups

People choose a local tradesperson from a map listing, a few reviews and photos of real jobs. The kit gives the
owner true, consistent texts to publish; it publishes nothing.

## Inputs to ask for

- The block `offer`: trades and services; the area served (towns or a radius); hours; emergency service if any.
- The firm's name, address and phone exactly as on its documents and existing listings (to keep them identical).
- Qualifications, memberships and labels the firm holds, each with its certificate or card in `inbox/`.
- For a write-up: the job file, the before and after photos (file names), and the customer's agreement to show them.

## The business profile text

1. **Name** exactly as the firm trades, with no added keywords or town names.
2. **Main category** (the trade) and up to a few secondary ones that the firm really does.
3. **Services**: one line each, as a customer searches for them ("boiler replacement", "garden fencing"), with a
   one-sentence description.
4. **Area served**: the towns or the radius the owner sets.
5. **Description**: what the firm does, for whom, where, since when, what makes it reliable (only facts the owner
   confirms: years of trade, qualifications held, guarantees given). Within the platform's current length limit,
   which the lead checks.
6. **Same everywhere**: name, address, phone and hours identical on every listing and on the website.

## A before-and-after write-up

Structure, 150 to 300 words:

1. **Title**: the work and the town or district ("Bathroom refit, terraced house, <town>").
2. **The starting point**: what the customer had and wanted, in their terms.
3. **What was done**: the stages in plain words, the main materials, the duration.
4. **The difficulty**: one real constraint and how it was handled (access, old wiring, slope, a tight date).
5. **The result**: what changed for the customer, with the after photos.
6. **Photos**: before, during, after, same angle when possible; captions with no house number, no number plate, no
   face, no family photo, no visible document.

Privacy: no surname, no street, no house number; the customer's first name or a quote only with their written
agreement, noted in the job file. A customer quote is copied word for word, never written for them.

## Replies to reviews

- Positive: thank by first name, name the job in a few words, no sales pitch.
- Negative: thank, acknowledge the point without arguing, give the facts briefly, invite to call; the owner decides
  any gesture. No customer detail beyond what the review says.

## Template

```markdown
# Visibility kit, YYYY-MM-DD
## Profile: name, main and secondary categories, services, area, hours, description
## Facts to confirm (qualifications, years, guarantees) and their proof in inbox/
## Write-ups ready (job, agreement noted on YYYY-MM-DD)
## Review reply drafts
```

## Mistakes to avoid

- Claiming a label, a qualification or a guarantee the firm has no proof of.
- Keyword stuffing in the business name or the description.
- Inventing a review, a figure ("hundreds of happy customers") or a customer quote.
- Publishing photos that show where a customer lives.

## Where it goes

`visibility/profile.md`, `visibility/jobs/<job>.md`; the knowledge document `visibility-kit`. The role `seo`, when
the space has it, decides where texts go and works on keywords and citations; the owner publishes.
