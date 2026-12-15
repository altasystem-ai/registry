---
name: lawful-basis
description: Checks the purpose and the lawful basis of a processing under the GDPR (Article 6, and Article 9 for special category data), runs the legitimate interests assessment (purpose, necessity, balance), checks that a consent is valid, and tests whether a new use of existing data is compatible with its first purpose. Use for "lawful basis", "legal basis", "can we use this data for", "legitimate interest", "do we need consent", "LIA", "purpose limitation", "base légale". Not for the cookie consent banner (skill privacy-notices) or a full impact assessment (skill dpia).
---

# Lawful basis and purpose check

A processing needs one purpose, stated before it starts, and one lawful basis that fits it. The basis is chosen
before the processing and written in the record; it is not swapped later when it turns out weak.

## Inputs to ask for

- The processing: what is done, by whom, with which data, about which people, with which tool.
- Its purpose, in one sentence starting with a verb ("send the monthly newsletter to customers who asked for it").
- How the data was collected and what people were told then (the notice in force, the form, the contract).
- The country: some uses depend on national law (marketing by e-mail or SMS, the age of consent online, staff
  monitoring, criminal record checks).

## Step 1: the purpose

- Specified, explicit, legitimate (Article 5(1)(b)). "Improve our services" is too vague; split it.
- Minimisation (Article 5(1)(c)): list each data field and why it is needed for this purpose. A field with no reason
  is dropped.

## Step 2: choose the basis (Article 6(1))

| Basis | Fits when | Watch |
|---|---|---|
| (a) consent | the person has a real choice and the processing is optional | freely given, specific, informed, unambiguous, as easy to withdraw as to give, recorded; weak for staff (imbalance of power) |
| (b) contract | the processing is necessary to perform a contract with the person or to take steps at their request before one | "necessary" is narrow: marketing or analytics is not necessary to deliver an order |
| (c) legal obligation | a law requires it (invoices kept, payroll declarations) | name the law; "to confirm with a professional" until its text is given |
| (d) vital interests | to protect someone's life | rare; emergencies only |
| (e) public task | a public authority or a task in the public interest set by law | rarely for a private company |
| (f) legitimate interests | a real interest of the company or a third party, the processing is necessary for it, and people's rights do not override it | needs the written assessment below; not available to public authorities for their tasks |

Common answers for a small company, each "to confirm" against the country: invoicing and accounting, (c); serving a
customer, (b); security logs, (f); direct marketing to existing customers about similar products, often (f) with an
easy opt-out, but electronic marketing also follows national ePrivacy rules that may require consent; marketing to
new prospects by e-mail, often consent, depending on the country and on whether the prospect is a person or a
business.

## Step 3: special category and criminal data

Health, racial or ethnic origin, political opinions, religious or philosophical beliefs, trade union membership,
genetic or biometric data used to identify, sex life or orientation: Article 9(1) forbids the processing unless one
condition of Article 9(2) applies (explicit consent, employment and social security law, vital interests, data made
public by the person, legal claims, and others set by national law). Criminal convictions and offences: Article 10,
national law only. Flag every case, write the condition proposed, and send to a professional.

## Step 4: the legitimate interests assessment (when the basis is (f))

```markdown
# Legitimate interests assessment: <processing>, YYYY-MM-DD

## 1. Purpose test
Interest pursued: <...>. Who benefits: <company, third party, people>. Is it lawful and clearly stated? <yes/no>

## 2. Necessity test
Does the processing really serve the interest? Is there a less intrusive way to reach it? Data minimised to: <...>

## 3. Balancing test
Nature of the data (sensitive, about children, private?): <...>
Reasonable expectations: would the people expect this, given the relationship and the notice? <...>
Likely impact on them (positive and negative), and its likelihood: <...>
Safeguards: opt-out, minimisation, short retention, pseudonymisation, access limits: <...>

## Outcome
Basis (f) holds / does not hold / holds with these safeguards: <...>. Right to object offered: <how>.
Review date: <YYYY-MM-DD>. Decided by: {{owner_display}}.
```

## Step 5: a new use of existing data (compatibility, Article 6(4))

When data collected for one purpose is wanted for another, and the new purpose has no consent or legal basis of its
own, weigh: the link between the two purposes; the context of collection and what people would expect; the nature
of the data; the possible consequences for them; the safeguards (pseudonymisation, encryption). Incompatible means a
new basis and a new notice before use.

## Step 6: a consent check

- Asked separately from other terms, in clear words, with each purpose ticked on its own; no pre-ticked box.
- The service does not depend on it, unless the data is needed for the service.
- What was shown, when, and by which version of the form is recorded, so that the consent can be proved.
- Withdrawal is one step, and stops the processing from then on.
- A child: the age set by the country for online services (between 13 and 16 under the GDPR, "to confirm").

## Output

`record/basis/<processing>.md` holds steps 1 to 6 as they applied, the basis retained and the gaps. The record of
processing gets the basis and a link. Answer the thread with the basis, how sure the reading is, and what needs
{{owner_display}}'s decision or a professional's view.

## Mistakes to avoid

- Choosing consent "to be safe" when the processing will happen anyway: if refusal changes nothing, consent is not
  the basis.
- Using contract for anything that merely helps the business.
- Writing "legitimate interests" without the written assessment.
- Relying on an old consent for a new purpose.
