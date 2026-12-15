---
name: client-onboarding
description: Opens a new client's file at the firm: the client card, the identification checklist of the firm's own procedure (identity, beneficial owners, activity, risk level set by the accountant), the engagement checklist (scope of services, engagement letter from the firm's template, letter to the previous accountant, access to documents, opening balances), and the plan of the first month. Use for "new client", "onboarding", "open the file", "engagement letter checklist", "client takeover", "know your client", "lettre de mission". Not for the monthly documents (skill document-chase) or the dates (skill client-deadlines).
---

# A new client's onboarding file and engagement checklist

Goal: on the day the first documents arrive, the firm knows who the client is, what it was asked to do and not to do,
what the previous accountant hands over, and what is still missing before work starts.

## Inputs to ask for

- The client's name, legal form, registration number, activity, address of the business, period end, and who the
  contact person is (by role in the files the firm shares).
- The services agreed and their frequency: bookkeeping (monthly, quarterly), annual accounts, tax returns, payroll,
  advisory. What is explicitly not included.
- The firm's own onboarding procedure: its client identification checklist and its engagement letter template
  (from the role `legal` when the space has it). Without them, use the generic lists below and mark them "generic,
  to align with the firm's procedure".
- The previous accountant's name if any, the last annual accounts, the last trial balance, the tax returns of the
  last period.

## Step 1: the client card

One card per client in `clients/<code>/onboarding.md`. The code is short and stable (for example the first letters
of the name and a number) and is the only name used in knowledge documents.

| Field | Content |
|---|---|
| Code, legal form, registration number | |
| Activity and its usual specifics (stock, cash takings, foreign sales, seasonal) | |
| Period end, accounting basis, currency | |
| Tax registrations as stated by the client and its documents | each "as stated", until the accountant checks it |
| Services agreed, frequency, not included | from the engagement letter |
| Partner and preparer (roles) | |
| How documents arrive (portal, shared folder, paper) and by which day of the month | |

## Step 2: the identification checklist

Accounting firms are subject to anti-money-laundering duties in many countries (customer due diligence: identify the
client and its beneficial owners, understand the nature and purpose of the business, keep the evidence, monitor the
relationship). The checklist is the firm's; the generic version is:

| Item | Received | Date | Note |
|---|---|---|---|
| Identity of the client (company extract or identity document for a sole trader) | yes / no | | |
| Identity of each person who signs for the client | | | |
| Beneficial owners: who owns or controls the business, above the threshold the firm's procedure states | | | |
| Nature of the business, source of the funds put in, expected size and flows | | | |
| Risk level of the client | set by the responsible accountant, never by you | | |
| Date of the next review of the file | from the firm's procedure | | |

Identity papers are listed as received or missing; they are not copied into this file or any other. A doubt about a
client is written in a thread to the lead and nowhere else.

## Step 3: the engagement checklist

1. **Scope** written in plain words: what the firm does, what the client does (keep the documents, send them by the
   agreed day, answer questions, approve the accounts), and what is not included.
2. **Engagement letter**: prepared from the firm's template, with the services, the fees as the firm states them, the
   period covered and the client's duties. A compilation of accounts is a different engagement from an audit or a
   review: the letter says which one, as the firm's template does. Status: drafted, sent by the firm, signed. Work does
   not start before the signed date, unless the partner records otherwise.
3. **Previous accountant**: in many professional bodies, the incoming accountant writes to the outgoing one before
   accepting. Prepare the draft letter from the firm's template; it asks for professional reasons not to accept, and
   for the hand-over items (last accounts, trial balance, fixed asset register, open tax matters, carried forward
   amounts). Status: drafted, sent, answered.
4. **Access**: how the client sends documents, which read-only exports the firm will receive (bank, sales, payroll),
   who at the firm holds them. No sign-in detail is written anywhere: the firm keeps its own access.
5. **Opening balances**: the closing trial balance of the previous period, tied to the last signed accounts. A
   difference is listed with its amount and goes to the accountant.

## Step 4: the first month's plan

- The documents expected each month for this client (it feeds skill `document-chase`).
- The dates of the client (it feeds skill `client-deadlines`): only the ones the firm gives.
- The first review of an export (skill `pre-accounting-review`), with its date.

## Template

```markdown
# Onboarding: <code>  (opened YYYY-MM-DD)

State: identification n of n items, engagement letter <status>, previous accountant <status>, opening balances <tied / difference>.
Missing before work starts: <list>.

## Client card
## Identification checklist
## Engagement checklist
| Item | Status | Date | Owner (role) | Note |
## Opening balances
## First month's plan
## Questions for the partner
```

## Rules

- The client is accepted by the responsible accountant. You report what is complete and what is missing.
- Nothing is started for a client whose engagement letter is not signed, unless the partner says so in writing.
- Update `clients/register.md` and, at the end, the `client-portfolio` document (counts by kind and service, files
  still incomplete by code).

## Mistakes to avoid

- A scope that says "accounting" without saying which returns, which frequency and what is excluded.
- Starting from the client's own figures instead of the previous signed accounts.
- Keeping a copy of an identity document in a working file.
