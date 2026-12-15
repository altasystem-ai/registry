---
name: data-protection
description: Handles the basics of personal data protection under the GDPR for a small company: the register of processing, the legal basis of each processing, the processor agreement checklist (article 28), a data subject request and its one-month deadline, a personal data breach and its 72-hour notification, and when an impact assessment is needed. Use for "GDPR", "privacy", "personal data", "DPA", "data processing agreement", "access request", "delete my data", "data breach", "leak", "DPIA". Not for the privacy notice of the site (commercial-terms), and not for a regulator's inquiry (lawyer).
---

# Data protection basics

When the role `privacy` (the data protection assistant) is in the space, the record of processing, the requests, the
breaches, the impact assessments and the processor register are kept by it: pass the task to it through the lead and
keep here only the contract side (the wording of a processing agreement, a national rule, what goes to a lawyer).
Without a `privacy` role, the sections below are done here.

First check that the GDPR applies: a company established in the EU or the EEA, or one that offers goods or services
to, or monitors, people there. The UK applies its own version with the same structure. Elsewhere, ask the lead for
the local law's text and do not transpose these deadlines.

## 1. The register of processing (article 30)

One line per processing activity, kept in `privacy/register.md`:

```markdown
| Processing | Purpose | Legal basis | People | Data | Sensitive data? | Recipients and processors | Transfers outside the EEA (safeguard) | Retention | Security measures | Owner |
|---|---|---|---|---|---|---|---|---|---|---|
```

Start from the usual ones of a small company: customers and invoicing, prospects and newsletter, website analytics
and cookies, recruitment, staff and payroll, suppliers, support tickets.

## 2. Legal basis (article 6)

One of six: consent, contract, legal obligation, vital interests, public task, legitimate interests. Rules: invoicing
is a legal obligation; serving a customer is the contract; marketing to new prospects is usually consent or
legitimate interests depending on the country and the channel (mark "to be checked" per country); legitimate
interests needs a written balancing test (purpose, necessity, balance). Sensitive data (health, religion, origin,
politics, union membership, sexual life, biometrics, genetics) needs an additional condition: flag it and send to a
lawyer if unusual.

## 3. Processor agreement checklist (article 28)

When a supplier processes personal data for the company, its agreement must say that the processor:

1. acts only on documented instructions, including for transfers outside the EEA;
2. binds its staff to confidentiality;
3. takes appropriate security measures (article 32), listed in an annex;
4. uses a sub-processor only with prior authorisation (specific or general with notice and a right to object), on the
   same terms, and stays liable for it;
5. helps the company answer data subject requests;
6. helps with security, breach notification and impact assessments;
7. deletes or returns the data at the end, at the company's choice;
8. gives the information needed to show compliance and allows audits.

Also present: subject matter, duration, nature and purpose, types of data, categories of people. Check also the
breach notice delay to the company (24 to 48 hours is good; "without undue delay" alone is weak), the list of
sub-processors and the transfer safeguard (standard contractual clauses or an adequacy decision).

## 4. A data subject request

Rights: access, rectification, erasure, restriction, portability, objection. Deadline: **one month** from receipt,
extendable by two more months for complex or numerous requests, with notice to the person within the first month.
Steps: log the date received; verify identity proportionately (never ask for more data than needed); search every
system of the register; prepare the answer; note exemptions to check with a lawyer. Write the due date in
`privacy/requests.md` and open a thread to the lead the same day.

## 5. A personal data breach

Clock: **72 hours** from becoming aware, to notify the supervisory authority, unless the breach is unlikely to result
in a risk to people. High risk to people: inform them without undue delay. Every breach goes in
`privacy/incidents.md`, notified or not. Prepare: what happened, when found, data and people concerned (numbers),
likely consequences, measures taken and planned, a contact. Open a thread to the lead immediately: the notification
is made by {{owner_display}}.

## 6. When an impact assessment is needed (article 35)

Likely high risk: two or more of these criteria usually mean yes: evaluation or scoring, automated decisions with
legal effect, systematic monitoring, sensitive data, large scale, matching datasets, vulnerable people (children,
staff, patients), new technology, a processing that blocks a right or a service. Prepare the questions; the
assessment itself is reviewed by a professional.

## Mistakes to avoid

- Counting one month from when the request was noticed rather than received.
- Waiting for a full picture before starting the 72-hour clock.
- Calling a supplier a processor when it decides the purposes itself.

## Where it goes

`privacy/` in your workspace; a `privacy-register` knowledge document with the register and the open deadlines, with
names reduced to a role (never a person's identity details).
