# Roles and Permissions

## Roles

| Role | Can do |
|---|---|
| Owner | Everything. Only an Owner can change roles to Owner. |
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
