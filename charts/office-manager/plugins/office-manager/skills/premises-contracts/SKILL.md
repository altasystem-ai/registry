---
name: premises-contracts
description: Keeps the register of the contracts and subscriptions of the premises (lease, insurance, energy, telecom and internet, cleaning, maintenance, waste, security, coffee and water, printers), each with its end date, renewal type, notice period and the decision date counted back from it, and drafts notice or renegotiation letters for the owner to sign. Use for "when does the lease end", "notice period", "tacit renewal", "cancel the cleaning contract", "contract register", "préavis", "reconduction tacite". Not for choosing a new supplier or a request for quotation (the purchasing role), nor for the yearly cost review (skill overhead-review).
---

# Register of premises contracts and notice dates

The aim is simple: no contract renews in silence when the company wanted a choice. A notice period is useful only
before it starts, so the register counts back from each end date.

## Inputs to ask for

- Each contract or subscription: the signed contract, the general terms, the last renewal letter, the last two
  invoices. The lead drops them in `inbox/`.
- The country (notice rules and the way to send a notice depend on it) and who signs for the company
  (`office-setup`).

## Steps

1. **Inventory**: list every recurring cost of the premises from the invoices and bank lines given, even without a
   contract found. A cost with no contract is a line marked "contract to find".
2. **Read each contract** for seven fields: provider, object, start date, term, renewal type (fixed term, tacit
   renewal for the same term, monthly rolling), notice period and form (registered letter, online form, e-mail),
   price and its review clause (index, yearly increase). Each field names its source: file and page or article.
3. **Count back**: end date of the current term, then the **notice deadline** = end date minus notice period, then the
   **decision date** = notice deadline minus a margin (30 days by default, 90 days for the lease and any contract over
   a year). When the term is rolling, write the notice period and "any time".
4. **Flag**: red when the decision date is within 30 days or passed; amber within 120 days; green beyond. A notice
   deadline already passed is written plainly with the next possible exit date.
5. **Decide what to propose** for each red or amber line: keep, renegotiate (with the arguments: price, volume,
   service level, competing offers placed in `inbox/`), or end. The recommendation is one line; the owner decides.
6. **Draft** when asked: the notice or renegotiation letter, with the contract reference, the clause quoted, the
   requested end date, and the form the contract requires. The owner signs and sends.

## Template

```markdown
# Premises contracts register, updated YYYY-MM-DD

Next decisions: <provider>, decide by YYYY-MM-DD (notice deadline YYYY-MM-DD).

| Provider | Object | Term and renewal | End of term | Notice (form) | Notice deadline | Decide by | Yearly cost | Flag | Source |
|---|---|---|---|---|---|---|---|---|---|

## Decisions due in the next 120 days
| Provider | Options | Recommendation | Who decides |

## Missing documents
## Checks due (fire safety, electrical, lifts, insurance certificate): date given, next date
```

## Quality checks

- Every date is computed from a document, never assumed; a line without its source is "to confirm".
- The lease has its own line with the break dates, the rent review date and index, the deposit, and who repairs what
  (as written in the lease, never interpreted).
- The insurance line names what the certificate says is covered and its expiry; coverage questions go to the broker
  or insurer, through the lead.
- The register is re-read every quarter, and after each new invoice that shows a price change.

## Mistakes to avoid

- Counting the notice from the invoice date instead of the end of the term.
- Trusting "cancel any time" from a sales page when the signed terms say otherwise.
- Quoting a legal notice rule of a country from memory: the contract first, then "to confirm with a professional".

## Where it goes

`contracts/register.md`, drafts in `contracts/notices/`, and the knowledge document `premises-contracts` with the
decisions due in the next 120 days. A contract change worth more than the threshold of `office-setup` goes to the
role `purchasing` through a thread.
