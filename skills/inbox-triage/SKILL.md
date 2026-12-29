---
name: inbox-triage
description: 'Triages LinkedIn DMs, comment replies, and comments on the user''s own posts: classifies each conversation, drafts replies for approval, and registers state so nothing hangs unanswered.'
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

## Comments on your own posts

Your own post's comment section is a separate queue with its own clock:
early replies keep the conversation, and the distribution, alive.

1. **Sweep in short windows on post day.** Check for new comments a few
   times in the first hours, then fold the post into the daily triage.
2. **Reply like a person, briefly.** One or two sentences, answer the point,
   ask a question back when it genuinely opens the thread. Never "thanks
   for commenting" on loop, never a pitch in your own comments.
3. **Same gate.** Drafts are approved exact-text, in batch, before posting.
   A fast approved reply beats an instant automatic one.
4. **Register per comment.** Commenter, post, reply text, date, so engagers
   feed the warm list with evidence and nobody is answered twice.

## Sorting before drafting

Classify first, draft second, in this order of attention:

- **Own-post comments:** lead, substance, peer, support, noise. Reply in
  that order; noise gets silence, support gets one human line at most.
- **Inbox:** lead, recruiter, peer, ask, spam. Recruiter is its own queue
  when a job search is live. Name the tell that gives an automated sequence
  away, so the user learns to spot the next one.

## Guardrails

- Never auto-reply. A draft waiting for approval beats a fast wrong answer.
- Pitches and spam are classified and left alone, never engaged to be polite.
- One reply per thread per run; follow-ups are a new decision, not a reflex.

## Top Voice quality standard

Replies in your own comment threads and inbox follow the quality bar
LinkedIn's Top Voices program rewards, in proportion to the format. The
program is invite-only; editors weigh consistent presence, quality and
originality, expertise, and trust, and public threads are where that trust
is built or eroded.

- **Specific substance.** Acknowledge the person's exact point and add one
  idea of your own: a trade-off, an example, an observed metric. No generic
  praise, no repeating the post. Without real input of your own, say less
  rather than invent.
- **Qualified conversation, no bait.** A question only when it genuinely
  opens the thread or a concrete next step needs it. Never a bait question
  to inflate comments, never a pitch disguised as a reply.
- **Credibility and safety.** No unverified exaggeration, no disrespectful
  tone, including toward dismissive comments: a short, firm, professional
  close ends the exchange without lowering the level.
