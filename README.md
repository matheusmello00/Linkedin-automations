<div align="center">

**🌐 English** · [Português](README.pt.md) · [Español](README.es.md)

<img src="assets/banner-en.svg" alt="LinkedIn Automations — Matheus Mello" width="100%">

*Nine LinkedIn automations with embedded skills for AI agents that prepare everything and send nothing on their own: posts, connections, messages, occasion greetings, comments, job monitoring, and profile audits, each with human approval gates, a register, and clean stop rules.*

<a href="https://www.linkedin.com/in/matheusmello00/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:m.mello00@outlook.com"><img src="https://img.shields.io/badge/Email-Say%20hello-6D1A36?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="Email"></a>

<img src="https://img.shields.io/github/stars/matheusmello00/LinkedIn-Automations?label=Stars&style=flat-square&color=6B7B3A" alt="Stars">

</div>

---

## 🧭 Start with the work in your hands

| You want to… | Use this | Ask for this |
|---|---|---|
| Publish a post about real work | [`post-writer`](skills/post-writer/SKILL.md) | Draft a lean post about this launch, from these facts only. |
| Grow your network without tripping limits | [`connection-outreach`](skills/connection-outreach/SKILL.md) | Find people in your field and city, verify each profile, and show me the list before inviting anyone. |
| Welcome people who accepted your invites | [`acceptance-thank-you`](skills/acceptance-thank-you/SKILL.md) | Check who accepted, classify each profile, and preview the thank-you messages. |
| Message a connection or follow up | [`direct-messages`](skills/direct-messages/SKILL.md) | Draft a short first message to this person, based on their profile. |
| Greet birthdays, new jobs, and promotions | [`occasion-greetings`](skills/occasion-greetings/SKILL.md) | Build today's occasion list with a personal greeting for each person, for my approval. |
| Stay visible with substantive comments | [`comment-engagement`](skills/comment-engagement/SKILL.md) | Find posts where I have something real to add and draft the comments. |
| Track relevant openings | [`job-monitor`](skills/job-monitor/SKILL.md) | Scan this week's roles against my criteria and verify every link. |
| Align your profile with your CV | [`profile-audit`](skills/profile-audit/SKILL.md) | Audit my profile against my CV and propose one approval package. |

## 🤖 Automations (skills embedded, ready to run)

People do not install fifty skills; they run one automation that solves a
problem. Each automation below embeds the skills it needs, plus cadence,
register, approval gate, and stop rules. Start with one, dry-run first
([START_HERE.md](START_HERE.md)).

| Automation | What it does | Cadence |
|---|---|---|
| [`network-growth`](automations/network-growth/README.md) | Verified candidates, whole-list approval, small invite batches, pending counts | Weekly |
| [`acceptance-thank-you`](automations/acceptance-thank-you/README.md) | Classify new connections from the opened profile, preview, thank once | Daily |
| [`occasion-greetings`](automations/occasion-greetings/README.md) | Birthdays, new jobs, promotions: personal list, approved, sent one by one | Daily |
| [`job-monitor`](automations/job-monitor/README.md) | Listings and hiring posts vs your criteria, every link verified, report only | Daily/weekly |
| [`weekly-content`](automations/weekly-content/README.md) | One lean post + substantive comments, exact-text approval | Weekly |
| [`profile-audit`](automations/profile-audit/README.md) | Profile vs your CV, one approval package, verified after reload | Monthly |
| [`inbox-triage`](automations/inbox-triage/README.md) | DMs and comment replies classified, drafted, approved, registered | Daily |
| [`post-analytics`](automations/post-analytics/README.md) | Weekly post autopsy, engagers named, next brief from data | Weekly |
| [`signal-warm-list`](automations/signal-warm-list/README.md) | Profile views, engagement, role changes into a verified warm list | Twice a week |

## 🔌 Runs on your agent

The manual is a `SKILL.md`, the register is a plain file, so these automations
are portable across agents. Support depends on five capabilities: logged-in
browser, scheduling, persistent register, reusable manual, approval gate.
Full matrix and per-tool setup: [`docs/tools.md`](docs/tools.md) and
[`adapters/`](adapters/README.md). Checked December 2026.

| Tool | Support | Note |
|---|---|---|
| **Muse** | **Full** | Reference runtime: scheduling, register, approval cards |
| **Manus** | **Full, with notes** | Automations + Agent Skills; credits metered, prefer Browser Operator for LinkedIn |
| **Grok Bot** | **Full, with notes** | Routines + skills + approvals; from $30/month, bots share one cloud computer |
| Claude in Chrome / Cowork | Partial | Recurring runs need your computer awake with Chrome open |
| ChatGPT (agent / Work) | Partial | Scheduled tasks; register discipline is on you |
| Gemini in Chrome + Tasks | Partial | Imports `SKILL.md`; Tasks/auto browse not in the EEA yet |
| Perplexity Comet / Computer | Partial | Shortcuts are manual; recurring tasks are query-style |
| Fellou | Partial | Scheduled browser tasks |
| Lindy / Gumloop / Relevance AI | Builder | Assemble the manual as a workflow with approval steps |
| n8n / Make / Zapier | Builder | Add a browser step for LinkedIn actions |
| Browser Use / Skyvern | Developer | You host scheduler, register, and gates |

## 🧱 Design principles

These skills were born from running LinkedIn automations in production, and from the failures that shaped them: an invalid profile link, a message sent with invented wording, a weekly invite limit hit mid-batch. Each rule below encodes a fix.

1. **Draft-first, always.** The agent researches, verifies, and drafts. Nothing is posted, sent, or invited without recorded approval of the exact content or the whole list.
2. **Verify, then persist.** A profile, link, or classification checked but not saved counts as unverified. Final URLs and evidence are stored with their check date.
3. **A register is the state machine.** Every person has one explicit state, moved only when the defining action actually happened, with evidence and a timestamp. Nobody gets invited, thanked, or greeted twice.
4. **Ambiguous stays ambiguous.** A profile that cannot be opened or classified with evidence is held and reported, never guessed.
5. **Stop cleanly.** Platform limits, warnings, checkpoints, or login blocks stop the run immediately with an exact partial report. No probing, no workarounds.
6. **No scraping, no mass actions.** Small batches, daily caps, and signals the user can already see. These skills make the judgment work fast; they do not blast strangers.

## 📦 How each skill is built

All skills follow the open [Agent Skills specification](https://agentskills.io/specification), so they work in any compatible assistant (Claude Code, Codex, Cursor, and others). Each skill is a folder with a `SKILL.md`: frontmatter plus the playbook the agent follows.

## ⚠️ Responsible use

LinkedIn's terms restrict automated activity. These skills are designed to keep a human in control of every consequential action and to stay well inside platform limits, but how you run them is your responsibility. If the platform warns or restricts your account, stop.

## 👤 Author

Built and used by [Matheus Mello](https://www.linkedin.com/in/matheusmello00/), Senior Product Manager and Agile Coach. MIT licensed: use them, adapt them, and keep the gates.
