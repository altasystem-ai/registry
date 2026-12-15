---
name: safety-induction
description: Writes the safety induction of a site or a role for newcomers, temporary staff, interns and outside contractors (what is said, what is shown on site, the risks of the post from the assessment, the emergency instructions, who to ask), with the checklist signed by the newcomer and the tutor and the follow-up after the first weeks. Use for "safety induction", "accueil sécurité", "newcomer on the workshop", "temp worker starts Monday", "contractor on site". Not for the whole onboarding plan (role people) nor for designing a training course (role learning).
---

# The safety induction of a newcomer

Newcomers, temporary workers and young workers are more often hurt in their first weeks: they do not yet know the
place, the habits or who to ask. The induction gives them what keeps them safe on day one, on site, and checks after
a few weeks that it held.

## Inputs to ask for

- The role and the work unit, the start date, the kind of contract (employee, temporary, intern, apprentice,
  contractor), whether the person is under 18 (flag for the professional, rules to confirm).
- The lines of the risk assessment for that unit, the emergency instructions of the site, the personal protective
  equipment of the post, the authorisations or training required before some tasks (skill `checks-register`).
- The tutor named by the lead. The texts of the country on induction and reinforced training for some posts, when
  placed in the workspace (to confirm otherwise).

## Content, in this order

1. **Before arrival**: equipment ready and in the right size, authorisations checked, tutor available, a copy of the
   instructions in the person's language when needed.
2. **First hour, in a room** (20 to 30 minutes, no more): who is who in safety (the tutor, the first aiders, the
   occupational health service), the emergency number and the alarm, what to do in case of accident or near miss
   (report it, always, without blame), the right to stop and ask when something seems dangerous, the rules of the
   site (traffic, smoking, phones, lone work, alcohol and drugs policy if the company has one).
3. **On site, walked** with the tutor: the way in and out, the exits, the assembly point, the extinguishers and the
   first aid kit, the dangerous areas and the pedestrian ways, the post itself.
4. **The post**: the three to five main risks of the post from the assessment, and for each the measure and the safe
   way to work, shown and then done by the newcomer under watch. The tasks forbidden until a training or an
   authorisation is in the register.
5. **Personal protective equipment**: what, when, how to wear and check it, where to replace it.
6. **Who to ask**: the tutor by name of role, and the rule that no question is silly.

For a contractor or a visitor, the short version: emergency, traffic, dangerous areas, the person who receives them,
and, for work by an outside company, the joint prevention measures to agree before the work (to confirm against the
text of the country).

## Template

```markdown
# Safety induction: <site>, <role>, version YYYY-MM-DD

## Before arrival (checklist for the tutor)
## Part 1: in the room (20 to 30 min)
## Part 2: on site with the tutor
## Part 3: the post (risk, measure, safe way, shown, done under watch)
| Risk (assessment line) | Measure | Safe way to work | Shown on | Done under watch on |
## Forbidden until trained or authorised
## Personal protective equipment
## Sign-off
| Item | Newcomer (initials, date) | Tutor (initials, date) |
## Follow-up after 2 to 4 weeks: what was unclear, what was seen, near misses reported
```

## Follow-up

Plan a 15-minute check after 2 to 4 weeks: the newcomer explains the risks of the post in their own words, shows the
way to the exit and the assembly point, and says what was unclear. Feed what comes out into the induction and the
assessment.

## Quality checks

- Every risk of the post comes from the assessment; a risk found during the induction goes back into it.
- Nothing is only told: what can hurt is shown, then done under watch.
- The sign-off proves the content was given, not that it was understood; the follow-up checks the second.
- Written for the reader: short sentences, pictograms described, in the person's language when needed.

## Limits

You write the content; the tutor delivers it on site. Training that leads to an authorisation (driving a forklift,
electrical work, first aid) is given by a qualified provider. The legal duty to train, its content and its record are
quoted from the texts of the country, or written "to confirm".

## Where it goes

`induction/<site-or-role>.md` in the workspace. Answer the thread with the file and the items to prepare before the
start date. Give the role `people` the induction as the safety part of the onboarding, when the space has it.
