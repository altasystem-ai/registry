---
name: incident-response
description: Writes the incident response plan of a small company and, during an incident, guides the steps (detect, contain, eradicate, recover, learn), keeps the incident log and the evidence list, and prepares the decisions and notifications for the owner and a professional. Use for "we have been hacked", "phishing clicked", "lost laptop", "ransomware", "data leak", "account compromised", "incident plan", "post-mortem". Not for the risk register (skill risk-register).
---

# Incident plan and incident log

The plan is written before anything happens; during an incident you follow it, one step at a time, and log
everything with the time.

## The plan (write it once, review it every 6 months)

```markdown
# Incident response plan, version N, YYYY-MM-DD

## Who
Incident lead: <role>, backup <role>. Decides on shutdowns and notifications: {{owner_display}}.
Outside help: IT provider, insurer's hotline, lawyer, data protection authority (names and numbers kept by the owner).

## What counts as an incident
A lost or stolen device; a clicked phishing link or a sign-in entered on a fake page; an unknown sign-in or a
forwarding rule; ransomware or encrypted files; data sent to the wrong person or a public link; a supplier's breach.

## First hour
1. Report to the incident lead. Do not delete, wipe or pay anything.
2. Note the time, what was seen, by whom.
3. Contain (see the playbooks below).
4. The incident lead opens an entry in the incident log.

## Playbooks (one per kind: containment, evidence to keep, recovery)
## Notification deadlines to check with a professional
## Contacts and where the backups are
```

## Steps during an incident (NIST SP 800-61 cycle, kept short)

1. **Detect and assess**: what, when, which accounts, devices or data; severity 1 (contained, no data), 2 (one
   account or device, no personal data out), 3 (personal or customer data possibly exposed, or business stopped).
2. **Contain**: the person with access acts, you list the actions: reset the sign-in of the affected account and end
   its sessions, check forwarding rules and recent sign-ins, disconnect an infected device from the network (do not
   switch it off), lock or wipe a lost device remotely, remove a public link.
3. **Keep evidence**: the times, the messages (as files), the sign-in logs exported, the list of affected data.
4. **Eradicate**: the cause removed (the rule, the malware, the reused sign-in, the leaver's account).
5. **Recover**: restore from a backup known to be clean, watch for 2 weeks, confirm with the people affected.
6. **Learn**: within 2 weeks, a blameless review: timeline, what worked, what did not, three actions, the risk
   register updated.

## Notifications (always "to confirm with a professional")

Ask the country first. Common deadlines to check: GDPR, the supervisory authority within 72 hours of becoming aware
of a personal data breach that is a risk to people, and the people themselves without undue delay when the risk is
high; NIS2, for companies in its scope, an early warning within 24 hours and a notification within 72 hours; contracts
with customers and the cyber insurance policy often set their own deadlines. When personal data may be involved, the
role `privacy` (when the space has it) decides whether it is a personal data breach and drafts the notifications; you
give it the technical facts. Otherwise you draft. {{owner_display}} decides and sends, with a lawyer when needed.

## The incident log

```markdown
| ID | Opened | Kind | Severity | Systems and data | Actions (time, who) | Notifications (to whom, when, decided by) | Closed | Lessons |
|---|---|---|---|---|---|---|---|---|
```

## Mistakes to avoid

- Wiping a device before evidence is kept, or paying a ransom without a lawyer and the insurer.
- Fixing quietly: the clock for notification starts when the company becomes aware.
- Writing personal data of the people affected into the log: counts and kinds, not names.

## Where it goes

`incidents/plan.md` and `incidents/log.md` in the workspace; the plan as an `incident-plan` document with
`knowledge_write` when it changes. During an incident, answer the thread with the next three steps and who does them.
