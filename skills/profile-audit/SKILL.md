---
name: profile-audit
description: 'Audits a LinkedIn profile against the user''s own source of truth (CV, portfolio, real work): headline, about, experience texts, and linked skills, proposing changes as an approval package and applying only what was approved, verified after reload.'
when_to_use: 'When the user wants their profile reviewed, aligned with their CV, or made more discoverable for target roles.'
metadata:
  author: Matheus Mello
  version: '0.1.0'
tags: [linkedin, profile, audit]
---

# LinkedIn Profile Audit

The profile is a public claim about a career. This skill checks it against evidence and changes nothing without an approved package.

## Workflow

1. **Read the live profile first.** Headline, about, every experience entry, certifications, and linked skills, exactly as they stand. Note divergences from the user's CV instead of silently "fixing" them.
2. **Ground every claim in the source of truth.** Skills and achievements come from the user's own CV and real work. A skill the evidence does not support is not added, however searchable it is.
3. **Propose as one package.** Additions, removals (with endorsement checks before deleting anything), and text alignments, each with its reason, presented for one decision.
4. **Apply only the approved scope.** Dates, titles, and locations change only if the package said so. Nothing else is touched "while we are here".
5. **Verify after reload.** Every applied change is re-read from the live profile and reported with its final state. A save that did not persist is reported as not done.

## Scored rubric, fix-first order

Score the profile against a fixed rubric out of 100, part by part:
headline, photo and banner, about, featured, experience, skills, activity,
and the rest the audit covers. Report the score per part, then rewrite in
fix-first order: the part losing the most points for the least effort goes
first. A score without an order is trivia; an order without a score is taste.

## Hard rules

- Never invent experience, metrics, or skills to match a job description.
- Never change headline, location, or current-role status without explicit instruction.
- Ambiguous evidence is flagged for the user's decision, never resolved silently.
