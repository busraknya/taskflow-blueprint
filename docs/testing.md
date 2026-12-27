# Testing and CI

## Test strategy

| Level | What | Why this level |
|---|---|---|
| Unit | Business rules, security logic, rate limits, ML features | Fast. Finds logic errors in seconds. |
| E2E (API) | Full flows with a real PostgreSQL and Valkey (Redis-compatible) | Mocks cannot catch database locks, transactions or real queue behaviour. |
| Browser | Main user flows in a real browser (Playwright), with emails | Only a real browser shows that the pages, cookies and email links work together. |
| ML | Training, quality gate, prediction endpoints, reasons | A model must be rejected when it is not good enough. This needs its own tests. |
| Data leakage | Features use only data known at that time | A model that sees the future looks great in tests and fails in real life. |
| Android | Offline queue, risk display, warnings, forms, errors | The phone must not lose changes. |
| Load | 50 users, 20,000 tasks (k6) | To know the board stays fast with real amounts of data. |
| Accessibility and speed | Lighthouse on public pages | Easy to measure, easy to forget. |
| Real data | Warning rules on public Jira issues | A rule that sounds right can still be wrong. |

For each requirement I aim to test **the normal case, the error case and the
security case**. Not every requirement has all three yet.

## CI steps (GitHub Actions, every pull request and push to `main`)

| Job | Steps |
|---|---|
| Backend | Install, apply database migrations, lint (0 warnings allowed), type check, unit tests, E2E tests with PostgreSQL and Valkey, build, dependency audit |
| Web | Install, lint, type check, build, dependency audit |
| ML service | Install, tests (pytest), dependency audit (pip-audit) |
| Android | Unit tests, debug build, device tests for the offline queue on an emulator |
| Docker Compose | Check the config, build all images, start all services, wait for health checks, run the browser tests, clean up |

## Test results

CI passed on 2026-12-25. The backend tests were run again on 2026-12-27:

| Suite | Result |
|---|---|
| Backend unit tests | 495 passed in 47 files |
| Backend E2E tests (real PostgreSQL 16 and Valkey 8.1) | 115 passed in 17 files |
| Browser tests (Playwright, Chromium) | 11 passed in CI. Also 11 of 11 in Firefox and in WebKit (Safari's engine), run once by hand on a local install |
| ML service (pytest) | 36 passed in 4 files |
| Android unit tests | 21 passed in 6 files (one is the Android Studio sample test) |
| Android device tests (emulator) | 5 passed (4 for the offline queue, one is the sample test) |
| SQL data-quality checks | 10 checks, 0 violations on test data and on the live demo database (1,816 tasks) |
| Load test (k6, 2026-11-28) | 0 failed requests, p95 under 50 ms ([details](performance/k6-results.md)) |
| Lighthouse (public pages) | Accessibility 100, performance 98–100 |

## Tests that prove isolation and data rules

**Tenant isolation** ([sample](../samples/tests/tenant-isolation.e2e-spec.ts)).
There are two organisations on one server. The owner of workspace B tries to
reach workspace A's data in three ways:

1. Directly, under A's address (31 routes).
2. Through B's own address, with the ids of A's tasks, projects, comments,
   members and invitations.
3. By linking: a task in A's project, or a task for A's owner.

Every attempt must answer "not found" or be refused. Before the test, I save
a copy (snapshot) of A's rows. After each test, A's rows must be the same.

**SQL data-quality checks** ([samples](../samples/sql/)). There are ten
checks. Each check returns the rows that break one rule. A test uses the app
through the API: it changes tasks, invites and removes a member, imports a CSV
file and deletes a project. After that, all checks must return zero rows.
Then the test breaks the data once for each rule. The matching check must
find it.

**Browser tests** (Playwright). They start from an empty server and click
through 11 main user flows in a real browser:

- the first account with the setup code, then a workspace, a project and a task
- an invitation: open the link from the email, sign up, join the workspace
- a Viewer who can only read
- a password reset from its email, and sign-out
- CSV export, hand over and leave, delete an account, delete a workspace
- the "page not found" page

Emails go to a test inbox (Mailpit), and the test reads the links from there.

**Account and workspace life cycle** (`workspace-lifecycle.e2e-spec.ts`).
It tests handing over, leaving, deleting a workspace and deleting an account.
For example: an Admin cannot delete the workspace, and a wrong name is
refused. After a delete, the rows are really gone, and the same Owner's other
workspace is not touched. After each action, the ten SQL checks must still
return zero rows.

**How I know these tests are real.** I removed two protections from the code
on purpose. First, the workspace filter when the app reads a task. Second, the
workspace check when a comment is deleted. The isolation test failed both
times. I also undid two bug fixes, and SQL checks 03 and 07 failed. Then I put
the code back.

## Requirement → test (examples)

| Requirement | Test file |
|---|---|
| FR-02 Sign-out ends the session at once | `auth-session.e2e-spec.ts` |
| FR-03 Other workspaces cannot see the data | `workspace-member.guard.spec.ts`, `taskflow.e2e-spec.ts`, `tenant-isolation.e2e-spec.ts` |
| FR-04 Invitations | `invitations.service.spec.ts`, `workspace-invitations.e2e-spec.ts` |
| FR-06 No silent overwrite | `tasks.service.spec.ts`, `taskflow.e2e-spec.ts` |
| FR-07 Offline changes | `OperationDaoTest.kt` |
| FR-09 Honest predictions | `risk-inference.e2e-spec.ts`, `leakage.spec.ts`, `test_training.py` |
| FR-11 Hand over, leave, delete a workspace | `workspace-lifecycle.e2e-spec.ts`, browser `main-flows.spec.ts` |
| FR-12 Delete your account | `workspace-lifecycle.e2e-spec.ts`, browser `main-flows.spec.ts` |
| FR-13 Export tasks as CSV | `task-export.spec.ts`, `tenant-isolation.e2e-spec.ts` |

## Real bug stories

**1. A test that failed 3 times in 10.**
A session test passed alone, but failed in about 3 of 10 full parallel runs
with "socket hang up". The cause: the test library opened and closed a
temporary server for every request, and under load some connections dropped.
The fix: one real listening server for the whole test file. After the fix:
0 failures in 10 parallel runs. I did not hide it with retries.

**2. A test that found a missing decision.**
An E2E test expected `403` when a stranger opened another team's workspace.
The backend returned `404`. The product rule was missing. We chose `404`,
recorded the decision and updated the test. The test found a gap in the
requirements, not only in the code.

**3. SQL checks that found two bugs.**
- Bug 1: some open tasks were still assigned to people who had left the
  workspace. The check "open tasks are assigned only to active members" found it.
- Bug 2: after a project was deleted, its tasks could still be opened by id.
  The check "a deleted project has no live tasks" found it.

Both are fixed. When a member is removed, their open tasks are unassigned.
This change is also saved in the task history. When a project is deleted, its
tasks are deleted too. The checks now guard both rules.

**4. A nightly reset that left the live demo empty.**
The reset first deleted all data and then wrote the new data in a separate
step. One night the second step failed and the demo stayed empty. Now both
happen in one database transaction, so a failed reset changes nothing. A new
test makes the reset fail on purpose and checks that the old data is still
there. It fails on the old code.

## Not tested yet

- Android UI tests on a real device, and real network loss with the new screens
- Real SMTP delivery on a live server (tested locally with Gmail)
- Backup and restore on a real server (tested between two local installs)
- Test coverage was not measured as a percentage
