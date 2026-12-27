---
name: signal-warm-list
description: 'Detects warm signals, profile views, post engagement, role changes, and builds a verified warm list for commenting and connecting.'
when_to_use: 'When the user wants to grow their network from people already showing interest, instead of cold outreach.'
metadata:
  author: Matheus Mello
  version: '0.1.0'
tags: [linkedin, signals, network, warm-list]
---

# LinkedIn Signal & Warm List

The best next connection is usually someone who already raised a hand: viewed
the profile, engaged with a post, or just changed roles. This skill turns
those signals into a short, verified list with a reason to act.

## Workflow

1. **Collect signals you can see.** Profile viewers, post engagers,
   new-role and promotion notifications, people who commented on posts the
   user commented on. No scraping, no third-party data brokers.
2. **Verify each person.** Open the profile, confirm role, geography, and
   the signal itself, and save the final URL with the evidence and date.
3. **Score and sort.** Relevance to the user's target, strength of signal,
   recency. Drop anyone already in the register as contacted, connected, or
   declined.
4. **Propose the action per person.** Comment on their post, connect with a
   note, or greet the occasion, each with the exact draft. The user approves
   the list in one shot before anything happens.
5. **Register.** Person, signal, evidence, action taken, date, so the next
   run starts from history and nobody is approached twice.

## Guardrails

- A signal is an invitation to be relevant, not a licence to pitch.
- Stale signals expire: a profile view from three months ago is not warm.
- Volume stays small. Five verified warm names beat fifty cold ones.
