# Start here

1. **Pick one automation**, not all six. Job Monitor and Occasion Greetings
   are the safest first runs; Network Growth is the most powerful and the
   one with real account risk.
2. **Pick your tool** in [`docs/tools.md`](docs/tools.md) and follow its
   adapter in [`adapters/`](adapters/README.md).
3. **Do the setup interview** in the automation's README, and provide what
   only you can provide:
   - your message texts, rewritten from `templates/messages.example.md`
     (acceptance thank-you, birthday and occasion greetings, invite note,
     outreach), approved once and sent literally;
   - for Job Monitor, the job type and title variants you want, the location
     and work regime, and your exclusions;
   - for Network Growth, who you want to connect with and who is out of scope.
   Write the answers into `config.yaml` (from
   `templates/config.example.yaml`). Keep `config.yaml`, `messages.md`, and
   your register private.
4. **Create your register** from `templates/register.csv`. It is the single
   source of truth for who was contacted. Keep it private, never commit it.
5. **First run is a dry run**: research, verify, draft, present the list,
   send nothing. Approve the shape of the report before any real send.
6. **Then schedule it**, with the approval gate on. Review the first three
   reports in full before trusting the cadence.

Rules that apply to every automation, on every tool: small batches, approval
before sending, register updated only after the action actually happened, and
an immediate stop with an exact partial report on any platform warning,
limit, checkpoint, or login block.
