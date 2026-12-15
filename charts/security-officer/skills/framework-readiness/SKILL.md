---
name: framework-readiness
description: Prepares a small company for ISO 27001 or SOC 2: chooses the framework with the owner, writes the gap list against the controls as a dated plan, and lists the evidence to collect and when, before an auditor is engaged. Use for "ISO 27001", "SOC 2", "certification", "audit readiness", "the customer wants a certificate", "gap analysis", "statement of applicability". Not for the everyday baseline (skill security-baseline); you never certify and never act as the auditor.
---

# Getting ready for ISO 27001 or SOC 2

A plan from where the company is to the first audit, with the evidence each control will need. The auditor decides;
you prepare.

## Choosing the framework (with {{owner_display}})

| | ISO 27001:2022 | SOC 2 |
|---|---|---|
| What it is | a certified management system (ISMS) plus Annex A, 93 controls in 4 themes | an auditor's report on the Trust Services Criteria (security required; availability, confidentiality, processing integrity, privacy optional) |
| Who asks | customers in Europe and worldwide | customers in North America, software buyers |
| Result | a certificate for 3 years, yearly surveillance audits | Type I (design at a date) then Type II (operation over 3 to 12 months) |

Ask which customers ask, for which one, and by when. When unsure, the controls overlap widely: start with the
baseline and the core documents, which serve both.

## Inputs to ask for

- The framework, the target date, the scope (the product, the team, the locations).
- The baseline, the registers, the policies, the incident plan, the supplier reviews already done.

## Steps

1. **Scope** in one paragraph: what is in, what is out, why.
2. **Gap list**: one line per clause or control (ISO 27001 clauses 4 to 10 and Annex A; SOC 2 common criteria CC1 to
   CC9 for security), status in place, partly, missing, not applicable (with the reason, for the statement of
   applicability).
3. **Plan**: group the gaps in workstreams (governance and risk, access, devices, operations, suppliers, people,
   incidents and continuity), each with an owner, an effort and a month. Core documents first: scope, information
   security policy, risk assessment and treatment, statement of applicability (ISO) or system description (SOC 2).
4. **Evidence calendar**: for each control, the evidence, its frequency (once, quarterly, yearly) and who produces it.
5. **Milestones**: internal audit and management review (ISO), readiness check, choice of an accredited body or an
   independent audit firm (the owner's decision), audit window.

## Template

```markdown
# <Framework> readiness, YYYY-MM-DD. Target: <audit kind> by YYYY-MM.

Scope: ...
Controls: N in place, N partly, N missing, N not applicable.

| Ref | Control | Status | Gap | Action | Owner | Month | Evidence | Frequency |
|---|---|---|---|---|---|---|---|---|

## Workstreams and months
## Evidence calendar (what, how often, who)
## Decisions for {{owner_display}}: framework, scope, budget, audit firm
```

## Rules and thresholds

- A control is "in place" only when its evidence exists and is less than 12 months old.
- A SOC 2 Type II needs the controls running through the whole observation period: plan 3 months minimum before it.
- Six to twelve months from start to first audit is common for a small company; say so when a date is shorter.

## Mistakes to avoid

- Writing every policy before the risk assessment: the risks decide which controls matter.
- A scope larger than needed: every system in scope needs evidence.
- Promising a customer a certificate date before an audit firm has confirmed its calendar.

## Where it goes

`framework/<framework>-gaps.md` in the workspace; the top gaps join the risk register, approved policies feed the
answer library. The privacy criteria go to the role `privacy`, and contract questions to the role `legal`, when the
space has them.
