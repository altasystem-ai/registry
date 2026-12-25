---
name: members-register
description: Keeps the members register in order (categories, status active, due, lapsed or left, fee paid and date, consent, joining date) from the exports given, checks it against the statutes and the fees received, and plans the yearly renewal campaign (segments, dates, message drafts in two or three steps, follow-up, renewal rate). Use for "members list", "membership register", "who has paid", "renewal campaign", "membership fees", "lapsed members", "registre des adhérents", "campagne de réadhésion", "cotisations". Not for donors who are not members (skill donor-stewardship) nor for volunteers' rota (skill volunteer-programme).
---

# The members register and the renewal campaign

Members are the association: they vote at the general assembly, they pay the fees that keep it independent, and their
number is the first figure any partner asks. A register that is out of date makes the vote disputable and the renewal
campaign blind. This skill keeps one clean register and runs a short, polite renewal each year.

## Inputs to ask for

- The export of the members list (spreadsheet or membership tool), with its date and its columns.
- The export of fees received over the period (from the treasurer or the ledger), with payment date and amount.
- The statutes and internal rules: membership categories, who is a voting member, how one joins, leaves or is
  excluded, when the fee is due and when an unpaid member loses the right to vote.
- The setup: fees by category, renewal date (calendar year, school year, anniversary of joining), currency.
- Last year's campaign and its results, if any.

## Step 1: the register's columns

Keep only what the association needs, and say so in the register's header (data minimisation, to confirm with the
role `privacy` when the space has it):

```markdown
| Member ID | Name | Category | Voting | Joined | Fee period | Fee paid (date, amount) | Status | Contact consent | Notes |
|---|---|---|---|---|---|---|---|---|---|
```

- **Category** as written in the statutes (active, supporting, honorary, legal entity...). Never invent one.
- **Status**: `active` (fee paid for the current period or exempt by the statutes), `due` (period open, not yet paid),
  `lapsed` (grace period passed), `left` (resigned, excluded or deceased, with the date and the article applied).
- **Contact consent**: which messages the member agreed to receive, and the date. A member who said no to newsletters
  still receives the notice of the general assembly if the statutes require it.

## Step 2: the check

Compare the members export with the fees received, line by line, and list:

1. Payments with no member (a new member not yet entered, or a gift wrongly taken as a fee).
2. Members marked active with no payment for the period and no exemption.
3. Duplicates (same person twice, a couple counted as one when the statutes say two, or the reverse).
4. Missing required fields for the vote (category, joining date).
5. Members whose status changed without a recorded decision (an exclusion needs the procedure of the statutes).

```markdown
# Members register check, YYYY-MM-DD (export of YYYY-MM-DD, fees to YYYY-MM-DD)

| Category | Active | Due | Lapsed | Left this year | Total |
|---|---|---|---|---|---|

## Findings (count, then the lines concerned by Member ID)
## Questions for the board or the treasurer
```

## Step 3: the renewal campaign

Work back from the renewal date. A common rhythm, to adapt to the statutes and the size:

| When | Step | Who receives it |
|---|---|---|
| 4 weeks before | Announcement: the year's highlights in three lines, the fee, how to pay, the deadline | all members due |
| Renewal date | Reminder: one line on what membership makes possible, the link or way to pay | members not yet renewed |
| 3 to 4 weeks after | Last call: the date the voting right or the benefits stop, as the statutes say | members still due |
| After the grace period | Status set to lapsed; a short "we would be glad to see you back" message in the next campaign | lapsed |

Segments, each with its own first sentence:

- **First renewal** (joined in the last 12 months): the most likely to lapse; remind them what they joined for.
- **Long-standing members**: thank them for the years; ask if they would give time as well.
- **Members who gave time this year**: name the activity they helped with.
- **Lapsed last year**: one invitation, never more than one per campaign.

Each message draft: a subject line, at most 120 words, the fee and the deadline in figures, one way to pay, the
association's name and the person who signs. Fee amounts come from the setup or the general assembly's decision,
never from memory.

## Step 4: results

Renewal rate = members renewed for the new period / members active at the end of the last period, excluding those who
left by decision or death. Write it by category and segment, next to last year's if known. A falling rate goes to the
board with the three most likely reasons from the evidence (comments received, timing, fee change), each marked as
an observation, not a cause.

## Rules

- The register is the list the general assembly relies on: its date is written on every attendance sheet.
- A member is never excluded, and a fee never changed, by the register: those are decisions of the body the statutes
  name, recorded in `meetings/decisions.md`.
- Payment details of a person (bank account, card) never enter the register.
- Two reminders per campaign at most for the same person.

## Mistakes to avoid

- Counting supporters, donors and newsletter subscribers as members.
- Removing lapsed members from the file: keep them with their status and the date, for the history and the vote.
- A renewal message that reads like an invoice: it is an invitation to stay.

## Where it goes

`members/register-status-YYYY-MM-DD.md` and `members/renewal-YYYY.md` in the workspace, the campaign dates in
`calendar.md`, then a `membership-status` document with `knowledge_write` (counts by category and status, renewal
rate, next steps; no names), superseding the previous one.
