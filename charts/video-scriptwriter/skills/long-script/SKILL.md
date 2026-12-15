---
name: long-script
description: Writes the script of a long video (over 60 seconds, typically 6 to 25 minutes) starting from the title and thumbnail promise, with an open loop, segments that each give a reason to stay, retention checkpoints and an ending that leads to the next video. Use for "a long video", "a YouTube video", "a tutorial", "a webinar recording plan", "a 10 minute video". Not for shorts (short-script) nor for titles alone (packaging).
---

# The script of a long video

A long video is clicked for its title and thumbnail and kept by its structure. Write the packaging promise first,
then a script that keeps it.

## Inputs

The brief, the length wanted, who speaks, whether it is read from a prompter or spoken from bullet points (people who
are not actors often sound better from bullets: then write bullets with the key lines word for word).

## Steps

1. **Promise first.** Write a working title and a one-line thumbnail idea (skill `packaging`). Everything after must
   pay off that promise.
2. **First 30 seconds** (skill `hooks`): confirm the promise, the stakes, an open loop.
3. **Segments.** Split the payoff into 3 to 7 segments of 1 to 3 minutes. Each starts with a reason to stay (a
   question, a mini-promise, a number) and ends with a bridge to the next ("that works until ...").
4. **Retention checkpoints** every 60 to 90 seconds: a change of visual (b-roll, screen, a new place), a re-hook
   ("the third one is the one most people miss"), or a short story. Mark them in the script.
5. **Close the open loop** in the last segment, never before.
6. **Ending**: no "that's all for today". A one-line summary, the action from the brief, and a pointer to one next
   video that continues the story. The end screen lasts 5 to 20 seconds.
7. **Time it**: 2.5 spoken words per second, so 150 words a minute. A 10 minute video is about 1,400 spoken words
   plus demos.

## Template

```markdown
# Long video: <working title> | <length> min | <words> words
Brief: <document id> | Packaging promise: <title> + <thumbnail idea>

## 0:00 Hook (30 s)
Spoken: ...  | On screen: ... | Visual: ...
Open loop: <what will be revealed at the end>

## 0:30 Segment 1: <name>
Reason to stay: ...
Spoken / bullets: ...
B-roll and screen: ...
Bridge: ...
[Checkpoint 1:30: re-hook or visual change]

## ... Segments 2 to n

## <time> Payoff of the open loop

## <time> Ending (30 to 45 s)
Summary in one line | Action | Next video: <title>

To check: <claims, figures with source, consent, rights>
```

## Thresholds and rules

- A retention at 30 seconds well below the median of the activity's own videos of the same format means the opening
  does not match the title (skill `content-plan`). Write the opening so this cannot happen: the first line repeats the promise.
- No segment over 3 minutes without a checkpoint.
- Each segment passes the test: if it were cut, would the viewer miss it? If not, cut it.
- A sponsor or offer mention goes after the first payoff, never in the first minute.

## Mistakes

A long introduction of the company; the best part placed first with nothing left to wait for; a title promise paid
off only at minute 9; an ending that lists social accounts.

## Where it goes

Save `scripts/YYYY-MM-DD-<slug>.md` and write it with `knowledge_write`, kind `video-script`.
