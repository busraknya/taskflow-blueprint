# Acceptance Scenarios

These 23 scenarios were the base for automated and manual tests. A green
build alone does not close a scenario.

**Priority:** P0 = data loss, security, the main user journey or the core ML
value; must be closed before release. P1 = important for a complete product.

| ID | Scenario | Expected result | Priority |
|---|---|---|---|
| E2E-01 | Sign up and sign in | A safe session starts | P0 |
| E2E-02 | Create a workspace | Workspace and Owner membership are created together | P0 |
| E2E-03 | Invite a member | Invite, accept, 7-day expiry and revoke work with the real backend | P1 |
| E2E-04 | An Admin tries to make someone Owner | `403` | P0 |
| E2E-05 | A Viewer creates a task | `403` | P0 |
| E2E-06 | A Member creates a task | Saved in the right workspace and project | P0 |
| E2E-07 | Assignee from another workspace | Request is refused | P0 |
| E2E-08 | Two clients update the same task | One wins, the other gets `409` | P0 |
| E2E-09 | Prediction after a task change | Result and model version are saved and shown | P0 |
| E2E-10 | ML service is down | The task is saved; no prediction is shown | P0 |
| E2E-11 | Android offline change | Saved in a lasting queue, shown as pending | P0 |
| E2E-12 | Android back online | The change is sent safely | P0 |
| E2E-13 | Android: switch from account A to B | A's queue is never sent with B's token | P0 |
| E2E-14 | Sync gets `409` | The change is not overwritten in silence | P0 |
| E2E-15 | A task is assigned | The right person gets one notification | P1 |
| E2E-16 | Sign out | The session is ended | P0 |
| E2E-17 | Clean Docker install | Migrations and health checks pass | P0 |
| E2E-18 | Backup and restore | Data comes back with correct links between records | P1 |
| E2E-19 | Same task on web and Android | Same fields, version and prediction | P0 |
| E2E-20 | Access with another workspace's ID | `404`, no data leaks | P0 |
| E2E-21 | The Owner hands over, then leaves | The member is the new Owner; the old Owner is gone; no open task is assigned to them | P1 |
| E2E-22 | A user deletes their account | Name and email are gone, old sessions stop working, comments show "Deleted user" | P0 |
| E2E-23 | The Owner deletes the workspace | A wrong name is refused; with the right name all its data is gone, other workspaces are not touched | P0 |

## Given / When / Then examples

- **Given** two people open the same task, **when** both save,
  **then** the second one gets `409` and the first change stays.
- **Given** a user signs out, **when** the old access token is used,
  **then** the API rejects it at once.
- **Given** an invitation for `a@example.com`, **when** an account with another
  email opens the link, **then** it cannot join.
- **Given** the ML service is down, **when** a task is saved,
  **then** the save works and no risk is stored.

## Honest status

Many scenarios are verified at **API level** with a real PostgreSQL and Valkey
(see [testing](../testing.md)). The main web flows also run in a real browser
(Playwright). Full user journeys on a real Android device are **not done yet**.
