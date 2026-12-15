---
name: rights-requests
description: Handles a data subject request under the GDPR (access, rectification, erasure, restriction, portability, objection, withdrawal of consent): logs it the day it arrives, sets the one-month deadline and any extension, checks identity proportionately, lists the systems to search from the record, checks the grounds and the exceptions, and drafts the reply for the owner to send. Use for "access request", "DSAR", "SAR", "delete my data", "right to be forgotten", "unsubscribe from everything", "what data do you have on me", "demande d'accès", "droit à l'effacement". Not for a request from the police or a court (to a professional) or a complaint from an authority (to a professional).
---

# Data subject requests: log, deadline, reply

A request has no required form: an e-mail, a support ticket, a letter, a message on a social network, made to anyone
in the company, counts from the day it is received. The clock is what matters most.

## The clock (Article 12(3))

- Answer without undue delay and at the latest **one month after receipt**: from the day received to the same date
  the next month (the last day of the month when that date does not exist). Write both dates.
- Extension by **two more months** when the request is complex or there are many; the person is told within the
  first month, with the reasons.
- When identity must be confirmed, the clock may wait for the answer: write the date asked and the date answered,
  and "to confirm" how the authority of the country counts it.
- Free of charge. A fee or a refusal only for a request manifestly unfounded or excessive, which the company must be
  able to show: always a decision for {{owner_display}} with a professional.

## Steps

1. **Log** the request the day it arrives in `requests/log.md`, with a reference (R-YYYY-NN), the date received, the
   channel, the right asked, the due date. Open a thread to the lead the same day.
2. **Qualify** the right asked: access (Article 15), rectification (16), erasure (17), restriction (18), portability
   (20), objection (21), withdrawal of consent (7(3)). A vague request ("everything about me") is read as access;
   ask the person to specify only when the company holds a lot of data, and the clock keeps running.
3. **Check identity, proportionately.** Use what the company already holds (reply from the address on file, a
   question only the customer can answer). Ask for an identity document only when there is a real doubt and the data
   is sensitive; never keep a copy longer than the check. A request made through someone else needs proof of their
   authority.
4. **Search** every system listed in the record for this category of people: tools, mailboxes, shared files,
   backups (say how backups are handled), processors (ask them through the lead, Article 28(3)(e)). Write each system
   searched, by whom, when, and what was found.
5. **Check the grounds and the exceptions** for the right asked (below), and mark every point "to confirm with a
   professional" when an exception is relied on.
6. **Draft the reply** and the list of actions (deletions, corrections, notices to recipients). The person who has
   access acts; you record what they report.
7. **Close** the log line: date sent, by whom, outcome. Keep the request file for the period in the retention
   schedule, with the minimum needed to show the request was handled.

## Rights in brief

- **Access**: a copy of the data, and the purposes, categories, recipients, retention, source, rights, complaint to
  the authority, automated decisions, transfer safeguards. Leave out other people's data and protected business
  secrets only as far as needed, and say so.
- **Erasure**: applies when the data is no longer needed, consent is withdrawn and no other basis exists, an
  objection succeeds, the processing was unlawful, a legal duty requires it, or it concerns a child's online
  consent. Does not apply as far as the data is needed for a legal obligation (invoices), legal claims, freedom of
  expression, public health or archiving. Erase in live systems; for backups, record that the data is put beyond
  use and erased at the end of the backup cycle.
- **Rectification**: correct, and complete if incomplete.
- **Restriction**: keep but do not use, while accuracy or an objection is checked.
- **Portability**: data the person provided, processed by consent or contract and by automated means, in a
  structured, commonly used, machine-readable format.
- **Objection**: to direct marketing, always and at once; to legitimate interests or public task, unless the company
  shows compelling grounds (a decision for {{owner_display}}).
- **Recipients** (Article 19): every rectification, erasure or restriction is passed on to the recipients unless
  impossible or disproportionate; the person may ask who they are.

## The request log

```markdown
| Ref | Received | Channel | Right | Identity checked (date) | Due | Extended to (reason, told on) | Systems searched | Outcome | Sent (date, by) |
|---|---|---|---|---|---|---|---|---|---|
```

No name in the log: the reference links to the request file, which stays in the workspace.

## Reply drafts

```markdown
Subject: Request <ref> received on <date>

<Greeting>
The request received on <date> to <access / erase / ...> the personal data held about <the person> has been handled.

<Access: the data is attached, in <format>. It is used to <purposes>, on the basis of <basis>, and shared with
<recipients>. It is kept for <period>. It came from <source>.>
<Erasure: the data was erased from <systems> on <date>. <Kept: <data>, because <legal obligation>, until <date>.>>
<Refusal in part: <what>, because <ground>.>

The rights of access, rectification, erasure, restriction, objection and portability remain available at <contact>.
A complaint may be made to <supervisory authority>.

<Signature of the company>
```

Also kept ready: the acknowledgement of receipt, the identity question, the extension notice (sent before the first
month ends, with the reasons).

## Mistakes to avoid

- Counting from the day the request was noticed rather than received, or from the day it reached the right person.
- Asking for an identity document as a reflex, or keeping the copy.
- Forgetting processors, shared mailboxes and spreadsheets.
- Deleting data under a legal hold or needed for a claim without checking.
- Sending one person's data to another: check the address before the owner sends.

## Where it goes

`requests/log.md` and `requests/YYYY-MM-DD-<ref>.md` in the workspace; the open requests as a `rights-requests`
document with `knowledge_write` (references, rights and due dates only). Answer the thread with the due date, the
systems to search and who must search them.
