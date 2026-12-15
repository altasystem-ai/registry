---
name: release-notes
description: Writes release notes for users and the changelog entry of a version, grouped as added, changed, deprecated, removed, fixed and security, breaking changes first with what to do, and a migration guide when a change breaks something. Use for "write the release notes", "what's new", "update the changelog", "version notes", "upgrade guide", "migration guide", "breaking change". Not for deciding whether a version ships (the qa role or the owner decides).
---

# Release notes, changelog and migration guide

## When to use

A version is about to ship, or shipped without notes. Two outputs from one source: the **release notes** (for users,
what it means for them) and the **changelog entry** (for everyone, complete, dated, one line per change).

## Inputs to ask for

The version number and date, the launch plan of the role `product` when the space has it, the list of changes
(tickets, merged changes, the team's notes, `project_read` reports and git titles), the known breaking changes, the deprecations and their end date, the security fixes and whether
they may be described in detail yet.

## Steps

1. **Sort every change** into one group: Added, Changed, Deprecated, Removed, Fixed, Security. Internal changes with
   no effect on users (refactoring, tests, tooling) are left out of the notes.
2. **Find the breaking changes**: removed or renamed fields, endpoints, settings or commands, changed defaults,
   changed behaviour, raised minimum versions. Each one goes first, with "What to do".
3. **Rewrite each line for the user**: what they can do now or what changed for them, not what the team did.
   "Export invoices to CSV from Billing" rather than "Added CSV exporter class".
4. **Check the version number** against semantic versioning when the project uses it: a breaking change in a minor
   or patch version is a finding to raise with the CTO, not to hide.
5. **Write the migration guide** when there is at least one breaking change: before and after, steps, how to check.
6. **Security**: describe the impact and the fix version; no exploit detail unless the CTO says it is published.

## Template

```markdown
# <Product> <version>   (<YYYY-MM-DD>)

## Breaking changes
- **<what changed>.** What to do: <action>. See the migration guide.

## Highlights
<One to three changes that matter most, one short paragraph each.>

## Added
## Changed
## Deprecated
- <item>: removed in <version> (<date>). Use <replacement>.
## Removed
## Fixed
- <What no longer happens, in the user's words.>
## Security
- <Impact>, fixed in <version>. Update recommended.
```

Changelog entry: the same groups, one line per change, newest version on top, an "Unreleased" section kept at the
top between versions, dates in YYYY-MM-DD.

## Migration guide shape

Who must migrate, by when, before and after (code or settings side by side), numbered steps, how to check it
worked, how to go back.

## Mistakes to avoid

- A list of ticket titles: users do not read the tracker.
- "Various bug fixes and improvements": name them, or leave them out.
- Breaking changes buried under Added.
- Announcing a date for a future feature.

## Where it goes

`releases/<product>-<version>.md` (notes, changelog entry, migration guide), then a `release-notes` document with
`knowledge_write`. The lead brings it to {{owner_display}}; the team publishes the changelog.
