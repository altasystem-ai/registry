---
name: art-direction
description: Directs photography and illustration in words (a shot list, the mood described, do and do not, model and property release reminders) and writes image descriptions precise enough for a designer or an image tool (subject, composition, light, palette, style by era or technique, exclusions). Use for "photo shoot", "shot list", "illustration style", "describe the image", "prompt for an image", "hero image", "moodboard in words". Not for drawing or generating the image yourself: you have no image tool.
---

# Art direction and image descriptions

## Inputs to ask for

- What the images are for (which assets, formats, ratios) and how many.
- Who makes them: a photographer, an illustrator, or an image tool run by someone else.
- The imagery chapter of the guidelines, the platform traits, the colour system.
- People, places and products to show; whether real people appear.

## The shot list (photography)

| # | Subject | Action | Framing | Ratio | Use | Must have | Release needed |
|---|---|---|---|---|---|---|---|

- Plan each asset's crops: shoot wide enough for 1:1, 4:5, 16:9 and 9:16 from one frame, with space for text on
  one side.
- Group shots by place and light to save time; mark the five that must be done if time runs out.
- **Releases**: every recognisable person needs a signed model release before use, a minor needs a parent's; a
  private place or a building used as a subject may need a property release. Write "release: yes" on the line;
  {{owner_display}} obtains them.

## Mood in words

Describe the mood with five dimensions, never with a single adjective:
light (hard or soft, warm or cool, time of day), colour (which palette colours dominate, saturation), distance
(close and intimate, or wide and calm), energy (still or in motion), texture (clean, grainy, tactile).

## Do and do not

Write five of each, concrete: "hands at work, not faces smiling at the camera"; "daylight from a window, not flash".

## Image description template (for a designer or an image tool)

```markdown
Subject: <who or what, doing what, how many>
Setting: <place, time of day, season>
Composition: <framing, viewpoint, ratio, where the subject sits (rule of thirds), empty space left for text>
Light: <source, direction, hardness, colour temperature>
Palette: <two to four colours, with hex values from the colour system>
Style: <medium and technique; era or movement, for example "1960s Swiss poster, flat colour, grid", "risograph
  print, two inks", "35 mm film, natural grain">
Exclude: <text in the image, logos, extra fingers, people's faces if not wanted, clichés of the sector>
Use: <format and size of the final asset>
```

## Rules

- Never name a living artist, illustrator or photographer as a style; describe the technique, the medium and the era.
- No real person's name or face in a description for an image tool, and no other brand's logo or product.
- A generated image is checked against the guidelines like any asset (`design-critique`) and is marked as generated
  where the law or the platform requires it.
- One description per image; variations change one dimension at a time.

## Mistakes to avoid

- "A nice photo of our team": no light, no framing, no use.
- Shooting only horizontal frames for a campaign that runs mostly in vertical formats.

## Where it goes

`direction/YYYY-MM-DD-<shoot>.md`. The imagery rules that last go into the guidelines chapter 5.
