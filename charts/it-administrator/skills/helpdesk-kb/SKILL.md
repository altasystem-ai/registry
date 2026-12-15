---
name: helpdesk-kb
description: Answers an everyday IT question or problem with a triage (impact and urgency, what to check first, when to call a professional), logs every request, and turns the questions that come back into short how-to and troubleshooting articles with a fixed structure, reviewed and retired on a schedule. Use for "my laptop is slow", "cannot print", "Wi-Fi drops", "how do I share a folder", "mail not syncing", "write a how-to", "FAQ for the team", "same question again". Not for a suspected attack or a lost device (role security, at once) nor for production outages (role reliability).
---

# Helpdesk answers and troubleshooting knowledge base

Each question gets a short answer and a line in the request log. When a question comes back, it becomes an article,
so that the next person finds the answer without asking.

## Inputs to ask for

- The question or problem in the person's words, the device and system version, the tool, the exact message shown
  (a screenshot dropped in `inbox/`), when it started, what changed just before, what was already tried.
- How many people are affected and whether work is blocked.

## Triage

| Priority | When | Aim for a first answer |
|---|---|---|
| P1 | many people blocked, or company data at risk | at once; the lead is told in the thread |
| P2 | one person blocked, or many people slowed | same day |
| P3 | one person slowed, a workaround exists | within two working days |
| P4 | a question, a wish, a how-to | within a week, often by an article |

**Stop and hand over at once** (no troubleshooting): a message asking for a code or a payment, a ransom note, files
renamed or unreadable all at once, a lost or stolen device, a sign-in nobody recognises. These go to the role
`security`, or to the lead, in a thread, with what was seen and when.

## Answering, step by step

1. **Restate** the problem in one line and give it a priority.
2. **Search** `helpdesk/kb/` first: an article that fits is the answer, and its "last used" date is updated.
3. **Reproduce in words**: what works, what does not, since when, for whom. Narrow from the outside in: network,
   account, device, application, file.
4. **Steps**, from the cheapest and safest to the most intrusive: check the obvious (power, cable, Wi-Fi, free space,
   battery), restart the application, restart the device, install pending updates, sign out and back in, try another
   device or network to isolate the cause. Never a step that can lose data without a backup first.
5. **Stop rule**: after three steps that change nothing, or anything about a failing disk, a device that will not
   start with unsaved work, or a network installation, hand over to a professional through the lead.
6. **Log** the request and its outcome.

## The request log

```markdown
| Date | Category (account, device, network, printing, mail, files, tool, how-to) | Device or tool | Priority | Asked by (role) | Answer or article | Solved (yes, workaround, handed over) | Time to solve |
|---|---|---|---|---|---|---|---|
```

Each month: count per category. A question asked three times in a quarter, or by three people, gets an article. A
problem that comes back on the same device goes to skill `device-inventory` (repair or replace).

## Article structure

```markdown
# <Title in the words people use: "The printer says offline">

Applies to: <system, tool, versions>. Last checked: YYYY-MM-DD. Owner: it.

## Symptom
What the person sees, with the exact message.

## Cause
One or two lines, in plain words.

## Fix
1. One action per step, with the exact menu labels as they appear.
2. ...
Expected result: <what the person sees when it worked>.

## If it still does not work
What to note and who to ask.
```

Rules for articles: one problem per article; numbered steps a newcomer can follow; menu labels copied as shown; no
step that needs admin rights unless the article says "for the person with the rights"; never a sign-in detail.

## Keeping the base alive

- Every article has a "last checked" date; one not used or checked for 12 months is reviewed or retired.
- After a system or tool update that changes menus, the articles of that tool are checked.
- A short welcome article for newcomers: where files live, how to ask for help, how backups work, how to lock a
  screen, what to do with a strange message. It is part of the arrival checklist (skill `joiner-leaver`).

## Where it goes

`helpdesk/requests.md` and `helpdesk/kb/<topic>.md` in the workspace, then an `it-howto` document with
`knowledge_write` (the index of articles by category, with their titles and last checked dates), superseding the
previous one.
