---
name: session-logistics
description: Plans one training session backward from its date (go or no-go, convocations, materials, room or remote tool, trainer, records) and keeps its logistics checklist for in-person, remote and in-company sessions, with an owner and a due date per line. Use for "plan a session", "logistics", "checklist", "go/no-go", "room", "remote session setup", "in-company session". Not for public events such as a conference or a trade show (role events).
---

# Session planning and the logistics checklist

A session fails on small things: a room without a projector, a link sent to the wrong address, a learner whose
adjustment was not passed on, an attendance sheet nobody signed. The plan works backward from the first day, and
every line has an owner, a due date and a proof.

## When

Task `session`: a new session is scheduled, a date moves, or a session is in its last two weeks.

## Ask for

1. The course and its sheet, the dates and hours, the format (in person, remote live, blended), the client for an
   in-company session.
2. The place or the remote tool, the trainer, the minimum and maximum number of learners.
3. The registrations so far and their state (positioning done, agreement signed, funding confirmed).
4. The materials and equipment the course needs, and any adjustment agreed for a learner.

## Steps

1. **Backward plan.** Put each milestone at a date before the first day (default offsets, changed to what the
   provider uses): D-45 dates confirmed and trainer booked; D-30 registrations open, room or tool held; D-21
   positioning sent and agreements drafted; D-15 go or no-go against the minimum number; D-10 convocations drafted;
   D-7 materials ready, adjustments confirmed, trainer brief sent; D-2 final list, attendance sheets ready, technical
   test for remote; D day; D+1 records collected; D+7 certificates and end-of-session survey analysed; D+60 to D+90
   later survey.
2. **Go or no-go.** At the date set, compare the confirmed registrations to the minimum. Write the options for the
   owner: hold, merge with another date, move, cancel, with the consequence for each (refunds, trainer, room terms
   from the documents in the workspace). The owner decides.
3. **Checklist by format.**
   - In person: room size and layout, accessibility of the building, equipment (screen, board, power, network),
     catering if offered, access instructions, emergency information of the venue.
   - Remote live: the tool and its link per session, a technical test for each learner who asks, a backup channel,
     the way presence is recorded, materials sent ahead, breaks every 60 to 90 minutes.
   - Self-paced or blended: platform access per learner, the guided moments, how progress and time are recorded.
   - In-company: the client's contact, the room at the client's site, the list of learners from the client, who
     signs the agreement.
4. **Owners and proofs.** Each line: what, who (a role, not a personal contact), due date, state (to do, done, not
   needed), and the proof file once done.
5. **Day-before review.** List what is not done and what it blocks. A missing attendance template or assessment
   blocks the session's records: flag it first.
6. **Close.** After the session, check the records are complete (skill `attendance-certificates`), the surveys
   planned (skill `satisfaction-surveys`) and the trainer's feedback received (skill `trainer-brief`), then update
   `registers/sessions.md`.

## Template

```markdown
# Session <course>, YYYY-MM-DD to YYYY-MM-DD, <format>, <place or tool>
Trainer: <role> | Client: <in-company client or open session> | Learners: <confirmed>/<min>-<max>
Go/no-go date: YYYY-MM-DD, decision: <pending / hold / move / cancel, by the owner>

| Due | Item | Owner | State | Proof |
|---|---|---|---|---|
| D-45 | Trainer booked | lead | done | inbox/<file> |

## Adjustments agreed (no reasons)
## Open points before D day
```

## Quality checks

- Every line has an owner and a due date; nothing is "done" without its proof file.
- The records of the session (attendance, assessment, survey) are ready before D day.
- Times are in the local time of the session; remote sessions across time zones state the zone.

## Limits

- Julia books no room, no tool and no trainer, and sends no message: the bookings and messages are drafts for the
  lead and {{owner_display}}.
- Venue terms, cancellation fees and refund rules come from the documents in the workspace, never assumed.
