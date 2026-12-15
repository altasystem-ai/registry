---
name: saved-reply
description: Writes or updates a saved reply (a canned response, a macro) for a frequent case, with the fields to fill and the cases where it must not be used. Use for "make a template for this", "saved reply", "macro", "we keep writing the same answer". Not for a public help article (skill help-article) nor for one customer's reply (skill reply-draft).
---

# A saved reply

A saved reply is an internal text the support desk adapts for a frequent case. It saves time and keeps answers the
same from one customer to the next. It lives in `replies/<slug>.md` and as a knowledge document of kind
`saved-reply`.

## When to write one

- The same reply was drafted 3 times or more in 30 days.
- The owner corrected the same point twice in drafts (write the correction into the saved reply).
- A new rule of the policy block changes what is said (update every saved reply that names it).

## Inputs to ask for

- The drafts or sent replies it comes from.
- The rule or the fact it rests on (policy block, `offer`, a help article).

## Template

```markdown
# <slug>: <the case in a few words>

Use when: <the exact situation, category and conditions>
Do not use when: <the cases that look similar but need another answer>
Rests on: <policy block line, help article>
Updated: YYYY-MM-DD

---
Hello {first_name},

<Acknowledge, adapted to the case: {what_happened}.>

<The answer. Link to help article: {help_link}.>

<Next step, with {due_time}.>

<Sign-off from the voice block>
---
Fields: first_name, what_happened, help_link, due_time
Must be adapted: the first sentence, always.
```

## Rules

- Fields in braces; every field is listed under `Fields`. A draft that still holds a brace is not handed over.
- The first sentence is always rewritten for the customer: a reply that reads as a template loses trust.
- "Do not use when" names at least one case. Typical: the customer is angry (skill `refund-complaint` first), it is
  the third contact on the case, the plan or the country changes the rule.
- At most 150 words of fixed text.
- A saved reply never carries an amount or a date that can change: it points to the policy block instead, and the
  draft fills the value from it.
- Name saved replies by case, not by answer: `refund-after-window`, not `refund-no`.

## Upkeep

- Each weekly review lists the saved replies used most and those not used in 90 days (candidates to remove).
- When a saved reply is used and the customer writes back with the same question, the reply is not clear: rewrite it.

## Result

The file in `replies/`, the knowledge document (kind `saved-reply`, `supersedes` when it replaces one), and a note to
the lead naming the cases it covers.
