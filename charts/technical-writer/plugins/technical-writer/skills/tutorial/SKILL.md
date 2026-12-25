---
name: tutorial
description: Writes a getting-started tutorial or another learning tutorial, one path that always works, under 10 minutes to the first success, every step with its expected result. Use for "getting started", "quickstart", "onboarding guide", "first steps", "hello world", "teach a new user". Not for a task an experienced user wants to finish (skill how-to-guide) nor for a full list of options (skill reference-page).
---

# The getting-started tutorial

## When to use

A new reader must reach a first real success with the product. The tutorial is a lesson: you take responsibility for
the reader getting there.

## Inputs to ask for

The product and version, the reader's starting point (account? installed tools? operating system?), the smallest
result that feels like success, the exact commands or clicks, and their real outputs (screens described or copied
from the source). Ask the CTO for anything not in the source.

## Rules and thresholds

- **One path.** No "alternatively", no "if you prefer", no choice of operating system mid-page (one tutorial per
  platform if needed).
- **Under 10 minutes** to the first success for an attentive reader; count 30 seconds per simple step, 2 minutes per
  install or sign-up. Over 10: cut, or prepare the reader's environment with a sample.
- **At most 10 to 12 steps.** Each step: one action, then "You see:" with the expected result.
- **Something visible early**: a result within the first three steps.
- **No explanation** beyond one sentence per step; link to the concept page at the end.
- **Sample data** given in the page, never "use your own data".
- **It must always work.** Every command copied as is, every version pinned. Steps you could not run are flagged.

## Steps

1. Write the end result first: what the reader has at the end, in one sentence.
2. List the prerequisites (at most three), with how to check each one.
3. Write the steps backward from the result; remove every step not needed for it.
4. Add the expected result to each step, from the source.
5. Add a "What you learned" list of 2 to 4 items and "Next steps" with 2 or 3 links (a how-to, a concept).
6. Mark every step you could not verify: "Untested: step 4, the output was not in the source."

## Template

~~~markdown
# Get started with <product>: <result in a few words>

In this tutorial, you <build/send/create> <result>. It takes about <N> minutes.

## Before you start
- <prerequisite> (check: `<command>` shows `<output>`)

## 1. <Action>
<one instruction>
```
<command>
```
You see:
```
<expected output>
```

## What you learned
## Next steps
~~~

## Mistakes to avoid

- Starting with installation of six tools: provide a hosted sandbox or a single install.
- "It's easy": the reader who fails feels stupid. Never.
- Screenshots of a command line: give the text.
- An expected result left out because it "is obvious".

## Where it goes

`pages/<product>/tutorials/<slug>.md`, with the header (kind, version, sources, date, untested steps). Ask the lead to
have a person run it end to end with a stopwatch before it is published; record the measured time.
