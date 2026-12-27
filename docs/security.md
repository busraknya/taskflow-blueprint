# Security and Data Protection

This page explains the security **design**. It does not contain code. The
reasons behind the biggest choices are in [decisions](decisions.md).

## 1. Authentication (who are you?)

- **Access token:** 15 minutes. It carries a session ID, so it stops working
  at once after sign-out or a password change.
- **Refresh token:** random 32 bytes, saved only as a SHA-256 hash, and
  changed on every use. If an old refresh token is used again, the whole
  session is ended (stolen token detection). Within 10 seconds of a refresh it
  is treated as a parallel request, for example from a second tab.
- **Session limit:** a session ends after 90 days, however often it is used.
- **Web:** the refresh token lives in an `HttpOnly`, `Secure`,
  `SameSite=Strict` cookie. JavaScript cannot read it.
- **Android:** tokens are stored encrypted on the phone.
- **Race safety:** sign-in, refresh, sign-out and password change for the same
  user run one at a time (database row lock). A race cannot keep a closed
  session alive.
- **Passwords:** at least 8 characters with a number, and at most 72 bytes.
  bcrypt ignores everything after 72 bytes. So a longer password is refused,
  not silently cut.
- **Login limits:** only **wrong** passwords are counted, per IP and account.
  A stranger cannot easily lock out the real user.
- **Sign-up:** invitation-only by default. Only invited email addresses can
  create an account.
- **First account on a new server:** it needs the setup code from the
  server's `.env` (at least 16 characters, compared in constant time). Without
  it, anyone who found a fresh install before its owner could take it over.
  An email check would not be enough, because sign-up does not verify email
  addresses. A database lock makes sure only one first account can exist.

## 2. Authorization (what can you do?)

- Every workspace request checks membership **in the database**. The role
  never comes from the client.
- **Two layers of tenant isolation:** the membership check at the door, and
  every query filtered by both the record id and the workspace id. A member
  of one workspace who sends another workspace's task id through their own
  workspace's address still gets "not found". A test tries
  this with tasks, comments, projects, members and invitations ([docs/testing.md](testing.md)).
- Four roles: Owner, Admin, Member, Viewer. Viewers cannot write. Admins cannot
  create Owners. The last Owner cannot be removed.
- Only the backend makes permission decisions. Hidden buttons in the apps are
  only for a better experience.
- Full rules: [roles and permissions](requirements/roles-and-permissions.md).

## 3. Workspace isolation

One team must never see another team's data.

- Database queries for workspace data are limited by the **workspace ID**.
  Even an update by task ID also checks the workspace.
- A non-member gets **`404 Not Found`**, not `403`. The answer does not even
  show that the workspace exists.
- E2E tests try to read and change another workspace's data by ID.
- **ML isolation:** each workspace has its own model folder. The ML service
  refuses a model that belongs to another workspace. ML features count only
  tasks in the same workspace.

## 4. Data masking

- **Invitation and reset links:** single use. Invitations last 7 days, reset
  links 1 hour. Only a hash of the token is saved. The token is after `#` in
  the link, so it never reaches server logs.
- **No account guessing:** invitation and password reset give the same answer
  for every email, so nobody can test which emails have an account.
- **Pending invitations** do not show the person's name or picture.
- **Error responses:** internal error messages never reach the client. Every
  error has a stable code, like `RATE_LIMITED`.
- **ML data:** no free text and no user IDs in the model features.
- **Jira validation data:** titles, descriptions and comments were dropped;
  people were replaced by salted hashes.

## 5. Log redaction

Logs are often sent to other tools and read by operators. So they must not
contain personal data or secrets. One central helper cleans log text:

| What | How it appears in logs |
|---|---|
| Email address | Masked, for example `a***@e***.com` |
| `Bearer` token | Replaced with `***` |
| Password, secret, token or API key in text (`password=…`) | Value replaced with `***` |
| User and password inside a URL | Replaced with `***` |
| Database error messages | Dropped; only the error type and stack lines are kept (they can contain query values) |

Email sending logs show only the masked address.

## 6. Setup and servers

- The backend does not start with a short, sample or weak `JWT_SECRET`, or
  without a Valkey (Redis) password in production.
- The ML service needs its own token for every call except `/health`.
- The API, web and ML containers run as a normal user, not as root. They and
  the HTTPS proxy also use `no-new-privileges` and drop all Linux
  capabilities. (PostgreSQL and Valkey use their official images as they are.)
- Database and Valkey are only on the private Docker network. Web and API ports
  are bound to `127.0.0.1`, so all traffic goes through the HTTPS proxy.
- Web: Content Security Policy with a new nonce on every request.
  API: Helmet security headers, HSTS in production.
- `npm audit` and `pip-audit` run in CI.

## 7. Deleting and exporting data

- **Delete your account:** the name, email and password are replaced. All
  sessions end at once. Comments and their text stay, with the name "Deleted user"
  ([decision 11](decisions.md)). The server admin can also do this with one
  command, for example when a request comes by email.
- **Delete a workspace:** everything in it is deleted
  ([decision 12](decisions.md)).
- **CSV export:** a cell that starts with `=`, `+`, `-` or `@` gets a `'` in
  front. So Excel shows it as text and does not run it as a formula.
- **Back to the page after sign-in:** the app sends you back only to a page on
  the same site. A link like `//evil.com` is refused (no open redirect).
- **Links in emails:** only `http` and `https` links can go into an email.

## Known limits

- Email addresses are not verified at sign-up.
- Someone guessing from many IPs (100 wrong passwords in an hour) can pause
  logins for one account until the hour ends. Open sessions keep working.
- While Valkey is down, sign-in, sign-up, password reset and invitations
  return `503`. Refresh and sign-out keep working.
