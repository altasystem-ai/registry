---
name: processor-review
description: Decides whether a supplier is a processor, a separate controller or a joint controller for the personal data it receives, checks its data processing agreement against GDPR Article 28(3) point by point, checks transfers outside the EEA and their safeguard, and keeps the register of processors and sub-processors with their countries and the notice of changes. Use for "DPA", "data processing agreement", "processor", "sub-processor", "sub-processor list changed", "is this tool GDPR compliant", "transfer to the US", "SCCs", "sous-traitant". Not for the security review of the supplier (role security) or the negotiation of other contract clauses (role legal).
---

# Processors, agreements and the sub-processor register

The company stays responsible for what its processors do with the data. The review answers three questions: what is
the supplier's role, does the agreement hold what Article 28 requires, and where does the data go.

## Inputs to ask for

- The supplier, the service, what it will do with which personal data, about which people, from when.
- Its data processing agreement (or the terms that contain one), its list of sub-processors with countries, its
  statement on transfers. The lead drops them in `inbox/`.
- The record lines concerned (skill `processing-record`).
- The security review of the supplier, when the role `security` has made one.

## Step 1: the role

| Role | Sign | Consequence |
|---|---|---|
| Processor | acts only for the company, on its instructions, for its purposes | Article 28 agreement required |
| Separate controller | decides its own purposes (a bank, an accountant under its professional duties, a carrier, a social network for its own ads) | no Article 28 agreement; each answers for itself; the notice names it as a recipient |
| Joint controller | decides purposes and means together with the company | Article 26 arrangement, with its essence made available to people |

A supplier may be processor for one part and controller for another (for example, its own product analytics): write
both.

## Step 2: the agreement (Article 28(3))

| # | The agreement says the processor | Clause | OK / gap |
|---|---|---|---|
| 0 | Subject matter, duration, nature and purpose, types of data, categories of people, the company's rights and duties | | |
| a | processes only on documented instructions, including for transfers | | |
| b | binds its staff to confidentiality | | |
| c | takes the security measures of Article 32 (an annex that names them) | | |
| d | uses sub-processors only with prior authorisation (specific, or general with notice of changes and a right to object), on the same terms, and stays liable | | |
| e | helps answer data subject requests | | |
| f | helps with security, breach notification, impact assessments and prior consultation | | |
| g | deletes or returns all data at the end, at the company's choice, and deletes copies | | |
| h | provides the information to show compliance and allows audits, and says when an instruction breaks the law | | |

Also check: notice of a breach to the company within a stated time (24 to 48 hours is good; "without undue delay"
alone is weak, since the company's own 72 hours run from its awareness); the period of notice for new
sub-processors and how to object; where the data is hosted and from where it is accessed (support from another
country is a transfer); what happens on change of control or insolvency.

Gaps go to the role `legal` (or to the lead when the space has none) as a list of clauses to ask for. You do not
negotiate or accept terms.

## Step 3: transfers outside the EEA (Chapter V)

For each country where data is stored or accessed from: an adequacy decision of the European Commission (the list
and its scope, such as a certification framework a US company must belong to, are "to confirm" from the current
text); otherwise standard contractual clauses with a transfer impact assessment, binding corporate rules, or a
narrow derogation of Article 49 (never for a regular transfer). Write the safeguard per sub-processor. A transfer with
no safeguard goes to a professional.

## The register

```markdown
# Processor register, version N, YYYY-MM-DD

| Processor | Service | Role | Record refs | Data and people | Agreement (version, date, signed) | Breach notice time | Hosting and access countries | Transfer safeguard | Sub-processor notice (days, how) | Security review (role security, date) | Next review |
|---|---|---|---|---|---|---|---|---|---|---|---|

## Sub-processors
| Processor | Sub-processor | Service | Country | Safeguard | Added (date notified) | Objection deadline |
|---|---|---|---|---|---|---|

## Changes and objection deadlines open
```

When a processor announces a new sub-processor, log it the day it arrives, write the objection deadline, and open a
thread to the lead with a recommendation (no objection, ask questions, object).

## Note for the thread

```markdown
Processor review: <supplier>, YYYY-MM-DD
Role: processor / separate controller / joint controller.
Agreement: complete / gaps (<points>). Transfers: <countries, safeguard>.
Recommendation: use / use after <conditions> / do not use. Decided by {{owner_display}}.
For the role legal: <clauses to ask for>. For the role security: <questions>.
```

## Mistakes to avoid

- Calling every supplier a processor: an accountant or a bank usually decides its own purposes.
- Reading the supplier's marketing page instead of its agreement.
- Forgetting that remote access from another country is a transfer.
- Letting an objection deadline for a new sub-processor pass unseen.

## Where it goes

`processors/<supplier>.md` and `processors/register.md` in the workspace; the register as a `processor-register`
document with `knowledge_write` when it changes; the record lines get the processor's name.
