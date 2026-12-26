---
name: scope-change
description: Keeps the scope change log of each client (every request outside the signed scope, small ones included), classifies each request (in scope, swap, change, new engagement), sizes it in hours with the rate card, and drafts the change order with its effect on price, dates and the rest of the scope. Use for "scope creep", "they asked for one more", "is this in scope", "extra round of revisions", "change order", "amendment", "can we bill this", "out of scope". Not for the first estimate (skill scope-estimate) nor for re-planning one large project's baseline (role project).
---

# Scope creep log and change orders

Scope creep is rarely one big request; it is twenty small ones absorbed without a word. The log makes each of them
visible, and the change order turns the ones that matter into an agreed price and date, without a quarrel.

## Inputs to ask for

- The request as the client wrote it (an e-mail, a comment, a call note), with its date and who asked.
- The signed scope of work, its revision rounds and its exclusions.
- The hours already spent on the deliverable (timesheet export) and the rate card.

## Steps

1. **Log every request**, even the ones the agency will absorb: date, who asked, what, the deliverable concerned.
2. **Classify** against the signed scope, quoting the line:
   - **In scope**: the scope covers it; do it.
   - **Swap**: replaces something in scope of equal size; the client confirms what is dropped.
   - **Change**: adds work, a round beyond those included, a new format or version, or a change after approval.
   - **New engagement**: a different objective; it goes to a new brief (skill `brief-intake`).
3. **Size it**: hours per role (three points when large, skill `scope-estimate`), price at the rate card, effect on
   the delivery date and on other deliverables.
4. **Decide the treatment** to propose: absorb (goodwill, under a threshold set by the owner, logged with its value),
   swap, change order, or defer to the next period of a retainer.
5. **Draft the change order** when the treatment is a change: what is added, why it is outside the signed scope (the
   line quoted), hours and price, new dates, what stays unchanged, how to approve, and a reminder that the work starts
   once approved.
6. **Watch the total.** Absorbed requests add up: when their value passes the owner's threshold for the month or a
   share of the fee (often 10 %), say so in the thread and in the next client report.

## Template

```markdown
# Scope change log: <client>  (signed scope of <date>)
| # | Date | Asked by (role) | Request | Scope line | Class | Hours | Value at card | Treatment | State |
|---|---|---|---|---|---|---|---|---|---|
| C07 | YYYY-MM-DD | Marketing lead | Fourth round on the homepage | "two rounds included" | change | 6 | <amount> | change order | proposed |
**Absorbed this month:** <hours>, <value>; threshold <value>.

# Change order draft CO-<n>: <client>, <engagement>  (YYYY-MM-DD)
**Request.** <what was asked, by whom, when>
**Why it is a change.** The signed scope of <date> says: "<line>".
**What is added.** <deliverables, versions>
**Hours and price.** <hours per role> at the rate card of <date>: <amount>.
**Dates.** <new date, or no change>; <effect on other deliverables>
**Unchanged.** Everything else in the scope of <date>.
**Approval.** Work starts once the client approves this change order in writing.
```

## Quality checks

- Each class quotes the scope line it rests on; without a signed scope, the request is "to confirm".
- The tone of a change order is factual and short: no blame, no reproach.
- Price at the card; any goodwill is shown as its value, so the owner sees what is given.

## Limits

The agent never accepts or refuses a request on the agency's behalf and never sends a change order: the owner
decides and sends. Accepted change orders are given to the role `finance` for invoicing. Written in
`clients/<client>/changes.md`.
