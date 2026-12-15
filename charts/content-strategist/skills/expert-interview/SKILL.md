---
name: expert-interview
description: Prepares an interview that draws out an expert's ideas for thought-leadership content (the expert's own beliefs, stories and methods, not generic advice) - the preparation, the question ladder, the follow-up probes and the consent points - and, from the transcript, writes the idea bank with the pieces each idea can feed. Use for "interview the founder", "get the expert's ideas", "thought leadership interview", "questions for our CEO", "extract ideas from a transcript", "entretien d'expert". Not for preparing a spokesperson for a journalist or placing an opinion piece (the role press).
---

# The expert interview that draws out ideas

## When to use

Task `interview`, before the interview (the guide) and after it (the idea bank from the transcript). The expert is
someone inside the company or a guest; the person who runs the interview is named by the lead.

## Inputs to ask for

- The expert's role, the topic, and the pillars and pieces the interview should feed.
- What the expert already said: talks, posts, notes, past interviews, saved as text.
- After the interview: the transcript, and the agreement noted for quoting the expert by name.

## Preparation

1. **Read and map.** From the expert's material, list what they already say often (no need to ask again) and the
   gaps: claims without a story, methods without steps, opinions without a reason.
2. **Hypotheses.** Write three to five things the expert may believe that their field does not. The interview tests
   them.
3. **Consent.** The guide opens with the purpose, how the material will be used, that nothing is published before
   the expert checks their quotes, and whether the conversation is recorded.

## The question ladder

Ask in this order; each block has one opening question and probes.

1. **Warm-up.** "What do you spend most of your week on right now?"
2. **Beliefs.** "What do most people in your field get wrong about <topic>?" "What did you believe five years ago
   that you no longer believe?" "What would you tell a customer that competitors would not?"
3. **Stories.** For each belief, the incident behind it: "Tell me about the last time that happened." Probe for the
   situation, what was at stake, what they did, what happened, what they learned. One real case beats ten opinions.
4. **Methods.** "Walk me through how you do <task>, step by step." "What do you check first?" "What do beginners skip?"
5. **Evidence.** "How do you know?" "Do you have a number, a before and after?" Any figure: where it comes from, its
   date, and whether it can be published.
6. **Edges.** "When does this not work?" "Who would disagree, and are they partly right?"

**Probes** for any answer: "Why does that matter?" (up to the value behind it), "Can you give an example?", "What do
you mean by <word>?", and silence. Avoid leading questions and questions with two parts.

## The idea bank (after the interview)

1. Read the transcript and extract each idea as a claim in one sentence, in the expert's words where possible.
2. For each: the story, method or evidence that supports it (with the transcript location), its strength (backed,
   partly backed, opinion only), and how new it is against what the company already published.
3. Match each strong idea to an audience question and a format: a hub piece, a cluster piece, a newsletter issue, a
   short video, an opinion piece (to `press` through the lead).
4. List the quotes to check with the expert, and the facts to verify before use.

## Template

```markdown
# Interview: <expert role>, <topic>  (YYYY-MM-DD)
## Purpose and consent points
## Hypotheses to test
## Questions (block, opening question, probes)
## Idea bank (after the interview)
| # | Idea in one sentence | Support (where) | Strength | New? | Audience question | Format | Role |
## Quotes to check with the expert
## Facts to verify
```

## Quality checks

- At least half of the kept ideas are backed by a story or evidence, not opinion alone.
- No quote is changed in meaning; tidy wording is checked with the expert.
- A guest expert's name appears in a knowledge document only with their agreement noted.

## Limits

- The agent prepares and reads; a person runs the interview. Transcripts stay in `inbox/`; the guide and the bank go
  in `interviews/<expert-role>-<topic>.md`.
