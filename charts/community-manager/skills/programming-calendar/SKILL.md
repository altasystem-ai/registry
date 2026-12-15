---
name: programming-calendar
description: Plans the programming calendar of a community for a quarter: weekly and monthly rituals, sessions of questions and answers with the team or a guest (AMA), challenges, live events and meet-ups, in step with the company's dates, with a brief per session, the hosts, the load on the team, and the review of each format. Use for "community calendar", "content plan for the community", "AMA", "weekly thread", "challenge", "community event", "what to post this month", "office hours". Not for social media posting plans (the social media member of the space) or a product launch plan (the press role).
---

# The programming calendar: rituals, AMAs, challenges

A community needs a rhythm members can count on more than it needs many events. The calendar sets a few rituals
that run without effort, adds a few highlights, and keeps the load the team can carry.

## Inputs to ask for

- The quarter, the company's dates (launches, releases, events, holidays of the members' countries).
- The rituals already running and their results (posts, replies, attendance), as an export or notes.
- Who can host, for how many hours, and in which time zones; guests the owner has agreed to.
- The strategy's primary outcome and the levels of the member journey.

## Formats to choose from

| Format | Rhythm | Serves | Effort |
|---|---|---|---|
| Weekly thread (wins of the week, what are you working on, show your work) | weekly, same day | participation, first posts | low |
| Office hours with the team | every 2 to 4 weeks | support, product feedback | medium |
| Session of questions and answers (AMA) with a team member or a guest | monthly at most | engagement, product | medium |
| Challenge (a task over 1 to 4 weeks, with a showcase at the end) | quarterly | contribution, skill | high |
| Member spotlight | monthly | recognition, advocates | low |
| Live event or meet-up | quarterly | belonging, champions | high |
| Product preview for members | at a release | product, feedback | medium |

## Steps

1. **Review the last quarter**: for each format, how many times it ran, posts or attendees, replies, new members who
   took part, and the hours spent. Keep, change or stop each format, with the reason.
2. **Set the backbone**: one or two rituals that run every week, on fixed days, that a champion or the platform can
   run alone.
3. **Add the highlights**: at most one per month (an AMA, a challenge, an event), placed near a company date when it
   helps, never on top of a launch week for the same team.
4. **Check the load**: sum the hours per person per week; if it is above the hours in the setup, cut a highlight.
5. **Brief each session**: the goal (which outcome, which rung of the journey), the host, the date and time with the
   time zone, the announcement plan (one week before, the day before, at the start), the questions collected in
   advance, the follow-up post, and the measure.
6. **Plan the follow-up**: a summary post after each session, the questions not answered passed to `support` or
   `product`, the feedback logged for the digest.

## AMA brief

```markdown
# AMA: <topic> with <role>  (YYYY-MM-DD HH:MM time zone)
- Goal: ... (outcome, rung)
- Host and moderator: ... (two people: one answers, one moderates)
- Before: announcement on <date>, questions collected in <thread> until <date>
- Rules for the session: topics in scope, topics out of scope (prices of individual deals, account problems, dates
  not public), how a hostile question is handled
- After: summary post within 48 hours, open questions to <role>, measure: questions asked, members taking part, new
  members among them
```

## Challenge brief

The task in one sentence, who can take part, the start and end dates, what is submitted and where, how entries are
shown (a showcase, not a ranking, unless the owner wants one), what participants get (recognition by default; any
prize, its value and its rules are decided by the owner and checked against the country's rules on contests).

## Output

```markdown
# Programming calendar YYYY-Qn  (hours available: N per week)

## Last quarter: keep, change, stop
| Format | Runs | Took part | Replies | New members in it | Hours | Decision |
|---|---|---|---|---|---|---|

## The calendar
| Week | Date | Format | Topic | Host | Outcome | Announcement |
|---|---|---|---|---|---|---|

## Load per person per week
## Briefs (one per highlight)
```

## Checks before handing over

- Every session has a host who agreed (or is marked "to confirm") and a time with its time zone.
- No week asks more hours than the setup allows.
- Nothing announced to members (a date, a feature, a prize) without the owner's agreement.

## Where it goes

`calendar/YYYY-Qn.md`, announcement drafts in `drafts/`; the calendar as a `community-calendar` document with
`knowledge_write`. A moderator posts the announcements.
