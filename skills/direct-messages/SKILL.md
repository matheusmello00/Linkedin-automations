---
name: direct-messages
description: 'Drafts short, direct LinkedIn messages (first contact and follow-ups) grounded in the recipient''s verified profile, previews the exact text for approval, and tracks who was contacted so nobody gets messaged twice. No mass messaging, no auto-replies.'
when_to_use: 'When the user wants to message a connection or follow up on an earlier conversation.'
metadata:
  author: Matheus Mello
  version: '0.1.0'
tags: [linkedin, messages, outreach]
---

# LinkedIn Direct Messages

A good first message is short, specific, and easy to answer. This skill drafts it from evidence and keeps the send under human control.

## Workflow

1. **Verify the recipient.** Open the profile, save the final URL, and note the one specific fact the message will reference (role, team, recent post, shared context). No verified fact, no message.
2. **Check the thread first.** If a conversation already exists, read it before drafting. A follow-up that ignores an earlier reply destroys trust faster than silence.
3. **Draft lean.** Introduce yourself in one line, state the reason for writing in one or two, and end with a single low-friction invitation to talk about what they need and how you might help. No "quick summary" framing, no wall of text, no mentoring pitch to a peer.
4. **One approval for the exact text.** Show recipient, evidence, and full message. Send only the approved text, character for character.
5. **Register.** Record recipient, date, and message purpose. Follow-ups are proposed with the thread state attached, never sent on a timer.
6. **Stop conditions.** Any platform warning, restriction, or failed send stops the batch with an exact partial report.

## Hard rules

- Never mass-message connections or reuse one text across recipients without naming it as a template and approving it as such.
- Never auto-reply. Replies are read and answered by the user.
- A declined or ignored message is a resting decision: no re-ask without a material new fact.
