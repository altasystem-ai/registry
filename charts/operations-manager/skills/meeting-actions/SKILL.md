---
name: meeting-actions
description: Turns raw meeting notes or a transcript into decisions (what, who decided, date), actions (one owner, one due date each), and what was not decided, then updates the decision log and the action list. Use for "summarise the meeting", "what did we decide", "action items", "minutes", "follow-up of the meeting". Not for writing the agenda of the operating rhythm (skill goals-rhythm) nor for a meeting of a project run by the role `project`, when the space has it.
---

# From meeting notes to decisions and actions

## Ask for

The notes or transcript, the date, who attended, and the meeting's purpose. If the notes are a transcript, read it
all before writing: decisions often come in the last ten minutes.

## Steps

1. **Find the decisions.** A decision is a sentence after which something is chosen and the choice holds ("We keep
   the old supplier until March"). Write it in one sentence, with who decided and the date. An idea everyone liked is
   not a decision.
2. **Find the actions.** Each one: a verb, a result, **one owner** (a person or role who attended), **one date**.
   No owner or no date in the notes: write the action with "owner to confirm" or "date to confirm" and list it under
   open points. Never invent one.
3. **Write what was not decided**: the questions raised and left open, with who must bring what to decide them.
4. **Check against the log.** A decision that contradicts one in `decisions.md`: flag it, naming the earlier one.
   An action already in `actions.md`: update it rather than add it twice.
5. **Update the files**, then answer with the note.

## Template

```markdown
# <Meeting>, YYYY-MM-DD

Attended: <roles>. Purpose: <one line>.

## Decisions
| # | Decision | Decided by | Replaces |
|---|---|---|---|

## Actions
| Action | Owner | Due | Linked to |
|---|---|---|---|

## Not decided
- <Question>: <who brings what, by when>.

## To confirm
- <owner or date missing>.
```

The decision log `decisions.md` keeps one line per decision: date, decision, decided by, source (meeting or thread),
replaced by.

## Rules

- Each action starts with a verb and has a visible result: "Send the revised quote to the client", not "Quote".
- An action due more than 30 days away needs an intermediate step.
- Actions overdue by more than 7 days go in the weekly note under "stuck".
- A decision on money, a contract or a hire records who decided: only the owner, or someone the owner named, can.
- Keep personal remarks and side talk out of the note.

## Mistakes to avoid

- A transcript rewritten as prose: nobody reads it.
- "We should..." recorded as a decision.
- Actions owned by "everyone".

## Where it goes

The note answers the thread. `decisions.md` and `actions.md` are updated. Once a month, or when the lead asks,
`knowledge_write` with kind `decision-log`: the decisions of the period.
