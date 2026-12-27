---
name: occasion-greetings
description: 'Turns LinkedIn occasion signals (birthday, work anniversary, new job, promotion) into a short, personal greeting list for one-shot approval, then sends one by one with a register so nobody is greeted twice or with the wrong occasion. Draft-first, never mass auto-send.'
when_to_use: 'When the user wants to greet connections on a birthday, work anniversary, new role, or promotion.'
metadata:
  author: Matheus Mello
  version: '0.1.0'
tags: [linkedin, messages, birthdays, occasions]
---

# LinkedIn Occasion Greetings

Occasion greetings work because they feel personal. Sent in bulk with identical text, they feel like spam. This skill keeps the personal part and removes the manual tracking.

## Workflow

1. **Start from signals the user can see.** LinkedIn notifications, the occasions view, or a list the user provides. No scraping connection data to build birthday lists.
2. **Verify the occasion.** Open the profile or notification and confirm what is being celebrated and that it is current. A new-job greeting for a role started eight months ago is worse than none.
3. **Draft per person, from a small set of approved shapes.** First name, the occasion, and one specific, true detail when there is one (team, project, shared history). Warm and short, with no embedded ask, pitch, or call to action.
4. **Present the whole list for one approval.** Person, occasion, evidence, and exact greeting in one table. Anyone the user removes stays out, no questions asked.
5. **Send one by one, under a daily cap.** Each send is confirmed before the next. Any platform warning or limit stops the run with an exact partial report.
6. **Register by person and occasion.** Record who was greeted, for what, and when, so next year starts from history instead of repeating last year's text.

## Hard rules

- Never auto-send greetings on a schedule without the list being approved that day.
- Never greet someone for an occasion that could not be verified.
- A greeting carries no ask. If there is business to discuss, that is a separate message on a separate day.
