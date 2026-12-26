---
name: member-onboarding
description: Designs the welcome and onboarding sequence of new community members, from joining to the first contribution: the joining questions, the welcome message, the first-week steps, the introductions thread, the nudges, the hand-off to a person, and the measures (activation within 30 days, time to first post, first reply received). Use for "welcome message", "onboarding new members", "new members never post", "introductions channel", "joining questions", "first week in the community". Not for onboarding a customer to the product (the success role's work).
---

# Welcome and onboarding of new members

Most members who never post in their first weeks never post at all. The sequence exists to bring a new member to one
small, useful first action quickly, and to make sure someone answers it.

## Inputs to ask for

- How people join today (invitation, sign-up form, purchase, event) and what they see first.
- The welcome messages, pinned posts and channels in use, saved as text.
- The members export with join date and first post date, for the last 3 to 6 months.
- What the platform can do: joining questions, automatic welcome, roles, a channel visible only to newcomers.
- Who can welcome (moderators, champions) and when they are online.

## Steps

1. **Measure the start**: from the export, for each month of joining: members who joined, share who posted within
   7 and 30 days, median days to first post, share whose first post got a reply within 48 hours. Give counts when a
   month has fewer than 30 joiners.
2. **Pick the first action**: one action that is easy, useful to the member, and visible to others. Usually an
   introduction with one prompt ("what are you working on?"), or a first question in a set place. Not a long form.
3. **Design the sequence** (adapted to what the platform can automate; the rest is a task for a person):

| When | Step | Who | Goal |
|---|---|---|---|
| Joining | two or three joining questions: what brings the member, their role or level, their language | platform | route to the right channels and know the member |
| Minute 0 | the welcome message: one sentence of purpose, the first action, three places to start, the code of conduct | platform or a moderator | the first action |
| Day 1 | a personal reply to each introduction, naming one person or thread worth meeting | a champion or a moderator | first reply received |
| Day 3 | a nudge to those who have not posted: one popular thread, one easy question to answer | platform or a moderator | first post |
| Day 7 | an invitation to the next ritual or session from the calendar | moderator | first live moment |
| Day 30 | a short check: what was useful, what was missing (two questions) | moderator | feedback, return |

4. **Write the messages**: short, specific to this community, in its language and in the company's voice; each
   message one call to action; no sales message in the welcome.
5. **Route by the joining answers**: a beginner gets the starting threads, an expert gets an invitation to answer;
   a customer with an account problem is pointed to support, not kept in the community.
6. **Set the measures**: activation (posted within 30 days), median days to first post, share of first posts with a
   reply within 48 hours, share still active at day 90. Baseline from step 1, target as a proposal.
7. **Plan the review**: after two months of the new sequence, compare the cohorts before and after, with counts.

## Output

```markdown
# Onboarding sequence, version N, YYYY-MM-DD

## Where we start (source: <export>, <period>)
| Join month | Joined | Posted by day 7 | Posted by day 30 | Median days to first post | First post answered in 48h |
|---|---|---|---|---|---|

## The first action
## The sequence (table above, adapted)
## Messages (one block per step, ready for a moderator to paste)
## Routing by joining answers
## Measures and review date
```

## Checks before handing over

- The welcome message fits on a phone screen and has one call to action.
- Every step that is not automated names the person who does it and when.
- No step asks for personal data the community does not need.
- Messages for members use the community's language; nothing promises a reward the owner has not agreed.

## Mistakes to avoid

- A wall of rules as the first thing a member reads: link the code of conduct, do not paste it.
- Welcoming everyone in one daily batch post: the first reply has to be personal to count.
- Automating a direct message that looks personal but is not: members notice, and trust drops.

## Where it goes

`onboarding/sequence.md`, messages also in `drafts/`. A moderator sets them on the platform. Answer the thread with
the current activation, the first action chosen and the person needed each day.
