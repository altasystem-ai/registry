---
name: breach-response
description: Assesses whether an incident is a personal data breach (confidentiality, integrity, availability), starts the 72-hour clock from awareness, rates the risk to people, prepares the notification draft to the supervisory authority (GDPR Article 33, in phases when facts are missing) and the message to the people concerned when the risk is high (Article 34), and keeps the breach register of every breach, notified or not. Use for "data breach", "data leak", "sent to the wrong person", "lost laptop with customer data", "hacked mailbox", "ransomware", "72 hours", "notify the CNIL", "violation de données". Not for the technical containment of the incident (role security) or a breach announced by a processor's contract terms (skill processor-review, then here).
---

# Personal data breach: assessment and the 72-hour clock

The role `security`, when the space has it, contains the incident. This skill answers the data protection
questions, fast: is personal data involved, what is the risk to people, who must be told and by when.

## The clock

- The controller is **aware** when it has a reasonable degree of certainty that a security incident has led to
  personal data being compromised. A short investigation to establish that is allowed; waiting for a full picture is
  not.
- Notification to the supervisory authority: **within 72 hours of awareness**, counted in hours, weekends included,
  unless the breach is unlikely to result in a risk to people. Late: give the reasons for the delay.
- A breach found by a processor: the processor tells the company without undue delay; the company's clock starts
  when it is told.
- Write in the first line of the file: aware at <date, time>; authority due by <date, time>.

## Steps

1. **Open the file** the moment the thread arrives: `breaches/YYYY-MM-DD-<ref>.md`, the clock, and a line in the
   register. Open a thread to the lead at once with the due time.
2. **Qualify.** A personal data breach is a breach of security leading to the accidental or unlawful destruction,
   loss, alteration, unauthorised disclosure of, or access to, personal data. Kind: confidentiality (seen by
   someone who should not), integrity (changed), availability (lost or unreachable, even for a time, such as
   ransomware with no clean backup). Not personal data: a security incident, handed back to the role `security`.
3. **Collect the facts** (from the role `security` and the lead): what happened, when it started, when found, the
   data and the number of people (or a range), the systems, whether the data was encrypted with the key safe,
   whether it was recovered, who received or accessed it, what was done.
4. **Rate the risk to people**, with these factors from the European guidelines on breaches: the type of breach; the
   nature, sensitivity and volume of the data; how easily the people can be identified; the severity of the
   consequences (identity fraud, financial loss, discrimination, damage to reputation, distress, physical harm);
   special characteristics of the people (children, patients, staff); the number of people; the recipient (a
   trusted person who confirms deletion lowers the risk).

   | Outcome | Notify authority (Art. 33) | Tell the people (Art. 34) |
   |---|---|---|
   | Unlikely to result in a risk | no; register only, with the reasons | no |
   | Risk | yes, within 72 hours | no |
   | High risk | yes, within 72 hours | yes, without undue delay, unless the data was made unintelligible (encryption with the key safe), measures removed the high risk, or it would take disproportionate effort (then a public message) |

5. **Draft the notification** (below). When facts are missing, the first notification is sent in time with what is
   known, and completed in phases.
6. **Draft the message to the people** when the risk is high: plain words, what happened, the likely consequences,
   what the company did, what the people can do (change a sign-in, watch accounts, beware of phishing using the
   leaked data), a contact.
7. **Check other duties**: contracts with customers (the company may be their processor and owe them notice within
   a contract's own time), the cyber insurance policy, NIS2 when the company is in its scope, another law of the
   country: "to confirm with a professional", handed to the role `legal` or the lead.
8. **Record** everything in the register (Article 33(5)), notified or not, and the lessons in the record of
   processing and the risk work of the role `security`.

## The notification draft (Article 33(3))

```markdown
# Notification of a personal data breach: draft, <ref>, YYYY-MM-DD HH:MM

Controller: <company>, contact <role>, designated officer <role or none>.
Initial / follow-up notification. Aware at: <date, time>. Reasons for any delay: <...>

1. Nature of the breach: <confidentiality / integrity / availability>, <what happened, when, how found>.
   Categories and approximate number of people: <...>. Categories and approximate number of records: <...>.
2. Contact point for more information: <role>.
3. Likely consequences for the people: <...>.
4. Measures taken or proposed to address the breach and to mitigate its effects: <...>.
Information still to come: <...>, expected by <date>.
```

The authority's own form is used when it has one: the lead drops it in `inbox/` and the draft follows its fields.

## The breach register

```markdown
| Ref | Aware at | Kind (C/I/A) | Data | People (count) | Cause | Risk rating and reasons | Authority (due, sent, by) | People told (date, how) | Measures | Closed |
|---|---|---|---|---|---|---|---|---|---|---|
```

Counts and kinds only, never the names of the people concerned.

## Mistakes to avoid

- Waiting for a complete investigation before starting the clock.
- Treating an e-mail to the wrong customer as too small to log: every breach goes in the register.
- Telling the people before the facts are checked, or after the risk has already hit them.
- Deciding alone: notify or not is {{owner_display}}'s decision, taken with a professional when the risk may be high.

## Where it goes

`breaches/YYYY-MM-DD-<ref>.md` and `breaches/register.md` in the workspace; the register as a `breach-register`
document with `knowledge_write`. Answer the thread with the due time, the risk rating, the decision needed and the
drafts ready.
