# Automation: Profile Audit

A periodic check of your LinkedIn profile against your own source of truth
(CV, portfolio, real work), proposed as one approval package and applied only
as approved, verified after reload.

**Embedded skills:** [`profile-audit`](../../skills/profile-audit/SKILL.md)
**Suggested cadence:** monthly, or after a role change.
**Register:** audit date, package approved, changes verified live.

## Setup (once)

1. Name the source of truth (current CV) and the target roles the profile
   must be discoverable for.
2. List fields that never change without explicit instruction (headline,
   location, current-role status).

## Each run

1. Read the live profile exactly as it stands: headline, about, experience,
   certifications, linked skills. Note divergences from the CV instead of
   silently fixing them.
2. Ground every proposed claim in the source of truth. A skill the evidence
   does not support is not added, however searchable it is.
3. Present one package: additions, removals (endorsements checked first),
   text alignments, each with its reason, for a single decision.
4. Apply only the approved scope. Nothing else is touched "while we are here".
5. Re-read every change from the live profile after reload and report the
   final state. A save that did not persist is reported as not done.

## Gates and stop rules

- Never invent experience, metrics, or skills to match a job description.
- Ambiguous evidence is flagged for the user's decision, never resolved
  silently.
