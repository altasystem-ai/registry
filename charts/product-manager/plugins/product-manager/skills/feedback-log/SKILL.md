---
name: feedback-log
description: Keeps the feedback log, one line per request or remark with its source, its date and a running count, each linked to a problem, and gives a monthly digest of the top problems by count. Use for "a customer asked for", "log this feedback", "how many people asked for X", "what are customers asking for", "feature requests". Not for interviews (discovery).
---

# The feedback log

## Why

Requests arrive by support, sales calls, reviews, the owner's own conversations. Without a log, the last one heard
wins. With a log, each request is counted, linked to a problem, and can be answered when it ships or when it is
declined.

## Inputs to ask for

For each item: the words of the request, the source (support, sales, interview, review, owner, team), the date, who
(first name or role and company type, plan, paying or not). Never a contact detail.

When the space has them, the role `support` hands over its bug reports and the product changes of its review, the
role `community` its feedback digest, and the role `ux-research` its insight cards: each item keeps that role as its
source.

## The file (`feedback-log.md`)

```markdown
# Feedback log
| Id | Date | Source | Who (role, company type, plan) | Request, in their words | Need behind it | Problem | Count | Status |
|---|---|---|---|---|---|---|---|---|
| F-031 | 2026-03-04 | support | ops lead, agency, paid | "export to spreadsheet" | share figures with a client | problems/client-reporting | 7 | linked |
```

Status: new | linked | on roadmap | shipped, requester told | declined, requester told.

## Steps

1. **Deduplicate.** Same need from another person: add a dated line with the same problem link, so the count rises.
   Count distinct accounts, not messages. Note paying accounts apart.
2. **Find the need.** Ask what they were trying to do. "Export to spreadsheet" may be "share figures with a client".
   Link to an existing problem in `problems/`, or create one with status "open" and the label "from feedback only".
3. **Weight, do not vote.** A request from a segment the `audience` block does not target is logged and marked
   "off target". A request from churned or churning accounts is flagged.
4. **Close the loop.** When a problem ships or is declined, list the requesters to inform; the lead or the team
   sends the answer, never the agent.

## Monthly digest (answer to the lead)

```markdown
# Feedback, <month>
- New lines: <n>, from <sources and counts>
- Top problems by distinct accounts: 1. <problem> <k> (<p> paying) 2. ... 3. ...
- Rising: <problem> from <a> to <b>
- Off target: <n> lines
- Waiting for an answer: <n> requesters (shipped or declined, not told)
```

Feed the counts into `prioritisation` as Reach and into `discovery` as evidence.

## Mistakes to avoid

- Logging the solution asked for instead of the need.
- Counting the same customer five times because they asked five times.
- A request with no source: it cannot be weighted.
- Deleting lines: a declined request stays, with its reason.
