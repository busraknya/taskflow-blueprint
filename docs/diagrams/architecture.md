# Architecture

## The parts

```mermaid
flowchart LR
    Web[Web app<br/>Next.js] --> Proxy[Caddy<br/>HTTPS]
    Android[Android app<br/>Kotlin] --> Proxy
    Proxy --> API[REST API<br/>NestJS]
    API --> DB[(PostgreSQL)]
    API --> Redis[(Valkey)]
    Redis --> Worker[Background jobs<br/>BullMQ, in the API process]
    Worker --> ML[ML service<br/>FastAPI]
    Worker --> Mail[SMTP<br/>optional]
```

| Part | Job | Technology |
|---|---|---|
| Web app | Screens in the browser | Next.js, TypeScript, Tailwind CSS |
| Android app | Screens on the phone, offline queue | Kotlin, Jetpack Compose, Room, WorkManager |
| REST API | All business rules and permission checks | NestJS, Prisma |
| Database | All lasting data | PostgreSQL 16 |
| Redis | Background job queue and rate-limit counters | Valkey 8.1 (Redis-compatible), BullMQ |
| ML service | Trains one model per team and predicts risk | Python, FastAPI, scikit-learn |
| Proxy | HTTPS certificates, one domain for web and API | Caddy |

## Main rules

- **Only the backend decides who can do what.** The web app, the Android app
  and the ML service never make permission decisions.
- **The ML service is optional for saving work.** If it is down, tasks still
  work.
- **One command starts everything:** `docker compose up`. A one-time migration
  container updates the database before the backend starts.
- **The backend is split by business area** (tasks, workspaces, auth …), not
  by technical layer. A change to "invitations" happens in one folder.
