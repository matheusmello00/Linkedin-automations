---
name: connection-outreach
description: 'Builds a LinkedIn network in small, authorized batches: every profile link verified and saved before any invite, pending invites counted before and after, and an immediate stop with an exact partial report on any platform restriction, limit, or checkpoint. No mass inviting, no scraping.'
when_to_use: 'When the user wants to find and invite relevant people on LinkedIn in a controlled, auditable way.'
metadata:
  author: Matheus Mello
  version: '0.1.0'
tags: [linkedin, network, outreach]
---

# LinkedIn Connection Outreach

Network growth that survives contact with platform limits: small batches, verified people, and a register that always knows who was invited and who was not.

## Workflow

1. **Define the target in writing.** Role, seniority, geography, and exclusions, agreed before searching. Ambiguous scope means no invites yet.
2. **Verify before inviting.** Open each profile, confirm it matches the target, and save the final profile URL with the evidence (headline, role, location) and the check date. A search-result snippet is not verification.
3. **Present the whole list first.** Names, roles, and links in one list for one-shot approval before any invite is sent, even under a broad standing permission.
4. **Count pendings before and after.** Record the pending-invite count, send only the approved batch, then count again. The delta must match the batch; if it does not, report the discrepancy instead of guessing.
5. **Respect the cap.** Stay well under platform invite limits, space batches out, and never probe a limit to see if it lifted. A weekly-limit message ends the run and sets the resume date at least a week out.
6. **Register every state.** One line per person: `candidate`, `invited`, `accepted`, `withdrawn`, each with date and evidence. A state moves only when the defining action actually happened.

## Hard rules

- Stop immediately on any restriction, checkpoint, invite limit, sign-out, or load failure. Report exactly what was sent and what was not. No workarounds, no alternate routes.
- Never invite someone already invited, already connected, or previously declined.
- Invite notes, when used, are short, specific, and approved as literal text before the batch.
