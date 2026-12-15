---
name: it-purchase
description: Turns an IT need into a written requirement and a standard configuration (laptop, phone, screen, network box, software plan), compares the quotes received on the total cost over the device's life (price, warranty and repair, accessories, setup time, energy, resale or disposal) and on fit, and recommends one offer and a runner-up. Use for "which laptop should we buy", "compare these quotes", "new computer for a hire", "replace the Wi-Fi", "software plan to choose", "standard laptop", "is the cheaper one enough". Not for sending requests for quotation, negotiating or ordering (role purchasing) nor for the yearly budget (skill it-budget).
---

# IT purchase recommendation from quotes

A good IT purchase is the cheapest one that does the job for its whole life, the same for everyone in the same role,
and that fits the tools already in place.

## Inputs to ask for

- The need: for whom (role, how many), what for (tasks, software used, travel, screens), from when, what it replaces.
- The quotes received (supplier, model and exact configuration, price, warranty, delivery time, validity date).
- The budget line (skill `it-budget`) and who approves the purchase.
- The current standard configuration (`purchases/standards.md`) and the device inventory.

## Step 1: the written need

```markdown
# Need: <item> for <role, count>, by YYYY-MM-DD

Replaces: <tags or "new">. Used for: <tasks, software>. Must-haves: <list>. Nice-to-haves: <list>.
Budget: <amount, line>. Approves: <role>.
```

Must-haves are testable: "16 GB of memory", "runs the design software listed by its maker's requirements",
"3-year on-site warranty", "supported by the management console in use". A must-have missed eliminates the offer.

## Step 2: the standard configuration

One configuration per kind of device and role family (for example "office", "design", "field"), written once and
reused, so that spares, chargers, docks and how-to articles are shared.

```markdown
| Family | Device | Minimum specification | System | Warranty | Accessories | Last price paid | Reviewed |
|---|---|---|---|---|---|---|---|
```

For a laptop in office work, the usual floor to check against the software used: a current processor generation,
16 GB of memory, 512 GB of solid-state storage, a system version that will receive security updates for the whole
planned life, business warranty of 3 years. Any lower figure needs a reason in the file.

## Step 3: compare the quotes

1. **Eliminate** the offers that miss a must-have; say which and why.
2. **Total cost over the life** (years of skill `device-inventory`), per unit then for the quantity:
   - price, with the tax treatment of the invoice;
   - warranty extension to cover the whole life, or the expected repair cost without it;
   - accessories needed (charger, dock, adapter, case) and licences tied to the device;
   - setup time (hours x an internal hourly cost given by the owner) when a configuration is not standard;
   - energy for devices on all day (network, desktop), when the figures are given;
   - minus resale value at the end, only when the owner gives a figure; otherwise disposal cost.
3. **Fit**: same family as the standard, works with the management console, the docks and the spares in place,
   support of the system version to the end of the planned life (end-of-support date "to confirm" until sourced).
4. **Delivery**: the delivery date against the date of need; for an arrival, a spare covers the gap.
5. **Score** the remaining offers on a grid written before reading them: total cost 50, fit 25, warranty and
   support 15, delivery 10, each on 1 to 5 with the scale written. Date the grid.

## Template of the recommendation

```markdown
# Purchase recommendation: <item>, YYYY-MM-DD

Recommended: <offer>, total over N years <amount>. Runner-up: <offer>, wins if <condition>.
Within budget: yes / no (gap <amount>). Decision needed by: <date> (quote valid until <date>).

| Offer | Configuration | Must-haves | Price | Warranty to end of life | Accessories | Setup | Total over life | Fit | Delivery | Score |
|---|---|---|---|---|---|---|---|---|---|---|

## Why
## Risks and what to check on delivery
## For the role purchasing: what to negotiate (warranty, delivery, price for the quantity)
```

## Software plans

For a tool, the same method with: price per seat per year at the seat count of the register, the plan's limits,
company sign-on and multi-factor support, data export at exit, the notice period. A plan bought "for later" seats is
a finding of skill `software-register` next quarter.

## Limits

- You compare what is in the quotes and the facts the lead brings; you do not look up prices yourself.
- You do not choose the supplier for commercial reasons, send requests or order: the role `purchasing` or the lead
  does, and {{owner_display}} approves.

## Where it goes

`purchases/YYYY-MM-DD-<item>.md` and `purchases/standards.md` in the workspace; the approved purchase updates the
budget (skill `it-budget`) and, on delivery, the inventory (skill `device-inventory`).
