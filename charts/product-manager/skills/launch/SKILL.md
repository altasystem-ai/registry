---
name: launch
description: Prepares a launch: the checklist (who is told what, support and sales ready, measurement in place, rollback), the release notes for customers and the internal note. Use for "we ship on Friday", "release notes", "changelog", "launch plan", "announce the feature", "what do support need". Not for the spec (product-spec) or for reading results after launch (product-metrics).
---

# Launch checklist and release notes

## Inputs to ask for

- What ships, the spec it comes from, the date, who gets it (everyone, a plan, a percentage).
- The launch tier: 1 major (new capability, a reason to talk to every customer), 2 notable (an improvement users
  will notice), 3 minor (a fix, a small change: release notes only).

## Checklist (`launches/YYYY-MM-DD-<slug>.md`)

```markdown
# Launch: <name>, tier <1|2|3>, <date>
Spec: specs/<file>. Status: draft | ready | shipped | rolled back

## Before (D-7 to D-1)
- [ ] Acceptance criteria all checked by someone other than the builder (the release decision of the role `qa`,
      when the space has it)
- [ ] Event live and seen firing in the measurement tool (metrics.md)
- [ ] Success criterion and guardrail written, dashboard or query ready
- [ ] Rollback: how (flag off, previous version), who can do it, how long it takes
- [ ] Support: what changes, 3 to 5 likely questions with answers, known limits
- [ ] Sales and success: the one-line pitch, who to tell first, what not to promise
- [ ] Docs or help page updated (role `docs`, when the space has it)
- [ ] Data and privacy: new personal data collected? if yes, the owner has agreed (and the role `privacy`, when the
      space has it, has recorded it)
- [ ] Go or no-go asked of the owner on D-1, through the lead

## Who is told what
| Audience | Message | Channel | When | Prepared by | Sent by |
|---|---|---|---|---|---|
| support | ... | ... | D-2 | Maya | the lead, after owner says yes |

## Day of release
- [ ] Rollout (percentage or all), time
- [ ] Watch for 2 hours: errors, guardrail, support queue
## After
- [ ] D+7 and D+30 reading against the criterion (product-metrics)
- [ ] Requesters in feedback-log told it shipped
```

## Release notes

```markdown
## <Feature name, a benefit in plain words> (<date>)
<What can now be done, in 1 to 3 sentences, from the customer's side.>
- How to use it: <steps>
- Who gets it: <plans, rollout>
- Known limits: <...>
```

When the space has the role `docs`, it writes the release notes and the changelog from this launch plan (its skill
`release-notes`); the plan says what ships and for whom, and the notes below are its brief.

Rules: lead with what the customer can now do, not with what the team built; one benefit per item; no internal
names, no ticket numbers; impersonal and concrete; a fix says what was wrong and that it is fixed. Write a version in
each language the customers read when the `audience` block names more than one.

Write the checklist and the notes with `knowledge_write`, kind `launch-plan`.

## Rules of the role

- Everything that goes outside (notes, e-mails, posts) is prepared here and sent by the lead after the owner agrees.
- No launch without a rollback path and an owner of the rollback.
- Tier 1 waits for support to be ready, even if the code is ready.

## Mistakes to avoid

- Telling customers before support knows.
- A date promised in public before the go.
- No one watching the first hours.
