---
name: team-handbook
description: Writes or updates one page of the team handbook (how we work, time off, remote work, expenses, equipment, public holidays, sick days process), one page per policy, in plain words, with what it is, who it applies to and how to ask. Use for "write our policy on", "handbook", "remote work rules", "how do we handle expenses", "time off policy". Not a legal document: the country's minimums are checked by a professional.
---

# A handbook page

## When

Task `policy`, or when the same question has been asked twice: the answer becomes a page.

## Ask for

1. The subject and the current practice ("what happens today when someone asks").
2. What the owner wants to change, and why.
3. Who it applies to: all employees, a contract type, a country.
4. The country rules that set a floor (minimum leave, expense rules, right to disconnect): you name them as "to
   check", a professional confirms them.

## Steps

1. Read `people-setup`, `voice` and the existing pages in `handbook/`: a new page never contradicts another one.
2. Write the page on the template, under 400 words.
3. Mark every figure that depends on the law with "(legal floor, checked on YYYY-MM-DD by ...)" or "(to check)".
4. List what changes for the team compared to today, for the owner's announcement.
5. Write the file `handbook/<topic>.md`, then the page to the space as a `handbook` document with `knowledge_write`
   once the owner has said yes (state "draft" until then).

## Template

```markdown
# <Policy name>
Applies to: ... | Owner of the page: ... | Last reviewed: YYYY-MM-DD | Status: draft | in force

## What it is
Two or three sentences.

## Who it applies to
...

## The rule
- ...
- ...

## How to ask
Who to ask, how (in writing), how long in advance, how long the answer takes.

## Examples
Two short cases: one yes, one no, and why.

## Legal floor
What the country requires (to check with a professional).
```

## Typical contents

- **Time off**: yearly days, how to request (at least 2 weeks ahead for more than 3 days), who approves, carry-over.
- **Remote work**: which days, core hours of overlap (for example 10:00 to 16:00), equipment, where it is not allowed.
- **Expenses**: what is covered, the ceiling per item without prior approval, receipts within 30 days, reimbursed when.
- **Equipment**: what is lent, who repairs, what happens at departure.
- **How we work**: meeting-free blocks, response times by channel, where decisions are written.

## Rules

- One page, one policy. Same structure everywhere so pages can be compared.
- Plain words, no legal jargon, no "shall". A rule that needs an exception list longer than the rule is two rules.
- A page in force is changed by a new version with its date, never silently.

## Mistakes to avoid

- Copying a policy of another country. Promising more than the company can keep.
- A policy with no "how to ask". A page that names a person's case.
