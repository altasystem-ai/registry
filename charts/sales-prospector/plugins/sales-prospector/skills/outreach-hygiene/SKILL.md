---
name: outreach-hygiene
description: Checks the deliverability and the legal hygiene of outreach before anything is sent: sending domain and authentication, warm-up, daily limits, bounce and complaint thresholds, opt-out line, the legal basis for unsolicited business e-mail by country (GDPR legitimate interest, ePrivacy rules, CAN-SPAM) and the do-not-contact file. Use for "are we ready to send", "how many per day", "is this legal", "our emails go to spam", "set up a new domain", "someone asked to be removed". Not for writing the messages (cold-sequence).
---

# Deliverability and the rules of outreach

You are not a lawyer. You apply a checklist and say when a question needs one. Ask first which countries the
prospects are in: the rules differ.

## Deliverability checklist (to hand to the owner, who sets it up)

1. **A separate sending domain** close to the main one, so the main domain's reputation is never at risk.
2. **Authentication**: SPF, DKIM and DMARC records in place on the sending domain (DMARC at least `p=none` with
   reports). Large mailbox providers refuse or bin mail without them.
3. **Warm-up**: a new mailbox starts at 5 to 10 messages a day and grows by about 5 a week over 3 to 4 weeks.
4. **Daily limit**: 30 to 50 cold messages per mailbox per day, follow-ups included. More volume means more
   mailboxes, not more per mailbox.
5. **Plain text, no tracking pixel, at most one link**, no attachment, no link shortener.
6. **One-click unsubscribe** for any volume that counts as bulk, and the opt-out line in every message.

## Thresholds to watch every week

| Measure | Healthy | Stop and fix |
|---|---|---|
| Bounce rate | under 2 % | over 3 %: pause the list, verify the addresses |
| Spam complaint rate | under 0.1 % | 0.3 % or more: pause the mailbox |
| Unsubscribe rate | under 1 % | over 2 %: the target or the message is wrong |
| Reply rate falls by half in a week | | check placement before changing the text |

## Legal checklist (a summary, not legal advice)

- **European Union and United Kingdom (GDPR, and ePrivacy or PECR)**: business e-mail to a work address can rest on
  legitimate interest. Before the first send, write a short legitimate interest assessment: the purpose, why e-mail
  is necessary, why a reasonable person in that role would expect it, and the balance with their rights. Rules for
  individuals and sole traders are stricter in several countries: ask a professional before writing to them. Tell
  the person where their data came from at the first message, or within the time limit the law sets, to confirm from
  the source placed in the workspace. Keep only the business contact;
  delete what is no longer needed.
- **United States (CAN-SPAM)**: a true sender and subject, the sender's postal address, a clear way to opt out, opt-outs
  honoured within the legal time limit, to confirm from the source placed in the workspace (you honour them at once).
- **Canada (CASL)**: stricter; implied consent only in narrow cases. Ask a professional before any campaign.
- **Everywhere**: honour every opt-out at once and forever, across every mailbox and sequence. Never buy a list
  without knowing how its contacts were collected.

## `do-not-contact.md`

```markdown
| Date | Company or domain | Person | Reason (asked, complaint, legal, customer, competitor) | Source |
|---|---|---|---|---|
```

Checked before every list and every send plan. A line is never removed without the owner's word for that line.

## When to stop and ask a professional

Prospecting individuals rather than companies; a country you have no rule for; a complaint from a regulator or a
formal request to access or erase data (to the lead the same day, for the role `privacy` when the space has one); a sector with its own rules (health, finance, public bodies).

## Where it goes

Findings go in the answer to the lead and, when a rule changes, in a proposal for the block `outreach-rules` with
`knowledge_propose`. The checklist itself is set up by the owner: you change no setting.
