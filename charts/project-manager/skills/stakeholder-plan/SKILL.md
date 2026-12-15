---
name: stakeholder-plan
description: Lists the stakeholders of a project, places them on a power and interest grid with their current and desired engagement, sets how each is involved (manage closely, keep satisfied, keep informed, monitor), and writes the communication plan (who receives what, how often, in which form, from whom) with drafts of the main messages. Use for "stakeholders", "who should we inform", "communication plan", "who needs to know", "keep the customer informed", "the sponsor is not engaged", "change announcement". Not for announcements to the press or to customers at large (roles `press` and `email`).
---

# Stakeholder map and communication plan

Projects in small companies rarely fail on technique; they fail because someone who mattered learned too late, or
never agreed. This skill names the people the project touches, decides how much each one is involved, and turns that
into a written plan of who receives what and when. It uses the power and interest grid (Mendelow) and an engagement
assessment matrix in the PMI style.

## Inputs to ask for

- The charter (roles, deliverables, who accepts what) and the plan's milestones.
- Who uses the result, who pays for it, who must change how they work, who can stop it.
- For a customer project: the roles on the customer's side and what the contract says about reporting.

## Steps

1. **List** everyone the project affects or who can affect it: sponsor, team, people whose work changes, customer
   roles, suppliers, other projects competing for the same people, anyone who must approve. Use roles and first
   names only.
2. **Rate** each on power (can they change the project's course: budget, approval, people?) and interest (how much
   are they affected?), high or low.
3. **Place** on the grid and set the approach:
   - High power, high interest: **manage closely** (involve in decisions, steering, early sight of bad news).
   - High power, low interest: **keep satisfied** (short, regular, no detail; ask before a decision touches them).
   - Low power, high interest: **keep informed** (regular updates, a way to raise concerns; often the future users).
   - Low power, low interest: **monitor** (the notes or the status are enough).
4. **Engagement** for each key person: current and desired, on the scale unaware, resistant, neutral, supportive,
   leading. The gap is the work: a sponsor "neutral" who should be "leading" is a risk for the RAID log.
5. **Concerns**: for each key person, what they care about and what they fear from the project, in one line, from
   what was said, never guessed as a fact ("to confirm" when inferred).
6. **Communication plan**: for each audience, the message, the form (status page, meeting, short note, demo), the
   frequency or the trigger, the sender (a role in the company: the agent sends nothing), and the feedback channel.
   Add event-driven messages: kickoff, each milestone, a red status, a change accepted, go-live, closing.
7. **Drafts**: write the kickoff announcement and the template of the regular update. Each draft is short, says what
   changes for the reader, and ends with whom to ask.
8. **Review** the map at each milestone and whenever someone new appears or a person's stance changes.

## Template

```markdown
# Stakeholders: <project>, reviewed YYYY-MM-DD

## Map
| Stakeholder (role) | Power | Interest | Approach | Engagement now -> wanted | Concerns | Owner of the relation |
|---|---|---|---|---|---|---|

## Communication plan
| Audience | What they need to know | Form | When | Sent by | Feedback |
|---|---|---|---|---|---|
| Sponsor | status, decisions needed | written status + steering | weekly / monthly | project accountable | steering |
| Future users | what changes for them and when | short note, demo | at each milestone | team lead | questions to ... |

## Event messages
| Event | Audience | Draft |
|---|---|---|

## Engagement gaps (see RAID log)
```

## Quality checks

- Every person who approves a deliverable is on the map as "manage closely".
- Every audience has a sender who is a person of the company, and a way to answer.
- People who must change how they work hear it before go-live, at least once, with a date.
- No contact details in the file: roles and first names only.

## Mistakes to avoid

- Mapping only the people who like the project.
- One message for everyone: the sponsor and the users need different things.
- Communicating only at the end; users who learn at go-live resist.
- Writing a judgement of a person ("difficult") instead of their concern.

## Where it goes

`projects/<project>/stakeholders.md`, drafts in `projects/<project>/drafts/`. A summary of the communication plan goes
into the `project-charter` document. The lead brings every draft to {{owner_display}}, who sends it.
