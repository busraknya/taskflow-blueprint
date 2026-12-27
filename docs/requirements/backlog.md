# Backlog

The list of work: what is done and what is left. It comes from the real
project history. I did not use fixed sprints. I worked in small branches and
closed an item after checking it, with automated tests where possible.

## Done

| Area | Work |
|---|---|
| Core | Workspaces, projects, tasks, comments, activity log, paging, filters |
| Core | Version check so two people cannot overwrite each other |
| Security | Token rotation, instant sign-out, 90-day session limit |
| Security | Rate limits, safe login limits, security headers |
| Security | App refuses weak secrets; internal errors and personal data stay out of responses and logs |
| Team | Email invitations, resend and revoke, only the invited email can join |
| Team | Password reset by email; invitation-only sign-up by default |
| Android | Offline queue with conflict state, new design, task create and detail |
| ML | Background risk jobs, per-team training, quality gate, rollback |
| ML | Reasons for each prediction, early warnings, CSV import, demo workspace |
| ML | Pipeline and warning rules checked on real public Jira issues |
| Quality | CI for all parts, lint at zero, load test, HTTPS proxy setup |
| Release | Version 1.0.0, install guide, backup and restore guide, live demo mode |
| Team | Hand over, leave and delete a workspace |
| Privacy | Delete your account (personal data removed), export tasks as CSV |
| Quality | Tenant-isolation test, ten SQL data-quality checks |
| Quality | Browser tests (Playwright) for 11 user flows, in CI |
| Release | Log size limits, "page not found" and error pages, password length limit |

## Left

| Work | Priority |
|---|---|
| Test the offline queue again with the new Android screens | High |
| Real SMTP delivery test on a live server | High |
| Backup and restore drill on a real server | High |
| Android UI tests on a real device | Medium |
| Email verification at sign-up | Low |
