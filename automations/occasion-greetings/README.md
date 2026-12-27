# Automation: Occasion Greetings

Birthdays, work anniversaries, new jobs, and promotions turned into a short,
personal greeting list for one-shot approval, sent one by one under a daily
cap, with a register so nobody is greeted twice or for the wrong occasion.

**Embedded skills:** [`occasion-greetings`](../../skills/occasion-greetings/SKILL.md)
**Suggested cadence:** daily, small list.
**Register:** `templates/register.csv`, one row per person + occasion + date.

## Setup (once)

1. Approve a small set of greeting shapes per occasion and language.
2. Decide who is in scope (close network only is a good default) and the
   daily cap.

## Each run

1. Start from signals you can already see: LinkedIn notifications or the
   occasions view. No scraping connection data to build birthday lists.
2. Verify each occasion on the profile or notification, and that it is
   current. A new-job greeting for a role started eight months ago is worse
   than none.
3. Draft per person: first name, the occasion, one specific true detail when
   there is one. Warm, short, no embedded ask or pitch.
4. Present the whole list (person, occasion, evidence, exact greeting) for
   one approval. Anyone removed stays out.
5. Send one by one, confirming each, under the daily cap. Register every
   greeting so next year starts from history, not repetition.

## Gates and stop rules

- The list is approved the same day it is sent. No scheduled auto-send.
- Unverifiable occasion, no greeting.
- Any platform warning or limit stops the run with an exact partial report.
