# Integrations

External services Cinebuzz talks to.

| Service | Used for | Required env vars |
|---------|----------|-------------------|
| **AWS RDS MySQL** | Primary data store | `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` |
| **Redis** (local on EC2 today) | OTP + password reset codes (TTL'd) | `REDIS_HOST`, `REDIS_PORT` |
| **Cloudflare R2** | Movie poster storage (S3-compatible) | `R2_ENDPOINT`, `R2_ACCESS_KEY`, `R2_SECRET_KEY`, `R2_BUCKET`, `R2_PUBLIC_URL` |
| **Gmail SMTP** | OTP, reset, booking emails | `SPRING_MAIL_USERNAME`, `SPRING_MAIL_PASSWORD`, `CINEBUZZ_MAIL_FROM` |

## Notes

- **Redis is local for now.** When you run multiple backend instances, move it to **AWS ElastiCache** (or any shared Redis) and update `REDIS_HOST/PORT`.
- **R2 public URL** must stay stable — old posters are served by URL, not via the API.
- **Gmail SMTP** is fine for low volume. Beyond that, switch to a transactional provider (SES, Postmark) so you don't get throttled.

## Where these are configured

| Environment | File |
|-------------|------|
| Local dev | `cinebuzz-backend/.env` (gitignored) |
| Production (EC2) | `/etc/cinebuzz.env` (server, mode 600) |

The example file lives in `cinebuzz-infra/env/cinebuzz.env.example`.
