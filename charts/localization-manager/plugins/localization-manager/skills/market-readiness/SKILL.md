---
name: market-readiness
description: Prepares the adaptation checklist for launching in a new country - language variant and form of address, content to localize and in what order, legal language requirements to confirm, formats, payment, address and tax display, units and sizes, imagery and cultural fit, support and channels, search terms, and the release check - each item with an owner, a status and the source it rests on. Use for "we launch in Germany", "what do we need for Quebec", "go-to-market localization", "is our site ready for Spain", "new country checklist", "internationalization audit of the offer". Not for sizing the market or choosing the country (the role research) or deciding what the law requires (the role legal or a professional).
---

# The adaptation checklist for a new country

Launching in a country is more than translating the site. The checklist lists what a customer of that country meets,
from the first search to the invoice and the support answer, and says for each item what must change, who decides,
and what is still unknown.

## Inputs to ask for

- The country, the language variant (for example es-ES or es-MX, fr-FR or fr-CA, de-DE or de-CH), the launch date.
- What will be sold there, through which channels (site, app, marketplace, resellers), and the support offered.
- The list of customer-facing content: site pages, app, e-mails, invoices, terms, packaging, documentation.
- What is known already about the market (from the role `research`, or the owner), and the budget for translation.

## Steps

1. **Language decision.** Which variant, which form of address, whether more than one official language is needed
   (Belgium, Switzerland, Canada), whether English is acceptable for some content (often for developer
   documentation, rarely for consumer pages). Record the decision and who took it.
2. **Content inventory and order.** List every customer-facing item with its word count, and rank it in three
   waves: what a customer needs to buy and use (wave 1), to get help (wave 2), the rest (wave 3).
3. **Legal language and mentions, to confirm.** Note the questions for a professional of that country: which content
   must exist in the local language (some countries require it for consumer information, contracts, labels or
   employment documents, for example France and Quebec), the consumer information and mentions required, the
   cookie and privacy notices. The agent writes them as questions with "to confirm", never as settled rules, and
   hands them to the lead and the role `legal`.
4. **Formats and commerce.** Currency and price display (tax included or not as customers expect there), payment
   methods customers expect, address and postal code formats, phone format, names (order, one or two surnames),
   date and number formats, units of measure, clothing or paper sizes, time zones and business hours.
5. **Cultural fit.** Imagery and examples, colours and symbols, holidays and the sales calendar, humour and tone,
   forms of politeness in e-mails and support.
6. **Discoverability.** The words customers of that country use to search for the offer (to be collected from real
   sources, not guessed), the app store listing, the names of features as known locally.
7. **Release check.** Who reads each wave before release (a native reader), the test of the localized product on
   real screens, the support process in that language.

## Template

```markdown
# Market adaptation: <country> (<locale>)  (YYYY-MM-DD)
Launch: YYYY-MM-DD. Channels: ... Language decision: ... (decided by ..., date)
## Summary: ready n, to do n, unknown n, needs a professional n
| # | Area | Item | What changes | Wave | Owner (role) | Status | Basis |
|---|---|---|---|---|---|---|---|
| 1 | Language | Form of address | "Sie" in all texts | 1 | lead | decided | setup |
| 7 | Legal | Consumer information in local language | to confirm | 1 | legal | needs a professional | question Q-3 |
## Questions for a professional of <country>
## Facts to collect (who, from what kind of source)
## Translation volume by wave: words per wave and locale
```

Status values: ready, to do, unknown, needs a professional, not applicable (with the reason).

## Quality checks

- Every item has an owner (a role or the lead), a status and the basis it rests on (the setup, a source file, or
  "to confirm").
- No legal statement is written as a rule without a source the lead provided.
- The volume per wave adds up to the inventory.

## Limits

- The agent does not know the current law of a country with certainty and has no web access: legal and tax items are
  questions for a professional, through the lead.
- Market attractiveness, pricing for the country and competitors are the role `research`; the agent uses what it
  writes.

## Where it goes

`markets/<country>.md` in the workspace, then the `market-readiness` document with `knowledge_write`, superseding the
previous version for that country.
