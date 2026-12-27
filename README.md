🇬🇧 English | 🇹🇷 [Türkçe](README.tr.md)

# TaskFlow Blueprint

**TaskFlow is a task and project management app for small teams.
It shows which tasks may be late, before the due date.**

<p align="center"><img src="media/board.png" width="760" alt="TaskFlow board with delay-risk labels"></p>

- **Live demo:** https://136.116.42.190.sslip.io
  (sign in with one click as Owner, Member or Viewer; demo data, reset every night)
- **Screenshots:** [media](media/)

**2-minute tour:**

https://github.com/user-attachments/assets/1ac439fb-5bd1-436e-8c84-8f7cc34b7c02

This repository is a **blueprint**, not the product. It shows how I built
TaskFlow. You can read the requirements, the architecture and the decisions.
You can also read about the ML work, the security design and the tests.

## Why the code is not here

I plan to sell the source code of TaskFlow on a marketplace, so it is not here.
Some files that are not the core of the product are in [samples](samples/).

## What it is

| Part | What it does | Technology |
|---|---|---|
| Web app | Board, tasks, comments, team settings, CSV import and export | Next.js, TypeScript, Tailwind CSS |
| REST API | All business rules and permission checks | NestJS, Prisma, PostgreSQL, Valkey (Redis-compatible), BullMQ |
| ML service | Trains one delay-risk model per team, predicts risk | Python, FastAPI, scikit-learn |
| Android app | Board and tasks on the phone, works offline | Kotlin, Jetpack Compose, Room, WorkManager |

After the settings file (`.env`) is filled in, one command
(`docker compose up`) starts everything on the team's own server.

## Architecture

```mermaid
flowchart LR
    Web[Web app<br/>Next.js] --> Proxy[Caddy<br/>HTTPS]
    Android[Android app<br/>Kotlin] --> Proxy
    Proxy --> API[REST API<br/>NestJS]
    API --> DB[(PostgreSQL)]
    API --> Queue[(Valkey<br/>job queue)]
    Queue --> Jobs[Background jobs<br/>in the API]
    Jobs --> ML[ML service<br/>FastAPI]
```

Only the backend decides who can do what. Saving a task never waits for the
ML service. A background job computes the risk later.
More: [architecture](docs/diagrams/architecture.md).

## How I use AI coding agents

I build TaskFlow with an AI coding agent (Claude Code). This is how I work
with it:

- **I plan, the agent helps with the details.** I set the main requirements
  and the structure of the project. I do the detailed analysis together with
  the agent. The code is built and tested against these documents.
- **Notes keep the context.** Next to the requirements, there is a plan and
  status file: what we did, how we solved problems, where we are in the plan
  and what is still open. I read it at the start of each session. The agent
  reads it too.
- **I do not trust the output blindly.** I accept a change only when the tests
  pass and CI is green. For important tests, I break the code on purpose and
  check that the test fails.
- **I keep the whole project in view.** I follow its structure and process.
  So I can see what is needed and solve it with the agent.

## Requirements and gap analysis

I set the main requirements and the structure. After a first version, I did
the detailed analysis with the agent: **12 workflows**, a role and permission
model and 23 acceptance scenarios. A gap analysis compared the code of that
time with the requirements. The changes after it followed these documents.
→ [docs/requirements](docs/requirements/) · [key decisions](docs/decisions.md)

## ML model and quality gate

<p align="center"><img src="media/delay-risk-model.png" width="640" alt="A workspace's own delay-risk model: data readiness and evaluation"></p>

- There is no ready-made model. Each team trains its own model on its own data.
- The app shows a risk level only if the model passes a **quality gate**.
  The model must beat simple baselines, and the gain must be confirmed.
  The model must also be calibrated.
- I tested it on **9,202 real public Jira issues**. In 5 projects the model
  beat the baselines (for example PR-AUC 0.88 vs 0.80). But **the gain was not
  statistically confirmed, or the calibration check failed**, so the gate
  rejected every model. This does not prove accuracy for a real company team.
- The live demo has an active model. Its demo history has planted delay
  patterns. This shows that the pipeline works, not real accuracy.

→ [docs/ml](docs/ml/)

## Team and account life cycle

A product must work on the last day too. The Owner can hand over or delete a
workspace, and every member can leave. Every user can delete their account:
the name and email are removed, comments stay as "Deleted user". Tasks can be
exported as CSV and imported into another TaskFlow.
→ [roles](docs/requirements/roles-and-permissions.md) · [decisions 11 and 12](docs/decisions.md)

## Data protection

- Short-lived tokens. Sign-out works at once.
- Role checks in the backend.
- Workspace isolation: strangers get `404`.
- A one-time setup code for the first account on a new server.
- Emails and tokens are masked in logs.
- No free text and no user IDs in ML features.
→ [docs/security.md](docs/security.md)

## Data quality

Ten SQL checks look for data that breaks the product's rules.
For example: a task outside its project's workspace. Or a task that is
different from its event history. Each check returns the rows that break one
rule. The checks run in a read-only transaction (`npm run db:check`).
Two checks found real bugs, and both are fixed. → [samples/sql](samples/sql/)

## Performance

Local k6 load test: **20,000 tasks, 50 users at the same time, p95 under 50 ms,
0 failed requests.** I measured it on one laptop. It is not a capacity promise.
→ [docs/performance](docs/performance/k6-results.md)

## Testing and CI

- Tests: unit, API end-to-end (real PostgreSQL and Valkey), browser, ML,
  Android, load.
- Browser tests (Playwright) click through 11 main user flows. They read the
  invitation and password-reset emails from a test inbox.
- A tenant-isolation test and SQL data checks.
- GitHub Actions runs them on every pull request and every push to `main`,
  except the load test, which I ran by hand. It also runs lint, type checks and
  dependency audits. It starts the full Docker setup with health checks, then
  runs the browser tests on it.
→ [docs/testing.md](docs/testing.md)

## Known limitations

- No model comes with the product. A new team waits weeks or months for
  enough data. Until then, early warnings, CSV import and a demo workspace help.
- There is no proof yet of model accuracy on a real company team.
- Real email delivery (Gmail) and backup and restore were tested on local
  installs, not on a live server. No Android UI tests on a real device.
- Email addresses are not verified at sign-up. The first account needs the
  setup code. After that, only invited people can join.
- Docker Compose, not Kubernetes: no automatic scaling. The load test ran on
  one laptop.
- Not in version 1.0: changing your email, editing comments, file
  attachments, subtasks, reminder emails, more languages.

## Repository map

```
README.md           English
README.tr.md        Turkish
docs/
├── requirements/   12 workflows, roles, acceptance scenarios, gap analysis
├── diagrams/       Architecture and invitation flow
├── ml/             Model card, quality gate, Jira validation
├── performance/    k6 load test results
├── decisions.md    12 key decisions with their cost
├── security.md     Security and data protection design
└── testing.md      Test strategy, CI steps, results
samples/            Load test, SQL data checks, tenant-isolation and browser tests
media/              Screenshots and demo video
```

## License

All rights reserved. See [LICENSE](LICENSE).
