---
name: volunteer-programme
description: Runs the volunteer cycle of a small association (plan the need, describe each role, recruit, welcome and train, schedule, support and thank, review and say goodbye) and produces role descriptions, the welcome path, the rota with its coverage check, and the yearly volunteer review. Use for "volunteers", "volunteer role", "volunteer onboarding", "rota", "schedule of volunteers", "who covers Saturday", "thank volunteers", "bénévoles", "mission bénévole", "planning des bénévoles", "accueil des bénévoles". Not for paid staff (role people) nor for members' fees (skill members-register).
---

# Volunteer roles, onboarding and rota

Volunteers give time, and time given badly organised is time lost twice. The method follows the volunteer cycle that
volunteer management practice uses everywhere: plan the need, describe the role, recruit, welcome, schedule, support
and recognise, review and part well. It stays small: a role fits on one page, a welcome fits in one hour, a rota fits
on one screen.

## Inputs to ask for

- The activities that need help, their dates and how many people each needs.
- The list of current volunteers, the roles they hold, their availability as they stated it, and their consent to be
  contacted.
- The current welcome material, internal rules, safety or safeguarding rules that apply, and the insurance cover the
  association states it has (as a document, never from memory).
- Feedback from volunteers, if any, and the number who stopped this year.

## Step 1: the need

One table: activity, period, slots per week, people per slot, skills needed, roles that work with children or
vulnerable people. That last column matters: checks required by law for such roles differ by country and are "to
confirm" with the lead or an adviser; the rota never places someone in such a role before the board confirms the check
is done.

## Step 2: the role description

```markdown
# Role: <name>

- **Purpose**: one sentence on what changes for the people served thanks to this role.
- **Tasks**: three to six, concrete verbs.
- **Time**: hours per week or per month, period, place or remote.
- **Skills**: required / welcome / learned on the role.
- **Support**: the reference person (a role), the training given, the expenses refunded and how (as the internal
  rules say).
- **Limits**: what the role does not do (handle cash alone, give advice reserved to professionals...).
- **Checks**: those required for this role, as confirmed by the board ("none", or the check and who keeps the proof).
```

A role description is not a contract: no hours imposed, no pay, no sanction. Wording that reads like employment is
removed, and a doubt on the line between volunteering and work goes to the lead for an adviser.

## Step 3: the welcome path

1. **Before the first day**: a welcome message draft (who to meet, where, when, what to bring), the role description,
   the internal rules in one page.
2. **First day, one hour**: the association in five minutes (purpose, people served, how it is run), the role, the
   safety and confidentiality points, who to call, a tour or a shadow shift.
3. **After two or three shifts**: a short check-in drafted as three questions (what works, what is unclear, what
   would help).
4. **After three months**: an invitation to say whether the role still fits, or to try another.

## Step 4: the rota

```markdown
# Rota <activity>, YYYY-MM-DD to YYYY-MM-DD

| Date | Slot | Role | Needed | Assigned | Backup | Gap |
|---|---|---|---|---|---|---|

## Coverage: slots fully covered x / y; gaps by date
## Load: shifts per volunteer this period (max agreed: n)
## Swaps: how to swap, by when, with whom
```

Rules of the rota:

- Assign only within each person's stated availability; never more shifts than the maximum they agreed.
- Each slot that cannot run short has a named backup.
- Spread the load: no volunteer above the agreed maximum while others are below theirs.
- Pair a new volunteer with an experienced one for the first shifts.
- Gaps are listed first, by date, with the number of people missing, so the lead can ask for help early.

## Step 5: recognition and review

- A rhythm of thanks: a note after a big event, a line in the activity report (counts and roles, names only with
  consent), a moment at the general assembly.
- The yearly review: number of active volunteers, hours given if recorded, roles filled and open, those who stopped
  and why when they said it, what to change. Hours are counted only from records; an estimate is labelled as such.
- A goodbye: when a volunteer stops, a draft of thanks, the return of keys or material, and the removal of their
  access to shared tools listed for the lead.

## Mistakes to avoid

- A rota built on who usually says yes: the same three people burn out.
- A welcome that is a pile of documents: one page and a person to call.
- A volunteer's personal situation written in the rota or a report.

## Where it goes

`volunteers/roles/<role>.md`, `volunteers/welcome.md`, `volunteers/rota-YYYY-MM.md` and `volunteers/review-YYYY.md`
in the workspace. Volunteer counts and hours feed the activity report (skill `activity-report`).
