---
name: supplier-vetting
description: Checks a new or current supplier before the company depends on it (financial and delivery reliability, references, samples and a trial order, certifications as stated by the supplier, dependency risk and a second source for anything critical) and writes the supplier file. Use for "can we trust this supplier", "onboard a supplier", "new vendor", "check this company", "second source", "we depend too much on". Not for comparing prices between offers (rfq-compare) nor for the quarterly performance score (supplier-scorecard).
---

# Supplier checks and onboarding

## Inputs to ask for

- The supplier's name, country, what it would supply, the expected annual spend.
- What it sent: company registration, recent accounts if any, references, certificates, insurance certificate,
  samples, terms of sale.
- For a current supplier: the order and delivery history, the defects and claims.

## Steps

1. **Risk level of the purchase** (Kraljic matrix): spend (low or high) x supply risk (few sources, long lead time,
   specific item). Strategic (high spend, high risk) and bottleneck (low spend, high risk) items get the full check; price-driven (high spend, low risk) and routine items a light one.
2. **Identity and finance**: registration number and date, legal form, years in business, size (staff, turnover),
   latest accounts if published, any late payment or legal proceedings the lead can find. Under two years old or
   with falling turnover: ask for a deposit-free trial and shorter commitments.
3. **References**: two or three customers of a similar size. Questions to give the owner: on time in full rate, how a
   problem was handled, would they choose it again.
4. **Certifications as stated**: write "stated by the supplier" next to each (ISO 9001, ISO 14001, a product mark, a
   food or safety approval), with the certificate number and expiry. Verification on the issuer's register is asked
   of the lead.
5. **Samples and trial order**: samples checked against each must-have of the need, with the measures; then a trial
   order of 1 to 3 months of need before any volume commitment.
6. **Dependency**: share of the company's spend in that category going to this supplier, and share of the supplier's
   turnover the company represents (over 30 % either way is a risk to name). For a critical item (listed in
   `purchasing-setup`), name a second source, qualified or to qualify, and its lead time.
7. **Verdict**: approved, approved after trial, or not approved, with the reasons.

## Template

```markdown
# Supplier: <name>

- Country, registration, since: ...    Supplies: ...    Annual spend expected: ...
- Category risk (Kraljic): routine / price-driven / bottleneck / strategic
- Verdict: approved / after trial / not approved, YYYY-MM-DD

## Checks
| Check | Found | Source | Status (ok / to confirm / risk) |
| Finance | | | |
| References | | | |
| Certifications (stated by the supplier) | | | |
| Samples against must-haves | | | |
| Trial order | | | |

## Dependency
Share of our category spend: ...    Our share of its turnover (estimate): ...
Second source: ... (qualified / to qualify, lead time ...)

## Terms as quoted
Prices, MOQ, lead time, payment terms, Incoterm, warranty, validity.

## History
| Date | Event | Source |
```

## Rules

- A supplier's bank details are never copied into its file; a change of bank details announced by email is a fraud
  signal, said first in the thread.
- A single source for a critical item is acceptable only with a written reason and a safety stock covering the time
  to qualify another source.

## Where it goes

`suppliers/<supplier>.md`, updated at each order, claim and review. Its score feeds `supplier-scorecard`.
