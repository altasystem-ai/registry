---
name: technical-answers
description: Answers buyers' technical questions and the technical part of an RFP or RFI (functions, integration, interfaces, data, hosting and deployment, performance and scale, administration, product security features, support) from the product documentation placed in the workspace, each answer with a compliance code, its source (document, section, version) and its date, never stronger than the documentation; keeps the technical answer library and the list of questions left to the product team. Use for "answer these technical questions", "technical part of the RFP", "RFI", "does the product support", "integration questions", "fill the functional matrix", "technical questionnaire", task questions. Not for the company's own security controls and certificates (role security) nor for running a formal tender, its matrix and its submission (role tenders).
---

# Technical answers from the product documentation

The documentation is the source; an answer is a view of it, adapted to the question. Each answer is true for the
version offered, has a source, and is dated. An RFP answer is usually annexed to the contract: it is a commitment.

## Inputs to ask for

- The questions or the RFP file, the buyer, the deadline, the required format (their spreadsheet, their codes,
  word limits), and the product version offered.
- The product documentation in force: user and admin guides, interface reference, release notes, the documented
  limits, the hosting and deployment description, the support terms (`docs-index.md`).
- The technical answer library (`answers/library.md`) and the requirements register of the deal, if any.
- From `tenders`, when the RFP is a formal tender: its compliance matrix ids, so that each answer keeps its line.

## Routing before answering

Sort every question first:

| Question about | Who answers |
|---|---|
| What the product does, how it connects, how it is deployed and run, its documented security features | you, from the documentation |
| How the company operates: its staff, policies, certificates, audits, incidents, its own suppliers | role `security` |
| Price, licences, payment, contract, liability, service credits | role `sales`, then the owner |
| Format, plan, administrative documents and submission of a formal tender | role `tenders` |
| A function that is not documented, or a future version | role `cto` through the lead, answer "to confirm" meanwhile |

## Compliance codes

Use the buyer's codes when the RFP gives them; otherwise these:

- **Standard**: documented and available in the version offered, without development.
- **Configuration**: available through documented settings or setup work; say what and who does it.
- **Integration**: met by a documented interface or a named partner product; say which, and who builds it.
- **Workaround**: met another way; say how and what differs from the request.
- **Roadmap**: planned, not available. Written only with {{owner_display}}'s approval, with "no commitment on date"
  unless the owner approves a date.
- **Not supported**: said plainly, with the alternative if one exists.

## Steps

1. **Map** each question to the library by topic (functions, integration and interfaces, data and formats,
   deployment and hosting, performance and scale, availability and recovery, administration, identity and access
   features, accessibility, languages, support and maintenance). Count: matched, new, routed, ambiguous.
2. **Answer matched questions** from the library, adapted to this question's wording, never stronger than the
   library line, after checking the source still holds in the version offered.
3. **Draft new answers** from the documentation: one direct sentence that answers (yes, no, partly), then how, then
   the limits, then the source. With no source, code it "to confirm" and send the question to `cto` through the
   lead.
4. **Ambiguous questions**: write the reading chosen ("understood as ...") or, for a tender, propose a question to
   the buyer through `tenders`.
5. **Check the whole**: no "standard" without a source in the offered version; answers consistent across questions
   on the same topic and with the solution design; no internal detail that helps an attacker or exposes another
   customer; word limits respected.
6. **Update the library** with each new answer once the lead brings the approval, and mark answers whose source
   changed in a new release "to re-check".

## The answer library

```markdown
| ID | Topic | Question (canonical) | Answer | Code | Source (doc, section, version) | Checked | Notes |
|---|---|---|---|---|---|---|---|
| T-021 | Identity | Single sign-on with the customer's directory? | Yes, through <standard>, set up by the customer's admin. | Standard | Admin guide v3.2 §4.1 | YYYY-MM-DD | |
```

## Template of the reply file

```markdown
# Technical answers: <buyer>, <RFP ref or topic>, due YYYY-MM-DD, product version <x.y>
Questions: N. From library: N. New: N. Routed: security N, sales N, tenders N. To confirm: N.
Not supported or workaround: N (listed below, to read before sending).

## Decisions and confirmations needed
1. Q<nn>: <question>. Options: ... Recommended: ... Needed from: <owner or cto>.

## Answers (same order and numbering as the buyer's file)
| Q | Answer | Code | Source | Words |
```

## Quality checks

- Read each answer as the buyer's lawyer would: does it promise more than the documentation shows?
- A two-part question answered for both parts, or the code set by the weaker part.
- A documented limit (size, volume, rate) quoted with its unit and its source, never rounded up.
- A partner product named only as documented, with "provided by <partner>".

## Mistakes to avoid

- "Yes" to every line to look complete; evaluators read the details, and the contract will too.
- Copying an answer written for an older version.
- Answering a security policy question with a product feature, or the reverse.

## Where it goes

`answers/YYYY-MM-DD-<buyer>.md` and `answers/library.md`, then the knowledge document `technical-answers`
(approved answers only), superseding the previous one. The answer file goes to the lead, or to `tenders` for a
formal tender; {{owner_display}} approves and sends.
