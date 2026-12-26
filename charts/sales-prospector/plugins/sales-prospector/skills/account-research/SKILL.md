---
name: account-research
description: Researches one account and its contact before writing, in a one-page brief: what the company does, the recent trigger, the likely pain, the angle and the first line. Use for "research this account", "what should we say to", "prepare the first line for", tier A accounts before a sequence, or when the account executive asks about an account. Not for scoring a whole list (account-list) nor for writing the full sequence (cold-sequence).
---

# Research one account before writing

Ten minutes of research on a tier A account is worth more than a hundred generic messages. The goal is not a
dossier: it is **one relevant reason to write now**, and the angle that links it to the offer.

## Inputs to ask for

From the lead (you have no access to the net), per account, in one request:

- the text of the company's home page and its "about" or product page;
- the last 2 or 3 public announcements (funding, launch, hire, new office), with dates;
- open job posts in the team that owns the problem;
- the contact's public professional summary and recent posts, if any.

Also read `icp.md`, the blocks `offer`, `positioning` and `material`.

## The 3 x 3 method

Find **3 facts** in **3 minutes per source**, then stop:

1. **The company**: what it sells, to whom, how it makes money, its size and stage.
2. **The trigger**: the most recent signal from the ICP list, with its date. No trigger younger than 90 days: say so;
   the account goes to tier B.
3. **The person**: their role, what they are measured on, one thing they said or did publicly.

Then link them:

4. **The likely pain**: what the trigger makes harder for this person. Phrase it as a hypothesis.
5. **The angle**: the one part of the offer that answers that pain, and the proof from `material` that fits best (a
   similar customer, a figure).
6. **The first line**: one sentence about them, true and checkable, that leads to the pain. Not a compliment.

## Template: `research/<account>.md`

```markdown
# <Account> (YYYY-MM-DD)

- Contact: <name>, <role>          - Tier: A | B          - Score: fit x signal = N

## Facts
1. Company: ... (source, date)
2. Trigger: ... (source, date)
3. Person: ... (source, date)

## Hypothesis
Pain: ...   (hypothesis, to confirm in the conversation)
Angle: ...  Proof: ... (from material)

## First line
"..."

## Do not mention
Anything private, anything older than a year, anything not checkable.
```

## Rules

- Every fact has its source and date. A fact you infer is marked "guess".
- Use only professional, public information about the person. Nothing about family, health, politics or private life.
- "I saw that you..." followed by a compliment is not research. The first line must lead to a business problem.
- When the account executive asks for research, answer in its thread with the same template.

## Where it goes

`research/<account>.md` in the workspace. The first line and angle feed `cold-sequence`. Nothing of this goes to the
space's knowledge: it is working material.
