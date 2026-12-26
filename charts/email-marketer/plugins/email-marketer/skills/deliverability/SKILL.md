---
name: deliverability
description: Reviews the health of the list and the conditions for reaching the inbox, sending authentication to have checked by the person who runs the domain (SPF, DKIM, DMARC), proof of consent, one-click unsubscribe, bounce and complaint rates, the sunset rule for people who no longer engage, and the consent law basics of the countries concerned. Use for "emails go to spam", "deliverability", "list cleaning", "GDPR for our newsletter", "CAN-SPAM", "complaint rate", "can we email this list". Not legal advice, and never a change in the sending tool.
---

# Deliverability and consent hygiene

## Inputs to ask for

- The countries of the company and of the subscribers (asked first: the rules depend on them).
- How people joined: form, checkout box, event, import. Single or double opt-in. Where consent proof is kept (date,
  source, wording of the form).
- The last 90 days per send: delivered, hard and soft bounces, complaints (spam reports), unsubscribes.
- Whether more than a few thousand messages a day go to large mailbox providers (bulk sender rules apply).

## Checklist

Authentication, for the person who runs the domain to check (you change nothing):

- [ ] SPF record lists the sending tool, and stays under 10 DNS lookups.
- [ ] DKIM signs with the company's own domain, not only the tool's.
- [ ] DMARC record published, at least `p=none` with reports, aiming for `quarantine` once reports are clean; the
      visible From domain aligns with SPF or DKIM.
- [ ] A sending subdomain for marketing (for example `news.` or `mail.`) keeps campaign reputation apart from daily mail.

Consent and the way out:

- [ ] Every contact has a consent record: date, source, wording. No bought, rented or scraped list, ever.
- [ ] One-click unsubscribe in the message header and a visible link in every marketing e-mail; honoured at once
      (the delay the large mailbox providers and the law of each country allow: to confirm from the source placed in
      the workspace).
- [ ] Sender identity and, where the law of the country asks for one, a postal address in the footer.
- [ ] The consent rule of each country of the list: to confirm from the source placed in the workspace before it is
      applied. As a reminder of what to check: in Europe (GDPR and ePrivacy), opt-in consent with no pre-ticked box
      and the conditions under which existing customers may be e-mailed; in Canada (CASL), the kinds of consent and
      their time limits; in the United States (CAN-SPAM), the opt-out model and honest subjects and headers.

Thresholds, as working marks: the limits the large mailbox providers publish change, and the current ones are to
confirm from the source placed in the workspace.

| Measure | Healthy | Act now |
|---|---|---|
| Complaint rate (complaints / delivered) | under 0.1 % | 0.3 % or more: stop sends to the segment involved |
| Hard bounce rate | under 0.5 % | over 2 %: the list source is suspect |
| Unsubscribe rate per send | under 0.3 % | over 0.5 %: frequency or relevance problem |

## The sunset rule

1. No click (or open, said so) in 120 to 180 days, after the win-back sequence: send 1 or 2 "stay or go" e-mails.
2. No click after them: propose to suppress from marketing sends. The owner decides; the tool keeps the
   suppression so the address is never re-imported.

## Template

```markdown
# List health at YYYY-MM-DD

Countries: ... | Opt-in: single / double | Subscribed: N

| Measure | Last 90 days | Threshold | State |
|---|---|---|---|

## Authentication to check (by the domain's administrator)
## Consent gaps
## Sunset proposal: N contacts, for the owner's decision
## Next three actions
```

## Where it goes

`health/YYYY-MM-DD.md` in the workspace, then a `list-health` document with `knowledge_write`, counts only. A doubt
about a consent basis goes to a lawyer through the lead.
