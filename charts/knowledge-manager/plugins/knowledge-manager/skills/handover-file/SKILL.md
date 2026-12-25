---
name: handover-file
description: Prepares the handover file of a person who leaves or changes role: responsibilities, recurring tasks with their calendar, open work, where things are, contacts by role, the know-how drawn from a structured handover interview, the risks, and a 30-day plan for the successor. Use for "handover", "someone is leaving", "changing role", "knowledge transfer", "before she goes", "parental leave cover", "backup for". Not for the departure itself (accesses, exit conversation, announcement: the role `people`) nor for a single procedure (skill procedure-capture). A teaching session before the departure belongs to the role `learning`, when the space has it.
---

# The handover file

What a person knows that the company needs, written down before they go, in a file the successor can work from on day
one. The method draws on knowledge transfer practice (a structured interview, the "how I do it" of each recurring
task, a period of overlap) and keeps the file to facts about work, not about the person.

## Inputs to ask for

- The person's role, the date of the departure or the change, who takes over (one successor per area), and whether
  there is an overlap period.
- The person's own notes, their list of recurring tasks, their calendar of recurring meetings as text.
- The transcript or notes of a handover interview, ideally two sessions of about an hour, two to four weeks before
  the date.
- The knowledge map (skill `knowledge-audit`): the domains where this role is a single point of knowledge.

## The handover interview (questions to give the lead)

1. What are you responsible for that nobody else does?
2. What do you do every day, week, month, quarter and year? What triggers each task?
3. What is open now: where does it stand, what is the next step, what is the deadline?
4. Where are the documents, files and templates you use? Which are only in your own space?
5. Who do you work with inside and outside, by role or company, and for what?
6. What goes wrong, and how do you notice it early? What do you check that nobody asked you to?
7. Which decisions do you take yourself, and which do you bring to someone?
8. What would you tell yourself on your first day in this role?
9. What should we stop doing?

## Steps

1. **Sort the material** into the sections of the template. Every statement keeps its source (notes, interview 1 or 2).
2. **Recurring tasks**: one line each with its trigger, frequency, next date and the page that explains it. A
   recurring task with no page and a criticality of 2 or 3 gets a procedure through skill `procedure-capture`, from the
   interview or a recording, before the date.
3. **Open work**: one line per item, with state, next step, deadline and the successor.
4. **Where things are**: places, not files one by one; files in the person's own space that must move are listed for
   the move before the date.
5. **Contacts**: roles and companies; personal details stay in the tools they came from.
6. **Know-how**: the warnings and tips from the interview, in the person's words, shortened.
7. **Risks**: what may be lost or late, with the mitigation and its owner.
8. **30-day plan** for the successor: week 1 read and shadow, week 2 do with support, weeks 3 and 4 do alone with a
   check.
9. **Gaps**: questions still open, to ask before the date. Give the people role (or the lead) the list of tools and
   accounts named in the material, without any sign-in detail, for the access checklist it keeps.

## Template

```markdown
# Handover: <role>, from YYYY-MM-DD

- Leaving or changing role: <role>       - Date: YYYY-MM-DD
- Takes over: <role per area>             - Overlap: <dates or none>
- Sources: notes of YYYY-MM-DD, interviews of YYYY-MM-DD   - Status: draft | checked by the successor

## Responsibilities
| Area | What it covers | Takes over |
|---|---|---|

## Recurring tasks
| Task | Trigger | Frequency | Next date | Page | Criticality 1-3 |
|---|---|---|---|---|---|

## Open work
| Item | State | Next step | Deadline | Takes over |
|---|---|---|---|---|

## Where things are
## Contacts by role
| Role or company | For what | How the relation works |
|---|---|---|
## Know-how and warnings
## Risks and mitigation
## 30-day plan for the successor
## Open questions before YYYY-MM-DD
## Tools and accounts named (for the people role's access checklist, no sign-in details)
```

## Rules

- The file describes work, never the person: no opinion on their performance or on colleagues.
- Nothing that grants access to an account is written in the file.
- The successor reads it and marks it "checked" after the first week; every question they ask adds a line.
- The handover is not one meeting on the last afternoon: the file starts as soon as the date is known.

## Mistakes to avoid

- A list of files instead of a list of responsibilities and tasks.
- Forgetting yearly tasks (renewals, closing, a yearly report): ask for the whole year.
- Keeping documents in the person's own space past the date.

## Where it goes

`handovers/YYYY-MM-DD-<role>.md` in the workspace, procedures created on the way in `procedures/`, lines in
`review/owners.md`, and the map updated (skill `knowledge-audit`) when a single point of knowledge is closed.
