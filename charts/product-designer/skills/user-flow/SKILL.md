---
name: user-flow
description: Maps a user flow and the information architecture behind it, with the entry points, the steps, the decisions, the exits, the screen inventory and the state matrix (empty, loading, error, partial, success, edge cases). Use for "user journey", "flow", "how does the person get from", "sitemap", "navigation", "which screens do we need", "onboarding", "checkout". Not for the detail of one screen (use screen-spec) nor for the wording (use interface-copy).
---

# A user flow and its screens

A flow shows how one person reaches one goal, step by step, including every way it can go wrong. It is written
before screens, so that no screen is designed that the flow does not need.

## When to use

- After a brief is agreed, before any screen specification.
- When a feature touches more than one screen, or when people get lost (support tickets, drop-off).
- To review the navigation or the structure of a product (information architecture).

## Inputs

The agreed brief (or its problem, person and goal), the screens that exist today, the entry points (link, e-mail,
notification, search, direct), and what the system knows about the person at each step (signed in, first visit, role).

## Steps

1. Name the goal and the single happy path, in 3 to 9 steps. More than 9 steps: split the flow or remove steps.
2. List the entry points and the exit points (goal reached, abandoned, sent elsewhere).
3. For each step, write the decision the person makes and the information they need to make it.
4. Add the branches: wrong input, no permission, nothing to show, slow network, offline, session expired, going back,
   double submit, interruption and return later.
5. Draw the flow as text (below). Each box is a screen or a system action; each arrow a person's action or an event.
6. Build the screen inventory: every distinct screen, with its states.
7. Fill the state matrix. A cell is either specified or marked `n/a` with a reason.
8. For navigation work: group content by the people's words (card sorting results if any), at most 7 items at the
   top level, depth of 3 levels at most for frequent tasks, and say where each item lives.

## Template

```markdown
# Flow: <goal>
- Person: <who>   - Entry: <points>   - Exit: <goal reached | abandon | elsewhere>

## Happy path
[Entry: e-mail link] -> (S1 Sign in) --valid--> (S2 Choose plan) --pick--> (S3 Pay) --ok--> (S4 Done)
                              \--invalid--> (S1 error)       \--back--> (S1)

## Steps
| # | Screen | The person decides | Needs to know | System does |
|---|---|---|---|---|

## Screen inventory and states
| Screen | Empty | Loading | Error | Partial | Success | No permission | Offline |
|---|---|---|---|---|---|---|---|
| S1 | n/a: form | spinner on button | inline per field | ... | redirect S2 | n/a | banner, retry |

## Edge cases
- Double submit: ...
- Session expires mid-flow: ...
- Back button after payment: ...

## Open questions
- ...
```

## Rules and thresholds

- Loading: under 1 second, no indicator; 1 to 10 seconds, an indicator; over 10 seconds, progress and a way to leave.
- An empty state is a screen of its own: what this is, why it is empty, the one action that fills it.
- An error state says what happened and what to do; it keeps what the person typed.
- Every destructive step has an undo or a confirmation naming the object ("Delete 3 invoices").
- Recognition over recall: no step asks the person to remember something from a previous screen.

## Mistakes to avoid

- Drawing only the happy path.
- One screen per database table instead of one screen per decision.
- Forgetting the return path: e-mail link opened on another device, a notification tapped a week later.

## Where it goes

`flows/<flow>.md`, then `knowledge_write` kind `screen-spec`, titled "Flow: <goal>".
