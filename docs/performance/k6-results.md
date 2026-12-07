# Load Test Results (k6)

## The test

A k6 script simulates people working on a board. Each virtual user:

1. signs in with its own account,
2. opens a board column (first page of 50 tasks),
3. opens a task,
4. writes a comment in one of ten rounds,
5. waits one second.

## Setup (28 November 2026)

- Docker Desktop on an Apple-silicon laptop
- One backend container, PostgreSQL 16 and Redis 7 from the default Compose file
- **20,000 tasks** in one project
- **50 concurrent users** for 60 seconds, after a 30-second ramp-up

## Results

| Request | Median | p95 | p99 |
|---|---|---|---|
| Board column (50 tasks) | 21 ms | 49 ms | 62 ms |
| Task detail | 14 ms | 34 ms | 41 ms |
| Add comment | 9 ms | 35 ms | 48 ms |

- About 80 requests per second in total.
- **0 failed requests** in two runs in a row.
- One earlier run, right after a wrongly configured test, had 0.57% failed
  list requests. This did not happen again.

## Why it is fast

The board uses **keyset pagination** ("give me the tasks after this one") with
matching database indexes, not page numbers. Measured on the first page of a
5,000-task column: 4.1 ms before, 0.18 ms after (51 rows read from the index
instead of 5,000). See [decision 5](../decisions.md#5-keyset-pagination-instead-of-page-numbers).

## Limits of this test

- These numbers are for **this workload on this machine**. They are **not a
  capacity promise**.
- Per-user limits (300 reads and 120 writes per minute) cap how fast one
  account can go.
- The test was run before the switch from Redis 7 to Valkey 8.1.
