# Requirements List

## What the system must do (functional)

| ID | Requirement |
|---|---|
| FR-01 | A user can sign up, sign in and reset a forgotten password by email. |
| FR-02 | Signing out or changing the password ends the session at once. |
| FR-03 | A team works in a workspace. Other workspaces cannot see its data. |
| FR-04 | Owners and admins can invite people by email. If there is no email server, they copy the link. |
| FR-05 | Members create tasks with assignee, priority, due date and status. Viewers cannot change anything. |
| FR-06 | If two people save the same task at the same time, the second one gets a warning. Nothing is overwritten. |
| FR-07 | Android shows the same data as the web. Changes made offline are sent later. |
| FR-08 | The team sees early warnings from day one. |
| FR-09 | A risk level is shown only when the team's own model passed evaluation, with up to 3 reasons. |
| FR-10 | A team can import old tasks from a CSV file. |
| FR-11 | The Owner can hand over the workspace or delete it. Every member can leave it. A workspace always keeps an Owner. |
| FR-12 | A user can delete their own account. Their personal data is removed. The team keeps their comments. |
| FR-13 | Every member can export the tasks as a CSV file. The file can be imported again. |

## How well it must work (non-functional)

| Area | Requirement | Result |
|---|---|---|
| Speed | Board column (50 tasks) with 20,000 tasks and 50 users | Median 21 ms, p95 49 ms ([details](../performance/k6-results.md)) |
| Speed | Saving a task never waits for the ML service | Risk is computed in a background job |
| Speed | Login page on mobile (Lighthouse) | Performance 98–100, accessibility 100 |
| Security | Short sessions | Access token 15 minutes, session max 90 days |
| Security | Password guessing | Limits per IP and per account. A stranger cannot easily lock out the real user. |
| Security | Unsafe setup | The app does not start with a weak or sample secret. |
| Security | Non-members | Get `404`, so they cannot even learn the workspace exists. |
| Reliability | Valkey (Redis) is down | Sign-in returns `503` (safe side). Sign-out still works. |
| Reliability | ML service is down | Tasks still work. |

The speed numbers come from a load test on one laptop. They are not a
capacity promise.
