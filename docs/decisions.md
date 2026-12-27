# Key Decisions

> **What is this document?** The most important choices in the project. For
> each one: the problem, the options, what I chose, why, and what it costs.
> Every choice has a cost. Knowing the cost is part of the decision.

## 1. No ready-made ML model. Each team trains its own.

- **Problem:** The first version had a model trained on six hand-written
  examples. The screen showed "85%" for High risk, but this was a fixed number,
  not a real probability. Users could believe it.
- **Options:** Keep the synthetic model · Train one model for all customers ·
  Each team trains its own model on its own server.
- **Choice:** Each team trains its own model. A model becomes active only if it
  passes an evaluation check: it must beat simple baselines with a confirmed
  margin, and its probabilities must be calibrated.
- **Why:** A wrong prediction is worse than no prediction. Task data also
  does not go to an outside ML service.
- **Cost:** A new team sees no prediction for weeks or months. To fix this I
  added early warnings (decision 2), CSV import of old tasks, and a clearly
  labelled demo workspace.

## 2. Early warning rules, checked on real data

- **Problem:** Without a model, a new team gets nothing from the risk feature.
- **Options:** Wait for the model · Add simple rules with thresholds I pick
  by feeling · Add rules, then test them on real data.
- **Choice:** Rules tested on 9,202 real public Jira issues ([results](ml/jira-validation.md)). I kept a rule
  only if flagged tasks were late more often than others. Two rules showed no
  link to delays, so I removed them. One threshold moved from 5 to 10 days.
- **Why:** A rule that "sounds right" can still be wrong. Data showed that
  "assignee has 10+ open tasks" had no link to delays.
- **Cost:** Open-source issues are not the same as a company team's tasks. The
  rules are always labelled "not a prediction".

## 3. Risk is computed in the background

- **Problem:** At first, saving a task called the ML service and waited. If ML
  was slow or down, saving a task was slow or failed.
- **Options:** Call ML inside the request · Call ML in a background queue.
- **Choice:** A background queue (BullMQ on Valkey), plus a nightly run for all
  open tasks.
- **Why:** Saving a task is the main action. It must never depend on an
  optional feature.
- **Cost:** The risk level appears a few seconds after the save, not at once.

## 4. Version check instead of "last save wins"

- **Problem:** Two people, or a phone that was offline, can change the same
  task at the same time.
- **Options:** Last save wins (silent data loss) · Lock the task while
  someone edits it · Version number with compare-and-swap.
- **Choice:** Each task has a version. An update says "I edited version 4".
  If the task is already version 5, the server returns `409` and saves nothing.
- **Why:** No silent data loss and no locks that stay open. It also works for
  Android: an offline change that comes late is marked as a conflict.
- **Cost:** The user sometimes has to reload and make the change again.

## 5. Keyset pagination instead of page numbers

- **Problem:** A board column with thousands of tasks was read and sorted in
  full on every request.
- **Options:** Offset pagination (`page=3`) · Keyset pagination (a cursor:
  "give me tasks after this one") with a matching index.
- **Choice:** Keyset pagination with composite indexes.
- **Why:** Measured on the first page of a 5,000-task column: 4.1 ms before,
  0.18 ms after (51 rows read from the index instead of 5,000). With offset,
  deep pages get slower; with a cursor, every page costs about the same.
- **Cost:** No "jump to page 7". The UI uses "Load more", which fits a board.

## 6. Short access token, rotating refresh token, instant sign-out

- **Problem:** A normal JWT stays valid until it expires, even after sign-out.
- **Options:** One long-lived JWT · Short JWT + refresh token · Server sessions
  only.
- **Choice:** A 15-minute JWT that carries a session id, and a random refresh
  token stored only as a hash and changed on every use. If an old refresh token
  is used again, the whole session is ended (except within 10 seconds, when two
  tabs may refresh at the same time).
- **Why:** Sign-out and password change take effect at once. A stolen refresh
  token is detected the next time either side uses it.
- **Cost:** One small database check on every request. I accepted this because
  security here matters more than a few milliseconds.

## 7. Login limits count only wrong passwords

- **Problem:** A simple rule like "lock the account after 20 tries" lets anyone
  lock out a real user just by typing wrong passwords for their email.
- **Options:** Lock per account · Limit per IP · Count only failed attempts per
  IP + account, plus a high limit per account.
- **Choice:** The last one. A successful login clears the counter for that
  place. Only many failures from many places (100 in an hour) pause an account.
- **Why:** It stops guessing without giving attackers an easy way to block users.
- **Cost:** The rules are harder to explain than a simple lockout.

## 8. If Valkey (Redis) is down: block sign-in, allow sign-out

- **Problem:** Rate limits live in Valkey. What happens when Valkey is down?
- **Options:** Let everything through · Block everything · Decide per action.
- **Choice:** Sign-in, sign-up, password reset and invitations return `503`
  (they must stay rate limited). Token refresh and sign-out keep working.
- **Why:** Allowing sign-in without limits would open the door to password
  guessing. Blocking sign-out would stop users from ending a session they
  don't trust. That would be worse.
- **Cost:** New sign-ins wait until Valkey is back.

## 9. Strangers get "not found", not "forbidden"

- **Problem:** If a non-member gets `403 Forbidden`, they learn that the
  workspace exists.
- **Choice:** `404 Not Found` for anyone who is not a member.
- **Why:** The response says nothing about other teams.
- **Cost:** Debugging is a little harder, because a wrong ID and a missing
  permission look the same. Server logs still show the real reason.

## 10. Self-hosted with Docker Compose, not Kubernetes

- **Problem:** Buyers are small teams, often with one server and no DevOps
  person.
- **Options:** Kubernetes · Docker Compose · Manual install.
- **Choice:** Docker Compose with a built-in Caddy proxy for HTTPS. Ports are
  bound to `127.0.0.1`, so the proxy cannot be skipped.
- **Why:** One command to start. Caddy gets certificates by itself. Each
  service can still be moved to Kubernetes later, since they are separate
  containers.
- **Cost:** No automatic scaling. For a team of 5 to 50 people, this is fine.

## 11. Deleting an account: remove the person, keep the comments

- **Problem:** A user must be able to delete their account (the "right to be
  forgotten" in GDPR). But every comment needs an author in the database.
- **Options:** Delete the user and all their comments · Do not allow it ·
  Remove the personal data and keep the row.
- **Choice:** Remove the personal data. The name becomes "Deleted user", the
  email becomes a fake address, and the password stops working. All sessions
  end at once. The user leaves every workspace, and their open tasks become
  unassigned.
- **Why:** The account's name and email are gone. The team's history and
  comments stay correct.
- **Cost:** A user who is the only Owner of a workspace cannot delete the
  account. They must hand over or delete the workspace first. The text of old
  comments stays, so a name written inside a comment is not removed.

## 12. Deleting a workspace: really delete, after typing its name

- **Problem:** Projects and tasks are "soft deleted" (hidden, but kept). Should
  a whole workspace work the same way?
- **Options:** Soft delete · Real delete.
- **Choice:** Real delete, only by the Owner. The Owner types the workspace
  name to confirm. The data is deleted in the right order (tasks, then
  projects, then the workspace), in one database transaction.
- **Why:** An Owner who deletes a workspace expects the data to be gone.
  Typing the name stops a delete by mistake.
- **Cost:** It cannot be undone. Only a backup can bring the data back.
