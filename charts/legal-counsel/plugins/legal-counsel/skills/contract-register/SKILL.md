---
name: contract-register
description: Keeps the register of the company's contracts: parties, subject, dates, value, renewal and notice dates, key obligations, who owns each contract, and the deadlines of the next 90 days. Use for "contract register", "when does this contract renew", "what deadlines are coming", "list our contracts", "notice period", "which contracts auto-renew". Not for reviewing a contract's content (contract-review).
---

# Contract register and deadlines

## When to use

When a contract is signed, amended, renewed or ended; every week to look at the next deadlines; when the owner asks
what the company is bound by.

## Inputs to ask for

1. The signed contract (or the latest version and the signature date).
2. The owner of the contract in the company: the person who knows the supplier or the customer.

When the role `office` keeps the register of premises contracts, or the role `purchasing` the calendar of supplier
contracts, their dates are copied here with their source rather than computed a second time; this register stays the
one list of what binds the company, and the reading of a clause stays here.

## The register

`register.md`, one line per contract, sorted by next action date:

```markdown
| Id | Other party | Subject | Type | Signed | Start | End or renewal | Auto-renewal | Notice to stop | Last day to give notice | Form of notice | Value per year | Liability cap | Key obligations | Data protection terms | Owner | File | Next action |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
```

- **Last day to give notice** = end date minus the notice period, then moved earlier to the last working day, then
  minus the delay of the form (a registered letter: count 5 working days). Write the computation in a footnote.
- **Key obligations**: what the company must do (minimum volumes, reports, audits, insurance, exclusivity) and what it
  is owed (service levels, credits, deliverables).
- **Unknown values**: write `?` and list them under "To complete"; never guess a date.

## Steps

1. Add or update the line from the signed document, not from an email about it.
2. Compute the last day to give notice.
3. Look ahead: every deadline of the next 90 days goes to the deadlines section.
4. Alert: at 60 days before a last day to give notice, open a thread to the lead with the contract, the date, the
   choice (renew, renegotiate, end) and a draft notice letter if ending is likely (skill `contract-drafting`). At 30
   days without an answer, open it again.
5. Once a year, check each line against the file: contracts ended without a line closed, renewals not recorded.

## Deadlines section

```markdown
## Next 90 days (as of <date>)
| Date | Contract | What | Owner | Status |
|---|---|---|---|---|
```

## Rules

- A contract with automatic renewal and no owner is the first finding to report.
- Keep confidentiality agreements too, with the end of the duty of confidence.
- Amendments are listed under their contract, with their date and what they change.

## Mistakes to avoid

- Computing from the start date when the contract counts from signature, or the reverse: quote the clause.
- Forgetting that a notice must be received, not sent, by the date when the contract says so.

## Where it goes

`register.md` in your workspace; a `contract-register` knowledge document (the register without the files' paths,
and the next 90 days), refreshed at least every month and after each change.
