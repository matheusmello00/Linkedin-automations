---
name: inbox-triage
description: 'Triages LinkedIn DMs and comment replies: classifies each conversation, drafts replies for approval, and registers state so nothing hangs unanswered.'
when_to_use: 'When the user wants their LinkedIn inbox and comment replies kept answered without living in the app.'
metadata:
  author: Matheus Mello
  version: '0.1.0'
tags: [linkedin, inbox, messages, triage]
---

# LinkedIn Inbox Triage

The inbox is where network growth either compounds or dies. Triage keeps
every conversation in an explicit state, with drafts ready and nothing sent
without approval.

## Workflow

1. **Collect what is open.** Unread DMs and replies to the user's comments
   since the last run. Read each thread in full before classifying it.
2. **Classify with evidence.** Reply now (question, opportunity, warm
   contact), reply later (needs thought or a file), no reply (spam, pitch,
   closed loop). Ambiguous stays ambiguous and is reported, not guessed.
3. **Draft, never improvise facts.** Short, direct replies in the user's
   voice and the thread's language. Anything that commits to a date, price,
   or deliverable is flagged for the user's own words.
4. **Approve the exact texts.** Present the list: person, thread summary,
   classification, exact draft. Send only what was approved.
5. **Register state.** `open → drafted → replied / parked / closed`, with
   date. A conversation is never marked replied before the send is confirmed
   in the thread.

## Guardrails

- Never auto-reply. A draft waiting for approval beats a fast wrong answer.
- Pitches and spam are classified and left alone, never engaged to be polite.
- One reply per thread per run; follow-ups are a new decision, not a reflex.
