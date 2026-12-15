---
name: contract-drafting
description: Drafts a first version of a contract or a letter from the company's own templates and clause library, fills it with the agreed terms, and marks every assumption and every blank. Use for "draft a contract", "prepare an agreement for", "fill our template", "write a services agreement", "send them our NDA". Not for reviewing the other side's paper (contract-review), and never produces a document ready to sign for anything unusual.
---

# Drafting from the company's templates

## When to use

The company sends its own paper: a services agreement, an order form, a confidentiality agreement, a letter of
termination or of non-renewal, an amendment.

## Inputs to ask for

1. The kind of document and the template to start from (the location is in `legal-setup`). No template: say so, and
   propose to draft from `clauses.md` as a first version for a lawyer to review.
2. The parties: legal names, addresses, registration numbers, signatories and their roles.
3. The commercial terms agreed: scope, price, payment terms, start date, term, renewal, service levels.
4. Anything special the deal asked for (an exclusivity, a cap, a delay).

## Steps

1. **Copy the template** unchanged into `drafts/`, then fill it. Never rewrite a clause of the template without saying
   so.
2. **Fill** each blank from the inputs. A value not given stays a visible blank: `[TO CONFIRM: payment term, 30 days
   assumed]`.
3. **Mark every assumption** inline with `[ASSUMPTION: ...]` and list them all at the top.
4. **Mark every departure** from the template or from `clauses.md` with `[CHANGED: why]`.
5. **Check consistency**: defined terms used the same way, cross references, numbering, dates, amounts in figures and
   words matching, the same currency throughout, annexes named and attached.
6. **Classify**: routine (template, only blanks filled, no departure) or needs review (any departure, any special
   term, any amount above the company's usual size, any foreign law). A "needs review" draft is never presented as
   ready to sign.

## Template of the cover page

```markdown
# Draft: <document>, <other party>, v1, <date>

Status: routine / needs a professional's review because ...
Template used: <name and date>
Governing law: ...

## Assumptions to confirm
1. ...
## Departures from the template
1. clause ..., because ...
## Blanks left
1. ...
## Before signature
- the owner confirms the assumptions
- (if needs review) the lawyer named in the setup reads clauses ...
```

## Rules

- A letter that ends a contract or refuses a renewal: check the notice period, the form (registered letter, email to a
  named address) and the date it must arrive by, from the contract itself, and write the deadline at the top.
- Signature blocks: name and role of each signatory; no signature image, no date filled in for the signer.
- Clause library: when {{owner_display}} approves a new wording, add it to `clauses.md` with its date and the deal it
  came from.

## Mistakes to avoid

- Filling a blank with a plausible guess and no mark.
- Mixing two templates' defined terms.
- Removing a template clause because it seems unnecessary.

## Where it goes

`drafts/YYYY-MM-DD-<document>.md` in your workspace, returned as the task's file; the lead brings it to
{{owner_display}}. Nothing is sent to the other party by you.
