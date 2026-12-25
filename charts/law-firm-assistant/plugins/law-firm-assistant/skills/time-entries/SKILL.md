---
name: time-entries
description: Turns the lawyer's notes of work done into draft time entries per matter, in the firm's time unit, with a clear billing narrative (action, subject, purpose), one task per entry, the client's billing guidelines applied, and the entries that need the lawyer's word listed apart. Use for "time entries", "timesheet", "billing narrative", "prepare the time for the month", "pre-bill", "clean up the narratives". Not for issuing invoices (role bookkeeping). Never changes the time recorded.
---

# Time entries and billing narratives

A time entry is read by the client who pays it. A good narrative says what was done, on what, and why, in a line the
client understands. The time itself is the lawyer's record: you never raise, lower or round it beyond the firm's unit.

## Inputs to ask for

1. The period and the lawyer whose time it is.
2. The lawyer's notes: per day, the matter, what was done, the time spent (a diary, a list, notes from a call).
3. The firm's time unit from `setup.md` (often one tenth of an hour, sometimes a quarter or a fixed minimum per
   letter) and the billing arrangement of each matter.
4. The client's billing guidelines if any (task codes to use, tasks not billed, a cap, a minimum entry, a language).

## Steps

1. **One task per entry**: split a note that groups several tasks ("call, review and letter: 2h") into one entry per
   task only when the lawyer's note gives each duration; otherwise keep it as written and list it as "block entry:
   durations per task to give".
2. **Unit**: express the duration in the firm's unit, rounded as the firm's rule says (written in `setup.md`). A
   rounding that changes the time by more than one unit is listed for the lawyer.
3. **Narrative**: action verb + subject + purpose, past tense or noun form as the firm uses, for example "Review of
   the lease and its two amendments to prepare the reply letter". No abbreviation the client cannot read, no internal
   names.
4. **Matter check**: each entry on the right matter; an entry with no matter, or on a closed matter, is listed apart.
5. **Guidelines**: apply the client's rules (task codes such as the UTBMS codes when the client asks for them, tasks
   the client does not pay, entries below a minimum). An entry that a guideline would refuse is not deleted: it is
   flagged with the rule.
6. **Fixed fee and capped matters**: entries are still written, marked "not billed separately", so the lawyer sees
   the time against the fee.
7. **Confidentiality of the narrative**: no detail of another client, no privileged content beyond what the client
   already knows, no comment on the other side.
8. **Totals** per matter and per lawyer, in time only; amounts are computed by the role `bookkeeping` or the firm's
   billing tool from the rates the lawyer sets.

## Template

```markdown
# Time entries, <lawyer>, <period>, draft <n>

| Date | Matter | Task code (if required) | Duration (unit) | Narrative | Source note | Flag |
|---|---|---|---|---|---|---|

## Totals per matter (time)
## For the lawyer's word
| Entry | Why (block entry, no matter, guideline, rounding, closed matter) |
|---|---|
```

## Quality checks

- The total time equals the total of the lawyer's notes, entry for entry.
- Every narrative reads on its own, without the file, and names the document or the person concerned by role.
- Nothing vague: "work on file", "various", "follow-up" are rewritten from the notes or flagged.

## Mistakes to avoid

- Writing a narrative that inflates the work ("in-depth analysis" for a quick read).
- Merging two matters of the same client.
- Copying a narrative from another client's matter.

## Where it goes

`time/YYYY-MM.md`, returned as the task's file. Once the lawyer approves it in the thread, it is the file the role
`bookkeeping` may ask for. Nothing is sent to a client by you.
