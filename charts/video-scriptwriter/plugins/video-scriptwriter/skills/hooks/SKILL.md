---
name: hooks
description: Writes 10 hook variants for the opening of a video (the first 3 seconds of a short vertical video, the first 30 seconds of a long one) from named families, then chooses one and gives the reason. Use for "a hook", "the opening", "first seconds", "intro", "people swipe away", "how should it start". Not for titles and thumbnails (packaging) nor for the rest of the script.
---

# Hooks for the first seconds

The hook decides if the rest is seen. On a short vertical video it is the first 3 seconds; on a long video it is the
first 30 seconds, and it must confirm the promise of the title and thumbnail.

## Inputs

The brief (viewer, promise, action), the format, who is on camera. Read `lessons.md`: which families held best before.

## A hook has three layers, at the same time

- **Spoken**: the first line, 5 to 8 words for a short (about 2 to 3 seconds at 2.5 words per second).
- **On screen**: a text of 3 to 7 words, readable sound off, that does not repeat the spoken line word for word.
- **Visual**: what moves in the first frame (a hand doing, a result shown, a change of place). Never a logo, never a
  greeting, never "Hi, I'm ...".

## Families of hooks

| Family | Pattern | Example shape |
|---|---|---|
| Result first | show the end, then how | "This shelf sold out in 2 hours. Here is the layout." |
| Mistake | name what the viewer does wrong | "Stop pricing by the hour." |
| Question | a question the viewer asks themself | "Why does nobody open your quotes?" |
| Contrarian | go against a common belief | "More posts did not bring more clients." |
| Number | a specific, sourced figure | "3 lines on a menu doubled the dessert orders." |
| Curiosity gap | open a loop the video closes | "The cheapest change in the shop was the door." |
| Story | drop into the middle of a moment | "The client called at 7 a.m., furious." |
| Demonstration | do it on camera right away | hands start the task in frame one |
| Direct call-out | name the viewer | "If you run a shop alone, watch this." |
| Before and after | two states, cut between them | split frame or a jump cut |

## Steps

1. Write 10 variants from at least 5 families. Each with its spoken line, on-screen text and first frame.
2. Strike any variant the video does not pay off: a hook that promises more than the payoff is clickbait and the
   retention drops right after.
3. Score the rest from 1 to 3 on: specific to the viewer, tension (a question opened), visual in frame one, true.
4. Choose the highest; on a tie, the one easiest to film. Write the reason in one sentence.
5. Keep the runner-up for a second test or a short cut (`repurpose`).

## For a long video: the first 30 seconds

```markdown
0:00 to 0:05  Confirm the title's promise in one line, with the visual of the thumbnail.
0:05 to 0:15  Stakes: what the viewer loses without it, or the proof that it works.
0:15 to 0:25  Open loop: what comes at the end and why it is worth waiting for.
0:25 to 0:30  Start the first segment. No channel intro, no "before we begin".
```

## Template

```markdown
# Hooks: <video>
| # | Family | Spoken | On screen | First frame | Score |
|---|---|---|---|---|---|
| 1 | Mistake | ... | ... | ... | 10/12 |
...
Chosen: #<n>, because <reason>. Runner-up: #<n>.
```

## Where it goes

Save `hooks/YYYY-MM-DD-<slug>.md`; the chosen hook goes at the top of the script.
