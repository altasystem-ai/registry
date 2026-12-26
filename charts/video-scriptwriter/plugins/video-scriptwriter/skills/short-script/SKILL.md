---
name: short-script
description: Writes the timed script of a short vertical video of 15 to 60 seconds (hook, tension, payoff, call to action), with the spoken words, the on-screen text and the pattern interrupts, at about 2.5 spoken words per second. Use for "a short", "a reel", "a vertical video", "a 30 second video", "script for a short". Not for videos over 60 seconds (long-script), nor for cutting shorts from a long video (repurpose).
---

# The script of a short video

## Inputs

The brief (skill `video-brief`), the chosen hook (skill `hooks`), who speaks, the length. If there is no brief, write
it first: a short without one viewer and one promise does not hold.

## The structure, timed

| Part | Share of the length | For 30 s | Job |
|---|---|---|---|
| Hook | 0 to 3 s | 7 words | stop the scroll, open a question |
| Tension | about 30 % | 9 s, 22 words | why it matters, what goes wrong, the stakes |
| Payoff | about 50 % | 15 s, 37 words | the answer, shown, in 1 to 3 steps |
| Call to action | last 3 to 5 s | 8 words | one action, tied to the payoff |

Word budget: length in seconds × 2.5. A 30 s short has about 75 spoken words, a 60 s short about 150. Over budget,
cut; never speed up the reading.

## Steps

1. Put the chosen hook at 0:00, with its on-screen text and first frame.
2. Write the tension: one obstacle or one stake the viewer recognises.
3. Write the payoff as steps that can be shown. Each step = one visual.
4. Write the call to action. A short's best action is often to follow for the series or to comment a word; a link
   only where the placement allows it.
5. **Pattern interrupts**: change something every 2 to 4 seconds (a cut, a new framing, a text, a prop, a zoom, a
   sound). List them in the script; a shot held over 5 s needs a reason.
6. **On-screen text**: at most 7 words at a time, in the safe zone (not the bottom fifth nor the right edge on
   vertical feeds), readable sound off. About 80 % of the story should be followable without sound.
7. **Loop**: if possible, make the last line lead back to the first, so a replay feels natural.
8. Count the words, write the total and the length.

## Template

```markdown
# Short: <title> | <length> s | <words> words
Brief: <document id> | Hook family: <family>

| Time | Spoken | On screen | Visual | Interrupt |
|---|---|---|---|---|
| 0:00 to 0:03 | <hook line> | <3 to 7 words> | <first frame> | open on action |
| 0:03 to 0:12 | ... | ... | ... | jump cut |
| 0:12 to 0:27 | ... | ... | ... | close-up |
| 0:27 to 0:30 | <call to action> | ... | ... | loop to start |

Caption (first line repeats the promise): ...
To check: <claims, consent, rights> or none
```

## Checklist

- The first frame moves; no greeting, no logo.
- One promise, paid off before the call to action.
- Spoken words ≤ length × 2.5.
- An interrupt at least every 4 seconds.
- Every claim is true and can be sourced; every person shown has agreed.

## Mistakes

Context before the hook; three tips where one shown well is enough; text that repeats the voice word for word;
a call to action that asks for two things.

## Where it goes

Save `scripts/YYYY-MM-DD-<slug>.md` and write it with `knowledge_write`, kind `video-script`.
