🇬🇧 English | 🇹🇷 [Türkçe](README.tr.md)

# TaskFlow Blueprint

**TaskFlow is a task and project management app for small teams that shows
which tasks may be late, before the due date.**

<p align="center"><img src="media/board.png" width="760" alt="TaskFlow board with delay-risk labels"></p>

**Live demo:** https://136.116.42.190.sslip.io (one-click sign-in as Owner,
Member or Viewer; generated demo data, reset every night) ·
**Video:** [90-second tour](media/demo-video.mp4) · More screenshots: [media](media/)

This repository is a **blueprint**, not the product. It shows how I built
TaskFlow: the requirements, the architecture, the decisions, the ML work, the
security design and the tests.

## Why the code is not here

TaskFlow is a commercial product, so its source code is not in this
repository. A few files that are not the core of the product are in
[samples](samples/). I can show the rest of the code live in an interview.

## What it is

| Part | What it does | Technology |
|---|---|---|
| Web app | Board, tasks, comments, team settings | Next.js, TypeScript, Tailwind CSS |
| REST API | All business rules and permission checks | NestJS, Prisma, PostgreSQL, Valkey (Redis-compatible), BullMQ |
| ML service | Trains one delay-risk model per team, predicts risk | Python, FastAPI, scikit-learn |
| Android app | Board and tasks on the phone, works offline | Kotlin, Jetpack Compose, Room, WorkManager |

Everything starts with one command (`docker compose up`) on the team's own
server.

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
ML service: risk is computed by a background job. More:
[architecture](docs/diagrams/architecture.md).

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

## Design before code

I set the main requirements and the structure first. The detailed analysis was
done with the agent: **12 workflows**, a role and permission model,
20 acceptance scenarios, and a gap analysis that compares the real code with
the requirements.
→ [docs/requirements](docs/requirements/) · [key decisions](docs/decisions.md)

## ML model and quality gate

<p align="center"><img src="media/delay-risk-model.png" width="640" alt="A workspace's own delay-risk model: data readiness and evaluation"></p>

- No ready-made model. Each team trains its own model on its own data.
- A risk level is shown only if the model passes a **quality gate**: it must
  beat simple baselines with a confirmed gain and be calibrated.
- Tested on **9,202 real public Jira issues**. In 5 projects the model beat
  the baselines (for example PR-AUC 0.88 vs 0.80), but **the gain was not
  statistically confirmed**, so the gate rejected every model. This proves the
  gate works. It does not prove accuracy on a real company team.
- The live demo has an active model because its generated history contains
  planted delay patterns. That shows the pipeline working, not real accuracy.

→ [docs/ml](docs/ml/)

## Data protection

Short-lived tokens and instant sign-out, role checks in the backend,
workspace isolation (strangers get `404`), a one-time setup code for the
first account on a new server, masked emails and tokens in logs, and no free
text or user IDs in ML features.
→ [docs/security.md](docs/security.md)

## Data quality

Ten SQL checks look for data that breaks the product's rules, for example a
task outside its project's workspace, or a task whose current state differs
from its event history. Each check returns the rows that break one rule, and
they run in a read-only transaction (`npm run db:check`). Two checks found
real bugs, which are fixed. → [samples/sql](samples/sql/)

## Performance

Local k6 load test: **20,000 tasks, 50 concurrent users, p95 under 50 ms,
0 failed requests.** Measured on one laptop; not a capacity promise.
→ [docs/performance](docs/performance/k6-results.md)

## Testing and CI

Unit, API end-to-end (real PostgreSQL and Valkey), ML, Android and load tests,
a tenant-isolation suite and SQL data checks. Every push runs them in GitHub
Actions, plus lint, type checks, dependency audits and a full Docker start with
health checks.
→ [docs/testing.md](docs/testing.md)

## Known limitations

- No model is shipped. A new team waits weeks or months for enough data.
  Early warnings, CSV import and a labelled demo workspace help until then.
- There is no proof yet of model accuracy on a real company team.
- Email addresses are not verified at sign-up. (The first account on a new
  server needs the setup code; everyone after that needs an invitation.)
- No browser end-to-end tests yet, and no Android UI tests on a real device.
- Real email delivery and a backup-restore drill are not tested on a live
  server yet (restore was tested between two local installs). The live demo
  runs on a small free server (1 GB RAM).
- The load test ran on one laptop.
- Docker Compose, not Kubernetes: no automatic scaling.
- If Valkey is down, new sign-ins wait (`503`) until it is back.

## Repository map

```
README.md           English
README.tr.md        Turkish
docs/
├── requirements/   12 workflows, roles, acceptance scenarios, gap analysis
├── diagrams/       Architecture and invitation flow
├── ml/             Model card, quality gate, Jira validation
├── performance/    k6 load test results
├── decisions.md    10 key decisions with their cost
├── security.md     Security and data protection design
└── testing.md      Test strategy, CI steps, results
samples/            Load test, SQL data checks, tenant-isolation test
media/              Screenshots and demo video
```

## License

All rights reserved. See [LICENSE](LICENSE).
