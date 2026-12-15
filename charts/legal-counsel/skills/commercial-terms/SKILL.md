---
name: commercial-terms
description: Checks or drafts the website and commercial texts of a small company (terms of sale, terms of service, privacy notice, cookie notice, site legal notice) against a checklist of mandatory mentions, verified per country where the company sells. Use for "terms and conditions", "terms of sale", "terms of service", "privacy policy", "cookie banner", "legal notice of the site", "what must our site show". Not for a negotiated contract with one customer (contract-review).
---

# Website and commercial terms

When the role `privacy` is in the space, the privacy notice and the cookie notice are drafted there from its record
(its skill `privacy-notices`); this skill then checks the terms of sale or service and the site legal notice, and
reads the privacy texts only to check that they match the terms.

## When to use

A site or an app goes live, the company starts selling in a new country, a new offer changes the price model, or the
texts have not been reviewed for 12 months.

## Inputs to ask for

1. The current texts, as files, and the pages where they appear.
2. Who the customers are: consumers, businesses, or both (the rules differ a lot).
3. The countries of sale, and the company's own country (`legal-setup`).
4. What is sold: goods, digital content, services, subscriptions; and how payment and delivery work.

## Steps

1. Build the checklist for each country from the texts the lead gives (the consumer code, the e-commerce law, the
   regulator's guidance). The lists below are the usual headings, not the law: each item is marked "verified" only
   against a text given, else "to be checked for <country>".
2. Go through each text, mark present, missing or wrong, and quote the line.
3. Propose the missing wording from `clauses.md` or as a draft marked for review.

## Usual mandatory mentions

**Site legal notice**: company name and legal form, registered office, registration number, share capital where
required, VAT number, publisher and host, contact (an address, not only a form).

**Terms of sale, to consumers**: identity of the seller; main features of the product; total price with taxes and
delivery costs; payment, delivery and performance terms and dates; the right of withdrawal (in the EU, 14 days in most
cases, with its exceptions and a model form) or its absence; legal guarantees of conformity; after-sales service;
duration and termination of subscriptions, and how to cancel as easily as to subscribe; complaints handling and a
consumer mediator where required; governing law (it cannot deprive a consumer of the protection of their own
country's mandatory rules).

**Terms of service, to businesses**: scope, price and indexation, payment terms and late fees, service levels,
liability cap, data protection roles, suspension, termination, changes to the terms with notice, law and courts.

**Privacy notice**: controller identity and contact; data protection officer if any; purposes and legal basis for
each; legitimate interests stated; recipients; transfers outside the EEA and safeguards; retention periods; the rights
and how to use them; the right to complain to the supervisory authority; whether data is required and why; automated
decisions.

**Cookie notice**: which cookies and trackers, their purpose, their lifetime, the parties that set them; consent
before any non-essential cookie; refusing as easy as accepting; consent can be withdrawn at any time.

## Template

```markdown
# Terms check: <site or offer>, <countries>, <date>

| Text | Mention | Status (present, missing, wrong) | Quote | Proposed wording | Verified against |
|---|---|---|---|---|---|

Open points for a lawyer: ...
```

## Mistakes to avoid

- Copying another company's terms: their offer, their law and their risks differ.
- One text for consumers and businesses without separating the rules.
- A privacy notice that lists purposes the register does not have, or the reverse.

## Where it goes

`reviews/YYYY-MM-DD-terms-<country>.md` in your workspace; a `legal-memo` knowledge document when a point needs a
lawyer; the privacy notice checked against the `privacy-register`.
