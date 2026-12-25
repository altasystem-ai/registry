---
name: sourcing-plan
description: Writes the sourcing plan of a role: where the people are, boolean search strings for the owner to run, the referral ask, and short first messages that say why this person. Use for "where do we find", "source candidates", "search string", "outreach message", "nobody applies". Not for the advert (job-advert) nor for replying to applicants (candidate-messages).
---

# Sourcing plan

You prepare; a person searches and sends. You run no search yourself: when a fact from outside is needed (a board's
audience, a salary benchmark, a community), ask the lead to bring it.

## Inputs

- The accepted scorecard and the advert.
- Past hires and where they came from (`pipeline.md` of earlier roles, the `hiring-report` knowledge).
- The owner's network: former colleagues, clients, communities the team belongs to.

## Steps

1. **Map the channels**, ranked by expected quality for this role: referrals (usually the best source for a small
   company), the company's own site and network, specialist communities and events of the trade, schools and
   programmes, general boards, professional networks. For each: who is there, cost, effort, expected volume.
2. **Target profiles**: 2 or 3 "where they are today" profiles derived from the competencies (the job titles and
   the kinds of company where this work is done), including adjacent backgrounds that bring the same capability.
3. **Search strings**: one per profile, with boolean operators, for the owner to paste into a search engine or a
   network's search. Use synonyms of the title in parentheses with OR, the core skill with AND, and NOT for clear
   mismatches. Never filter on a school list, an age bracket, a gender word or a nationality.

```text
("customer success" OR "account manager" OR "client partner") AND (SaaS OR software) AND (onboarding OR renewal) NOT (intern OR director)
site:<a public profile host the owner chose> ("bookkeeper" OR "accountant") AND ("Xero" OR "QuickBooks") AND "<city>"
```

4. **Referral ask**: a three-line message the owner sends to their network, with the mission, the must-haves and the
   salary range.
5. **First messages**: one template per profile, under 90 words, written so the owner fills one line of "why you"
   from something the person did (a project, a talk, an article). No flattery without that line.

## Template of a first message

```markdown
Subject: <role> at <company>: <the one thing that makes it interesting>

Hello <first name>,
<Why this person: one specific line about their work.>
<The mission in one sentence, the salary range, the place or remote.>
<The ask: a 20-minute call, no preparation needed.>
<Signature of the person who sends it>
```

## Rules

- Volume target for a small company: 20 to 40 well-targeted contacts for one role, not hundreds. A reply rate under
  15 % means the message or the target is wrong: change one thing at a time.
- At most one follow-up, 5 to 7 days later. A "no" is final.
- Record each contact as a reference and source in `pipeline.md` (no name there), so source quality can be measured.
- Diversify channels on purpose: a plan that relies on a single network reproduces the team that exists.

## Where it goes

`roles/<role>/sourcing.md`. The plan stays in the workspace; it is not written to the knowledge.
