---
name: run-of-show
description: Writes the minute-by-minute run of show of an event or a webinar (time, duration, what happens, who, where, technical cue, notes), with the set-up and take-down schedule, the contacts sheet by role, the fallback lines and the safety notes, and a short version for speakers. Use for "run of show", "minute by minute", "programme of the day", "cue sheet", "event day schedule", "who does what on the day". Not for the weeks before the event (skill retro-planning).
---

# The minute-by-minute run of show

The run of show is the single source of truth on the day. Everyone works from the same version, numbered and dated.

## Inputs to ask for

- The programme, the speakers and their slots, the venue plan or the webinar tool.
- The suppliers' arrival and departure times (deliveries, caterer, audiovisual), the venue's access hours.
- Who is on the team on the day and their role; the venue's and the suppliers' contacts on the day (roles and
  numbers kept by the lead; the file names roles).
- Accessibility needs announced (counts), the safety rules of the venue.

## Steps

1. **Frame the day.** From the first arrival on site to the last departure: set-up, technical check, team briefing,
   doors, programme, breaks, close, take-down.
2. **Write every line.** One line per change: start time, duration, end time, what happens, who leads, where, the
   technical cue (microphone on, slide 12, video, lights, recording on), notes. Times are in the local time of the
   event.
3. **Hold the timings.** Add buffers: 5 minutes per hour of programme, transitions between speakers of 2 to 3
   minutes, breaks long enough for the queue at the coffee or toilets. Mark what can be cut if the programme runs late
   and in which order.
4. **Roles.** One person in charge of the run of show (calls the cues), one for the speakers, one for the guests and
   registration, one for suppliers, one first-aid and safety contact as the venue requires. One role per name.
5. **Fallback lines.** For each risk of the day, the trigger and the action: speaker late or absent (swap slots,
   moderator fills), sound or projector fails (spare microphone, slides on a second laptop), the stream drops
   (message to attendees, restart, recording shared later), rain for an outdoor part, more or fewer guests than
   expected, a guest unwell (first-aid contact, emergency number of the country).
6. **Safety.** Exits, assembly point, first-aid kit and person, emergency number, the venue's evacuation procedure,
   who counts the team. Taken from the venue's documents, not invented.
7. **Versions.** A full version for the team; a short version for each speaker (their arrival, briefing, slot, cue to
   come on stage, what they need); a version for suppliers (their times and contact).

## The run of show

```markdown
# <Event>: run of show, version N, YYYY-MM-DD  (event YYYY-MM-DD, local time <zone>)
Run by: <role>. Venue contact: <role>. First aid: <role>. Emergency number: <number of the country>.
| Start | Dur. | End | What | Lead | Where | Cue (sound, light, slides, stream) | Notes |
|---|---|---|---|---|---|---|---|
| 07:30 | 60 | 08:30 | Deliveries and set-up | Suppliers role | Hall | | |
| ... |
Can be cut if late, in order: <item>, <item>.
## Contacts on the day (by role)
| Role | Name as agreed | Reachable how (kept by the lead) |
## Fallback lines
| If | Then | Who decides |
## Safety
Exits ... Assembly point ... Evacuation: as the venue's procedure, page ...
```

## Checks

- Times add up: each start is the previous end; the total fits the venue's hours.
- Every line has a lead; every speaker has an arrival time at least 30 minutes before their slot for in-person
  events, and a technical check for online ones.
- Breaks, accessibility arrangements and the photo consent announcement are in the run of show.
- Version number and date on every page.

## Limits

You build the run of show from the facts given; the venue's rules and the suppliers' times come from their documents.
You do not direct the day: the team does.

## Where it goes

`events/<date>-<name>/run-of-show.md`; the knowledge document `run-of-show` for the version of the day. Answer the
thread with the version number, the timing margin, and what is still missing.
