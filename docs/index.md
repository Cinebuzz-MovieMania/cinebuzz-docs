# Cinebuzz Documentation

Welcome to the central docs for **Cinebuzz** — a movie ticket booking system.

This site explains **how the system is built and operated**. Repo-specific details (local setup, components, code conventions) live in each repo's own `docs/` folder.

## Start here

- New to the project? → [Overview](overview.md)
- Looking at the architecture? → [Architecture / System overview](architecture/system-overview.md)
- Need to deploy a change? → [Deployment / Day-to-day deploys](deployment/day-to-day-deploys.md)
- Production is broken? → [Operations / Runbook](operations/runbook.md)

## Repositories

| Repo | Purpose | Repo docs |
|------|---------|-----------|
| [cinebuzz-backend](https://github.com/Cinebuzz-MovieMania/cinebuzz-backend) | Spring Boot REST API | [`/docs`](https://github.com/Cinebuzz-MovieMania/cinebuzz-backend/tree/main/docs) |
| [cinebuzz-frontend](https://github.com/Cinebuzz-MovieMania/cinebuzz-frontend) | React + Vite SPA | [`/docs`](https://github.com/Cinebuzz-MovieMania/cinebuzz-frontend/tree/main/docs) |
| [cinebuzz-infra](https://github.com/Cinebuzz-MovieMania/cinebuzz-infra) | Nginx + systemd + deploy scripts | [`/docs`](https://github.com/Cinebuzz-MovieMania/cinebuzz-infra/tree/main/docs) |

## How docs are organized

If a question only makes sense inside one repo (e.g. *"how do I run the backend?"*), the answer lives in that repo's `docs/`.

If a question spans the whole system (architecture, deployment, ops), the answer lives **here**.

See [Contributing](contributing.md) for the full rule.
