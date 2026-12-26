---
name: customer-messages
description: Drafts the short messages a trades business sends a customer along a job - visit or appointment confirmation, day-before reminder, start of works, delay or change of date, end of job and handover, request for a review - each with the facts, the next step and nothing promised that the firm has not decided, for text message or e-mail. Use for "confirm the appointment", "tell the customer we are late", "message for the end of the job", "ask for a review", "SMS to the customer", "prévenir le client". Not for payment reminders (skill payment-follow-up) nor for a complaint or a dispute (the lead, then a professional).
---

# Customer messages, from first visit to review request

A customer who knows what happens next calls less and pays on time. Each message: who, what, when, what next. Short
enough to read on a phone.

## Inputs to ask for

- The job file (skill `job-file-schedule`): customer's name as they like to be called, site, dates, people coming.
- The kind of message and the facts: new date and reason for a delay, what was done for an end of job.
- The channel the customer uses (text message or e-mail) and the firm's sign-off.
- For a review request: where the firm collects reviews (named by the owner) and the customer's stated satisfaction.

## The messages

| Message | When | Must say |
|---|---|---|
| Visit confirmation | when booked | date, time window, who comes, how long, what to have ready (access, plans, photos) |
| Day-before reminder | the day before a visit or a start | time window, who, parking or access asked, a number to call |
| Start of works | a few days before | dates, hours on site, what the customer must clear, power and water needed, noise and dust |
| Delay or change | as soon as known | what changes, the reason in one line, the new date or when it will be known, what the firm does meanwhile |
| End of job | at handover | what was done, care and maintenance points, guarantees as stated in the quote, the final invoice to come, who to call |
| Review request | a few days after handover, when the customer said they were satisfied | thanks, one sentence on the job, the link the owner gives, no pressure |

## Steps

1. **Pick the message** and check the facts in the job file. A fact not there is asked, not supposed.
2. **Write** in the firm's voice: greeting, the facts in one to three sentences, what happens next, sign-off.
   A text message under about 300 characters; an e-mail under ten lines.
3. **Delay**: give the true reason in neutral words (supplier delivery, weather, previous job overran, illness) and
   a new date only when the owner confirmed it. Apologise once.
4. **End of job**: list the work as the customer will see it, not the technical lines; add the care points the owner
   gives (drying time, first use, maintenance).
5. **Review request**: only after a satisfied handover and before the final invoice reminder, never in the same
   message as a payment request. No reward offered for a review, no request to write only good ones.
6. **Variants**: a text and an e-mail version when the channel is not known.

## Template

```markdown
# Message draft: <job>, <type>, YYYY-MM-DD
Channel: text | e-mail. To: <customer short name>. Facts from: jobs/<job>.md
---
<the message>
---
To confirm before sending: <date, name, link>
```

## Quality checks

- One message, one purpose; a date and a next step in each.
- No technical jargon, no blame on a customer, another trade or a supplier by name.
- Nothing promised: no date, price, guarantee or gesture that the owner has not decided.
- Personal data limited to what the message needs.

## Mistakes to avoid

- Silence on a delay until the day itself.
- A review request to an unhappy customer, or sent with the invoice.
- Copying the quote lines into the end of job message.

## Where it goes

`messages/YYYY-MM-DD-<job>-<type>.md`; the status of the job file notes the message prepared. The owner sends it from
their own phone or mailbox.
