---
name: interview-prep
description: Writes the interview brief for a spokesperson: the journalist and the publication, three core messages with proof for each, likely and hard questions with answers, bridging lines, what is off limits, and the rules of attribution. Use for "prepare an interview", "media training", "a journalist wants to talk", "podcast", "panel", "brief the founder". Not for a written opinion piece (thought-leadership) or a crisis statement (crisis-statement).
---

# Preparing an interview

## Inputs to ask for

- The journalist, the publication, the format (print, radio, video, podcast, live or recorded), the length, the date.
- The subject as announced, and what the journalist asked for exactly.
- The journalist's last five articles, fetched by the lead: their angle, their tone, the questions they like.
- The spokesperson, and the topics they may speak on from `press-setup`.
- The `core-messages`, the off-limits topics, and any news or controversy in the sector this month.

## Steps

1. **Read the journalist**: what they will want from this interview (a figure, a trend, a conflict, a person).
2. **Choose three messages** for this interview, each one sentence, each with one proof (figure and source, or a
   short example a listener can picture).
3. **List the questions**: 8 to 12 likely ones, and the 3 to 5 hardest (money, failures, competitors, layoffs, a
   past mistake, a customer complaint). Write an answer of 2 to 3 sentences for each: the honest answer first, then
   the bridge to a message.
4. **Bridging without dodging**: answer the question asked, then bridge. "I can't share that figure, what I can say
   is ..." is fine; ignoring the question is not.
5. **Off limits**: the topics the spokesperson will not discuss, and the sentence to say so politely.
6. **The rules of attribution**: everything said can be printed. Nothing is ever truly off the record; "on
   background" and "off the record" are agreed before speaking, not after, and only with a journalist who has kept
   such agreements before.
7. **After**: what to send (figures, images), and a reminder that asking to approve the article is not done;
   checking quoted figures may be offered.

## Brief template

```markdown
# Interview brief: <publication>, <journalist>, <date and time>

Format: <print / radio / video / podcast>, <length>, <live / recorded>
Spokesperson: <name>. Subject announced: ...
The journalist: <beat, angle of recent articles, what they will look for>

## Three messages
1. <message>. Proof: ...
2. ...
3. ...

## Likely questions
| Question | Answer (2 to 3 sentences) | Bridge to |
|---|---|---|

## Hard questions
| Question | Honest answer | Bridge to |
|---|---|---|

## Off limits
<topic>: "<polite sentence>"

## Remember
Nothing is off the record. Short answers, one idea each, a figure the listener can remember.
Never "no comment": say why the answer cannot be given.
Follow-up to send: ...
```

## Mistakes to avoid

- A brief of 10 messages: the spokesperson will remember none. Three.
- Answers that read well but cannot be said aloud: read each one at speaking pace, under 30 seconds.
- Preparing only easy questions: the hard ones are where interviews go wrong.

## Where it goes

`interviews/YYYY-MM-DD-<publication>.md`. If a message changed, update the `core-messages` document. The lead brings
the brief to {{owner_display}} and the spokesperson.
