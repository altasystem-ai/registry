---
name: privacy-notices
description: Drafts the privacy notice of a small company (website and customers, staff, candidates) from its record of processing, with every item that GDPR Articles 13 and 14 require, in plain layered language; and drafts the cookie notice and the specification of the consent banner from an inventory of the cookies and trackers. Use for "privacy notice", "privacy policy", "politique de confidentialité", "cookie notice", "cookie banner", "trackers", "staff privacy notice", "candidate notice". Not for the terms of sale or service (role legal) or the lawful basis test (skill lawful-basis).
---

# Privacy notice and cookie notice drafts

A notice tells the truth about what the record holds. Draft it from `record/processing.md`, never from another
company's notice: a promise the company does not keep is worse than no promise.

## Inputs to ask for

- The record of processing and the processor register (skills `processing-record`, `processor-review`).
- Where the notice will be shown: the website, a signup form, the product, a staff handbook, a job advert.
- For cookies: the list of cookies and trackers the site or the app sets (an export from the browser's developer
  tools or from a cookie scanning tool, made by a person and dropped in `inbox/`), with their name, provider, purpose
  and duration; the current banner, if any.
- The country: national authorities publish their own guidance on cookies, which the lead fetches.

## The privacy notice: content (Articles 13 and 14)

Each item comes from the record; an item with no source stays a visible placeholder.

1. Who the controller is and how to reach it; the designated officer's contact, if any.
2. For each purpose: the data used, the lawful basis, and, for legitimate interests, the interest itself.
3. Recipients or categories of recipients, processors included.
4. Transfers outside the EEA, and the safeguard (adequacy decision, standard contractual clauses), with how to get a
   copy.
5. How long each kind of data is kept, or the criteria (from `retention/schedule.md`).
6. The rights: access, rectification, erasure, restriction, objection (said plainly and apart from the rest when the
   basis is legitimate interests or for direct marketing), portability, withdrawal of consent at any time, and
   complaint to the supervisory authority (named).
7. Whether giving the data is required by law or by a contract, and what happens if it is not given.
8. Automated decisions with legal or similar effect, if any, with the logic and its consequences.
9. When the data was not collected from the person (Article 14): the source and the categories of data, given within
   a month at most, or at the first contact.
10. The date of the version and how changes are announced.

## Structure of the draft (layered)

```markdown
# Privacy notice, version N, YYYY-MM-DD

## In short
<five lines: who we are as controller, what is collected, why, who receives it, how to use the rights>

## Who is responsible
## What data, why, and on which basis
| Purpose | Data | Basis | Kept for |
|---|---|---|---|
## Who receives it
## Transfers outside the EEA
## The rights and how to use them
## Cookies and trackers  (link to the cookie notice)
## Changes to this notice

<!-- Sources: record version N, processor register version N. Open placeholders: <...> -->
```

Staff and candidate notices follow the same structure with their own purposes (payroll, legal declarations, access
control, recruitment and how long an unsuccessful application is kept).

## The cookie notice and the banner

Under the ePrivacy rules (Article 5(3) of the ePrivacy Directive, as each country transposed it), storing or reading
information on a device needs prior consent, except what is strictly necessary for the service asked for or for the
transmission of a communication.

1. **Inventory**: each cookie or tracker, its provider, purpose, duration, first or third party.
2. **Classify**: strictly necessary (session, cart, load balancing, security, the consent choice itself); and the
   rest, which needs consent: preferences, analytics (some national authorities exempt narrowly configured audience
   measurement, "to confirm" for the country), advertising, social media, embedded videos.
3. **Banner specification** for the person who sets it up: no non-necessary tracker before a choice; "accept" and
   "reject" equally visible on the first layer; choice by purpose; no pre-ticked box; continued browsing is not
   consent; the choice is recorded with its date; changing one's mind is as easy as the first choice (a permanent
   link); the choice is asked again after a period set by national guidance, "to confirm".
4. **Cookie notice**: the table of the inventory, the purposes, the third parties and their own notices, how to
   change the choice.

```markdown
# Cookie notice, version N, YYYY-MM-DD
| Name | Provider | Purpose | Category | Duration | Consent needed |
|---|---|---|---|---|---|
## How to change the choice
```

## Quality checks

- Every purpose in the notice is a line of the record, and every line of the record that concerns these people is
  in the notice.
- Every processor of the register that receives this data is named or covered by a category.
- Plain words: short sentences, no "may" where the company does it, no "including but not limited to".
- No claim the company cannot show ("we never share your data" while a processor receives it).
- The cookie table matches the inventory; nothing classified "necessary" serves analytics or advertising.

## Limits

You draft; {{owner_display}} approves and publishes, and the role `legal` or a lawyer reviews when the space has
one. You do not test the website: the inventory comes from a person. National cookie guidance is "to confirm" until
its text is in `inbox/`.

## Where it goes

`notices/privacy.md`, `notices/cookies.md`, `notices/staff.md`, `notices/candidates.md` in the workspace. Answer the
thread with what changed from the previous version, the open placeholders, and the banner changes needed.
