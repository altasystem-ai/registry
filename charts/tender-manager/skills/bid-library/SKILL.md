---
name: bid-library
description: Keeps the library of reusable tender content (company presentation, method blocks, quality, environment, social and security answers, references with their key data, CV summaries, standard answers to recurring questions), each block dated, owned, with its proof and its review date, and adapts blocks to a new tender without copying them blindly. Use for "answer library", "boilerplate", "content library", "references sheet", "reuse our past answers", "bibliothèque de réponses", "fiches références". Not for writing a whole proposal (skill technical-proposal).
---

# The library of reusable answers

Most tenders ask the same things: who the company is, how it works, its quality and environment approach, its
references, its team. A kept library saves days on each offer. A library that ages produces offers with wrong names,
old figures and expired certificates.

## Inputs to ask for

- Past offers, won and lost, with the scores obtained when known (the high-scoring answers are the best sources).
- The space block `material`, approved case studies, certificates with their dates, CVs, the company's figures.
- The lessons of debriefs (skill `bid-debrief`).

## The blocks

```markdown
| ID | Topic | Title | Version | Words | Last checked | Owner (role) | Proof | Used in (ref, score) | Review by |
|---|---|---|---|---|---|---|---|---|---|
| L-012 | Method | Project start in the first 30 days | 3 | 420 | YYYY-MM-DD | lead | ref <ref> | <ref> 17/20 | YYYY-MM-DD |
```

Topics: company (identity, figures, organisation), method (start, delivery, follow-up, end of contract and
handover), quality, environment and social responsibility, security and data protection (from the role `security`
when the space has it), team (one summary per person: role, years, skills, certifications, projects), means and
equipment, references, standard answers (subcontracting, insurance, warranty, support).

## Reference sheets

One sheet per reference, the same fields every time, because tenders ask for references "of similar nature and
size":

```markdown
# Reference: <client, or "a public body, region" if the client did not agree to be named>
- Contract: <object>, <dates>, <value range>, <role: sole, lead of a group, subcontractor>
- Scope and volumes: ...
- What was delivered, and the measured result: ... (proof: <document>)
- Contact who agreed to confirm: <role only; the details stay in the source file>
- May be named: yes / no / on request. Agreement recorded on YYYY-MM-DD.
- Tags: sector, size, service, country
```

## Steps

1. **Collect** from past offers the passages that scored well or that recur in most tenders.
2. **Clean**: one block per topic and length (short and long versions), neutral of any buyer, with placeholders for
   what changes: `<buyer>`, `<site>`, `<volume>`.
3. **Prove**: each block names its proof; a claim with no proof is removed or marked "to prove".
4. **Date and own**: each block has a role who answers for its truth and a review date (12 months by default, 6 for
   figures, the expiry date for a certificate).
5. **Approve**: a new or changed block enters the library only when the lead brings {{owner_display}}'s agreement.
6. **Reuse**: in a proposal, a block is a starting point. Replace every placeholder, answer the exact question of
   this tender, check every name, date and figure, and record the use and the score obtained.

## Rules

- A reference is named only with the client's agreement, and the reference sheet says so.
- A certificate is quoted with its scope and its validity dates, as on the certificate.
- Personal details of staff stay in the CV files they came from; the library holds summaries, never an identity
  number, a private address or a date of birth.
- Blocks older than their review date are marked "to re-check" and not reused before.

## Mistakes to avoid

- The name of the previous buyer left in a pasted block.
- One long generic block reused for every question, which answers none of them precisely.
- Counting the same project twice under two names to look bigger.

## Where it goes

`library/` in the workspace (one file per topic, `library/references/<ref>.md`, `library/team/<role>.md`), then the
`bid-library` document with `knowledge_write`: the index of approved blocks, their dates and owners, never the CVs.
