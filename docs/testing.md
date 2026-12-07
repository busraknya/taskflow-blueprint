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

For each requirement I wrote tests for **the normal case, the error case and
the security case**.

## CI steps (GitHub Actions, every push)

| Job | Steps |
|---|---|
| Backend | Install, apply database migrations, lint (0 warnings allowed), type check, unit tests, E2E tests with PostgreSQL and Redis, build, dependency audit |
| Web | Install, lint, type check, build, dependency audit |
| ML service | Install, tests (pytest), dependency audit (pip-audit) |
| Android | Unit tests, debug build, device tests for the offline queue on an emulator |
| Docker Compose | Check the config, build all images, start all services, wait for health checks, clean up |

## Test results

Run on 2026-11-29 and 2026-11-30 on a local machine, with the same settings
as CI:

| Suite | Result |
|---|---|
| Backend unit tests | 433 passed in 41 files |
| Backend E2E tests (real PostgreSQL 16 and Redis 7) | 82 passed in 12 files |
| ML service (pytest) | 36 passed in 4 files |
| Android unit tests | 20 passed in 5 files |
| Android device tests (Pixel 6 emulator, Android 14) | 4 passed (offline queue) |
| Load test (k6) | 0 failed requests, p95 under 50 ms ([details](performance/k6-results.md)) |
| Lighthouse (public pages) | Accessibility 100, performance 98–100 |

## Requirement → test (examples)

| Requirement | Test file |
|---|---|
| FR-02 Sign-out ends the session at once | `auth-session.e2e-spec.ts` |
| FR-03 Other workspaces cannot see the data | `workspace-member.guard.spec.ts`, `taskflow.e2e-spec.ts` |
| FR-04 Invitations | `invitations.service.spec.ts`, `workspace-invitations.e2e-spec.ts` |
| FR-06 No silent overwrite | `tasks.service.spec.ts`, `taskflow.e2e-spec.ts` |
| FR-07 Offline changes | `OperationDaoTest.kt` |
| FR-09 Honest predictions | `risk-inference.e2e-spec.ts`, `leakage.spec.ts`, `test_training.py` |

## Two real bug stories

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

## Not tested yet

- Browser end-to-end tests (for example with Playwright)
- Android UI tests on a real device, and real network loss with the new screens
- Real SMTP delivery on a live server
- Backup and restore drill on a real server
