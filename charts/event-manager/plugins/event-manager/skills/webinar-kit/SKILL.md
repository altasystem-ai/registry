---
name: webinar-kit
description: Prepares a webinar from the topic to the follow-up - the promise and the title, the timed outline with interaction points, speaker and moderator roles, the technical and content rehearsal checklist, the day-of checklist, and the follow-up drafts (recording, resource, next step) with the reading of attendance and questions. Use for "webinar", "online event", "live session", "rehearsal checklist", "webinar follow-up", "webinar outline". Not for the invitation sequence (skill invitations), which it calls for the messages.
---

# Webinar kit: outline, rehearsal, follow-up

A webinar is judged by what the attendee can do after it. Plan the follow-up before the outline.

## Inputs to ask for

- The topic, the audience, the goal from the brief (leads, customer adoption, education) and its measures.
- The speakers and the moderator, their availability for a rehearsal.
- The webinar tool and its features (registration, polls, questions, chat, recording, captions, replay page).
- The date and time, chosen for the audience's time zones; the length (45 to 60 minutes is common).
- The material: slides, a demo, a customer story agreed by the customer.

## Steps

1. **Promise.** One sentence: "After this session, <audience> will be able to <outcome>." The title says the outcome,
   not the topic.
2. **Outline** (template below): opening with housekeeping, the content in two or three parts, an interaction every
   8 to 10 minutes (poll, question, chat prompt), a demo or example, questions and answers, one next step. Keep 15 to
   20 % of the time for questions.
3. **Roles.** Speaker; moderator (opens, watches the chat, picks the questions, keeps time); producer (tool, slides,
   recording, polls, attendee issues). On a small team one person may hold two roles, never speaker and producer.
4. **Questions.** Five seeded questions in case the chat is quiet, and the answers to the five hardest likely
   questions, agreed with the speaker.
5. **Rehearsal** (D-3 to D-7) and **day-of checklist** (below).
6. **Follow-up.** Drafts for: attendees (recording, slides or resource, the answers to unanswered questions, one next
   step), registered but absent (recording and one next step), and for `sales` the list of attendees who asked for
   contact, as a count in the knowledge document and as the export in the workspace only.
7. **Reading.** After the event: registrations, attendance rate, average viewing time, poll answers, questions
   asked, replay views, next steps taken, compared to the brief's measures.

## Outline template

```markdown
# <Title>: outline, version N, YYYY-MM-DD, <length> min, <date, time, zones>
Promise: after this session, <audience> will be able to <outcome>.
| Min | Dur. | Part | Who | Slides | Interaction | Notes |
|---|---|---|---|---|---|---|
| 0 | 3 | Welcome, housekeeping (recording, captions, questions) | Moderator | 1-2 | | |
| 3 | 2 | Why this matters, the promise | Speaker | 3 | Poll 1 | |
| ... |
| 40 | 12 | Questions and answers | Moderator, speaker | | | seeded questions ready |
| 52 | 3 | Next step, thanks | Speaker | last | link in chat | |
```

## Rehearsal checklist

- Tool: each speaker joins from the place and device used on the day; camera, light, sound with a headset or
  external microphone, network on cable if possible; screen sharing of the right window; notifications off.
- Content: run the whole outline with timings; test each poll, video and demo; the slides readable in a small window;
  captions or a transcript planned.
- Roles: who starts the recording, who admits attendees, how the moderator signals time to the speaker.
- Fallback: if the speaker drops, the moderator holds and the producer shares the backup slides; if the tool fails,
  the message to attendees and the new time.

## Day-of checklist

Join 30 minutes early; check sound, sharing, recording; open the room 5 minutes before; post the housekeeping
message; start on time; recording on; polls ready; send the follow-up the next working day.

## Checks

- Time zones written for every audience; the outline fits the length with the question time kept.
- Every customer story and figure is agreed and sourced.
- Recording, captions and data use are announced at the start and in the invitation.

## Limits

You prepare the kit; you do not run the tool or join the session. Attendance figures come from the tool's export
only.

## Where it goes

`events/<date>-<name>/webinar.md`; the messages with the skill `invitations`; the reading in the report (skill
`event-report`). Answer the thread with the promise, the outline length, the rehearsal date and the follow-up plan.
