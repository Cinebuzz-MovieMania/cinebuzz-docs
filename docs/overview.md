# Overview

## What is Cinebuzz?

A web app for **discovering movies, picking seats, and booking tickets**. Think a smaller, focused take on BookMyShow.

## Who uses it?

| Role | What they do |
|------|--------------|
| **Guest** | Browses cities, theatres, movies, showtimes, and seat maps without signing in. |
| **User** | Registers (email + OTP), logs in, holds seats, completes bookings, receives confirmation email, views booking history. |
| **Admin** | Manages cities, theatres, screens, movies, persons (cast/crew), and showtimes. |
| **Super Admin** | Everything an admin can do, plus promote/demote admins via the user directory. |

## What makes it up

```mermaid
flowchart LR
  U[User Browser] --> N[Nginx :80]
  N -- "/" --> SPA[Static SPA<br>/var/www/cinebuzz-frontend]
  N -- "/cinebuzz/" --> API[Spring Boot :8010]
  API --> DB[(MySQL — RDS)]
  API --> R[(Redis — local)]
  API --> R2[(Cloudflare R2)]
  API --> SMTP[(Gmail SMTP)]
```

| Piece | Tech | Purpose |
|-------|------|---------|
| Frontend SPA | React 19, Vite 8, React Router | UI for guests, users, admins. |
| Backend API | Spring Boot 3.4, Java 21 | Business logic, persistence, auth. |
| Database | MySQL 8 (AWS RDS) | Persistent state. |
| Redis | Redis 6+ (local on EC2) | OTP and password reset codes (TTL'd). |
| Object storage | Cloudflare R2 | Movie posters. |
| Mail | Gmail SMTP | OTP, reset, booking confirmation emails. |
| Reverse proxy | Nginx | Routes `/` to SPA and `/cinebuzz/` to API. |
| Process manager | systemd | Keeps the JAR running, restarts on failure. |
| Host | One Ubuntu EC2 | Single instance for now. |

## Where it runs

- **Production**: One AWS EC2 instance, Nginx + JAR + static files + Redis on the same box.
- **Local dev**: Backend on `:8010`, frontend Vite dev server on `:5173`, MySQL + Redis local.
- **CI**: Currently **none** — deploys are run from a developer Mac via the scripts in `cinebuzz-infra`.

## Key design choices

- **Stateless backend** with JWT — easy to scale horizontally later, no session stickiness needed.
- **Redis for OTP/reset codes** — TTL'd entries; nothing sensitive persists in MySQL.
- **R2 (S3-compatible)** for media — keeps DB small and serves images via CDN.
- **One EC2 host for now** — the system is designed to run that way; multi-instance scaling is a later concern (see [Integrations](architecture/integrations.md)).

## Where to go next

- [System overview](architecture/system-overview.md) — diagram + how a request flows.
- [Auth and roles](architecture/auth-and-roles.md) — JWT, OTP, and the three roles.
- [Day-to-day deploys](deployment/day-to-day-deploys.md) — what happens when you push a code change.
- [Runbook](operations/runbook.md) — what to do when something breaks.
