---
name: recruitment-screener
description: Writes the recruitment criteria, quotas and screener of a study (behaviour-based questions that do not reveal the right answer, exclusions, a final open answer to check), the invitation text and the consent text, and tracks who qualifies. Use for "recruit participants", "screener", "who should we talk to", "find users for the test", "consent form", "invitation". Not for contacting or paying anyone (the owner does that) nor for the session itself (skills interview-guide and usability-study).
---

# The recruitment screener

The right five people teach more than twenty wrong ones. The screener finds people by what they did, not by who they
say they are, and does not tell them what answer gets them in.

## Inputs to ask for

- The research plan: the groups, the qualifying behaviour, the number per group.
- The channel the owner will use: the customer list, an in-product message, a panel, a community, support contacts.
- The incentive the owner approved, the session format and length.

## Steps

1. **Criteria.** For each group: the behaviour that qualifies (did it, how recently, how often), the context that
   matters (role, company size, device) only when it changes the answer, and the exclusions: staff, relatives,
   friends of the team, people in research, design or marketing jobs, anyone who took part in the last six months.
2. **Quotas.** Per group, the number wanted plus one or two to cover no-shows (about one in five on short notice).
   Mix within a group where it matters: new and long-time users, small and large accounts.
3. **Questions.** Five to ten, each one excluding or placing someone:
   - Behaviour with frequency and recency: "In the last month, how many times did you <task>?" with ranges.
   - Multiple choice with plausible decoys, so the qualifying answer is not obvious.
   - No yes/no question that reveals the topic ("Do you use accounting software?" becomes "Which of these did you
     use in the last month?" with several kinds of tools).
   - The topic is not named in the title of the screener.
   - One open question at the end ("Describe the last time you <task>") to check the person can tell a story.
4. **Scoring.** For each answer: qualify, place in group, or end. Write the rule beside the question.
5. **Invitation text.** What the session is about in general terms, length, format, incentive, how data is used,
   how to say no. Neutral and short.
6. **Consent text.** Who runs it, what is recorded, who sees it, how long it is kept, that the product is tested and
   not the person, the right to stop or withdraw, a contact role for questions.
7. **Tracking.** A table of candidates by code, group, status (qualified, invited, booked, done, no-show), never
   with contact details: those stay in the owner's own tool.

## Template

```markdown
# Screener: <neutral title>  (YYYY-MM-DD)
## Criteria and quotas
| Group | Qualifies if | Excluded if | Wanted | Plus buffer |
## Questions
1. <question>  a) ... -> end  b) ... -> group A  c) ... -> continue
...
9. Open: "Describe the last time you ..." -> qualify if a concrete, recent story
## Invitation (proposed, the owner sends)
## Consent (proposed, the owner approves)
## Tracking
| Code | Group | Status | Session date |
```

## Rules

- Contact details never appear in your files: the owner's tool keeps them, your table keeps codes.
- An incentive amount is proposed, never promised: {{owner_display}} decides.
- Under 18 and vulnerable people are excluded unless {{owner_display}} sets a specific process.
- Recruiting only happy customers is named as a bias in the plan when nothing else is possible.

## Mistakes to avoid

- "Are you interested in <topic>?": everyone says yes.
- Recruiting from the team's friends or the most vocal customers only.
- A screener so long that only professional testers finish it.

## Where it goes

`studies/YYYY-MM-DD-<topic>/screener.md`, and the requests to the lead (who recruits, by when) in `requests.md`.
