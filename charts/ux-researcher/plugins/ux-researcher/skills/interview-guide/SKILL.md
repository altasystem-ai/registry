---
name: interview-guide
description: Writes a user interview guide built on stories of past behaviour (in the spirit of The Mom Test and continuous discovery interviewing), with neutral follow-up prompts, a note template and the rules for the interviewer, and reviews an existing guide for leading questions. Use for "interview guide", "what should we ask users", "discussion guide", "customer interviews", "check my questions", "how to interview". Not for the plan of the study (skill research-plan) nor for usability tasks (skill usability-study).
---

# The interview guide that does not lead

People are poor at predicting what they will do and kind about ideas they are shown. A good interview collects
specific stories from the past and lets the problems appear without being named.

## Inputs to ask for

- The research plan: the decision, the research questions, the group interviewed.
- Session length (30 to 45 minutes is usual) and format, remote or in person.
- Any guide already written, to review rather than rewrite.

## Steps

1. **From research question to story prompts.** For each research question, find the moment in the person's life
   where the answer lives, and ask for the last time it happened: "Tell me about the last time you <did the job>."
2. **Excavate the story.** Follow the timeline: what started it, what they did first, then, who was involved, what
   tool, where it got hard, what they did about it, how it ended. Prompts that do not lead: "What happened next?",
   "Tell me more about that.", "Why was that important?", "How did you handle it?", "What did it cost (time,
   money, people)?", "What else did you try?".
3. **Order.** Warm-up on their role and a normal week; one to three stories; specific probes; a close with "Is there
   anything I should have asked?" and "Who else should I talk to?".
4. **Neutral wording check.** Remove: the product's name and features, adjectives that suggest an answer ("how
   frustrating was"), double questions, hypotheticals ("would you"), price questions, yes/no questions.
5. **Note template.** One per participant, coded, with the story timeline, quotes word for word, what they did
   versus what they said, pains with their cost, workarounds, and the interviewer's own reactions kept apart.
6. **Interviewer rules** at the top of the guide, so anyone can run it.

## Template

```markdown
# Interview guide: <learning goal>  (YYYY-MM-DD)
Group: <who, qualifying behaviour>. Length: <30 to 45 min>. Consent read and agreed before recording.

## Interviewer rules
- Talk 20 percent, listen 80. Silence is fine: wait.
- Ask about the past and specifics, not the future or "usually".
- Never pitch, never name the feature, never defend the product.
- Follow the story, not the script order. Ask "why" up to three times, gently.
- A compliment or a wish is noted, then redirected: "When did that last happen?"

## 1. Warm-up (3 min)
"What is your role, and what does a normal week look like?"
## 2. The story (20 min)
"Tell me about the last time you <did the job>." Then: what started it, then what, who else, which tool,
the hardest part, what you did about it, how it ended.
## 3. Probes for <research question 2> (10 min)
## 4. Close (3 min)
"Anything I should have asked?" "Who else should I talk to?"

## Banned
"Would you use...?", "How much would you pay...?", "Do you like...?", "Wouldn't it be easier if...?"

## Notes, P<n>
| Time | Said or did | Quote (word for word) | Pain and its cost | Workaround | My reaction (kept apart) |
```

## Reviewing a guide

For each question: leading (contains the answer), hypothetical, about the future, double, closed, or fine. Propose a
rewrite for every question that is not fine, and say which research question each one serves.

## Rules

- One research question can need several story prompts; one prompt never serves no research question.
- Two interviewers when possible: one asks, one takes notes.
- Write in `studies/YYYY-MM-DD-<topic>/guide.md`.

## Mistakes to avoid

- A list of 25 questions read in order: the guide is a map, not a survey.
- Asking people to design the solution.
- Counting "I would definitely use it" as evidence.
