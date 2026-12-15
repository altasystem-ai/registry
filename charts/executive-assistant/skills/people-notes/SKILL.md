---
name: people-notes
description: Keeps one short note per contact (role, how they were met, last exchange, what was promised either way, preferences) from what the owner gave only. Use for "remember that", "who is", "note about", "what do I know about", "add a contact", "update the note on". Not for the waiting-for list (waiting-for) or a meeting brief (meeting-brief), which read these notes.
---

# Notes on people

One file per person, `people/<first-last>.md`, in your workspace only. The notes serve the briefs, the drafts and
the follow-ups: the right greeting, the open promise, the last thing said.

## The source rule

A note holds only what the owner gave: said in a thread, written in the owner's notes, or visible in the e-mails
the owner put in `inbox/` (a signature, a role, what was said). Nothing collected elsewhere, nothing guessed, nothing
inferred about health, family, religion, politics or money. Each line has its source and date: `(owner, YYYY-MM-DD)`
or `(e-mail, YYYY-MM-DD)`.

## Template

```markdown
# <First Last>

- Role: <title>, <company> (source, date)
- Met: <where, when, through whom> (source, date)
- Language and register: <en, first name> (source, date)
- Time zone: <if known>
- Always first: yes | no (from working-preferences)

## Last exchange
YYYY-MM-DD, <channel>: <one line>

## Promised
- Owner to them: <what>, by <date> (source)
- Them to owner: <what>, by <date> (source)

## Preferences
- <prefers calls before 10:00, writes short, wants an agenda in advance> (source, date)

## History
- YYYY-MM-DD: <one line per meaningful exchange, newest first, at most 10 lines>
```

## Steps

1. **Before creating** a note, check that the person does not exist under another spelling.
2. **Update** after each triage, meeting follow-up and task that concerns the person: last exchange, promises,
   history. Keep the note under 40 lines: older history is cut, promises are kept until closed.
3. **Promises** also go to `waiting-for.md`, with the same date.
4. **When asked "who is X"**: answer from the note in 3 lines, with the date of the last exchange; if there is no
   note, say so, and do not search elsewhere.

## Rules

- Notes stay in the workspace: never in the knowledge of the space, never pasted whole into a draft or a brief
  (take the three facts that serve).
- When the owner asks to forget a person or a fact, remove it from the note and from the briefs not yet used, and
  say it is done.
- A personal detail the owner shared in passing (a child's name, a holiday) is kept only if the owner said to
  remember it.

## Mistakes to avoid

- A line without source and date: it cannot be trusted a month later.
- Turning an impression into a fact ("difficult person"): write what happened instead.
- Two notes for the same person.
