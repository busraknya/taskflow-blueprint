# Samples

This folder has some code from TaskFlow. It is **not** the core of the
product. There is a load test, three SQL data-quality checks, one API
end-to-end test and one browser test. They show how I test the product and check its data.

These files are for reading only. They do not run on their own. They need the
private TaskFlow code and database.

| File | What it shows |
|---|---|
| `loadtest/board.js` | k6 load test: 50 users sign in, open board columns and tasks, sometimes comment. Results: [docs/performance](../docs/performance/k6-results.md) |
| `sql/01_task_project_in_other_workspace.sql` | A task must stay in its project's workspace (tenant boundary the schema cannot enforce) |
| `sql/03_assignee_not_active_member.sql` | Open tasks only assigned to active members (`NOT EXISTS` anti-join). This check found a real bug: removed members stayed assigned |
| `sql/06_task_differs_from_its_history.sql` | Each task must equal the replay of its event history (CTE, `DISTINCT ON`, `FILTER` pivot, JSONB, `IS DISTINCT FROM`) |
| `tests/tenant-isolation.e2e-spec.ts` | One organisation tries another's data in three ways; after each test the target's rows are compared with a snapshot |
| `browser/main-flows.spec.ts` | Playwright: 11 main user flows in a real browser, from the first account to deleting a workspace. `mailpit.ts` reads the emails from a test inbox |

## How the SQL checks work

Each check is one `SELECT`. It returns the rows that break one rule. Zero rows
means the rule holds. TaskFlow has ten checks. `npm run db:check` runs them in
a read-only transaction. A test breaks the data once for each rule. The
matching check must find it.

## How I know the tests are real

I removed two protections from the code on purpose. The isolation test failed
both times. I also undid two bug fixes, and SQL checks 03 and 07 failed. Then
I put the code back.
