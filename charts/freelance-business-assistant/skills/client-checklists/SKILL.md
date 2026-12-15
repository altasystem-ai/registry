---
name: client-checklists
description: Prepares the onboarding checklist of a new client (signature, deposit, purchase order, kick-off agenda, accesses, communication rhythm, data handled, first invoice date) and the offboarding checklist at the end of a mission (deliverables handed over, accesses returned, final invoice, feedback, case study permission, archive, next contact date). Use for "new client", "kick-off", "onboarding", "starting with", "end of mission", "offboarding", "wrap up", "handover to the client". Not for running the mission itself (role project when present).
---

# Client onboarding and offboarding checklists

The first week sets the client's expectations; the last week decides whether there is a next mission, a referral and
a case study. Both are checklists, ticked with a date, kept in `clients/<client>/`.

## Inputs to ask for

- The signed proposal or contract, the statement of work, the start or end date.
- Who the contacts are (roles), who approves deliverables, who pays the invoices.
- The tools and accesses the mission needs or used, the documents exchanged, whether personal data is handled.

## Onboarding, step by step

1. **Paper before work**: contract or proposal signed, deposit invoice drafted (skill `time-to-invoice`), PO number
   received when the client uses them, the client's billing details checked against the contract.
2. **Kick-off**: an agenda drafted (template below), sent by the owner before the meeting.
3. **Accesses**: the list of what the owner needs (tools, files, people), who grants it, by when; each access is
   personal to the owner, never a shared account.
4. **Rhythm**: the channel, the weekly or fortnightly check-in, the response time each side can expect, the
   approval delay for deliverables (from the statement of work).
5. **Data**: if the mission handles personal data of the client's customers or staff, flag it: a data processing
   agreement may be needed (role `privacy` or `legal` through the lead, or a professional).
6. **Calendar**: milestones, invoice dates and the first check-in in the week plan (skill `week-capacity`).

```markdown
# Onboarding: <client>, start YYYY-MM-DD

| # | Item | Owner of the item | Due | Done |
|---|---|---|---|---|
| 1 | Proposal or contract signed | client | | |
| 2 | Deposit invoice issued / paid | owner / client | | |
| 3 | PO number, billing contact | client | | |
| 4 | Kick-off held | both | | |
| 5 | Accesses granted (list) | client | | |
| 6 | Check-in rhythm agreed | both | | |
| 7 | Data processing question answered | owner | | |
| 8 | Milestones and invoice dates in the plan | Karim | | |

## Kick-off agenda (45 to 60 minutes)
1. Goal and measure of success, in the client's words
2. Scope reminder: deliverables, not included, change requests
3. Plan and milestones; what is needed from the client and when
4. Contacts, channel, rhythm, approvals
5. Risks seen today; next two weeks
```

## Offboarding, step by step

1. **Deliverables**: final versions handed over, the acceptance recorded (date, by whom), source files transferred as
   the contract says.
2. **Accesses**: every access of the list given back or removed, asked of the client in writing; the owner's copies
   of client files kept or deleted as the contract says.
3. **Money**: final invoice drafted, expenses rebilled, the receivables checked to zero.
4. **Feedback**: three questions drafted (what worked, what to change, would they recommend and to whom).
5. **Proof**: ask whether the client agrees to a case study, named or anonymised, and to a quote; record the answer.
6. **Next**: a date to get back in touch (a follow-up need seen during the mission, a review in three or six months),
   added to `pipeline.md` as a lead from a former client.
7. **Archive**: the mission folder, the time log, the lessons for the offer sheet.

```markdown
# Offboarding: <client>, end YYYY-MM-DD

| # | Item | Done | Note |
|---|---|---|---|
| 1 | Deliverables accepted (date, by whom) | | |
| 2 | Source files transferred as agreed | | |
| 3 | Accesses returned or removed (list) | | |
| 4 | Client files kept or deleted as agreed | | |
| 5 | Final invoice issued; receivables at zero | | |
| 6 | Feedback asked; answers saved | | |
| 7 | Case study and quote: agreed / anonymised only / refused | | |
| 8 | Next contact date in the pipeline | | |
| 9 | Lessons for the offer and the rate | | |
```

## Quality checks

- No work starts in the plan before items 1 and 2 of the onboarding, unless {{owner_display}} wrote otherwise.
- Every access in the onboarding list appears in the offboarding list.
- The case study permission is recorded as the client's own words, with the date.

## Limits

- You draft the messages and the agenda; {{owner_display}} sends them and holds the meetings.
- When the space has the role `project`, it runs the mission between the two checklists; when it has the role
  `success`, it may own the relationship after the mission.
- Accesses are listed by tool and role; you never note sign-in details.
- Write in `clients/<client>/`.
