# Automation: Network Growth

Grow your LinkedIn network in small, authorized batches, with every profile
verified before any invite and a register that always knows who was invited.

**Embedded skills:** [`connection-outreach`](../../skills/connection-outreach/SKILL.md)
**Suggested cadence:** weekly batch, sized well under platform invite limits.
**Register:** `templates/register.csv`, states `candidate → invited → accepted / withdrawn`.

## Setup (once)

1. Define the target in writing: role, seniority, geography, exclusions.
2. Agree the batch size and cadence, and whether invites carry a note
   (if yes, approve the literal note template).
3. Create the register file. It is the single source of truth.

## Each run

1. Search for candidates matching the target. Open each profile, verify it
   matches, and save the final URL with headline/role/location evidence.
2. Drop anyone already in the register, already connected, or previously
   declined.
3. Present the whole list for one-shot approval. Nobody is invited before it.
4. Count pending invites, send only the approved batch, count again. The
   delta must match the batch; report any discrepancy instead of guessing.
5. Update the register (`invited`, date, evidence) and report: sent, skipped
   and why, pendings before/after, next run date.

## Gates and stop rules

- Whole-list approval before every batch, even under standing permission.
- Stop immediately on any restriction, checkpoint, invite limit, sign-out, or
  load failure. Report exactly what was sent and what was not. Never probe a
  limit to see if it lifted; a weekly-limit message sets the resume date at
  least a week out.
- Never invite the same person twice. The register decides, not memory.
