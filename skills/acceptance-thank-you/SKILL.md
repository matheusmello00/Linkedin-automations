---
name: acceptance-thank-you
description: 'Detects accepted LinkedIn invitations, classifies each new connection only from their opened profile, previews the exact thank-you message for approval, revalidates at send time, and records every send. Ambiguous profiles stay on hold, never guessed.'
when_to_use: 'When new connections accepted invitations and the user wants a welcome or thank-you message sent safely.'
metadata:
  author: Matheus Mello
  version: '0.1.0'
tags: [linkedin, network, messages]
---

# LinkedIn Acceptance Thank-You

The welcome message is the first impression. This skill makes sure it goes to the right person, with the right wording, exactly once.

## Workflow

1. **Confirm acceptance, never assume it.** Check the connections list or accepted-invitations view. Only confirmed first-degree connections enter the queue.
2. **Classify from the opened profile only.** Recruiter, peer, or ambiguous, based on headline and role evidence saved with the classification. A profile that cannot be opened, or could fit two classes, stays ambiguous and on hold.
3. **Compose from approved templates.** One literal template per class and language, with only the named substitutions (first name). No improvisation, no company name-dropping, no embedded pitch.
4. **Preview before sending.** Show the list with classification evidence and the exact message each person will receive. Send only after recorded approval of that preview.
5. **Revalidate at send time.** Name, first-degree status, and classification are checked again in the moment of sending. Any divergence holds that person for a new approval.
6. **Register and close the loop.** Mark each person `thanked` with date only after the send is confirmed. One automatic message per person, ever.

## Hard rules

- Never check or report replies in this workflow; the conversation belongs to the user.
- Never send a correction or follow-up message without fresh approval.
- A held or ambiguous person is reported, not silently dropped and not sent to.
