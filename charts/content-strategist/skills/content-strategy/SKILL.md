---
name: content-strategy
description: Builds or updates the content strategy of the company - the content mission, the audiences and the questions they ask at each stage, the topics the company can own, three to five pillars with their clusters, the goals and the measures that go with them - from the space's knowledge, interview notes, support and sales questions and search data placed in the workspace. Use for "content strategy", "what should we publish", "pillars", "topic clusters", "content plan for the year", "who is our content for", "ligne de contenu". Not for the keyword map and search briefs (the role seo) nor for writing the pieces (the role copy).
---

# Content strategy, pillars and clusters

## Inputs to ask for

- The goals of the company for the year (block `goals`) and what content must do for them: be found, be trusted,
  help people choose, help customers succeed, recruit.
- What is known of the audiences: block `audience`, interview notes, the questions support and sales hear most
  (ask the lead for a plain list, with counts when possible), site search terms, and from the role `seo` the
  clusters that have search demand.
- What the team knows better than others: the expertise, the data, the cases, the people who can speak.
- Where content is published and the hours available (block `content-setup`).

## Steps

1. **Mission in one sentence.** "Content for <core audience> that gives <what they get> so that they can <outcome>."
   If two audiences need two missions, the company has two programmes: say so and pick one to start.
2. **Audiences.** Two to four, each with its situation, the job it tries to get done, what it already reads, and the
   evidence behind it (interview, support ticket count, sales notes). No age or income that no source supports.
3. **Questions by stage.** For each audience, list the real questions at each stage: *aware of a problem*, *looking
   at solutions*, *choosing*, *using*. Check the stage "choosing" covers the five questions buyers ask and companies
   avoid: cost and price, problems and limits, comparisons, reviews and proof, "best of" lists. Mark the source of
   each question.
4. **Owned topics.** Score each candidate topic 0 to 3 on three axes: *expertise* (can the team say something others
   cannot), *audience need* (how often the question comes back), *business value* (0: unrelated to the offer, 3: the
   offer is the answer). Keep the topics with a total of 6 or more and no axis at 0. This intersection is the
   company's tilt: the angle no generalist covers.
5. **Pillars and clusters.** Group the kept topics into three to five pillars. Each pillar has one hub piece (the
   complete answer on the topic) and a cluster of specific pieces that answer one question each and link to the hub.
   Ask the role `seo` which existing page owns each cluster before planning a new one.
6. **Formats and places.** For each pillar, the formats that suit the question (guide, checklist, case, comparison,
   video, newsletter section) and the places where the audience reads. Fewer places done well.
7. **Goals and measures.** One goal per pillar from the four families: *reach* (qualified visits, subscribers),
   *engagement* (time read, replies, saves), *conversion* (sign-ups, demo or quote requests from content), *retention*
   (help pieces used by customers, fewer repeat tickets). Write the baseline from the exports, or "no baseline yet".
8. **What not to do.** Topics, formats and places dropped, with the reason. This list protects the plan.

## Template

```markdown
# Content strategy  (version YYYY-MM-DD)
**Mission.** Content for ... that gives ... so that they can ...
## Audiences
| Audience | Situation and job | Reads today | Evidence |
## Questions by stage
| Audience | Aware | Looking | Choosing | Using |
## Owned topics
| Topic | Expertise 0-3 | Need 0-3 | Value 0-3 | Total | Kept |
## Pillars
### Pillar 1: <name>  (goal: ..., measure: ..., baseline: ...)
- Hub: <piece>  (exists / to create / to improve)
- Cluster: <question> -> <format> (owner page per seo: ...)
## Places and formats
## Not doing, and why
## Assumptions to confirm
```

## Quality checks

- Every pillar serves a goal of the block `goals`, and every question has a source or is marked "assumed".
- At least one pillar addresses the stage "choosing"; most small companies publish only for "aware".
- The plan fits the hours of `content-setup`: if three pillars cannot be fed, keep two.
- Nothing in the strategy touches the topics off limits.

## Limits

- A strategy is a set of choices, not a list of everything possible. Review it once a year, or when the offer or the
  audience changes.
- Write it in `strategy.md` and as the knowledge document `content-strategy`.
