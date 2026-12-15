---
name: cold-sequence
description: Writes a cold outreach sequence for a segment or one account (e-mails and first messages on a professional network) and its send plan: short, plain text, one idea and one ask per message, each follow-up bringing new value. Use for "write a sequence", "cold email for", "first message", "follow-ups", "connection note", "rewrite this email". Not for answering a reply (reply-handling) nor for deciding the target (icp-signals).
---

# A cold sequence and first messages

## Inputs to ask for

- The segment or account, the tier, and the research (`research/<account>.md` for tier A).
- The blocks `offer`, `positioning`, `voice` and `material`; the block `outreach-rules` (sender, opt-out line, daily
  limit, countries).
- The channel: e-mail only, or e-mail plus a professional network.
- The ask: a 15 to 20 minute call, a reply, a resource. One ask for the whole sequence.

## The shape

Four to five steps over 14 to 21 days, each one able to stand alone:

| Step | Day | Channel | Purpose | Length |
|---|---|---|---|---|
| 1 | 0 | e-mail | the trigger, the pain, one ask | 50 to 90 words |
| 2 | 1 to 2 | network | connection note, no pitch | under 200 characters |
| 3 | 3 to 4 | e-mail, same thread | new value: a proof, a figure, a short case | 40 to 70 words |
| 4 | 8 to 10 | e-mail, new thread | another angle or another pain | 50 to 80 words |
| 5 | 14 to 21 | e-mail | the close: one line, permission to stop | under 40 words |

## Writing rules

- **Subject**: 2 to 5 words, lower case, looks internal ("hiring in support", "question on onboarding"). No
  clickbait, no "re:" on a first message, no emoji.
- **Opening**: about them (the first line from research). Never "I hope this finds you well", never "My name is".
- **Body**: one idea. Problem, then what changes, then one proof from `material`. No feature list.
- **Ask**: one question that can be answered in a word ("worth a 15 minute look?", "who owns this on your side?").
  Interest-based asks beat calendar links on a first message.
- **Plain text**: no image, no tracking pixel, no attachment, at most one link and none on step 1.
- **Reading level**: short words, sentences under 20 words, readable on a phone without scrolling.
- **Personalisation tokens**: only fields that exist in the list; a missing field must not leave a blank.
- **Footer of every e-mail**: sender's full name, role, company, postal address when the country requires it, and the
  opt-out line from `outreach-rules` ("Not relevant? Reply 'no' and I will not write again.").
- **Follow-ups**: never "just bumping this" or "did you see my email". Each one adds a fact, a proof or a new angle.

Frameworks that fit: Problem, Agitate, Solve for step 1; Before, After, Bridge for step 3; the Mom Test for the
questions (ask about their past and present, not about a hypothetical future).

## Template: `sequences/<segment-or-account>.md`

```markdown
# Sequence: <segment or account> (YYYY-MM-DD, status: draft | approved by the owner)

Target: <segment, tier, N accounts from accounts/...>   Ask: <...>   Sender: <from outreach-rules>

## Step 1, day 0, e-mail
Subject: ...
Body:
...
Footer and opt-out: ...

## Step 2 ... (same layout)

## Send plan
| Day | Mailbox | New contacts | Follow-ups | Total (limit N) |
|---|---|---|---|---|
Stop rules: a reply of any kind, a bounce, an opt-out, a meeting booked.

## Variants to test (one variable only)
A: subject "..."   B: subject "..."   Measured on: positive reply rate, 100 sends each at least.
```

## Before handing it over

- Every message read aloud: under 30 seconds.
- No claim missing from `material`; no promise of price, date or feature.
- Checked against `outreach-hygiene` (limits, opt-out, legal basis of the country).

## Where it goes

The file in `sequences/`, then `knowledge_write` of kind `outreach-sequence` with the target, the steps and the
send plan. The lead brings it to the owner, who sends or not.
