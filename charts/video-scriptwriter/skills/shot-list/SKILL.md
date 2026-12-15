---
name: shot-list
description: Turns a script into a storyboard and shot list (shot number, framing, action, line, on-screen text, b-roll, duration) grouped for a fast shoot, saying what can be filmed with a phone. Use for "shot list", "storyboard", "what do we film", "plan the shoot", "découpage". Not for writing the script (short-script, long-script) nor for editing instructions after the shoot.
---

# Storyboard and shot list

The shot list is what the person filming holds in hand. It must let one person film the whole video in the time
the block `video-scriptwriter/filming` allows, with the gear it names.

## Inputs

The script, the place, the gear (phone, tripod, microphone, light), who is on camera, the time available.

## Steps

1. **Number the shots** in script order: 1, 2, 3... A shot is one framing without a cut. A 30 s short has 8 to 15
   shots; a 10 minute video 40 to 80, b-roll included.
2. **For each shot** write: framing, action, line (or "none"), on-screen text, b-roll needed, duration.
3. **Framings**, with their shorthand: WS wide shot (the place), MS medium shot (waist up, the speaking default), CU
   close-up (face or hands), ECU extreme close-up (a detail), OTS over the shoulder, POV point of view, top shot
   (hands on a table, top down), screen (a screen recording).
4. **Phone check**: mark each shot `phone` or `needs`. A phone does WS, MS, CU, top shot with a tripod arm, POV and
   slow motion. Mark `needs` for a moving shot that must be smooth (gimbal), low light without a lamp, or clean sound
   farther than an arm's length without a microphone.
5. **Shoot order**: regroup the shots by place and framing so the camera moves as little as possible. Talking shots
   in one block, b-roll in another.
6. **B-roll list**: every 3 to 5 seconds of voice needs a picture to cut to. List b-roll shots separately with 2
   seconds of margin before and after each.
7. **Time the shoot**: about 2 minutes per talking shot (with retakes), 1 minute per b-roll shot, plus 20 minutes of
   set-up. If it exceeds the time available, cut shots, not quality.

## Template

```markdown
# Shot list: <video> | <place> | <gear> | shoot time: <estimate>

| # | Framing | Action | Line | On screen | B-roll | Dur. | Phone |
|---|---|---|---|---|---|---|---|
| 1 | CU hands | pours the batter | "Stop pricing by the hour." | STOP PRICING BY THE HOUR | none | 3 s | phone |
| 2 | MS | to camera | ... | ... | B1 | 6 s | phone |

## B-roll
| Id | What | Framing | Dur. |
|---|---|---|---|
| B1 | the till receipt | ECU | 4 s |

## Shoot order
Place A: 1, 4, 7 (MS) then 2, 5 (CU) | Place B: B1 to B6

## Before the shoot
- Vertical or horizontal fixed for all shots; lens cleaned; phone in airplane mode.
- Light facing the speaker, window in front not behind.
- 10 seconds of room silence recorded for the editor.
- Consent of each person who appears, and of the place's owner, obtained by the owner.
```

## Mistakes

Shots in script order on a shoot with two places; no b-roll for a long talking part; a framing the phone cannot hold
steady; no margin before and after a b-roll shot.

## Where it goes

Save `shots/YYYY-MM-DD-<slug>.md`. Add it to the script's `video-script` document as a new version with
`knowledge_write` and `supersedes`.
