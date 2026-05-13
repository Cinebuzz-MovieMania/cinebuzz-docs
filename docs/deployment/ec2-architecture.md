# EC2 architecture

Cinebuzz currently runs on **a single Ubuntu EC2 instance** with everything except MySQL co-located.

## What's on the box

| Path / port | What |
|-------------|------|
| Port 80 | Nginx |
| Port 8010 (loopback) | Spring Boot JAR |
| `/var/www/cinebuzz-frontend` | Built React SPA |
| `/home/ubuntu/app.jar` | Backend JAR (replaced on each deploy) |
| `/etc/cinebuzz.env` | Env vars (mode 600, never in Git) |
| `/etc/systemd/system/cinebuzz.service` | systemd unit |
| `/etc/nginx/sites-enabled/cinebuzz` | Nginx site |
| `127.0.0.1:6379` | Redis (local) |

## What's external

- **AWS RDS MySQL** — not on the EC2 box.
- **Cloudflare R2** — posters.
- **Gmail SMTP** — email.

## Why one host?

- Simple, cheap, easy to reason about.
- One config file (`/etc/cinebuzz.env`) holds everything.
- No load balancer, no orchestrator, no shared cache.

## When to outgrow this

| Signal | Move to |
|--------|---------|
| You need zero-downtime deploys | Two EC2s behind an ALB; deploy script targets one at a time. |
| You need horizontal scaling | Same as above; also move Redis to ElastiCache. |
| You need disaster recovery | Multi-AZ RDS, snapshots, infrastructure-as-code (Terraform). |

## See also

- [First-time setup](first-time-setup.md) — how to put a fresh EC2 in this state.
- [Day-to-day deploys](day-to-day-deploys.md) — how to push new code.
- [Runbook](../operations/runbook.md) — what to do when it breaks.
