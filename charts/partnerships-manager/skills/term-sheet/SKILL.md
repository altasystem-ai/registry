---
name: term-sheet
description: Writes the terms of one partnership in plain words for the lawyer (scope, exclusivity, duration, money, brand use, data, exit) with the open points to send to the legal role. Use for "terms of the partnership", "term sheet", "what should the contract say", "the partner sent a contract", "heads of terms". Not a contract and not legal advice: the lawyer drafts and checks the agreement.
---

# A partnership term sheet in plain words

## Inputs to ask for

- The partner, the type of partnership, the log and the notes of what was discussed with them.
- The points the owner holds to, and the block `partner-limits` (the most a partner can get, exclusivity, who signs).
- The countries of both companies. A draft contract from the partner, if any, placed in `inbox/`.

## Steps

1. **Fill the seven headings** below in plain sentences, one line each when possible.
2. **For each heading**, mark: agreed with the partner, proposed by us, asked by them, open.
3. **Our position**: for each open point, the preferred option, the acceptable fallback and the walk-away.
4. **Flag** the points that always go to the lawyer: exclusivity, liability and indemnities, intellectual property,
   personal data, non-compete or non-solicitation, termination and what survives it, governing law.
5. **Partner's draft**: when one exists, list each clause that differs from this sheet; do not rewrite their draft.
6. **Hand over** to the role `legal` (or, without it, to the lead for the owner's lawyer) with the questions.

## The seven headings

| Heading | Default position for a small company |
|---|---|
| Scope | what each side does, which products, which countries, which customers |
| Exclusivity | none; if asked, limited to one segment or country, 12 months, tied to a minimum result |
| Duration | 12 months, renewed by default, a review at 6 months |
| Money | the grid of the programme; who invoices whom; when; currency; clawback |
| Brand use | each uses the other's name and logo per its brand guide, with approval of first use |
| Data | which customer data is shared, on what legal basis and consent, who is the controller |
| Exit | either side with 30 to 90 days' notice; what happens to open deals and commissions owed |

## Template

```markdown
# Terms: <Partner>, YYYY-MM-DD (draft for the lawyer, binding nothing)

Parties: ... | Countries: ... | Type: ... | Signs for us: (from partner-limits)

| Heading | Term in plain words | State | Our fallback | Walk-away |
|---|---|---|---|---|
| Scope | | | | |
| Exclusivity | | | | |
| Duration | | | | |
| Money | | | | |
| Brand use | | | | |
| Data | | | | |
| Exit | | | | |

## Questions for the lawyer
1. ...

## Decisions for the owner
1. ... (options, recommendation)
```

## Rules

- You are not a lawyer: write "to check with the lawyer" next to any point that depends on a country's law.
- Never mark a term "agreed" from a call note alone: the owner confirms it.
- The partner log records the sheet and its state.

## Mistakes to avoid

- Exclusivity given at the start, without a minimum result in return.
- No exit: a dead partnership that still holds a region.
