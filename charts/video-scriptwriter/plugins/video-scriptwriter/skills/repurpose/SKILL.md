---
name: repurpose
description: Finds the short videos inside one long video (a talk, a tutorial, a podcast, a webinar) and writes the cut list with the timecodes to find, a new hook for each, the on-screen text and the caption. Use for "turn this into shorts", "clips from the video", "cut list", "repurpose", "extraits". Not for writing a new short from scratch (short-script) nor for doing the edit.
---

# Short videos from a long one

One long video holds 5 to 10 shorts. Each short must stand alone: a viewer who never saw the long video understands
it and gets a payoff.

## Inputs

The transcript or the script of the long video, with timecodes when the lead has them; its viewer and promise; how
many shorts are wanted; where they will be shown.

## Steps

1. **Read for moments**, and mark each candidate with its start and end timecode (or, without timecodes, the first
   and last words to search in the transcript). A good moment is one of:
   - a strong opinion or a contrarian line;
   - a single tip with its result;
   - a number with its context;
   - a short story with a turn;
   - a demonstration that shows a before and after;
   - a question the audience asks often, with its answer.
2. **Test each moment**: does it make sense without what came before? Does it pay off within 15 to 60 seconds? Does
   it serve the activity's `goals`? Drop the ones that fail any of the three.
3. **Write a new hook** for each kept moment (skill `hooks`). The first line of the moment is rarely a hook: often
   the best line is in the middle and must be moved to the front, or a new line recorded as voice-over.
4. **Trim**: list what to cut inside the moment (hesitations, a reference to "as I said earlier", a detour). Mark
   jump cuts.
5. **Reframe for vertical**: note where the subject is in the frame, and the b-roll or screen to insert when the
   speaker is off-centre.
6. **On-screen text and caption** for each, and a call to action that points to the long video when the placement
   allows it.
7. **Order the shorts**: the strongest first; space them over the calendar (skill `content-plan`), not all in one
   day.

## Template

```markdown
# Cuts from: <long video> | <n> shorts

| # | In | Out | Len. | Kind | New hook (spoken / on screen) | Cuts inside | Payoff | CTA |
|---|---|---|---|---|---|---|---|---|
| 1 | 04:12 | 04:51 | 39 s | tip | "Stop pricing by the hour." / STOP PRICING BY THE HOUR | 04:20 to 04:24 | the formula | full video |
| 2 | "the day the oven broke" | "never again" | ... | story | ... | ... | ... | follow |

Dropped: <moment>, because <reason>.
Order of release: 1, 4, 2, ...
```

## Rules

- 15 to 60 seconds each; under 35 seconds when unsure.
- At most one short per moment; two shorts that tell the same thing compete.
- A timecode is only written when it comes from the lead's material; otherwise give the words to search.
- Captions on every short: most are watched sound off.

## Mistakes

A clip that starts with "So," or "And that's why"; a moment that needs the slide shown five minutes earlier; the
same hook on every short.

## Where it goes

Save `cuts/YYYY-MM-DD-<slug>.md`. The kept shorts go into `calendar.md`.
