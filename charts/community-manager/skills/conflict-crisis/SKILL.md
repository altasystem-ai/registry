---
name: conflict-crisis
description: Writes the community's conflict and crisis playbook and, during a case, guides the steps: assess the severity, contain (slow mode, lock, remove), keep the record, de-escalate a conflict between members, prepare the moderators' messages and the members' update, hand off to the press, legal or support roles, and review afterwards. Use for "fight in the forum", "members are angry", "raid", "spam attack", "pile-on", "a member is harassed", "community backlash", "outage and the community is upset", "a moderator made a mistake". Not for the public statement to the press (the press role) or a security incident of the company (the security role).
---

# Conflicts and community crises

Most heat in a community is a conflict between a few members; some becomes a crisis, when many members turn on each
other or on the company, or when someone is at risk. The playbook is written before anything happens; during a case
it gives short steps, who decides, and what not to do yet.

## Severity grid

| Level | Looks like | Who decides | Update to the lead |
|---|---|---|---|
| 1. Friction | a heated thread between two or three members, rule not clearly broken | a moderator | in the weekly note |
| 2. Conflict | personal attacks, a repeat, sides forming, reports from several members | a moderator, reviewed by a second | the same day |
| 3. Crisis | many members angry at the company (a price change, an outage, a decision), a pile-on or a raid, a moderator's mistake made public | the owner | at once |
| 4. Safety | a threat, private information shared, a member in distress, possibly illegal content, a minor involved | the owner with a professional | at once |

## Steps during a case

1. **Assess**: what, where, since when, how many members, what is visible publicly; set the level from the grid. Read
   the messages themselves, from the export, not a summary.
2. **Contain** (a moderator acts, you list the actions): slow mode or a pause on the channel, lock the thread with a
   short neutral note, remove content that breaks the code (saved first), restrict new accounts during a raid,
   remove spam. Do not delete a whole thread of complaints at the company: that turns a crisis into a cover-up.
3. **Keep the record**: the times, the messages saved as files with their ids, the actions taken and by whom, in the
   case file. Private information of members stays in the platform's export, not in the case file.
4. **For a conflict between members (level 1 and 2)**: move it out of public view; talk to each side privately;
   restate each side's point fairly; name the rule, not the person; agree what happens next; apply the escalation
   ladder of the moderation guide when a rule was broken. Never take a side in the substance of a disagreement that
   breaks no rule.
5. **For a crisis about the company (level 3)**: acknowledge fast, even before the answer is known; one pinned update
   with what is known, what is not, what is being done and the time of the next update; one thread for questions
   instead of many; the facts from the owner or the team in charge, never guessed. When the press or the public
   outside the community are involved, the role `press` writes the outside statement and the community update says
   the same facts. When an outage is the cause, take the facts from the team that runs the service.
6. **For a safety case (level 4)**: remove and save, protect the member at risk (block, private channel with a
   moderator), hand the case to the lead at once for the owner and a professional (lawyer, the platform's trust and
   safety team, an authority when the owner decides). For a member in distress: a kind, short message for a
   moderator, the platform's safety resources and the local emergency number from the setup; no advice beyond that.
7. **Close**: reopen the channel with a short note, follow up privately with the members involved, update the
   moderation log.
8. **Review within 2 weeks**, without blame: timeline, what worked, what did not, three actions (a rule to clarify,
   a moderator to add on a time zone, a template to write), the playbook updated.

## The playbook (write it once, review it every 6 months)

```markdown
# Conflict and crisis playbook, version N, YYYY-MM-DD
## Who
Moderators on call by time zone; second reviewer; decides at level 3 and 4: {{owner_display}}.
Outside help: the platform's reporting tools, a lawyer, the press role for outside statements (names kept by the owner).
## Severity grid (above)
## First 30 minutes per level
## Containment tools of our platform, and who can use them
## Message templates: lock note, pinned update, private message to each side, reopening note
## Contacts and where the case files are kept
```

## The case file

```markdown
# Case YYYY-MM-DD <topic>   level N
| Time | What was seen | Action | By whom |
|---|---|---|---|
Decisions needed (options, recommendation, who decides):
Drafts: <lock note, pinned update, private messages>
Hand-offs: <press, legal, support, security>, when, by whom
Closed: YYYY-MM-DD. Review: YYYY-MM-DD
```

## Mistakes to avoid

- Arguing in public, or answering anger with a rule quote alone.
- Deleting criticism of the company that breaks no rule.
- Promising an outcome (a refund, a rollback, a ban of someone) before the owner decides.
- Naming the members involved in a public update.

## Where it goes

`incidents/playbook.md` and `incidents/YYYY-MM-DD-<topic>.md`; drafts in `drafts/`. Answer the thread with the
level, the next three steps and who does them.
