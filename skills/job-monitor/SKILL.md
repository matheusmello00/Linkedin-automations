---
name: job-monitor
description: 'Monitors LinkedIn job listings and hiring posts against written criteria (role, geography, work regime), verifies every link by opening it, and reports grouped results without applying to anything. Applications happen only on explicit instruction, one role at a time.'
when_to_use: 'When the user wants a recurring, trustworthy scan of relevant openings and hiring posts.'
metadata:
  author: Matheus Mello
  version: '0.1.0'
tags: [linkedin, jobs, monitoring]
---

# LinkedIn Job Monitor

A job scan is only useful if every result is real, current, and matched against criteria written down before searching.

## Workflow

1. **Write the criteria first.** Roles and title variants (including local-language equivalents), geography priority, work regime (remote, hybrid, on-site flagged explicitly), and exclusions.
2. **Search listings and hiring posts.** Both channels, since many roles surface as posts before they become listings. Record the search scope and date with the results.
3. **Verify every link by opening it.** Confirm the role is still accepting applications, the location and regime match the posting itself (not the search snippet), and save the final URL. Reopen before reporting if time has passed.
4. **Report grouped, with regime flagged.** By region or priority, each role with company, title, location, regime, and verified link. Note competition signals when visible, without inventing applicant counts.
5. **Persist the register.** Every reported role is saved with its state, so the next scan shows what is new instead of repeating the same list.
6. **Stop at reporting.** Evaluation, CV tailoring, and application are separate, explicitly requested steps.

## Hard rules

- Never apply, message a recruiter, or save a job on the user's behalf from a monitoring run.
- A role whose work-authorization or sponsorship terms are unclear is flagged, never assumed eligible.
- No extra sweeps beyond the agreed cadence and scope.
