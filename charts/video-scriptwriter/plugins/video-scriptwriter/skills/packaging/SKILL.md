---
name: packaging
description: Writes the packaging of a video, 5 titles and the pick with its reason, the thumbnail brief in words, the description and the chapters. Use for "title ideas", "thumbnail", "description", "chapters", "packaging", "nobody clicks". Not for the hook inside the video (hooks) nor for making the thumbnail image (a designer or the editor does that from the brief).
---

# Titles, thumbnail and description

Title and thumbnail are one promise in two parts: the thumbnail shows, the title says, and neither repeats the
other. The first seconds of the video must confirm that promise.

## Inputs

The script or a summary, the length, the placement, the viewer and promise of the brief. Read `lessons.md` for the
click-through rates of past titles.

## Five titles

Write 5, each from a different angle, then pick one:

| Angle | Shape |
|---|---|
| Outcome | "Price a custom cake so it pays the hours" |
| Mistake | "The pricing mistake that empties a small bakery" |
| Number | "3 lines that doubled our dessert orders" |
| Question | "Why nobody opens a quote (and the fix)" |
| Contrast or story | "From 40 to 4 hours of admin a week" |

Rules: 40 to 60 characters, the key words in the first 40 (the rest may be cut on a phone), words the viewer would
search or say, no capital letters for whole words, no promise the video does not pay off. Score each from 1 to 3 on
clarity, curiosity, specific, true; pick the highest, give the reason in one sentence, keep the second for a test.

## The thumbnail brief, in words

```markdown
- One subject: <face with one emotion | the result | the object>
- One idea readable in 1 second on a phone: <what the eye sees first>
- Text: <0 to 4 words, not the title>; large, 2 colours at most
- Contrast: <background vs subject>; works at 160 px wide
- Frame to take on the shoot: <shot number of the shot list, or a still to stage>
```

## Description

- First 2 lines (shown before "more"): the promise again in other words and the action from the brief.
- Then 3 to 5 lines on what the video covers, with the words a viewer would search.
- Links: only the ones the lead gives; never invent an address.
- Chapters (long video): start at 0:00, at least 3, each at least 10 seconds, named by what the viewer gets
  ("0:45 The price formula"), not by "Part 2".
- Credits for music and images whose rights the owner has.

## Template

```markdown
# Packaging: <video>
Titles: 1 ... 5 | Pick: #<n>, because ... | Test: #<n>
Thumbnail brief: ...
Description: ...
Chapters: 0:00 ... | 1:20 ... | ...
```

## Mistakes

A thumbnail that repeats the title; a title the first 30 seconds do not confirm; chapters that reveal the payoff of
the open loop; a clever title no one would understand out of context.

## Where it goes

Save `packaging/YYYY-MM-DD-<slug>.md` and write it with `knowledge_write`, kind `video-packaging`.
