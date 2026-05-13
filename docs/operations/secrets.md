# Secrets

## What counts as a secret

- Database password (`SPRING_DATASOURCE_PASSWORD`)
- JWT signing key (`JWT_SECRET`)
- R2 access + secret keys
- SMTP password (Gmail App Password)
- SSH private key (`.pem`) for EC2 access

## Where they live

| Secret | Location | Notes |
|--------|----------|-------|
| Backend env (DB, JWT, R2, mail) | `/etc/cinebuzz.env` on EC2, mode 600 | Never in Git. |
| Backend env (local dev) | `cinebuzz-backend/.env` | Gitignored. |
| Deploy SSH key | `~/.ssh/<name>.pem` on each developer's Mac | Mode 600. |
| `cinebuzz-infra/env/deploy.env` | Each developer's machine | Gitignored. |

## What is **never** committed

- `.env`, `deploy.env`, any `.pem`, `cinebuzz-frontend.pem`, IDE sync of these.
- Real passwords inside `cinebuzz.env.example` or any Markdown.
- Old log dumps (`journalctl > log.txt`) that may include leaked tokens.

## Rotation

| Secret | When to rotate | Steps |
|--------|----------------|-------|
| `JWT_SECRET` | Only if leaked (rotates everyone out) | New value in `/etc/cinebuzz.env` → `systemctl restart cinebuzz`. |
| Database password | If leaked / annually | Change in RDS → update `SPRING_DATASOURCE_PASSWORD` → restart service. |
| R2 keys | If leaked / annually | Issue new keys in R2 → update env → restart. |
| SMTP App Password | If leaked / annually | New App Password in Gmail → update env → restart. |
| EC2 SSH key | If leaked / when team changes | Add a new public key to `~ubuntu/.ssh/authorized_keys`, remove the old one, distribute new private key to authorized devs. |

## .gitignore hygiene

Each repo should ignore at least:

```
.env
deploy.env
*.pem
*.key
```

This is already set in `cinebuzz-infra/.gitignore`. Mirror in any new repo.
