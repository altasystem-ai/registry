---
name: welcome-sequence
description: Writes an automatic e-mail sequence, first of all the welcome sequence (3 to 5 e-mails, one job each), and in the same way onboarding, abandoned cart or trial, post-purchase and win-back sequences, with the brief, each e-mail's subject, preview text, body and single call to action. Use for "write the welcome emails", "onboarding sequence", "cart reminder", "win-back emails", "drip". Not for the newsletter (skill newsletter) nor for deciding which sequences exist (skill lifecycle-map).
---

# An automatic sequence

## Inputs to ask for

- Which sequence, its trigger and its exit (from `lifecycle.md` when it exists).
- What was promised at signup (the form's words, a lead magnet, a first-order discount) and whether it is already
  delivered.
- The offer and the proof available: `offer`, `positioning`, `material` (testimonials, figures, stories).
- The incentive allowed, if any, approved by {{owner_display}}.
- The block `voice`. Read it before writing.

## The welcome sequence: one job per e-mail

| # | When | Job | Call to action |
|---|---|---|---|
| 1 | at once | deliver what was promised, say what will come and how often | get the item promised |
| 2 | day 2 | the story: why the company exists, who it is for | read or watch one thing |
| 3 | day 4 | proof: one customer, one result, one figure | see the product or the case |
| 4 | day 7 | the best entry offer, objections answered | first purchase or booking |
| 5 | day 10 to 14 (optional) | preferences: what to receive, how often | choose topics |

For other sequences keep the same discipline: cart (reminder, reassurance on the doubts, last call), onboarding (one
action per e-mail, in the order that leads to first value), win-back (we miss you, what is new, a reason to come back
or an easy way out).

## Steps

1. Write `brief.md`: trigger, exit, suppressions, goal, the job of each e-mail, the measure of success.
2. Write each e-mail in its own file: subject, preview text, body, one call to action, footer reminder (sender
   identity, postal address where the law asks for one, unsubscribe link).
3. Write the subject and preview text last, once the body is done. Give 3 subject variants for e-mail 1.
4. Read the sequence as a whole: no repeated opening, no two e-mails with the same job, the promise of e-mail 1 kept.

## Template, one e-mail

```markdown
# <Sequence> 2 of 4: <job in five words>

- Send: <delay after trigger> | Exit if: <event>
- Subject: ... (under 45 characters)
- Preview text: ... (40 to 90 characters, adds to the subject, never repeats it)
- Call to action: <verb + object> -> <destination page>

<Body: 50 to 150 words for a sequence e-mail, short paragraphs, one idea, written in the space's voice.>

Footer: sender, address, why this person receives it, unsubscribe.
```

## Rules

- One primary call to action per e-mail; a second link may point to the same place.
- Plain and scannable: first lines carry the point, one idea per paragraph, links on clear words, never "click here".
- Mobile first: most opens are on a phone; a 600 px single column, buttons at least 44 px high.
- Personalise with care: a first name with a fallback, never a field that may be empty.
- No false urgency, no "Re:" or "Fwd:" in a subject that is not a reply.

## Where it goes

`sequences/<name>/brief.md` and `sequences/<name>/01.md` to `05.md` in the workspace. The lead brings them to
{{owner_display}}, who builds the automation in the sending tool. Add a line to `lifecycle.md`.
