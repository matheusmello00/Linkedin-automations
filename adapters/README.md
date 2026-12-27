# Adapters: run these automations on your tool

Every automation in this repo is a manual (`SKILL.md`) plus a register file.
Pick your runtime, give it the manual, and keep the register somewhere the
tool can read and write between runs. Support levels and caveats are in
[`docs/tools.md`](../docs/tools.md).

## Muse (reference runtime, full support)

1. Point Muse at this repo and ask it to install the automation you want.
2. Answer the setup interview (target, cadence, caps, templates).
3. Muse schedules the runs, keeps the register, asks for approval before
   sending, and reports in chat after every run.

## Manus (full support, with notes)

1. Create a Project and add the automation manual and register as files.
2. Save the manual as an Agent Skill, or reference it in the Project
   instructions.
3. Create an Automation on your cadence that runs the manual and updates the
   register. For LinkedIn steps, prefer Browser Operator in your own browser
   over the cloud browser, and watch credit consumption on daily runs.

## Grok Bot (full support, with notes)

1. Create a bot for the automation and give it the manual as a skill, written
   as instructions or recorded with Teach a task. Put the register on the
   bot's cloud computer.
2. Sign in to LinkedIn in the bot's browser yourself (Take control), so the
   session persists between runs.
3. Create a Routine on your cadence that runs the skill, updates the
   register, and stops for approval before sending. Remember every bot on
   the account shares the same computer and sign-ins.

## Claude in Chrome / Cowork (partial)

1. Save the manual as a skill and trigger it with `/` in the side panel.
2. For recurring runs, create a scheduled task in Claude Desktop that asks
   Claude to use Claude in Chrome, with "require this computer" on. The
   computer must stay awake with Chrome open.
3. Keep the register in a folder Cowork can access, and tell the skill to
   read it before acting and update it after.

## ChatGPT (partial)

1. Put the manual in a Custom GPT or project instructions, with the register
   as a file.
2. Use scheduled tasks for the cadence. Confirm before anything is sent.
3. Re-upload or sync the register after each run; there is no register
   discipline built in, so the manual's rules carry the weight.

## Gemini in Chrome + Tasks (partial, region-limited)

1. Import the `SKILL.md` into Gemini in Chrome skills and attach the register
   or reference files.
2. Where Tasks is available, schedule the run; it pauses before sending or
   submitting. As of December 2026 Tasks and auto browse were not available
   in the EEA/UK/Switzerland.

## Perplexity Comet / Computer (partial)

1. Create a Space with the manual and register, or a Shortcut with the
   manual's instructions for manual triggering.
2. Use recurring tasks (paid) for query-style runs such as Job Monitor.
   For sending actions, run in-session and approve each batch yourself.

## Fellou (partial)

1. Describe the automation as a scheduled task, pasting the manual as the
   procedure and the stop rules as constraints.
2. Review the plan Fellou proposes before the first run, and keep the
   register in a file or sheet it can update.

## Builders: Lindy, Gumloop, Relevance AI, n8n, Make, Zapier

Reproduce the manual as a workflow: trigger/schedule → research and verify →
approval step → send → update register → report. Gumloop gives each agent a
real browser with saved logins and human handoff; n8n/Make/Zapier need a
browser step added for LinkedIn actions. The manual's gates and stop rules
become explicit workflow steps, which is exactly where they belong.

## Developer runtimes: Browser Use, Skyvern

Use the manual as the agent's instructions, host your own scheduler and
register, and implement the approval gate as a hard pause in code. You own
the reliability and the account risk.
