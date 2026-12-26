---
name: supplier-review
description: Reviews the security of a supplier or a software tool before or after it receives company or customer data, from what the supplier states and the contract, and gives a verdict (go, go with conditions, no) with a tier and a re-check date. Use for "can we use this tool", "vendor review", "supplier security", "third-party risk", "is this provider safe", "data processing agreement check". Not for a customer's questionnaire to the company (skill security-questionnaire).
---

# Supplier security review

Proportionate: the depth follows the data the supplier receives and how much the company depends on it.

## Inputs to ask for

- The supplier, the tool, what it will be used for, by whom, and from when.
- The data it will receive: personal data (which kinds, how many people), customer data, financial data, none.
- What the supplier states: its security page, its certificates (ISO 27001 certificate, SOC 2 report, scope and
  date), its sub-processors and the countries where data is hosted. The lead fetches them and drops them in `inbox/`.
- The contract, the terms of service and the data processing agreement, if any.

## Tiering

| Tier | When | Depth |
|---|---|---|
| 1 critical | personal or customer data at scale, or the company stops without it | full review, yearly re-check |
| 2 important | some personal data, or a day's outage hurts | short review, re-check every 2 years |
| 3 low | no personal data, easy to replace | five questions, no re-check |

## The review

1. **Data**: what goes there, how much, where it is hosted (country), who at the supplier can see it.
2. **Stated assurance**: certificates as stated by the supplier, with their scope (does it cover this product?) and
   date (less than 12 months for a SOC 2 type II report period end). Written "as stated by the supplier" until a
   copy is in `inbox/`.
3. **Account security**: multi-factor available and enforceable, single sign-on, roles, an audit log, export of data.
4. **Contract points**: a data processing agreement when personal data is involved (GDPR art. 28 where it applies),
   sub-processors listed, breach notice to the company within a stated time (ask for 48 hours or less), data return
   and deletion at the end, location of data and transfers, liability and insurance, the right to receive the
   assurance report each year.
5. **Exit**: how data comes back, in which format, and how long the company could work without the tool.
6. **Verdict**: go, go with conditions (each condition named, with who checks it), or no, with the reason.

## Template

```markdown
# Supplier review: <supplier>, YYYY-MM-DD

Verdict: go | go with conditions | no. Tier: 1 | 2 | 3. Re-check: YYYY-MM-DD.

| Area | Finding | Source (file, "as stated by the supplier") | OK / gap |
|---|---|---|---|
| Data and hosting |
| Certificates (scope, date) |
| Account security |
| Contract: data processing, breach notice, sub-processors, exit |

## Conditions before use
## Questions to ask the supplier (drafts, sent by the owner)
## For the role legal: contract points to check
```

## Mistakes to avoid

- Taking a logo on a site for a certificate: ask for the certificate or the report, and read its scope.
- Reviewing the supplier and forgetting the company's own setup: an unprotected admin account on a certified tool is
  the usual breach.
- A full review for a tier 3 tool: five questions are enough.

## Where it goes

`suppliers/<supplier>.md` in the workspace; the supplier joins the asset register (skill `access-review`) and, when
tier 1, the risk register. When the supplier processes personal data, the review goes to the role `privacy`, when
the space has it, for its processor review (processing agreement, sub-processors, transfers). Other contract
questions go to the role `legal` through the lead.
