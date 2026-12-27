# Automation: Job Monitor

A recurring scan of LinkedIn listings and hiring posts against written
criteria, every link verified by opening it, reported grouped, with nothing
applied to and nobody messaged.

**Embedded skills:** [`job-monitor`](../../skills/job-monitor/SKILL.md)
**Suggested cadence:** daily or weekly, fixed scope.
**Register:** one row per role, so each scan shows only what is new.

## Setup (once)

1. Write the criteria: roles and title variants (including local-language
   equivalents), geography priority, work regime with hybrid/on-site flagged,
   exclusions.
2. Agree cadence and report format. No extra sweeps beyond the agreed scope.

## Each run

1. Search listings and hiring posts. Record scope and date with the results.
2. Open every link: confirm the role still accepts applications and that
   location/regime match the posting itself, not the search snippet. Save
   the final URL. Reopen before reporting if time has passed.
3. Drop roles already in the register. Flag unclear work-authorization or
   sponsorship terms instead of assuming eligibility.
4. Report grouped by region or priority: company, title, location, regime,
   verified link. Note visible competition signals without inventing counts.
5. Persist the register with each role's state.

## Gates and stop rules

- Monitoring stops at reporting. Evaluation, CV tailoring, and application
  are separate, explicitly requested steps, one role at a time.
- A dead or unverifiable link is reported as such, never presented as open.
