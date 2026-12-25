---
name: sign-in-rollout
description: Plans the rollout of a team sign-in manager and of multi-factor sign-in across the company's tools, in waves (admins first, then critical tools, then everyone), with the methods ranked by strength (passkeys and security keys, authenticator app, text message as a last resort), the recovery path for a lost phone or key, the messages to staff, the help sessions and the tracker per person and per tool, from the user exports and the policy given. Use for "roll out MFA", "two-factor for everyone", "sign-in manager rollout", "passkeys", "enforce multi-factor", "people still use text codes". Not for writing the security policy itself (role security) nor for the access review (role security).
---

# Sign-in manager and multi-factor rollout

The rule is decided once, by the security role or the owner. This skill makes it real: who, which tool, in which
order, with which help, and how to know it is done. Enforcement comes last, when everyone is enrolled.

## Inputs to ask for

- The policy to apply (from the role `security`, or the owner): methods allowed, tools in scope, the date.
- The software register (skill `software-register`) with the sign-in method of each tool.
- The user export of each tool in scope with the multi-factor state of each account, and of the suite.
- The sign-in manager chosen, or the short list to choose from (then compare with skill `it-purchase`).
- The people and their devices (company phone or personal phone; people without a smartphone).

## Methods, from strongest to weakest

| Method | Resists phishing | Use for |
|---|---|---|
| Passkey or hardware security key | yes | admins first, then everyone where the tool allows it |
| Authenticator app with number matching or push confirmation | partly | everyone, by default |
| Authenticator app with a six-digit code | partly | tools that offer nothing better |
| Text message or voice call | no | last resort only, with a date to move away from it |

Current guidance on secrets people choose (NIST SP 800-63B): length over complexity (at least 15 characters when it
is the only factor, 8 at least with multi-factor), no forced periodic change unless there is a sign of compromise, a
check against lists of known leaked or common choices, paste allowed so that a manager can fill the field. The policy
given decides; this guidance is quoted when the policy is silent.

## The plan, in waves

1. **Wave 0, preparation (week 1)**: inventory of tools and their sign-in methods; company sign-on turned on where the
   suite allows it, so that one strong sign-in covers many tools; the recovery path written and agreed (below);
   two admins enrolled with two methods each.
2. **Wave 1, admins and critical tools (week 2)**: every admin account, the suite, mail, finance and bank, domain and
   website, code hosting. These carry the most damage when taken over.
3. **Wave 2, pilot group (week 3)**: three to five people from different teams, one of them not at ease with
   technology. Their questions feed the how-to articles (skill `helpdesk-kb`).
4. **Wave 3, everyone (weeks 4 to 6)**: by team, with a 30-minute help session per team and a how-to per method.
5. **Enforcement (week 7)**: the setting that makes multi-factor mandatory is turned on per tool by a person with the
   rights, once the tracker shows every active account enrolled; a grace period of a few days for the last ones.
6. **Clean-up (week 8)**: text-message methods replaced where a better one exists; shared accounts moved into shared
   vaults of the sign-in manager with multi-factor; the tracker closed.

## The sign-in manager part

- One company account per person, created at arrival (skill `joiner-leaver`) and removed at departure.
- Shared vaults per team, never personal vaults for shared accounts; each shared vault has an owner (role).
- The master sign-in of the manager follows the length rule above, with multi-factor on the manager itself.
- Account recovery for the manager set up before wave 3, with two admins able to recover.
- Departure: the person's access to shared vaults is removed and the shared accounts they used are changed.

## The recovery path

Written before wave 1, in one page: what a person does when their phone or key is lost, who can reset (two named
roles), how identity is checked (in person or a video call with the manager, never a message alone), and how long the
person waits. Recovery codes are printed or stored in the manager by the person themselves; the plan says where, never
what.

## Messages to staff

Three short drafts, prepared for the lead: the announcement (why, what changes, the dates, the help sessions), the
how-to link for the person's wave, and the reminder 3 days before enforcement. Plain words, no blame, a way to ask.

## The tracker

```markdown
# Rollout tracker, updated YYYY-MM-DD (sources: user exports of YYYY-MM-DD)

| Tool | Accounts active | Enrolled (strong) | Enrolled (text message) | Not enrolled | Enforced on | Wave |
|---|---|---|---|---|---|---|

People not enrolled after their wave: N (roles, teams). Help asked: N. Blockers: <list>.
```

## Mistakes to avoid

- Enforcing before enrolment: people are locked out and the helpdesk is flooded.
- Forgetting the admin accounts, the bank and the domain registrar, which matter more than the chat tool.
- A recovery path that a caller can use by sounding convincing on the phone.
- Writing any sign-in detail, recovery code or one-time code in a plan, a tracker or a thread.

## Where it goes

`rollout/plan.md` and `rollout/tracker.md` in the workspace. The plan and the tracker counts go to the role
`security` in a thread; the tool lines update `software/register.md`.
