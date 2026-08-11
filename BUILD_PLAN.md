# DebtRadar — Build Plan

## Repo layout

Monolith for v1, not microservices — no reason to split yet.

```
DebtRadar/
├── app/                  Kotlin + Spring Boot — API, scan engine, scheduler, all one deployable
├── dashboard/            React + Vite + TS
├── docker-compose.yml    Postgres + TimescaleDB for local dev
└── README.md
```

## Architecture calls already made

- **Kotlin + Spring Boot** for the backend — most productive default, mature Postgres/Flyway/security tooling. Ktor/Quarkus were considered for faster cold-start, but that only matters once you're spinning up ephemeral scan workers, which isn't a v1 problem.
- **OpenRewrite embedded as a library** (`rewrite-java`, `rewrite-core`, `rewrite-maven`), not shelled out to via CLI/Gradle plugin — this is the one architectural bet that actually matters, since it's what gives you structured per-recipe findings to score, not just a diff.
- **Postgres + TimescaleDB** for storage — drift-over-time is a time-series problem; Timescale gives you retention/rollups without hand-rolling them.
- **Flyway** for migrations.
- **No job queue/Temporal yet** — a scheduled job inside the Spring Boot app is enough until this is running across real numbers of repos.

## Phased milestones

1. **Skeleton** — Gradle wrapper, Spring Boot app boots, Postgres/Timescale via `docker compose up`, Flyway runs an empty baseline migration, Vite/React dashboard boots and hits a `/api/health` endpoint. Proves the stack wires together.

2. **Single-repo scan MVP** — a service that checks out one hardcoded repo, runs a couple of built-in OpenRewrite recipes against it programmatically, and returns structured findings as JSON from a `/api/scan` endpoint. This is the bet-validation step — proves "library, not CLI" is viable without building anything on top of it.

3. **Scoring + persistence** — define what a "score" actually is (recipe count? severity-weighted? category-weighted?), persist scan runs to the Timescale hypertable, expose a `/api/scan/history` endpoint.

4. **Dashboard drift view** — React page charting score-over-time for a repo (ECharts or Observable Plot), reading from the history endpoint.

5. **GitHub App + PR gating** — webhook receiver for PR events, run a scoped scan on the diff, post a Check Run (pass/fail/score-delta) back to the PR. This differentiates it from a one-shot tool.

6. **Multi-repo** — repo registration/onboarding flow, scheduled full scans across the portfolio, dashboard repo list view.
