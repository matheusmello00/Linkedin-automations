# AGENTS.md

Instructions for AI agents working in this repository.

- This repo publishes automation manuals, not personal data. Never add real
  names, profile URLs, registers, configs, messages, or metrics from a real
  account. Examples are fictional and labelled as such.
- Every automation keeps the same contract: setup interview, workflow,
  approval gate before sending, register as state machine, stop rules, and a
  report that states what was NOT done. Do not weaken a gate to make an
  automation sound more autonomous.
- Tool claims in `docs/tools.md` must be checked against the vendor's own
  pages and dated. Regions, prices, and scheduling support change fast.
- Skills live in `skills/<name>/SKILL.md` with frontmatter `name` matching
  the folder. Automations embed skills; they do not duplicate their text.
- READMEs are trilingual (EN/PT/ES). A change to one is a change to all three.
