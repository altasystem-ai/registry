---
name: request-triage
description: Sorts an incoming customer request: category, impact and urgency, priority P1 to P4, who must act, the time the first answer is due, and the next step. Use when new requests arrive, "sort these", "what is urgent", "triage the inbox", "who should handle this". Not for writing the reply itself (skill reply-draft) nor for a bug report (skill bug-escalation).
---

# Sorting an incoming request

Every request gets one line in `queue.md` and a case file before any reply is drafted. Triage takes a minute per
request; if it takes longer, the request is two requests: split it.

## Inputs to ask for

- The message as received, the channel and the time it arrived (the clock of every target starts there).
- What is known of the customer: plan or order, earlier cases (search `cases/` by reference).
- The response targets in the block `customer-support/policy`. If the block is empty, use the defaults below and
  say so in the note to the lead.

## Steps

1. **Read twice.** Once for what the customer asks, once for what they need (often different: "how do I export" may
   mean "I am leaving").
2. **Category**, one only: `question` (how to), `problem` (something does not work as expected), `bug` (the product
   is wrong), `incident` (many customers hit the same failure now), `billing` (invoice, payment, refund), `account`
   (access, data, deletion), `feedback` (idea, feature request, praise), `complaint` (unhappy with the company),
   `other`.
3. **Impact**: one customer, several, all. **Urgency**: can they work or buy at all? Is money, data or a deadline at
   stake today?
4. **Priority** from the matrix below.
5. **Who acts**: support alone (a known answer), the owner (money outside policy, legal, press), product (bug,
   feature), success (an account at risk). Name one owner of the next step.
6. **Due time** of the first answer: arrival time plus the target, counted in support hours from the policy block.
7. **Signals** to flag in one word each: `churn` (cancel, leave, competitor), `legal` (lawyer, consumer body, data
   request), `public` (review site, social media), `repeat` (third contact on the same case), `vip`.

## Priority matrix (impact x urgency)

| | Blocked now | Hindered | Can wait |
|---|---|---|---|
| All or many customers | P1 | P2 | P3 |
| Several customers | P2 | P2 | P3 |
| One customer | P2 | P3 | P4 |

Default first response targets, when the policy gives none: P1 within 1 hour, P2 within 4 support hours,
P3 within 1 working day, P4 within 2 working days. Any `legal` or `public` signal raises the priority one step.

## Template, one line of `queue.md`

```markdown
| ref | received | customer | category | priority | signals | who acts | first answer due | state |
| C-0142 | 2026-12-14 09:12 | Marie (Pro plan) | billing | P3 | churn | owner | 2026-12-15 09:12 | draft ready |
```

## Rules

- Priority is about impact and urgency, never about how loud the message is. An angry P4 stays P4, with care.
- Three or more reports of the same failure within a day make an `incident`: open a bug report at once.
- A security issue, a data leak or an account taken over is P1 whatever the count.
- Spam and sales pitches are closed with category `other` and no reply drafted.

## Mistakes to avoid

- Two categories for one request (the weekly counts become wrong).
- A due time counted in calendar hours when the policy says support hours.
- Losing the second question in a long message: list every question the customer asked.

## Result

`queue.md` updated, one case file per request, and a note for the lead: how many, how many P1 and P2, what is due
first, and what needs the owner.
