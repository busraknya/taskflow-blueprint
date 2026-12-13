# Samples

Selected code from TaskFlow that is **not** the core of the product: a load
test, three SQL data-quality checks and one end-to-end test. They show how I
test the product and check its data.

These files are shown for reading only. They do not run on their own: they
need the private TaskFlow code and database.

| File | What it shows |
|---|---|
| `loadtest/board.js` | k6 load test: 50 users sign in, open board columns and tasks, sometimes comment. Results: [docs/performance](../docs/performance/k6-results.md) |
| `sql/01_task_project_in_other_workspace.sql` | A task must stay in its project's workspace (tenant boundary the schema cannot enforce) |
| `sql/03_assignee_not_active_member.sql` | Open tasks only assigned to active members (`NOT EXISTS` anti-join). This check found a real bug: removed members stayed assigned |
| `sql/06_task_differs_from_its_history.sql` | Each task must equal the replay of its event history (CTE, `DISTINCT ON`, `FILTER` pivot, JSONB, `IS DISTINCT FROM`) |
| `tests/tenant-isolation.e2e-spec.ts` | One organisation tries another's data in three ways; after each test the target's rows are compared with a snapshot |

## How the SQL checks work

Each check is one `SELECT` that returns the rows breaking one rule, so zero
rows means the rule holds. TaskFlow ships ten of them and runs them with
`npm run db:check` inside a read-only transaction. A test breaks the data once
per rule and expects that check to report it.

## How I know the tests are real

I removed protections from the code on purpose (the workspace filter on task
lookup, the workspace check on comment deletion) and the isolation test
failed. With two bug fixes reverted, the SQL checks 03 and 07 failed. Then the
code was restored.
