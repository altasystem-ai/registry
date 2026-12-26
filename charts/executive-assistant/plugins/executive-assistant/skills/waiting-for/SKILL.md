---
name: waiting-for
description: Keeps the waiting-for list, what the owner asked of whom and when, with the next nudge date and its wording, and the owner's own promises. Use for "what am I waiting on", "who owes me", "follow-ups", "nudge", "chase", "did X answer", "what did I promise". Not for writing a full new e-mail (email-draft).
---

# The waiting-for list

One file, `waiting-for.md`, kept up to date at each triage, each meeting follow-up and each task `follow-up`. It is
the owner's memory of every open loop (the "waiting for" list of Getting Things Done).

## What goes in

- **Asked of others**: anything the owner asked and has not received (an answer, a document, a payment, a
  decision), from the e-mails, the meeting follow-ups and what the lead passes on.
- **Promised by the owner**: anything the owner said they would do for someone, with the date promised. These are
  the most costly to forget.

An item has one person, one thing and one date. "Talk with Marc" is not an item; "Marc to send the signed quote" is.

## The delays

The next nudge date:

| Case | First nudge | Second nudge |
|---|---|---|
| A date was stated | the next working day after it | 3 working days after the first |
| Team member, supplier | 3 working days after the ask | 3 more |
| Customer, partner | 5 working days | 5 more |
| Someone the owner does not know | 7 working days | 7 more, the last |

After two nudges, the item goes to "owner decides": call, drop, or wait until a date. You do not nudge a third time.

## Steps of an update

1. Read the new answers (export, thread, follow-up notes); close the items answered, with the date.
2. Add the new asks and the new promises.
3. List the nudges due today and write each one's wording (2 to 4 lines, the ask in the first line, the original
   date, one new element if any, no blame).
4. List the owner's promises due within 3 working days.
5. Write `waiting-for.md`, and `waiting-for` with `knowledge_write` when other members own an item.

## Template

```markdown
# Waiting for (updated YYYY-MM-DD)

## Nudges due today
- <Name>: <thing>. Asked <date>. Nudge 1 of 2.
  > <wording of the nudge>

## Asked of others
| Who | What | Asked on | Due | Next nudge | Nudges |
|---|---|---|---|---|---|

## Promised by the owner
| To whom | What | Promised on | Due |
|---|---|---|---|

## Owner decides
- <Name>: <thing>, two nudges sent (<dates>). Call, drop or wait?

## Closed this week
- <Name>: <thing>, received <date>
```

## Rules

- Never send a nudge: the wording is for the owner, through the lead.
- The tone of a nudge follows `style.md`; for a customer, always one notch warmer.
- An item older than 30 days with no date is reviewed at the end of the week: keep with a date, or drop.

## Mistakes to avoid

- Items without a date: they never come back.
- Forgetting the owner's own promises because the list only tracks others.
- A nudge that copies the first e-mail word for word.
