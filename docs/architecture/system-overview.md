# System overview

A high-level look at how the pieces of Cinebuzz fit together and how a request flows through them.

## Topology

Cinebuzz runs as a **single Ubuntu EC2 instance** with:

- **Nginx** on port 80 (reverse proxy + static file server)
- **Spring Boot JAR** on `127.0.0.1:8010`, context path `/cinebuzz`
- **Static SPA** on disk at `/var/www/cinebuzz-frontend`
- **Redis** on `127.0.0.1:6379` (OTP / reset codes)

External services it talks to:

- **AWS RDS MySQL** — primary data store
- **Cloudflare R2** — movie poster storage (S3-compatible API)
- **Gmail SMTP** — transactional email

```mermaid
flowchart LR
  subgraph EC2 [Ubuntu EC2 Instance]
    N[Nginx :80]
    API[Spring Boot :8010]
    SPA[/var/www/cinebuzz-frontend]
    R[(Redis :6379)]
    N -->|"/"| SPA
    N -->|"/cinebuzz/"| API
    API --> R
  end

  U[User Browser] --> N
  API --> DB[(MySQL — RDS)]
  API --> R2[(Cloudflare R2)]
  API --> SMTP[(Gmail SMTP)]
```

## Request lifecycle

### A page load

1. Browser hits `http://<host>/`.
2. Nginx serves `/var/www/cinebuzz-frontend/index.html` and the bundled JS/CSS.
3. JS boots React; `App.jsx` mounts.
4. The app reads `localStorage.cinebuzz_user` (set on login). If a token exists, it's attached to subsequent requests.

### A guest API call (e.g. browse movies)

1. SPA → `GET /cinebuzz/api/v1/browse/movies?city=Delhi`.
2. Nginx forwards to `127.0.0.1:8010` keeping the path.
3. `JwtFilter` runs but doesn't fail (route is public).
4. `SecurityConfig` allows the path; `BrowseController` handles it.
5. Service queries MySQL via JPA; result is wrapped in `ApiResponse` and returned.

### An authenticated booking

1. User picks seats → `POST /cinebuzz/api/v1/bookings/{showtimeId}/hold` with `Authorization: Bearer <jwt>`.
2. `JwtFilter` validates the token and sets the `SecurityContext`.
3. `SecurityConfig` requires `ROLE_USER`/`ADMIN`/`SUPER_ADMIN`.
4. `BookingService` flips matching `ShowtimeSeat` rows to `HELD` (TTL = 20s).
5. User confirms → another endpoint flips to `BOOKED` and writes a `Booking`.
6. A `BookingConfirmedEvent` fires; `BookingEmailListener` sends the confirmation email asynchronously.
7. If the user abandons checkout, `SeatHoldExpiryService` releases expired holds back to `AVAILABLE`.

### An OTP / password-reset flow

1. `POST /cinebuzz/api/v1/auth/register/send-otp` `{email}`.
2. `RegistrationOtpService` generates an 8-char code, stores it in Redis with a TTL, mails it.
3. `POST .../verify-otp` checks Redis, returns a short-lived registration-proof JWT (15m).
4. `POST .../complete` consumes the proof and creates the `User`.

(Password reset uses the same shape but a different Redis key namespace.)

## Why each component is there

| Component | Why it's needed |
|-----------|-----------------|
| **Nginx** | One port for everything (80), serves static files at native speed, proxies API on a sub-path so frontend and backend share an origin (no CORS). |
| **systemd** | Restarts the JAR if it crashes; starts it on boot. |
| **Redis** | OTP and reset codes need TTL semantics that we don't want in MySQL. Cleared on rotation/expiry automatically. |
| **R2** | Posters are large and benefit from a CDN; we don't want them in MySQL or in `/var/www/`. |
| **JWT** | Stateless backend — no session table, no sticky load balancing. |
| **MySQL** | Standard relational store; fits the tabular booking domain (cities → theatres → screens → showtimes → seats). |

## Failure modes (one-line summaries — see [Runbook](../operations/runbook.md) for fixes)

- **`cinebuzz` service down** → API returns 502 from Nginx.
- **Nginx misconfigured** → `nginx -t` fails, reload skipped, old config keeps serving.
- **MySQL unreachable** → service starts but every request fails with 500.
- **Redis down** → registration / password reset fail; rest of the app is fine.
- **R2 down or wrong keys** → poster uploads fail; existing posters still served via `R2_PUBLIC_URL`.
- **SMTP wrong** → emails fail (booking still completes; user just doesn't get the email).

## Key URLs in production

| URL | What it serves |
|-----|----------------|
| `http://<host>/` | React SPA |
| `http://<host>/cinebuzz/api/v1/...` | Application API |
| `http://<host>/cinebuzz/v3/api-docs` | OpenAPI JSON |
| `http://<host>/cinebuzz/swagger-ui/index.html` | Swagger UI |

## Design constraints we live with

- **Single host** — no high availability. Acceptable for current scale; called out in [Integrations](integrations.md).
- **`hibernate.ddl-auto: update`** — schema evolves via JPA, not migrations. Convenient now; needs Flyway/Liquibase before two services touch the same schema.
- **Local Redis** — OK for one host. Multi-host deployments need a shared Redis (e.g. ElastiCache).
