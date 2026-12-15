---
name: content-plan
description: Plans the video calendar and its series (pillars, formats, a cadence that can be kept) and, each month, reads the results of past videos (retention curve, drop points, click-through rate, average view duration) to decide what the next scripts change. Use for "content calendar", "video plan", "series ideas", "how often should we post", "why did this video flop", "read the analytics", "what worked". Not for one video's brief (video-brief).
---

# Calendar, series and results

## Part 1: the calendar

### Inputs

The block `goals`, `audience`, `offer`, the block `video-scriptwriter/filming` (who films, when, how long), the last
`video-review` document, and the time the owner can give each week. When the space has the role `content`, its
`editorial-calendar` document comes first: the video calendar takes its dates, pillars and campaigns from it and does
not plan a second one.

### Steps

1. **Pillars**: 3 to 4 themes the activity can talk about for a year, each tied to a goal. For example: how it is
   made (trust), mistakes to avoid (reach), customer results (sales, with consent), behind the scenes (voice).
2. **Series**: a format repeated with the same structure and name ("Pricing mistake #n", "One question, one minute").
   A series makes writing faster and lets the viewer know what to expect. Start with 1 or 2 series, not 5.
3. **Cadence that can be kept**: count the hours. A short costs about 1 hour written, filmed and edited when batched;
   a long video 6 to 12 hours. A cadence kept for 12 weeks beats a high one kept for 3. Default for a small company:
   2 to 3 shorts a week, or 1 long video every 2 weeks plus 3 shorts cut from it.
4. **Batching**: plan one shoot day for 4 to 8 shorts, same place, same outfit changes listed.
5. **The weeks**: fill 4 to 6 weeks with a date, the pillar, the series, the format, a working title and the status
   (idea, brief, script, shot, edited, published).
6. **Ratio**: about 70 % proven formats, 20 % variations, 10 % experiments.

```markdown
# Video calendar: <period>
Pillars: 1 ... | 2 ... | 3 ...
Series: <name>, <format>, <structure in one line>
Cadence: <n> shorts / week, <n> long / month | Shoot days: <dates>

| Week | Date | Pillar | Series | Format | Working title | Status |
|---|---|---|---|---|---|---|
```

## Part 2: reading the results (monthly, or task `review`)

Use only the figures the lead gives, with their source and period. Compare a video with the activity's own previous
videos of the same format, never with another channel.

The healthy sign is the median of the activity's own last videos of the same format (at least 5); until there are
5, write "no baseline yet" and compare only from one video to the next. A platform's published average is used only
when it is in a source placed in the workspace, with its date.

| Signal | Where to look | Healthy sign | What it says to change |
|---|---|---|---|
| Click-through rate | impressions to views | at or above the median of the same format | title and thumbnail |
| Retention at 30 s (long) | retention curve | at or above the median of the same format | first 30 s do not match the promise |
| 3 s hold (short) | viewed vs swiped | at or above the median of the same format | hook, first frame |
| Average percentage viewed (short) | | at or above the median of the same format | length, tension |
| Steep drop | curve falls over 5 points in a few seconds | | a slow part, an intro, a broken promise at that timecode |
| Bump | curve rises | | rewatched: a moment to reuse as a short or a hook |
| Flat end | curve holds to the end | | the open loop works; keep the structure |

Steps: for each video, note the 1 to 3 timecodes where the curve drops or rises, open the script at those times and
name the cause in one line. Then write three changes for the next scripts, each tied to a figure. Wait for 3 videos
of the same format before calling a pattern; one video is not a trend.

```markdown
# Video results: <month>
| Video | Format | CTR | Hold 3 s / 30 s | Avg viewed | Drops (time: cause) | Bumps |
|---|---|---|---|---|---|---|
Three changes for the next scripts: 1 ... (because ...) 2 ... 3 ...
Series to keep / change / stop (owner's call): ...
```

## Where it goes

`calendar.md` and `knowledge_write` kind `content-calendar`; `reviews/YYYY-MM.md` and `knowledge_write` kind
`video-review`; one line per lesson in `lessons.md`.
