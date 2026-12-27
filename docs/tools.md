# Tool compatibility

These automations are tool-agnostic by design: the manual is a `SKILL.md`, the
register is a plain file, and the workflow only assumes five capabilities.
How completely each tool provides them decides the support level.

**The five capabilities**

1. **Logged-in browser** — act on LinkedIn in your own session.
2. **Schedule** — run recurring work without you starting it.
3. **Persistent register** — keep state between runs (who was invited, thanked,
   greeted), so nobody is contacted twice.
4. **Reusable manual** — load a `SKILL.md` or equivalent saved instructions.
5. **Approval gate** — pause for your OK before anything is sent.

| Tool | Logged-in browser | Schedule | Persistent register | Manual / skill | Approval gate | Support |
|---|---|---|---|---|---|---|
| **Muse** | Yes, cloud browser + your Chrome | Yes, unattended | Yes, files + memory | `SKILL.md` native | Yes, approval cards | **Full** |
| **Manus** | Yes, Browser Operator in your tab; cloud browser logs in separately | Yes, Automations (2 free / 20 Pro) | Yes, Projects + files | Agent Skills | Partial, pauses for approval/sign-in | **Full, with notes** |
| **Grok Bot** | Yes, persistent cloud browser session | Yes, Routines on schedule/event (up to 50 per bot) | Yes, persistent cloud computer files | Skills, written or recorded (Teach a task) | Yes, approval prompts before consequential actions | **Full, with notes** |
| **Claude in Chrome / Cowork** | Yes, your Chrome session | Via Claude Desktop, computer must stay awake with Chrome open | Partial, files via Cowork | Skills native | Yes, plan approval | **Partial** |
| **ChatGPT (agent / Work)** | Yes, cloud browser | Yes, scheduled tasks on paid plans | Partial, files/memory, no register discipline built in | Custom instructions / GPTs | Yes, confirmation before consequential actions | **Partial** |
| **Gemini in Chrome + Tasks** | Auto browse (preview, US/India first) | Tasks schedules, **not available in the EEA/UK/Switzerland** | Partial, Drive files | Skills, imports `SKILL.md` | Yes, pauses before send/submit | **Partial, region-limited** |
| **Perplexity Comet / Computer** | Yes, Comet Assistant in your session | Recurring tasks (paid); Comet Shortcuts are manual triggers | Partial, Spaces hold files/instructions | Shortcuts / Spaces | Yes, pauses before sending | **Partial** |
| **Fellou** | Yes, AI browser | Yes, scheduled tasks | Partial | Saved tasks | Plan review before running | **Partial** |
| **Lindy / Gumloop / Relevance AI** | Gumloop: real browser per agent; others via connectors | Yes | Yes, workflow state | Agent instructions | Yes, approval steps | **Builder: you assemble it** |
| **n8n / Make / Zapier** | No native logged-in browser (add a browser node/service) | Yes, triggers + schedules | Yes, workflow data | Workflow definition | Yes, wait/approval nodes | **Builder: you assemble it** |
| **Browser Use / Skyvern** | Yes, your session or cloud | You host the scheduler | You host the files | Code + prompts | You build it | **Developer** |

Checked December 2026. Features, regions, and prices change fast; verify on
the vendor's own pages before relying on a row.

## Notes per tool

- **Muse** is the reference runtime: these automations were built and run
  there, with the register, gates, and stop rules exercised in production.
- **Manus** is the closest alternative: cloud computer, scheduled/event
  Automations, Agent Skills, connectors (incl. custom MCP), and Browser
  Operator for your logged-in tab. Two cautions: work is metered in credits,
  so a daily automation has a running cost; and the cloud browser signs in
  separately from datacenter IPs, which LinkedIn may challenge, so prefer
  Browser Operator in your own browser for LinkedIn steps.
- **Grok Bot** also runs these end to end: named bots on one persistent cloud computer with browser, files, and terminal, Routines on a schedule or event, skills written as instructions or recorded, and approval prompts. Notes: it starts at the Premium plan ($30/month, December 2026), all bots on an account share the same computer, files, and sign-ins (not a security boundary), and the cloud browser session is separate from your own browser, so LinkedIn may challenge it.
- **Claude in Chrome** runs the manual well in-session. Recurring runs need
  Claude Desktop with "require this computer", so the machine must stay awake.
- **Gemini** imports `SKILL.md` into Chrome skills, which makes the manuals
  portable, but Tasks and auto browse were not available in the EEA as of
  December 2026.
- **Perplexity Comet** is strong in-session; treat Shortcuts as manual
  triggers and keep the register in a Space or file you control.
- **Builders (Lindy, Gumloop, Relevance, n8n, Make, Zapier)** can reproduce
  every automation here as a workflow. You trade the ready-made manual for
  full control of triggers, state, and approvals.
- **LinkedIn automation SaaS** (Expandi, Waalaxy, Dripify, HeyReach) and
  **AI SDRs** (Artisan, 11x, AiSDR) are a different category: cloud campaigns
  and sales outbound, not personal-network care with your own register and
  gates. They are listed for orientation, not as runtimes for this repo.

## Responsible use, on every tool

LinkedIn's prohibited-software page names unauthorized AI agents that automate
activity, and permits official APIs and OAuth-authorized agentic tools. No
runtime choice changes that. These automations are designed for supervised
autonomy: small batches, daily caps, approval before sending, and an immediate
stop on any platform warning or limit. If your account is warned or
restricted, stop the automation.
