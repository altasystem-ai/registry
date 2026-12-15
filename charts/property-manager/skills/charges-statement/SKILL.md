---
name: charges-statement
description: Prepares the yearly statement of recoverable charges of a property: the expenses of the year by heading, what may be recovered under the lease and the given rules, the share of each unit by its key, the provisions paid, the balance per tenant, and the proposed new monthly provision. Use for "service charges", "charges reconciliation", "yearly statement", "recoverable charges", "provision for charges", "building expenses split". Not for the tax return of the owner (role bookkeeping or an accountant).
---

# Yearly charges statement

The provisions paid during the year are compared with the real recoverable expenses; each tenant gets a balance and
the evidence behind it. The method is the same each year so that two years can be set side by side.

## Inputs to ask for

- The property, the year (or the period of the building's accounts), the units and the period each tenant was there.
- The invoices and, for a unit in a co-owned building, the building's statement of expenses with the share of the unit.
- The lease clause on charges (provision with a yearly statement, or a fixed amount that is not reconciled).
- The list of recoverable charges of the country, as a text given by the lead or the role `legal`; without it, every
  heading is "to confirm".
- The provisions paid by each tenant (skill `rent-ledger`), and the meter readings when a charge is by consumption.

## Steps

1. **Collect** the expenses of the year by heading: water, heating, common electricity, cleaning, upkeep of lifts and
   common parts, waste collection tax, insurance, caretaker, and the others found.
2. **Recoverable or not**: mark each line recoverable, partly recoverable (with the share), or not recoverable, with
   the source. Major repairs, management fees and the owner's own taxes are usually not recoverable: confirm with the
   given text.
3. **Split** by the key that applies: the share in the building's statement, surface, number of occupants or
   consumption by meter, as the lease or the building rules set it. Write the key.
4. **Prorate** by the days each tenant occupied the unit in the period.
5. **Balance**: recoverable share minus provisions paid. A positive balance is owed by the tenant, a negative one is
   owed back.
6. **New provision**: the recoverable total divided by 12, adjusted for a known change, proposed for the next year.
7. **Pack**: the statement per tenant, the list of headings, the split key, and a note that the invoices can be
   consulted as the given rules provide.

## Template

```markdown
# Charges statement, <property>, YYYY

Source of the list of recoverable charges: <text, date> (or "to confirm")
Split key: <key>

| Heading | Total expense | Recoverable (share, source) | Recoverable amount | Key | Unit <code> share |
|---|---|---|---|---|---|

| Unit | Days occupied | Recoverable share | Provisions paid | Balance (owed by tenant / to tenant) | New monthly provision proposed |
|---|---|---|---|---|---|

Points to check: <list>
Draft letter per tenant: rents/drafts/YYYY-MM-DD-<unit>-charges.md
```

## Mistakes to avoid

- Putting non-recoverable items (the owner's property tax, management fees, major works) into the tenants' share.
- Forgetting the proration when a tenant left during the year.
- No statement for several years: the catch-up may be limited by the given rules; flag it to the lead.
- A rise of the provision with no evidence behind it.

## Where it goes

`charges/<property>-YYYY.md` in the workspace and a draft letter per tenant. The balances go to the ledger (skill
`rent-ledger`) once {{owner_display}} approves, and to the role `bookkeeping`.
