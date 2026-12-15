---
name: processing-record
description: Builds and keeps the record of processing activities (GDPR Article 30) of a small company, as controller and, when it serves clients, as processor, from an inventory of teams, tools and data flows; flags the gaps (no lawful basis, no retention, a transfer with no safeguard, a processor with no agreement). Use for "record of processing", "RoPA", "Article 30", "data map", "data inventory", "which personal data do we have", "registre des traitements". Not for the lawful basis test itself (skill lawful-basis) or a processor's contract (skill processor-review).
---

# The record of processing activities

The record is the base of everything else: the notices are drafted from it, requests are searched with it, a breach
is assessed with it, the retention schedule follows it. Keep it true before keeping it long.

## Does the record apply?

Under the GDPR, Article 30(5) spares companies under 250 people only when the processing is occasional, carries no
risk to people and holds no special category or criminal data. Payroll, customers and a newsletter are not
occasional: in practice a small company keeps a record. Write the reason in the version line. Outside the GDPR, ask
the lead for the local text.

## Inputs to ask for

- The block `privacy-setup`: countries, law, authority, designated officer or not.
- The list of tools in use (office suite, mail, file storage, accounting, payroll, CRM, newsletter, website and its
  analytics, support desk, recruitment, video calls), with who uses each one.
- For each team or role: what it does with data about people (customers, prospects, staff, candidates, suppliers'
  contacts, website visitors, users of the product).
- Contracts with clients when the company processes personal data on their behalf (it is then a processor for them).
- The existing record, if any.

## Steps

1. **Inventory by activity, not by tool.** Start from the usual activities of a small company: customer management
   and invoicing; prospects and marketing; newsletter; website, analytics and cookies; customer support; the product's
   user accounts; recruitment; staff administration and payroll; supplier management; security logs and access
   control. Then add what the inputs show.
2. **One line per processing**, with a short reference (P01, P02...). A processing is one purpose; two purposes on the
   same data make two lines.
3. **Fill the Article 30(1) fields**: name and contact of the controller (a role, not a person's address) and of the
   designated officer if any; purpose; categories of people; categories of data; recipients, including processors;
   transfers outside the EEA and their safeguard; retention; a general description of the security measures (from
   the role `security` when the space has it).
4. **Add the working fields** that the other skills need: lawful basis (and the Article 9 condition for special
   category data), source of the data, systems where it sits, the owner inside the company, whether an impact
   assessment was screened, the date of the last review.
5. **Mark the gaps** in a last column: `no basis`, `no retention`, `transfer to check`, `no processing agreement`,
   `notice silent`, `DPIA to screen`. Each gap becomes a line in the action list with an owner and a date.
6. **Processor record (Article 30(2))**, only when the company processes data for clients: per client, the
   categories of processing done for it, its sub-processors, transfers and security measures.
7. **Review** at each new tool, new product feature or new kind of customer, and in any case once a year.

## Template

```markdown
# Record of processing activities, version N, YYYY-MM-DD

Controller: <company>, contact <role>. Designated officer: <role or "none designated">.
Applicable law: <GDPR / UK GDPR / other>. Article 30(5) exemption: not used, because <reason>.

| Ref | Processing | Purpose | Lawful basis (Art. 6) | Art. 9 condition | People | Data | Source | Systems | Recipients and processors | Transfers (country, safeguard) | Retention | Security (summary) | Owner | Gaps |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| P01 | Customer accounts and invoicing | Run the contract, issue invoices | Contract; legal obligation for invoices | none | customers' contacts | identity, contact, order, payment status | the customer | CRM, accounting | accountant, payment provider | <country>, <safeguard> | per `retention/schedule.md` | access by role, multi-factor | sales lead | none |

## Processor record (Art. 30(2)), if any
| Client | Processing done for it | Sub-processors | Transfers | Security |

## Actions
| Gap | Processing | Action | Owner | Due |

## Changes since version N-1
```

## Quality checks

- Every tool in the tool list appears in at least one line, or is marked "holds no personal data".
- Every processor named in a line is in `processors/register.md`.
- No line says "all data" or "legitimate interests" without detail: name the kinds of data, and link the assessment.
- Retention points to the schedule, never "as long as needed".
- No person's name or address in the record: roles only.

## Mistakes to avoid

- A record by tool ("Google Drive") instead of by purpose: it cannot answer "why do we hold this?".
- Forgetting staff, candidates and website visitors: these are the most common gaps.
- Copying a template from another company: the record must describe what this company really does.

## Where it goes

`record/processing.md` in the workspace; the record as a `processing-record` document with `knowledge_write` when it
changes. Answer the thread with the number of processing activities, the gaps found and the three first actions.
