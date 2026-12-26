---
name: tender-analysis
description: Reads every document of a tender file (rules of the tender, specifications, contract terms, pricing forms, annexes, amendments) into a compliance matrix where each requirement has an id, its source, its type, where it is answered in the offer and its status, plus the key dates and the back-planning to the deadline. Use for "read the tender", "analyse the RFP", "compliance matrix", "matrice de conformité", "what does the buyer require", "dépouiller le DCE", "shred the RFP", task analyse. Not for the go / no-go grid (skill bid-qualification) nor for writing the answers (skill technical-proposal).
---

# From the tender file to the compliance matrix

The matrix is the spine of the answer. Every "shall", "must", "is required", every form to fill, every limit of pages
or of format becomes one line. An offer can be excellent and still be rejected as non-compliant because one line was
missed. This is the method bid teams call "shredding" the request.

## Inputs to ask for

- The complete tender file as published, with its list of documents, so that a missing document is seen.
- Every amendment, and the questions and answers already published to all bidders. The latest version wins.
- The block `tender-setup`: country and procurement rules, which change the names of the documents.

The names differ by country and buyer. In a French public tender, for example: the rules of the tender (RC), the
administrative terms (CCAP), the technical specifications (CCTP), the deed of commitment (AE or ATTRI1), the price
forms (BPU, DQE or DPGF), the application forms (DC1, DC2 or the European single procurement document, DUME). In a
private RFP: the instructions to bidders, the statement of work, the contract draft, the pricing sheet. Use the
buyer's names in the matrix.

## Steps

1. **Inventory** the file: every document, its version, its date, its number of pages. Check it against the list in
   the rules; a missing document is a question for the buyer.
2. **Key data**: buyer, reference, procedure, lots, duration and renewals, estimated value, place of delivery,
   variants allowed or not, mandatory site visit, language, currency, validity of offers, submission platform,
   signature required, deadline with its time and time zone.
3. **Award criteria**: each criterion and sub-criterion, its weight, and how it is scored (scale, formula for the
   price). Copy them word for word; the proposal is built on them.
4. **Shred**: read every document line by line. Each requirement becomes one line with an id (R-001...), the exact
   source (document, article, page), the text quoted short, the type, and whether it is mandatory.
   Types: eligibility (who may bid), administrative (a form, a certificate), technical (what is delivered and how),
   contractual (a clause accepted by bidding), pricing (a form, a rule of price), format (pages, font, file type,
   naming), and evaluation (a criterion).
5. **Map** each requirement to where it will be answered: the section of the technical proposal, the form, the
   annex. A requirement with no place is a gap.
6. **Flag**: contradictions between documents (the rules say 20 pages, the specifications say 30), ambiguous
   requirements, requirements the company may not meet, clauses of high risk (penalties without a cap, unlimited
   liability, payment terms longer than the law allows, transfer of intellectual property). Each flag becomes a
   question for the buyer (skill `buyer-questions`) or a point for `legal`.
7. **Dates and back-planning**: the deadline for questions, the site visit, the submission deadline. Count back:
   final check and signature (2 working days before), pricing frozen (3), proposal draft complete (5), plan and
   contributors assigned (the first days). Put a name of a role on each step.
8. **Count**: requirements total, mandatory, mapped, gaps, flags. This count opens the note.

## Template of the matrix

```markdown
# Compliance matrix: <buyer>, ref <ref>, file version <v / amendment n>, read YYYY-MM-DD

Requirements: N (mandatory N). Mapped: N. Gaps: N. Flags: N. Deadline: YYYY-MM-DD HH:MM (time zone).

## Award criteria
| Criterion | Sub-criterion | Weight | How it is scored | Answered in |

## Requirements
| ID | Source (doc, art., page) | Requirement (short quote) | Type | Mandatory | Answered in | Owner | Status |
|---|---|---|---|---|---|---|---|
| R-001 | RC art. 5.2, p.6 | "the technical proposal shall not exceed 20 pages" | format | yes | whole proposal | tenders | to check at end |

Status: to answer, drafted, checked, gap, deviation (with the lead's agreement), question asked.

## Flags
| ID | Issue | Proposed action (question, legal, decision) |
```

## Quality checks

- Every document of the inventory has been read to the last annex; note the page where reading stopped if not.
- Every award criterion has at least one place in the proposal; every mandatory requirement has a status.
- After each amendment, the matrix gets a new version line and the changed requirements are marked.
- Quotes are short and exact; the matrix never paraphrases a number, a date or a limit.

## Mistakes to avoid

- Reading only the specifications and skipping the contract terms, where penalties and insurance hide.
- Missing the format rules (page limits, file naming, file size), which cause rejection with no reading of the content.
- Working from an old version after an amendment.
- Treating a requirement written "should" as optional without checking how it is scored.

## Where it goes

`tenders/<ref>/matrix.md` and `tenders/<ref>/calendar.md`, then the `compliance-matrix` document with
`knowledge_write`: the key data, the counts, the gaps and the flags, never the buyer's documents in full.
