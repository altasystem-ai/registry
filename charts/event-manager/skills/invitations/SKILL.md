---
name: invitations
description: Drafts the invitation and reminder sequence of one event (save the date, invitation, reminders to the undecided, confirmation and practical information, day-before and same-day reminders, thank-you and missed-it messages) with the send dates counted from the event, the audience of each message, the consent and photo notes, and the registration tracking table. Use for "invitation e-mail", "save the date", "reminder for the event", "RSVP", "practical information for attendees", "thank-you after the event". Not for the newsletter or the lifecycle sequences (role email), nor for press invitations (role press).
---

# Invitation and reminder sequence

One message, one job. Each draft says who receives it, when, and the single action asked.

## Inputs to ask for

- The brief: event, date, place or link, audience, goal, capacity.
- The audiences: customers, prospects, partners, team; how each is reached (the e-mail tool run by the role `email`,
  personal invitations sent by {{owner_display}} or `sales`), and their consent to receive e-mails.
- The registration process or link, the confirmation sent by the tool, the deadline, the price if any.
- The practical facts: address, access, accessibility, dress, programme, what to bring, photo and recording policy.
- The block `voice` and an invitation the owner liked, if any.

## The sequence (adapt to the event and the audience)

| # | Message | When (D = event day) | To whom | Job |
|---|---|---|---|---|
| 1 | Save the date | D-8 to D-6 weeks for in person, D-4 weeks for a webinar | all invited | hold the date |
| 2 | Invitation | D-5 to D-4 weeks; D-3 weeks for a webinar | all invited | register |
| 3 | Reminder to the undecided | D-2 weeks | invited, not registered, not declined | register |
| 4 | Last call | D-1 week, or when seats run low | invited, not registered | register |
| 5 | Confirmation and practical information | at registration, then D-1 week | registered | come prepared |
| 6 | Day before | D-1 | registered | come (time, place or link, contact) |
| 7 | Same day | D-0, 1 hour before for a webinar | registered | join now |
| 8 | Thank you | D+1 | attended | the promised resource, one next step |
| 9 | Missed it | D+1 | registered, absent | the recording or a summary, one next step |

The timings are a frame to adapt to the audience and to what the company's past events showed; use the past
registration and attendance figures in `events-setup` when they exist, and say when there are none.

## Steps

1. Choose the messages the event needs; a small internal event may need 2, a conference 9.
2. For each message: subject line (under 50 characters, says what and when), preview line, body (what, for whom,
   why it is worth the time, date, time with time zone, place or link, how to register, deadline), one call to
   action, and the signature agreed with the lead.
3. Practical information: address, access by public transport, parking, step-free access, a contact for
   accessibility or dietary needs, the programme, the photo and recording notice.
4. Write the plain-text version and the calendar entry text (title, time, place or link, description).
5. Personal invitations for key guests: a short draft for {{owner_display}} or `sales` to adapt and send.
6. The registration tracking table, updated from the exports the lead drops.

## Draft template

```markdown
## Message <#>: <name>, send on YYYY-MM-DD at HH:MM (<zone>)
To: <segment>, about <n> people. Excluded: declined, unsubscribed, already registered.
Sent by: <role, tool>.
Subject: ...
Preview: ...
Body:
...
Call to action: <one>.
Consent note: <basis for sending to this audience, as given by the role email>.
```

## Tracking table

```markdown
| Date | Invited | Registered | Declined | Waiting list | Registration rate | Target at this date |
```

## Checks

- Date, day of the week, time and time zone are consistent across all messages and the calendar entry.
- Every message has one call to action and an unsubscribe as the tool requires; the photo notice is in the
  invitation and the confirmation.
- No message goes to people without the consent the role `email` confirmed; personal invitations are drafts only.
- No invented scarcity ("last seats") unless the tracking table shows it.

## Limits

You draft and schedule on paper; the role `email` loads the messages and applies its segments, consent and
deliverability rules, and {{owner_display}} sends. You do not handle guest lists with names in knowledge documents.

## Where it goes

`events/<date>-<name>/invitations.md`. Answer the thread with the list of messages and their dates, and hand the
drafts to the role `email` through a thread when the space has it.
