---
name: demo-script
description: Writes a demo script built on the buyer's situation found in discovery, not on the product menu, with the outcome shown first, tell-show-tell scenes mapped to the buyer's problems and requirement ids, the people in the room, timing, the demo data and environment checklist, the risky moments and their fallback, the questions to ask, the next step to ask for, and the debrief after the demo. Use for "prepare the demo", "demo script", "what should we show", "tailored demo", "demo for the IT team", "demo debrief", task demo. Not for capturing the requirements first (skill technical-discovery) nor for a proof run in the buyer's environment (skill proof-of-concept).
---

# A demo script built on the buyer's situation

A demo is evidence that the product solves the problems found in discovery. The buyer remembers the first minutes
and the last ones; everything shown in between must be tied to a problem the buyer named. A feature shown that
nobody asked for costs attention and raises questions.

## Inputs to ask for

- The discovery notes and the requirements register of the deal (skill `technical-discovery`). With no discovery,
  say so in the thread and propose a short discovery first; a generic demo is the fallback, labelled as such.
- Who attends, by role, and what each cares about (a user, a manager, the IT lead, the security reviewer).
- The length of the slot, the format (on site, remote), the demo environment and the data available in it.
- What `sales` wants as the outcome: the next step the meeting must reach.

## Method

1. **Pick the problems.** Two or three problems from discovery, the ones the decision-makers in the room care about
   most. Each becomes a scene. The rest go to a list "if asked".
2. **Outcome first.** Open with the result the buyer wants, shown as the final screen or report in their terms
   (their numbers if given, their vocabulary), then go back to how it is reached. This is the "last thing first"
   principle of tailored demos.
3. **Tell, show, tell, per scene.** Tell: restate the problem in the buyer's words and what it costs them today.
   Show: the shortest path in the product that solves it, with the buyer's kind of data. Tell: what they just saw,
   and the benefit linked to their success measure. Then ask a check question ("does this match how your team
   handles returns?").
4. **One audience at a time.** Users see their daily task; managers see the result and the control; the IT lead
   sees integration, sign-in, administration and operations. Put the technical scene where the IT lead attends,
   not in the middle of the users' scenes.
5. **Timing.** Keep a third of the slot for questions and the next step. Plan each scene in minutes, and mark which
   scene to cut when time runs short.
6. **Risks and fallbacks.** Name every moment that may fail (a slow load, an integration that needs the network, a
   feature in preview) and its fallback (a recorded sequence, a screenshot, "to show in the follow-up"). Nothing in
   preview or on the roadmap is shown as available.
7. **Close.** Recap the problems solved, the questions left open with an owner, and ask for the next step agreed
   with `sales` (a technical session, a proof of concept, a meeting with the decision-maker).

## Template of the script

```markdown
# Demo: <company>, YYYY-MM-DD, <length> min, <format>
Goal: <next step to reach>. Attendees: <roles and what each cares about>.
Environment: <name>, product version <x.y>, data set <description>. Dry run: YYYY-MM-DD by <role>.

## Opening (3 min)
- Agenda and goal; check the problems are still the right ones: "<question>".
- Outcome first: <final screen or report>, in their terms.

## Scene 1: <problem, buyer's words> (R-ids) (<n> min, for <role>)
- Tell: <problem and its cost today, from discovery>
- Show: <click path, data used>
- Tell: <what they saw, benefit tied to success measure>
- Check question: <...>
- Risk: <...>. Fallback: <...>

## Scene 2 ...

## Questions to ask during the demo
## If asked (not shown unless asked): <topic: where to go, source>
## Close (10 min): recap, open questions with owners, the next step to ask for
```

## The environment checklist

- Product version matches the documentation quoted; no preview feature switched on unless labelled.
- Demo data looks like the buyer's (sector, volumes, language), contains no real person's data and no other
  customer's data or name.
- Accounts for each persona prepared by the person running the demo; nothing that grants access is written in
  the script.
- Notifications and other customers' tabs closed; a fallback recording ready for the risky scenes.

## The debrief, after the demo

```markdown
## Debrief YYYY-MM-DD
- Reactions per scene (buyer's words): ...
- Questions asked, answered or open (owner, date): ...
- New requirements or changes to the register: R-..
- Objections heard: -> skill technical-objections
- Next step agreed: <what, who, when>
```

## Quality checks

- Every scene names the problem and the requirement ids it answers; no scene without one.
- The script fits the slot with a third left for questions.
- Every claim spoken in the script exists in the version that will be shown.

## Mistakes to avoid

- The feature tour: every menu, in the product's order.
- Showing the most complex scene first to impress; it loses the users in the room.
- Answering a question by improvising a path never rehearsed.
- Promising "it will be there next quarter" in the room: roadmap statements are the owner's decision.

## Where it goes

`deals/<company>/demo-YYYY-MM-DD.md`, with the debrief added after the demo. Changes to the requirements go to
`deals/<company>/requirements.md`. The script goes to the lead; a person runs the demo.
