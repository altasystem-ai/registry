---
name: client-intake
description: Prepares a client intake questionnaire for a law firm, adapted to the practice area and to a person or a company, with the list of documents to bring, and once answered sorts the answers into the matter sheet and the open points. Use for "intake form", "client questionnaire", "first meeting preparation", "what should the client send", "new client onboarding". Not for the conflict check (matter-opening). Gives no advice in the questionnaire.
---

# Client intake questionnaire

The questionnaire gathers facts and documents before the first meeting, so the lawyer's time goes to the question
and not to collecting names and dates. It asks; it never answers, reassures or assesses.

## Inputs to ask for

1. The practice area and the kind of client (person, company, association).
2. What is known of the request so far, in the lawyer's words.
3. The language of the client and the firm's template, if any, in `templates/`.
4. Whether the identity checks the firm runs for new clients are handled elsewhere (often by the lawyer): the
   questionnaire then asks for no identity document.

## Structure (keep the order: identity, request, facts, documents, practical)

1. **Who**: name, kind, address for correspondence, preferred way and hours to be reached; for a company, its
   registered name, number as shown on its registration extract, the person who gives instructions and their
   authority.
2. **The request**: in the client's own words, what happened and what outcome is sought. One open question, then
   closed ones.
3. **The people involved**: every other person or company, their role, and whether the client has a link with them
   (this feeds the conflict check).
4. **The facts**: a dated list the client fills in, one event per line, with "approximate" allowed. Questions
   specific to the area, written as facts to give, for example:
   - employment: start date, job title, contract type, the event, the letters received;
   - commercial dispute: the contract, the invoices, the exchanges, the amount at stake;
   - family: the persons concerned, the dates of the main events, the documents of civil status the lawyer asks for;
   - property: the property, the deeds, the other owners or tenants, the dispute;
   - company: the entity, the shareholders, the decision or transaction concerned.
   Use only the areas the firm practises, from `setup.md`.
5. **Dates already running**: any letter, notice, summons or decision received, with its date of receipt and how it
   was received. Ask for a copy. These go first to the lawyer.
6. **Documents to bring**: a checklist for the area (contracts, correspondence, notices, decisions, invoices,
   photographs), each with "have / do not have / not sure".
7. **Other advisers**: another lawyer consulted on the matter, an insurer who may cover legal costs.
8. **Practical**: language, accessibility needs, the times to avoid.

## Rules for the wording

- Short questions, one fact each, in the client's language and with no legal terms unless the area needs them, then
  explained in a few words.
- No question that asks the client to assess their own case ("is the other side at fault?"): ask what happened.
- Ask only for the personal data the matter needs; no identity or bank number unless the lawyer asks for it.
- A closing line says the answers are read by the firm and do not create a lawyer's opinion; the wording is the
  firm's, from its template when there is one.

## Once answered

1. Copy the answers into `matters/<ref>/intake.md` below the questions, unchanged.
2. Update the matter sheet: parties, dates, known documents. A new party goes to the conflict check first.
3. Any date of receipt of a notice or a decision goes to `deadlines.md` as "received on", for the lawyer to set the
   deadline (skill `deadline-calendar`).
4. List the open points and the missing documents for the lawyer.

## Mistakes to avoid

- A generic questionnaire of forty questions: keep it to what the area needs, about one page per section.
- Missing the date a notice was received because it sits among the facts: it has its own section.

## Where it goes

`matters/<ref>/intake.md`, returned as the task's file. The lead brings it to {{owner_display}}, who reviews and
sends it.
