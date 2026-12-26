---
name: document-chase
description: Builds, each month, the list of documents expected from each client (bank statements, sales and purchase invoices, payroll, cash takings, loan and lease statements), matches it to what was received, writes the chase list by client and a reminder draft for each step of a three-step ladder, and flags the clients blocked. Use for "what is missing from the clients", "chase list", "document reminders", "relances des pièces", "who has not sent their documents". Not for anomalies in what was received (skill pre-accounting-review) or the year-end list (skill year-end-questions).
---

# The monthly document chase list and reminder drafts

Goal: by the firm's cut-off day, every client either sent its documents or received a clear, short reminder, and the
partner knows which clients block the month.

## Inputs to ask for

- The month, and the clients with a monthly or quarterly service (from `clients/register.md`).
- What was received for each client: the portal or folder listing, the exports placed in `inbox/`.
- The date and step of the last reminder sent to each client, and the firm's cut-off day for documents.
- The firm's own reminder wording, if it has one.

## Step 1: the expected list per client

Built once at onboarding and adjusted when the client changes. For a month:

| Expected | Rule |
|---|---|
| Bank statement of each account | every account, the whole month, opening balance equal to last month's closing |
| Card and payment platform statements | when the client uses them |
| Sales invoices or the sales register | numbering continues from last month |
| Purchase invoices | one per bank line over the amount the firm sets, or every line when none is set |
| Cash takings record | when the client takes cash |
| Payroll summary | when the client has staff and the firm does not run payroll |
| Loan, lease and financing statements | when a repayment appears |
| Anything announced | new contract, new vehicle, grant, insurance claim |

## Step 2: match

For each client: received, partial (what is missing, with the period), missing. Purchase documents are matched to
bank lines: a bank line with no document is listed with its date, payee and amount, so that the client can find it.

## Step 3: the chase list

```markdown
# Document chase YYYY-MM  (state at YYYY-MM-DD, cut-off YYYY-MM-DD)

State: n clients complete, n partial, n missing, n blocked (2 reminders without answer).

| Client code | Expected | Received | Missing | Last reminder (date, step) | Next step | Blocks |
|---|---|---|---|---|---|---|

## Reminder drafts
### <code>, step n
...
## Blocked clients: decision asked of the partner
```

## Step 4: the reminder ladder

| Step | When | Tone and content |
|---|---|---|
| 1. Friendly | 2 working days after the cut-off | the list of what is missing, the period, why it is needed, how to send it |
| 2. Firm | 7 days after step 1 | the same list, what it delays (the month's accounts, a return the firm prepares), the new date |
| 3. Partner | 7 days after step 2 | a draft for the partner to send or call: the consequence for the work agreed, the date after which the firm cannot meet its own dates |

Each draft:

- Opens with what is missing, in a list: document, period, amount when a bank line is concerned.
- Says how to send it, in one line.
- Uses the client's language and the firm's tone, no jargon, no blame.
- Never mentions a penalty or a tax consequence the firm did not state: that is for the accountant.

## Rules

- You draft; the firm sends. Each draft says "draft" at the top until the lead confirms it was sent, then the date
  and step are written in the chase list.
- A client blocked two months in a row goes on the workload board (skill `workload-board`) as "waiting on client".
- The `document-chase` knowledge document has counts and client codes only, never a client's bank line.

## Mistakes to avoid

- Asking again for a document already received: match before drafting.
- One long reminder with every month mixed: one list per period.
- A reminder that only says "documents missing" without the list.
