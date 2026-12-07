🇬🇧 English | 🇹🇷 [Türkçe](README.tr.md)

# TaskFlow Blueprint

**TaskFlow is a task and project management app for small teams that shows
which tasks may be late, before the due date.**

<!-- Screenshots: add 1–2 images or a GIF to media/ and show them here, for example:
<p align="center"><img src="media/board-light.png" width="700" alt="TaskFlow board"></p>
-->

This repository is a **blueprint**, not the product. It shows how I built
TaskFlow: the requirements, the architecture, the decisions, the ML work, the
security design and the tests.

## Why the code is not here

TaskFlow is a commercial product, so its source code is not in this
repository. I can show the code live in an interview.

## What it is

| Part | What it does | Technology |
|---|---|---|
| Web app | Board, tasks, comments, team settings | Next.js, TypeScript, Tailwind CSS |
| REST API | All business rules and permission checks | NestJS, Prisma, PostgreSQL, Redis, BullMQ |
| ML service | Trains one delay-risk model per team, predicts risk | Python, FastAPI, scikit-learn |
| Android app | Board and tasks on the phone, works offline | Kotlin, Jetpack Compose, Room, WorkManager |

Everything starts with one command (`docker compose up`) on the team's own
server.

## Architecture

```mermaid
flowchart LR
    Web[Web app<br/>Next.js] --> API[REST API<br/>NestJS]
    Android[Android app<br/>Kotlin] --> API
    API --> DB[(PostgreSQL)]
    API --> Redis[(Redis<br/>job queue)]
    Redis --> ML[ML service<br/>FastAPI]
```

Only the backend decides who can do what. Saving a task never waits for the
ML service. More: [architecture](docs/diagrams/architecture.md).

## How I work with AI agents

<!-- DRAFT: please review and rewrite in your own words. -->

I use AI coding agents (Claude Code) as a pair programmer. I stay responsible
for every decision and every line that goes into the product.

- **Requirements first.** I write the requirement and its test idea before an
  agent changes any code.
- **Check, don't trust.** An agent's summary is not proof. I accept a change
  only with evidence: a passing test and a green CI run.
- **Small tasks.** One problem per branch, so every change is easy to review.
- **Clear credit.** Commits made with an agent carry a `Co-Authored-By` line.
- **Current docs for the agent.** I added official Prisma agent skills, so the
  agent follows the current Prisma documentation.

## Design before code

I described the product as **12 workflows**, with a role and permission
model, 20 acceptance scenarios, and a gap analysis that compares the real code
with the requirements.
→ [docs/requirements](docs/requirements/) · [key decisions](docs/decisions.md)

## ML model and quality gate

- No ready-made model. Each team trains its own model on its own data.
- A risk level is shown only if the model passes a **quality gate**: it must
  beat simple baselines with a confirmed gain and be calibrated.
- Tested on **9,202 real public Jira issues**. In 5 projects the model beat
  the baselines (for example PR-AUC 0.88 vs 0.80), but **the gain was not
  statistically confirmed**, so the gate rejected every model. This proves the
  gate works. It does not prove accuracy on a real company team.

→ [docs/ml](docs/ml/)

## Data protection

Short-lived tokens and instant sign-out, role checks in the backend,
workspace isolation (strangers get `404`), masked emails and tokens in logs,
and no free text or user IDs in ML features.
→ [docs/security.md](docs/security.md)

## Performance

Local k6 load test: **20,000 tasks, 50 concurrent users, p95 under 50 ms,
0 failed requests.** Measured on one laptop; not a capacity promise.
→ [docs/performance](docs/performance/k6-results.md)

## Testing and CI

Unit, API end-to-end (real PostgreSQL and Redis), ML, Android and load tests.
Every push runs all of them in GitHub Actions, plus lint, type checks,
dependency audits and a full Docker start with health checks.
→ [docs/testing.md](docs/testing.md)

## Known limitations

- No model is shipped. A new team waits weeks or months for enough data.
  Early warnings, CSV import and a labelled demo workspace help until then.
- There is no proof yet of model accuracy on a real company team.
- Email addresses are not verified at sign-up.
- No browser end-to-end tests yet, and no Android UI tests on a real device.
- Real email delivery, HTTPS on a real domain, and a backup and restore drill
  are not tested on a live server yet.
- The load test ran on one laptop.
- Docker Compose, not Kubernetes: no automatic scaling.
- If Redis is down, new sign-ins wait (`503`) until it is back.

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
samples/            Selected code samples (not the product's core)
media/              Screenshots and demo
```

## License

All rights reserved. See [LICENSE](LICENSE).
