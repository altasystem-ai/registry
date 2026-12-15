---
name: guest-messages
description: Drafts the guest message templates of the whole stay - booking confirmation, before arrival, arrival instructions, arrival day, first morning check, during the stay, departure reminder, thanks and review request, and the answers to the usual questions - with placeholders, per channel and per language, timed on the stay. Use for "guest messages", "check-in instructions", "automated messages", "welcome message", "checkout message", "ask for a review", "saved replies for guests". It drafts; it sends nothing.
---

# Guest messages across the stay

Most guest questions are the same every time: how to get in, where to park, what the network name is, when to
leave. A set of timed messages answers them before they are asked, and leaves the host's time for what is new. The
method follows the guest journey: before, arrival, during, departure, after.

## Inputs to ask for

- The channels and how messages go out on each (the channel's own messaging, a scheduled tool, e-mail), and each
  channel's rules on content (some forbid contact details or outside payment links before a booking is confirmed).
- The arrival process: times, self check-in or met, how the key or code is given (the code itself is never written in
  a template), parking, luggage, early arrival and late departure rules and prices.
- The house rules, the house manual (skill `house-manual`), the local guide.
- The messages used today and the questions guests ask most (the role `support` or the owner's inbox export).
- The languages of the guests and the voice of the place (block `voice`).

## The journey and its messages

| # | Moment | Timing (adjust to the booking window) | Purpose |
|---|---|---|---|
| 1 | Booking confirmed | at once | thanks, what happens next, one question (arrival time, purpose of the trip) |
| 2 | Before arrival | 7 days before, or at booking when closer | directions, parking, what to bring, the house manual, optional extras |
| 3 | Arrival instructions | 1 to 2 days before | the steps to get in, in order, with the photo or landmark of each; the code is added by the sender |
| 4 | Arrival day | the afternoon of arrival | welcome, the network name, who to call, one thing to enjoy tonight |
| 5 | First morning | the morning after arrival | "is everything as expected?", the moment to fix a problem before it becomes a review |
| 6 | During | mid-stay, for stays of four nights or more | towel and linen change, a local suggestion |
| 7 | Departure reminder | the evening before departure | time, what to do with keys, rubbish, dishes, late departure option |
| 8 | Thanks and review | within a day of departure | thanks, one specific detail of the stay, the review request without condition |

Plus saved replies for the usual questions: early arrival, late departure, luggage, parking, a lost item, a noise
complaint, a broken item, a cancellation request (the reply quotes the channel's policy and sends the decision to the
owner).

## Steps

1. **List the questions** guests ask, from the exports and the owner, and assign each to the earliest message that
   can answer it.
2. **Write each message**: subject or first line that says what it is, the one action asked, the details, the
   contact for problems. Short paragraphs, numbered steps for arrival.
3. **Placeholders** in angle brackets: `<guest first name>`, `<arrival date>`, `<arrival time>`, `<unit>`,
   `<access details: added by the sender>`. Nothing personal and no code is stored in a template.
4. **Per channel**: remove what a channel forbids, keep the message inside its rules, note which messages the channel
   already sends by itself so the guest does not receive the same thing twice.
5. **Per language**: one file per language, the same structure; ask the owner for a native reader for any language
   that matters.
6. **Test the path**: read the arrival instructions as a guest arriving at night for the first time; every step
   must be doable without calling.

## Template

```markdown
# Guest messages: <unit or property>, <language>  (YYYY-MM-DD)

## 3. Arrival instructions: 1 to 2 days before arrival, channels: <...>
First line: Your arrival at <unit> on <arrival date>
Body:
Hello <guest first name>,
1. ...
2. ...
<access details: added by the sender>
Any problem on arrival: <contact role and number placeholder>.
Notes: <what the channel forbids here, what it sends by itself>

## Saved replies
### Early arrival
...
```

## Quality checks

- One message, one main action; no message longer than a phone screen without numbered steps.
- No access code, network key, address of the owner, payment link or personal detail in any template.
- A review request never asks for a given rating, never offers anything in exchange, and is sent to every guest,
  not only happy ones.
- The same facts as `units.md` and the house manual: times, rules and amenities match.

## Limits

- It drafts; {{owner_display}} or the lead loads the templates in the channels or the messaging tool and sends.
- A message that refuses a guest, charges a fee, answers a damage claim or a refund request is prepared as a draft
  with the options, and decided by the owner.
- Guest registration and identity documents follow the country's rules: quote `lodging-setup`, otherwise "to
  confirm", and send the handling of the documents to the role `privacy`.

## Where it goes

`messages/<language>.md` in the workspace, then a `guest-journey` document with `knowledge_write`: the table of
messages, their timing and channel, the saved replies listed, the date of the version.
