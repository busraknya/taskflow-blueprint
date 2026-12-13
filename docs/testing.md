# Testing and CI

## Test strategy

| Level | What | Why this level |
|---|---|---|
| Unit | Business rules, security logic, rate limits, ML features | Fast. Finds logic errors in seconds. |
| E2E (API) | Full flows with a real PostgreSQL and Redis | Mocks cannot catch database locks, transactions or real Redis behaviour. |
| ML | Training, quality gate, prediction endpoints, reasons | A model must be rejected when it is not good enough. This needs its own tests. |
| Data leakage | Features use only data known at that time | A model that sees the future looks great in tests and fails in real life. |
| Android | Offline queue, risk display, warnings, forms, errors | The phone must not lose changes. |
| Load | 50 users, 20,000 tasks (k6) | To know the board stays fast with real amounts of data. |
| Accessibility and speed | Lighthouse on public pages | Easy to measure, easy to forget. |
| Real data | Warning rules on public Jira issues | A rule that sounds right can still be wrong. |

Each requirement has tests for **the normal case, the error case and the
security case**.

## CI steps (GitHub Actions, every push)

| Job | Steps |
|---|---|
| Backend | Install, apply database migrations, lint (0 warnings allowed), type check, unit tests, E2E tests with PostgreSQL and Redis, build, dependency audit |
| Web | Install, lint, type check, build, dependency audit |
| ML service | Install, tests (pytest), dependency audit (pip-audit) |
| Android | Unit tests, debug build, device tests for the offline queue on an emulator |
| Docker Compose | Check the config, build all images, start all services, wait for health checks, clean up |

## Test results

Run on 2026-12-13 with the same settings as CI (CI passed on the same code):

| Suite | Result |
|---|---|
| Backend unit tests | 470 passed in 44 files |
| Backend E2E tests (real PostgreSQL 16 and Valkey 8.1) | 108 passed in 15 files |
| ML service (pytest) | 36 passed in 4 files |
| Android unit tests | 21 passed in 6 files |
| Android device tests (emulator) | 5 passed (4 for the offline queue) |
| SQL data-quality checks | 10 checks, 0 violations on test data and on the live demo database (1,816 tasks) |
| Load test (k6, 2026-11-28) | 0 failed requests, p95 under 50 ms ([details](performance/k6-results.md)) |
| Lighthouse (public pages) | Accessibility 100, performance 98–100 |

## Tests that prove isolation and data rules

**Tenant isolation** ([sample](../samples/tests/tenant-isolation.e2e-spec.ts)).
Two organisations on one server. The owner of workspace B tries to reach
workspace A's data in three ways: directly under A's address (27 routes),
through B's own routes with A's task, project, comment, membership and
invitation ids, and by creating tasks in A's project or assigning A's owner.
Every attempt must answer "not found" or be refused. After each test, A's rows
are compared with a snapshot taken before: nothing may change.

**SQL data-quality checks** ([samples](../samples/sql/)). Ten checks, each
returning the rows that break one rule. A test drives the app through the API
(task life cycle, invitation, removing a member, CSV import, deleting a
project) and expects zero rows. Then it breaks the data once per rule and
expects that check to report it.

**How I know these tests are real.** I removed protections from the code on
purpose: the workspace filter on task lookup, and the workspace check on
comment deletion. The isolation test failed both times. With two bug fixes
reverted, SQL checks 03 and 07 failed. Then the code was restored.

## Requirement → test (examples)

| Requirement | Test file |
|---|---|
| FR-02 Sign-out ends the session at once | `auth-session.e2e-spec.ts` |
| FR-03 Other workspaces cannot see the data | `workspace-member.guard.spec.ts`, `taskflow.e2e-spec.ts`, `tenant-isolation.e2e-spec.ts` |
| FR-04 Invitations | `invitations.service.spec.ts`, `workspace-invitations.e2e-spec.ts` |
| FR-06 No silent overwrite | `tasks.service.spec.ts`, `taskflow.e2e-spec.ts` |
| FR-07 Offline changes | `OperationDaoTest.kt` |
| FR-09 Honest predictions | `risk-inference.e2e-spec.ts`, `leakage.spec.ts`, `test_training.py` |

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
The check "open tasks are assigned only to active members" found tasks still
assigned to people who had been removed from the workspace. The check "a
deleted project has no live tasks" found that deleting a project left its tasks
reachable by id. Both are fixed: removing a member now unassigns their open
tasks (and records it in the task history), and deleting a project deletes its
tasks. The checks now guard both rules.

## Not tested yet

- Browser end-to-end tests (for example with Playwright)
- Android UI tests on a real device, and real network loss with the new screens
- Real SMTP delivery on a live server
- Backup and restore drill on a real server
