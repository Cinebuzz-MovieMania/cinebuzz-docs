# Backups

## What needs backing up

| Asset | Owner | Backup method |
|-------|-------|---------------|
| **MySQL data** (RDS) | AWS | Automated daily snapshots (RDS) — enable if not on. |
| **Cloudflare R2 posters** | Cloudflare | Versioning + occasional `aws s3 sync` to a second bucket. |
| **`/etc/cinebuzz.env`** | You | Keep a private offline copy; never in Git. |
| **`/etc/nginx/sites-enabled/cinebuzz`, `cinebuzz.service`** | You | Already in `cinebuzz-infra` repo. |

## What does NOT need backing up

- The EC2 host itself — it can be rebuilt from `cinebuzz-infra/docs/ec2-setup.md`.
- The deployed JAR — it's reproducible from `git` + `mvnw package`.
- The deployed `dist/` — it's reproducible from `git` + `npm run build`.

## Recovery exercise (do once a quarter)

1. Spin up a throwaway EC2 from scratch using [First-time setup](../deployment/first-time-setup.md).
2. Restore the latest RDS snapshot to a new instance.
3. Point `/etc/cinebuzz.env` at the restored RDS.
4. Deploy the latest `cinebuzz-backend` and `cinebuzz-frontend`.
5. Confirm a smoke-test booking works.
6. Tear down the throwaway resources.

If this exercise breaks, your real recovery would too.
