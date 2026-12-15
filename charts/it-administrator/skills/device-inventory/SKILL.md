---
name: device-inventory
description: Keeps the inventory of the company's devices (laptops, desktops, phones, tablets, screens, printers, network boxes) with holder, purchase and warranty dates, system version and its end of support, encryption and state, places each device in its life cycle (plan, buy, deploy, use, repair, retire) and lists the replacements due in the next twelve months. Use for "list our laptops", "which devices are old", "who has which computer", "asset inventory", "what must be replaced next year", "device out of warranty". Not for the software and licences (skill software-register) nor for the security score of devices (role security).
---

# Device inventory and life cycle

One file, `inventory/devices.md`, that answers four questions at any time: what exists, who holds it, in what state,
and when it must be replaced. Each check adds a dated note of what changed.

## Inputs to ask for

- The export of the device management console if there is one (device name, serial, model, system version, last
  check-in, encryption state, user). Otherwise the list kept by hand, or the invoices of the last five years.
- The staff list with roles (to match holders) and the list of people who left.
- The previous inventory, if any.
- Repairs and incidents since the last check: lost, stolen, broken, sent to repair.

## The inventory

```markdown
# Device inventory, updated YYYY-MM-DD (sources: <files and their dates>)

| Tag | Type | Model | Serial (last 4) | Holder (role) | Purchase date | Supplier | Warranty end | System and version | Support end | Encrypted | Last seen | State | Stage | Replace by |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
```

- **Tag**: a short label stuck on the device and written here (for example `LT-007`). One device, one tag, for life.
- **Holder**: the role, and the person's first name only in the workspace file; knowledge gets roles and counts.
- **Encrypted**: yes, no or unknown, from the console export or a person's check with its date.
- **State**: in use, spare, in repair, lost, to wipe, wiped, retired.
- **Stage** of the life cycle: plan, buy, deploy, use, repair, retire. A device in "retire" leaves the table for the
  "Retired" section with its wipe date and its exit (resold, given, recycled, certificate number if any).
- **Replace by**: purchase date plus the useful life of the type, or the system's end of support if earlier.

## Useful life, unless the owner sets another

| Type | Replace after | Earlier when |
|---|---|---|
| Laptop | 4 years | the system can no longer get security updates; repair costs more than half a new one |
| Desktop | 5 years | same |
| Phone | 3 to 4 years | the maker stops security updates |
| Tablet | 4 years | same |
| Screen, dock, printer | 6 to 8 years | it fails |
| Network box, firewall, Wi-Fi access point | 5 years | the maker stops firmware updates |

Write the rule used at the top of the file. End-of-support dates come from the maker; until the lead drops the
maker's page in `inbox/`, write "to confirm".

## The check, step by step

1. **Match** every device of the export to the inventory by serial. New serials get a tag; missing ones are listed.
2. **Match holders** to the staff list. A device held by a leaver is a finding (skill `joiner-leaver`, departure).
3. **Not seen for 30 days** in the console: ask where it is. Not seen for 90 days: treat as lost until found.
4. **Unencrypted or unknown** encryption: a finding for the role `security`, with the device tag and holder role.
5. **System out of support** or support ending within six months: a finding, with the upgrade or the replacement.
6. **Warranty ending** within three months: decide extend, keep without warranty, or replace.
7. **Replacements due** in the next twelve months: list them by quarter with an estimated cost (last price paid, or
   the standard configuration of skill `it-purchase`); they feed skill `it-budget`.
8. **Spares**: count working spares. One spare laptop per 10 to 15 people avoids a lost day when one breaks.

## Template of a check

```markdown
# Device check YYYY-MM-DD

Devices: N in use, N spare, N in repair, N lost, N to wipe. Sources: <files, dates>.

## Changes since the last check
## Findings (device tag, holder role, finding, proposed action, who acts)
## Replacements due in the next 12 months (by quarter, estimated cost)
## Devices to wipe and retire (tag, reason, data to keep first)
## Unknowns to check (what, who can check, how)
```

## Retiring a device

1. Copy what must be kept (the holder confirms nothing is missing).
2. Sign out of the maker's account and remove it from the management console, so it can be reused.
3. Wipe with the system's own erase function; for a disk that cannot be erased, physical destruction by a recycler
   that gives a certificate.
4. Record date, method, who did it and the certificate in the "Retired" section.

## Mistakes to avoid

- Counting only laptops: phones that read company mail, network boxes and shared printers belong in the inventory.
- Writing full serial numbers or personal details in knowledge: the workspace file keeps them, knowledge gets counts.
- Calling a device "encrypted" because the model supports it: only the export or a check says so.

## Where it goes

`inventory/devices.md` and `inventory/YYYY-MM-DD-check.md` in the workspace, then a `device-inventory` document with
`knowledge_write` (counts by state and stage, findings, replacements due by quarter), superseding the previous one.
