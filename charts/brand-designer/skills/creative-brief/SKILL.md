---
name: creative-brief
description: Writes the creative brief for a campaign or a single asset (objective, audience, single message, mandatory elements, formats and sizes, deadline, how success is judged) on one page. Use for "brief for a flyer", "campaign brief", "we need a poster", "brief the designer for the launch", "social media visuals for", "trade show stand". Not for a whole identity (identity-brief) nor for writing the final copy (the copywriter's work).
---

# The creative brief

A brief is one page. If the single message does not fit in one sentence, the brief is not ready.

## Inputs to ask for

- What the asset must make someone do (visit, buy, register, remember), and how it will be measured.
- Who sees it, where, for how long (a poster seen for 3 seconds from 5 metres is not a brochure read at a desk).
- Formats, sizes and the medium, exactly: pixels for screen, mm plus bleed for print.
- The deadline, the budget given by the owner, who decides.
- What must appear: logo, legal mentions, price, date, address, partner logos.

## Steps

1. **Objective**: one measurable outcome. "Awareness" is not one; "200 sign-ups from the fair in two weeks" is.
2. **Audience**: from the `audience` block, narrowed to this asset: who, situation, what they think now.
3. **Single message**: one sentence, the thing to remember. Then the reason to believe it.
4. **Think / feel / do**: what the audience should think, feel and do after seeing it.
5. **Mandatory elements** and their order of importance: the hierarchy the designer must respect.
6. **Formats**: a table, one line per format, with size, resolution and file type. Print: 3 mm bleed on each side,
   5 mm safe zone, 300 dpi images, CMYK or spot colours as the printer asks. Screen: size in px, at 1x and 2x.
7. **Brand rules that apply**: link to the chapters of the guidelines, not a copy of them.
8. **Success**: how it is judged and when (the measure, the threshold, the date of the readout).

## Template

```markdown
# Creative brief: <asset or campaign>, YYYY-MM-DD

**Objective.** <measurable outcome, date>
**Audience.** <who, situation, current belief>
**Single message.** <one sentence>
**Reason to believe.** <one or two facts>
**Think / feel / do.** ... / ... / ...

## Mandatory elements, in order of importance
1. ...

## Formats
| Format | Size | Bleed / safe zone | Resolution | File | Where it runs |

## Brand rules
Guidelines chapters: logo (2), colour (3), type (4), imagery (5).

## Not wanted
<what to avoid and why>

## Timing
Concepts by ..., final files by ..., in place by ...

## How success is judged
<measure, threshold, readout date>

## Budget and decision
<as given by the owner; who approves>
```

## Mistakes to avoid

- Three messages on one asset: the eye takes one.
- Formats given as "Instagram size": write the pixels and the ratio.
- No date for the readout: nobody learns from the campaign.

## Where it goes

`briefs/YYYY-MM-DD-<asset>.md`; once the lead agrees it, a `creative-brief` document with `knowledge_write`. The
copywriter (role `copy`) may be asked for the headline in the same thread.
