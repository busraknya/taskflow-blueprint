# Roles and Permissions

## Roles

| Role | Can do |
|---|---|
| Owner | Everything. Only the Owner can hand over the workspace or delete it. |
| Admin | Members, invitations, projects, settings, model training |
| Member | Create and edit tasks, write comments |
| Viewer | Read only (for example a client) |

Two more actors exist in the analysis:

| Actor | Limit |
|---|---|
| Visitor (not signed in) | Cannot see any workspace data |
| System / background worker | Runs only limited, checked jobs |

## Permission rules

| ID | Rule |
|---|---|
| AUTHZ-01 | Every workspace request checks active membership in the backend. |
| AUTHZ-02 | The backend never trusts a user ID or role sent by the client. It reads them from the token and the database. |
| AUTHZ-03 | A Viewer cannot change anything. |
| AUTHZ-04 | An Admin cannot make someone Owner or do Owner-only actions. |
| AUTHZ-05 | The last Owner cannot be removed or downgraded. |
| AUTHZ-06 | A removed member loses access on the next request. |
| AUTHZ-07 | Nobody can read or change another workspace's data by guessing an ID. |
| AUTHZ-08 | A role change cannot make someone Owner. Only a hand-over by the Owner can do this. |

## Leaving and deleting

| Action | Who can do it | Rule |
|---|---|---|
| Hand over the workspace | Owner | The new Owner must be an active member. The old Owner becomes an Admin. |
| Leave the workspace | Every member | The last Owner cannot leave. They must hand over or delete first. |
| Delete the workspace | Owner | They type the workspace name. Everything in it is deleted. |
| Export tasks as CSV | Every member, also Viewers | Viewers can already read the tasks, so they can download them. |
| Delete your account | Every user, for themselves | Confirmed with the password. Refused while you are the only Owner of a workspace. |

When someone leaves or is removed, their open tasks become unassigned. This
change is saved in the task history.

## Where the decision is made

**Only the backend decides who can do what.** The web app and the Android app
hide buttons a user cannot use, but this is only for a better experience. It
is not a security check. The ML service never makes permission decisions.

## A decision that came from a test

What should a non-member get when they open another team's workspace:
`403 Forbidden` or `404 Not Found`?

A test expected `403`, but the backend returned `404`. The product rule was
missing. We chose **`404`**, because it does not even show that the workspace
exists. The decision was recorded and the test was updated.
