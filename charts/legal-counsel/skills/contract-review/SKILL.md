---
name: contract-review
description: Reviews a commercial contract clause by clause (parties, obligations, money, term and renewal, termination, liability cap and exclusions, indemnities, intellectual property, confidentiality, data protection, governing law and disputes, unusual clauses) and returns a risk table with proposed wording and the three points to negotiate first. Use for "review this contract", "can we sign this", "what should we push back on", "is this agreement OK". Not for a confidentiality agreement alone (nda-check), not for comparing two versions (redline-compare), and not a legal opinion.
---

# Contract review

## When to use

A contract from a customer, a supplier or a partner arrives, before the company signs or negotiates it.

## Inputs to ask for

1. The full contract, with every annex, schedule and document it incorporates by reference ("the terms at...",
   "the order form"). A missing annex is a finding, not a detail.
2. Which side the company is on (buyer, seller, licensor, licensee, processor, controller).
3. The governing law and the country, if the contract does not say (else `legal-setup`).
4. What matters in the deal: its value per year, its length, what would hurt most if it went wrong.

## Steps

1. **Identify the parties**: exact legal names, registration numbers if given, who signs. Flag a party that is a
   holding or a subsidiary when the money or the assets sit elsewhere.
2. **Map the promises**: what each side must do, by when, measured how (service levels, acceptance, deliverables).
3. **Walk the checklist** below, clause by clause. For each, note the clause number, a short quote, a risk level and
   why. Compare with `clauses.md` (the company's preferred wording and fallbacks) when it exists.
4. **Look for what is missing**: a clause that should be there and is not (no liability cap, no termination for
   convenience, no data protection terms when personal data is processed).
5. **Rank**: pick the three points to negotiate first by impact on the company times likelihood.
6. **Check the stop list** of AGENTS.md: a matter on it goes to a lawyer, say so at the top.

## Checklist

| Area | What to verify |
|---|---|
| Money | price, currency, indexation, payment term (days), late interest, set-off, invoicing disputes |
| Term and renewal | start date, length, automatic renewal, notice period to stop it and its form |
| Termination | for convenience (who, notice), for breach (cure period), for insolvency, what survives, exit help, refunds |
| Liability | a cap (amount, per year or total, tied to fees paid), carve-outs from the cap, excluded losses (indirect, lost profit, data), symmetry |
| Indemnities | who indemnifies whom, for what (third-party IP claims, data breaches), capped or not, defence and control of the claim |
| Intellectual property | who owns what is made, licence scope (exclusive, territory, duration, sublicence), background IP, open source |
| Confidentiality | definition, duration, exclusions, return or destruction |
| Data protection | roles (controller, processor), processor terms present when personal data is processed (skill `data-protection`) |
| Warranties | what is promised about quality, disclaimers, remedy limited to repair or refund |
| Governing law and disputes | law, courts or arbitration, seat, language, an escalation step before court |
| Unusual clauses | exclusivity, non-compete, non-solicitation, most favoured customer, unilateral change of terms, assignment without consent, audit rights, publicity, penalty clauses |

## Risk levels

- **High**: uncapped or one-sided liability or indemnity, automatic renewal with a notice longer than 90 days,
  transfer of the company's own IP, exclusivity or non-compete, unilateral right to change the terms, a law or court
  far from the company.
- **Medium**: a cap below 12 months of fees, payment beyond 60 days, a cure period under 15 days, no termination for
  convenience on a contract over one year.
- **Low**: drafting quality, a missing definition with little effect.

## Template

```markdown
# Review: <contract>, <other party>, <date>

- Company's side: ... | Governing law: ... | Value: ... per year | Term: ...
- Confidence overall: sure / likely / unsure | Lawyer needed: no / yes, because ...

## The three points to negotiate first
1. <clause>: <what to ask for, in one line>
2. ...
3. ...

## Clause table
| Clause | Quote | Risk | Why | Proposed wording | Confidence |
|---|---|---|---|---|---|

## Missing clauses
## Questions for the other party
## Points to be checked by a lawyer
```

## Mistakes to avoid

- Reviewing the main body and skipping the annexes or the documents incorporated by reference.
- Calling a clause "standard": say what it does for the company.
- Proposing wording that cites a law you were not given.

## Where it goes

`reviews/YYYY-MM-DD-<party>-<contract>.md` in your workspace; a `contract-review` knowledge document with the header
lines, the three points and the lawyer question; the contract added to `register.md` once signed.
