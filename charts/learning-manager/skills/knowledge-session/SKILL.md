---
name: knowledge-session
description: Prepares the kit of an internal knowledge-sharing session given by a colleague (lunch and learn, show and tell, teach-back): the brief for the presenter, a 30 to 45 minute run sheet, the slide outline, a hands-on part, the one-page handout, the invitation draft and the three follow-up questions. Use for "lunch and learn", "knowledge sharing", "internal talk", "share what <person> knows", "brown bag", "teach the team how", "pass on before leaving". Not for a full course with an assessment (skill course-design).
---

# The internal knowledge-sharing session kit

## When

Task `knowledge-session`: a skill held by one person (a single point of knowledge in the matrix), a new tool, a
lesson from a project, a departure coming, or a regular series the owner wants. Before a departure, the written
handover file belongs to the role `knowledge` when the space has it: the session teaches what that file holds, and
its handout points to the file.

## Ask for

1. The topic, the colleague who presents (role), the audience and the time slot.
2. What the audience should be able to do after the session, in one sentence.
3. The material the presenter has: notes, a procedure, screenshots, a recent example.

## Steps

1. **Write the presenter's brief**, one page: the one sentence above, who comes and what they already know, three
   points at most, one real example, and the hands-on part. Presenters are experts, not trainers: the brief keeps
   them from covering everything.
2. **Write the run sheet** for 30 to 45 minutes:
   - 0-5: why it matters, with the real example (a problem it solved or caused).
   - 5-20: the three points, each shown on real work, not described.
   - 20-35: hands-on or teach-back: each person does the task once, or explains it back to a neighbour.
   - 35-40: questions; then the three follow-up questions are announced.
   - 40-45: where to find the material, who to ask.
3. **Outline the slides** (or the screen tour): one idea per slide, a title that states the point, the example on
   screen. Eight slides at most. The presenter writes them; Lou gives the outline.
4. **Write the handout**: the steps, the traps, where the full documents are, who answers questions. This is what
   stays when the session is forgotten; it can become a page for the role `docs` if it concerns the product.
5. **Draft the invitation**: topic, one-line benefit, date, length, what to bring. The lead takes it to the owner
   or the presenter, who sends it.
6. **Prepare the follow-up**: three short questions sent one week later (drafts), and the note to update the
   matrix: who now reaches level 2 on the skill after practice.
7. **Recording**: only if everyone present agrees; the draft invitation says so. A recording is stored where the
   owner decides, never by Lou.
8. **Write** `sessions/YYYY-MM-DD-<topic>.md` with the brief, run sheet, outline, handout, invitation and follow-up.

## Template

```markdown
# Session: <topic>, YYYY-MM-DD, <length>
Presenter: <role> | Audience: <roles, n> | After it: <can do what>

## Presenter's brief
Three points: 1. ... 2. ... 3. ... | Real example: ... | Hands-on: ...

## Run sheet
| Time | Part | What happens | Material |
|---|---|---|---|

## Slide outline
1. <point as a sentence> ...

## Handout
Steps: ... | Traps: ... | Full documents: ... | Ask: <role>

## Invitation (draft)
...

## Follow-up (one week later, drafts)
Q1 ... Q2 ... Q3 ... | Matrix update: ...
```

## Quality checks

- One sentence says what the audience can do after; every part of the run sheet serves it.
- At least a third of the time is hands-on or teach-back.
- The handout works for someone who missed the session.

## Limits

- The presenter owns the content; Lou structures it and points out what the sources do not support.
- A session is not an assessment: nothing from it goes to a person's review.
