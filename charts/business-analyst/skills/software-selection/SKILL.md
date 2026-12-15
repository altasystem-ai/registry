---
name: software-selection
description: Builds the selection grid for a new internal tool from the written needs: knockout criteria, weighted criteria fixed before reading the offers, a scoring scale with anchors, a fit-gap per vendor scored only from the material placed in the workspace (brochures, price lists, written answers, demo notes), the three-year cost, a sensitivity check on the weights, the scripted demo and the questions to vendors, and a recommendation with its conditions. Use for "which software should we choose", "compare these tools", "selection grid", "shortlist", "request for information", "demo script", "fit-gap". Not for the list of subscriptions and their renewals (role operations) nor for the security review of a supplier (role security).
---

# The software selection grid

A choice of tool made from requirements, not from demos. The method is the classic weighted scoring model of a
request for proposal, scaled to a small company: a short list of three to five vendors, written evidence for every
score, and the cost over the period the tool will be used.

## Inputs to ask for

- The requirements or stories (skills `requirements-spec`, `user-stories`), or at least the problem statement and
  the to-be process.
- The vendors considered and how they were found; for each, the material saved as text in `inbox/`: product pages,
  brochures, price lists with their date, terms, written answers to the questions, demo notes, references heard.
- The budget envelope, the period of use (usually three years), the number of users by role, the decider.

## Steps

1. **Knockout criteria first**: the few Musts without which a tool is out (works in the company's language, exports
   all data in an open format, hosts data where the company requires, connects to the accounting tool, fits the
   budget envelope). Checked yes, no or unknown; a no ends the evaluation of that vendor.
2. **Weighted criteria**, five to ten, grouped: functional fit (from the Musts and Shoulds), usability for the
   roles, integration and data, vendor (viability, support, language, references), security and compliance (the
   role `security` reviews in depth), cost (three-year total), exit (export, notice period, data return). Weights
   sum to 100; the decider agrees them, and the date is written, **before** any vendor material is read.
3. **Scoring scale with anchors**, 0 to 5: 0 absent; 1 possible only with custom work; 2 by workaround or another
   tool; 3 meets the requirement with configuration; 4 meets it out of the box; 5 meets it out of the box and
   exceeds it in a way that matters to a named need. The anchors are written in the grid.
4. **Fit-gap per vendor**: one line per Must and Should requirement: fits, configurable, workaround, gap, unknown,
   with the evidence (file and section). A claim on a marketing page is "claimed"; it becomes "shown" when seen in a
   demo with the company's own scenario, or "written" when the vendor answered in writing.
5. **Score** each criterion from the fit-gap, with one line of justification. Unknown scores 0 and becomes a
   question to the vendor; it is never guessed.
6. **Three-year cost** per vendor, from the price lists and quotes only: licences by user and tier, setup and
   migration, training, integrations, support level, internal time (from an estimate of a named role), price
   increase clauses, exit cost. The cost per year and the total; unknown lines marked, not zero.
7. **Rank and test the ranking**: the weighted total per vendor, then the sensitivity: change each heavy weight by
   plus or minus 10 points and see whether the first place changes. A ranking that flips on one weight is reported
   as such.
8. **The scripted demo**: three to five scenarios taken from the to-be process and the acceptance criteria, with the
   company's own test data, the same for every vendor, and what to observe. The lead asks the vendors to follow it.
9. **Questions to vendors**: one list per vendor from the unknowns and the claims to verify, drafted for the owner
   to send.
10. **Recommend**: the first choice, its gaps and how each is covered (workaround, process change, later version
    written in the contract), the conditions before signing (security review, contract points for the role
    `legal`, a trial with the scenarios), and the second choice.

## Template

```markdown
# Software selection: <need>  (YYYY-MM-DD, version n)
**Recommendation.** <vendor>, weighted total <score> out of 500 (score 0 to 5 x weights summing to 100), three-year cost <amount>, under conditions <...>.
Ranking robust | sensitive to <criterion>.
## Knockout criteria
| Criterion | Vendor A | Vendor B | Vendor C |
## Criteria and weights (agreed by <role> on YYYY-MM-DD, before reading the offers)
| Group | Criterion | Requirements | Weight |
## Scoring scale
0 absent, 1 custom work, 2 workaround, 3 configuration, 4 out of the box, 5 exceeds for <need>
## Scores
| Criterion | Weight | A score | A why [evidence] | B score | B why | C score | C why |
| Weighted total | 100 | | | | | | |
## Fit-gap (Must and Should)
| Req | A | B | C |
| FR-07 | fits, shown in demo [D-A] | claimed [S-B2] | gap |
## Three-year cost
| Line | A | B | C | Source |
## Sensitivity
## Demo script
## Questions to vendors (drafts)
## Conditions before signing
```

## Quality checks

- Weights written and dated before the first score; any later change is written with its reason.
- Every score has evidence; no score above 2 rests on "claimed" alone.
- Doing nothing (or keeping the current tool) is a column when it is a real option.
- Prices carry the date they were seen and the tier; a price older than six months is marked "to recheck".
- The vendor's own comparison with its rivals is never evidence.

## Limits

- The agent contacts no vendor, books no demo, signs and buys nothing; it reads only what is placed in its workspace.
- The list of subscriptions, renewals and seat counts after the purchase belongs to the role `operations`, and the
  software register, the accounts and the sign-in setup to the role `it`; the supplier security review to the role
  `security`; contract terms to the role `legal`; requests for quotation, negotiation and the order to the role
  `purchasing`.
