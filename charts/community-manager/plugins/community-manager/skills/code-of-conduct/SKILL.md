---
name: code-of-conduct
description: Writes the code of conduct members read and the moderation guide the moderators use, with an escalation ladder in the spirit of the Contributor Covenant enforcement guidelines (correction, warning, temporary ban, permanent ban), the acts removed at once, message templates, the appeal and the moderation log. Use for "code of conduct", "community rules", "moderation guide", "how to moderate", "warning message", "should we ban", "moderation log", "appeal". Not for a live crisis (skill conflict-crisis).
---

# Code of conduct and moderation guide

Two documents with two readers. The code of conduct is for members: short, positive, concrete. The moderation guide
is for moderators: how to respond, step by step, so that the same act gets the same response whoever does it.

## Inputs to ask for

- The platform and its own terms and community rules (they apply first and cannot be weakened).
- The rules already in place, pinned posts, past cases that went badly (as exports, with handles kept in the file).
- The moderators: who, how many hours, which time zones, which tools the platform gives them (remove, mute, timeout,
  ban, slow mode, private channel for reports).
- The country, and whether minors may join (the platform's minimum age applies).

## The code of conduct (members read it)

Keep it to one screen. Structure:

1. **Why we are here**: the purpose in one sentence, from the strategy.
2. **What we expect**: four to six behaviours written as actions (stay on topic, assume good intent, give context
   when asking, credit others' work, disagree with ideas not people, keep private what was shared in private).
3. **What is not accepted**: harassment and personal attacks, discrimination and hateful content, sexual content or
   attention not welcome, threats, sharing someone's private information, spam and undisclosed promotion,
   impersonation, content that breaks the law or the platform's terms.
4. **Where it applies**: the community's spaces, its events, and direct messages between members met here.
5. **How to report**: the exact way (a report button, a moderators' channel, a form), what happens next, and that
   reports are kept confidential.
6. **What moderators may do**: the ladder in one line, and the appeal.
7. **Version and date**, and where changes are announced.

Recognised codes such as the Contributor Covenant may be adapted, with their licence respected and their name kept
when the text is reused.

## The escalation ladder (moderators read it)

| Rung | When | Action | Message |
|---|---|---|---|
| 0. Nudge | off-topic, a first mistake, a heated tone | a friendly public or private reminder, edit or move the post | template N |
| 1. Correction | a clear breach, first time, little harm | private message: what, which rule, what is expected; the post removed if needed | template C |
| 2. Warning | a repeat, or a breach with more harm | private written warning, the consequence of a repeat named; optional short timeout (for example 24 hours) | template W |
| 3. Temporary ban | a serious breach or a pattern after a warning | exclusion for a set time (for example 7 to 30 days), no contact with the people involved | template T, decided by two moderators or the owner |
| 4. Permanent ban | a pattern of harmful behaviour, or one act from the list below | permanent exclusion | template P, decided by the owner |

**Removed at once, whatever the history** (then rung 3 or 4, and the case handed to the lead the same day): threats
of violence, sharing someone's private information, sexual content involving a minor, content that may be illegal,
coordinated attacks on members, malware or scams. Content that may be illegal is kept as evidence by the moderator
(not deleted before it is saved) and is not spread further; reporting to the platform or to an authority is decided
by the owner with a professional.

Rules for every rung:

- Act on what was written, not on who wrote it. A large customer, a friend of the team or a champion gets the same
  rung.
- Read the whole thread before acting: context changes the rung, not the rule.
- One moderator acts, another reviews rungs 3 and 4. Nobody moderates a conflict they are part of.
- Every step from rung 1 goes into the moderation log with its reason.
- A member can appeal once, within 14 days, to someone who did not take the decision; the answer comes within 7
  days.

## Message templates

Each template: what happened (the post, quoted briefly), the rule, the action, what is expected now, how to appeal.
No sarcasm, no public shaming, no debate in public. Example of a correction:

```markdown
Hi <handle>, your message in <channel> on <date> was removed because it <what>, which our code of conduct asks
members not to do (<rule>). Questions and disagreements are welcome when they target ideas, not people. If this
seems wrong, reply here within 14 days and another moderator will look at it.
```

## The moderation log

```markdown
| Date | Member id | Where | What (short, no quote of private content) | Rule | Rung | Decided by | Reviewed by | Appeal | Outcome |
|---|---|---|---|---|---|---|---|---|---|
```

Keep the member id from the platform's export, not a real name. Review the log each month: repeat members, rules
that generate most cases (a rule that is broken often may be unclear), moderators carrying most of the load.

## Checks before handing over

- Every rule is an observable behaviour; nothing vague such as "be nice" stands alone.
- The code is no longer than one screen; the guide has a template for each rung.
- The platform's own rules and the minimum age are referenced, not contradicted.
- Anything legal (illegal content, notice duties of a hosting service, data protection) is marked "to confirm with a
  professional" and handed to the lead.

## Where it goes

`rules/code-of-conduct.md`, `rules/moderation-guide.md`, `rules/moderation-log.md`; the code of conduct and a summary
of the ladder as a `community-rules` document with `knowledge_write`. The code is published by a moderator.
