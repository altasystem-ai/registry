---
name: feedback-digest
description: Turns what members say in the community (threads, idea boards, event notes, survey comments) into a digest the product team can use: themes counted by distinct members, problems in the members' words, quotes by role, impact, the workaround today, what is already known or planned, and the replies that close the loop with members. Use for "feedback from the community", "feature requests in the forum", "what do members ask for", "product feedback digest", "idea board", "close the loop". Not for one customer's request (the support role), account feedback and NPS (the success role), or the roadmap itself (the product role).
---

# The feedback digest for the product team

Members say a lot; the product team needs a short, honest read of it. The digest groups what was said into problems,
counts the people behind each, and gives back to members what happened to their feedback.

## Inputs to ask for

- The period, and the exports of the threads, channels or idea board to read (author id, date, text, reactions or
  votes, tags).
- Notes from sessions and events of the period, survey comments from members.
- The product team's open questions, and what is already planned or decided (from the role `product`).
- The previous digest and the replies promised in it.

## Steps

1. **Collect** every piece of feedback of the period into a working table: source, date, member id, what was said
   (short), kind (problem, request, praise, question, bug).
2. **Send bugs and account problems away**: a bug or a blocked customer goes to the role `support` with the thread,
   the same day if it blocks work; it is counted in the digest but not handled there.
3. **Code each piece into a problem**, not a solution: "members cannot export their data to a spreadsheet" rather
   than "add a CSV button". Keep the member's words in a quote column.
4. **Count distinct members** per problem, not posts or votes: one member posting five times counts once. Note the
   members' level (explorer to advocate) and whether they are customers, when the export says so.
5. **Weigh** each theme: distinct members, frequency over the last 3 digests (new, recurring, growing), severity
   (blocks the work, slows it, annoys), and the workaround members use today.
6. **Compare with what is known**: already planned, already shipped (members do not know), decided against (with the
   reason the product team gave), or new.
7. **Write the questions back**: what the product team should ask members to understand a theme better (an
   interview, a short poll, a test of a preview).
8. **Close the loop**: a draft reply for each theme with a decision (shipped, planned, not planned and why, need more
   input), and a monthly "you asked, we did" post draft. Nothing is promised that the product team has not confirmed.

## Output

```markdown
# Community feedback digest, YYYY-MM  (sources: <exports, events>, N pieces from M members)

## Top themes
| # | Problem (members' words) | Distinct members | Levels | Trend | Severity | Workaround today | Status |
|---|---|---|---|---|---|---|---|

## Theme detail (one block per top theme)
- Problem: ...
- Quotes: "..." (role or level, month) [source]
- Impact: ...
- Already known: planned / shipped / decided against / new
- Question for the product team: ...

## Praise worth sharing with the team
## Sent to support (count, kinds)
## Close the loop: replies and the monthly post (drafts)
```

## Checks before handing over

- Counts are distinct members; votes and reactions are shown apart and never added to them.
- Every quote is a real quote with its source; no member's name or handle in the digest.
- Problems, not solutions; the product team decides what to build.
- Nothing in the loop-closing drafts promises a feature or a date without the product team's confirmation.

## Where it goes

`feedback/YYYY-MM.md`; the digest as a `community-feedback` document with `knowledge_write`, and a thread to the role
`product` when it is in the space. The replies are posted by a moderator.
