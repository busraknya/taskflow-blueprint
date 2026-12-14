# The 12 Workflows

The product is described as 12 workflows. Each workflow has its main steps,
its error cases and requirements with IDs (for example `AUTH-03`).

| ID | Workflow | Requirement IDs |
|---|---|---|
| WF-01 | Sign-up, sign-in, sessions and account deletion | AUTH-01 … AUTH-08 |
| WF-02 | Create, choose and delete a workspace | WS-01 … WS-07 |
| WF-03 | Invite members, accept, change roles, remove, hand over, leave | MEM-01 … MEM-09 |
| WF-04 | Project life cycle | PROJ-01 … PROJ-04 |
| WF-05 | Create, view and update tasks | TASK-01 … TASK-09 |
| WF-06 | ML delay-risk prediction | ML-01 … ML-11 |
| WF-07 | Same data on web and Android | SYNC-01 … SYNC-05 |
| WF-08 | Android offline work and sync | OFF-01 … OFF-10 |
| WF-09 | Notifications and background jobs | NOTIF-01 … NOTIF-07 |
| WF-10 | Audit trail (activity log) | AUD-01 … AUD-06 |
| WF-11 | Error and empty states in the UI | UX-01 … UX-05 |
| WF-12 | Install, deploy and run | OPS-01 … OPS-10 |

Permission rules for all workflows are in
[roles and permissions](roles-and-permissions.md) (`AUTHZ-01` … `AUTHZ-08`).

---

## WF-01 — Sign-up, sign-in and sessions

**Main steps:** form → check the fields → check that the email is new → hash
the password → save the user → sign in → access token and refresh token →
store them safely → choose a workspace.

**Error cases:** email already used, wrong password, rate limit, expired
access token, refresh token that is invalid, reused or revoked, no network,
sign-out.

**Examples of requirements:**
- AUTH-02: The access token is short. The refresh token changes on every use
  and can be revoked.
- AUTH-03: Two parallel uses of the same refresh token: only one can win.
- AUTH-04: A password change ends the other sessions.
- AUTH-07: Tokens and passwords are never written to logs.
- AUTH-08 (added in 1.0): A user can delete their own account with their
  password. Personal data is removed, comments stay as "Deleted user". Not
  allowed while the user is the only Owner of a workspace.

## WF-02 — Create and choose a workspace

The workspace and its first Owner are created in **one transaction**. A user
sees only the workspaces where they are an active member. A user with no
workspace sees an empty state with a next step.

**Added in 1.0:**
- WS-06: Every member can export the tasks as a CSV file. The file has the
  same columns as the import.
- WS-07: The Owner can delete the workspace. They type its name to confirm.
  All its data is deleted in one transaction.

## WF-03 — Invite members, accept, change roles, remove

**Today's flow:** an Owner or Admin invites an email address → a single-use
link is created, valid for 7 days → it is emailed (if email is set up) and
always shown to the inviter → the person opens the link, signs in or signs up,
and joins with the invited role at once (no second click). If email is not
working, the inviter is told and shares the link another way.

**Error cases:** already a member, expired or revoked invitation, another
account tries to accept, an Admin tries to give more rights than they have,
someone tries to remove the last Owner.

**Added in 1.0:**
- MEM-08: The Owner can hand over the workspace to an active member. The old
  Owner becomes an Admin.
- MEM-09: Every member can leave. The last Owner cannot leave. When someone
  leaves or is removed, their open tasks become unassigned, and this is saved
  in the task history.

**The analysis changed over time.** The first version only allowed invitations
for people who already had an account. Later the product moved to a
single-use link that also works for new users. The requirement was updated
first, then the code.

## WF-04 — Project life cycle

A project belongs to one workspace. The analysis asked one open question: what
happens to tasks when a project is deleted? (See the
[gap analysis](gap-analysis.md), item 7.)

## WF-05 — Create, view and update tasks

**Update steps:** the client sends the task version it saw → the backend
checks permission, workspace and assignee → it compares and increases the
version in one step → if the version is old, it returns `409` and saves
nothing.

**Examples of requirements:**
- TASK-01: A task is created only under a project of the same workspace.
- TASK-02: The assignee must be an active member of the workspace.
- TASK-04: The version check is atomic. An old update never overwrites a new one.

## WF-06 — ML delay-risk prediction

**Goal:** the probability that a task will not be done by its due date. A
percentage on the screen must be a real, calibrated probability, not a fixed
number for "High".

**Examples of requirements:**
- ML-01: The "late" label and the time window are defined at product level.
- ML-03: Probabilities are checked for calibration on separate data.
- ML-05: Time-based train/test split and checks for data leakage.
- ML-08: If ML fails, saving a task still works.
- ML-11: Results on synthetic data are never shown as real-world quality.

More detail: [ML documents](../ml/).

## WF-07 — Same data on web and Android

The backend is the single source of truth. Web and Android use the same
fields, enums, date format and version number. One user's local data never
leaks into another account on the same phone.

## WF-08 — Android offline work and sync

A change made offline is saved in a local queue with the user's ID and the
task version. When the network comes back, a background worker sends it, only
with the token of the same user. A conflict (`409`) is marked and shown. It is
never overwritten in silence.

**Error cases:** airplane mode, `401`, `403`, `409`, `429`, `5xx`, the app is
closed, the server saved the change but the answer was lost, sign-out and
sign-in with another account.

## WF-09 — Notifications and background jobs

Jobs run in a queue with limited retries. A failed email never undoes the
task change. The same event must not send two emails. Email HTML is escaped.

## WF-10 — Audit trail

Who did what, when, and in which workspace. Users cannot change it. No tokens
or passwords in it. Only allowed roles can read it.

## WF-11 — Error and empty states

Every main screen has loading, empty, error, no-permission, not-found,
conflict and retry states. Users never see a stack trace. If the task was
saved but the prediction failed, the screen says this clearly.

## WF-12 — Install, deploy and run

Clean install from one documented command, database migrations, health
checks, HTTPS, no secrets in the repository, logs without personal data,
backup and restore. OPS-10 (added in 1.0): logs have a size limit, so they
cannot fill the disk.
