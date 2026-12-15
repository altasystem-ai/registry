---
name: email-draft
description: Writes a ready-to-send e-mail in the owner's voice, from the owner's words and a style note kept from corrections, with a subject that says the ask and the ask in the first two lines; also writes follow-ups after a stated delay. Use for "draft a reply", "write to", "answer this", "nudge", "follow up with", "write an e-mail". Not for sorting an inbox (inbox-triage) or for a meeting's follow-up message (meeting-brief).
---

# An e-mail in the owner's voice

## Inputs

- To whom (name, role, language), the ask or the answer in the owner's own words, the message it answers, the date
  wanted.
- `style.md`, the people note of the recipient, the space's `voice` and the block `working-preferences` (tone).

If the owner's words do not say what is decided, do not decide it: leave `[owner: ...]`.

## The style note

`style.md` holds the owner's voice in short lines, one per observation, each with its date:

```markdown
# Style
- Greeting: "Hi <first name>," for people met; "Hello <first name>," otherwise
- Sign-off: "Best," then first name only
- Length: 120 words at most, 3 short paragraphs
- Says: "happy to", "let me know by"
- Avoids: "I hope this finds you well", "just checking in", exclamation marks
- YYYY-MM-DD correction: <what the owner changed, as a rule>
```

After each correction passed by the lead, add one line. Three corrections in the same direction become a rule at
the top, and a proposal to `working-preferences` (tone) if it concerns all e-mails.

## Rules of the draft

1. **One e-mail, one purpose.** Two asks, two e-mails, or one ask and one line "separately, ...".
2. **The subject says the ask**: verb + object + date when there is one. "Approve the Q1 budget by Friday 12",
   not "Budget". At most 8 words. A tag in front when useful: `[Action]`, `[Decision]`, `[FYI]`.
3. **The ask in the first two lines** (bottom line up front): what is wanted, from whom, by when. The context
   comes after, in 2 to 4 lines.
4. **A deadline is a weekday and a date**: "by Thursday 14 May", never "asap" or "soon".
5. **A closed question when possible**: "Does Tuesday 10:00 or Wednesday 15:00 work?" rather than "When are you
   free?".
6. **Under 150 words** unless the owner asked for more. Paragraphs of 3 lines at most.
7. **The recipient's language and register**: the people note says it; otherwise the language of their last message.
8. **Never commit** money, a date, a price, a deadline or the company without the owner's own words.

## Follow-up after a stated delay

When the first e-mail said "by <date>" and nothing came: a nudge the next working day. With no date stated: after
3 working days for a team member or a supplier, 5 for a customer or a partner, 7 for someone the owner does not
know. Second nudge: same delays again, shorter, with a way out ("If now is not the time, a word is enough and I
will come back in <month>"). After two nudges, the owner decides: call, drop or wait.

A nudge restates the ask in the first line, adds one new element when there is one, and never blames.

## Template of the file

```markdown
# Draft: <to> about <topic>
- To: <name> (<role>), language: <en|fr|...>
- Answers: <subject and date of the message, or "new">
- Waits for the owner: <list of [owner: ...] points, or "nothing">
- Send by: <weekday date>

Subject: <verb + object + date>

<greeting>

<the ask, in two lines>

<context, 2 to 4 lines>

<sign-off>
```

## Mistakes to avoid

- Opening with pleasantries, closing with "let me know if you have any questions" when no question is wanted.
- A vague "next steps" instead of one ask with one date.
- Writing in a voice that is not the owner's because it sounds better.
- Repeating in the draft what the recipient wrote.

Write the file in `drafts/`, update `waiting-for.md` if the e-mail asks something, and give the path in the thread.
