# Day-to-day deploys

How a code change on your laptop becomes live on production.

!!! info "Prerequisites"
    - EC2 has been set up once — see [First-time setup](first-time-setup.md).
    - You have `cinebuzz-infra/env/deploy.env` filled in with `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_KEY`, and `VITE_API_BASE`.
    - SSH works: `ssh -i ~/.ssh/your-key.pem ubuntu@<EC2_HOST> "echo connected"`.

## TL;DR

```bash
# (optional) push source to GitHub
git add . && git commit -m "..." && git push origin main

# deploy
cd /path/to/CINEBUZZ
./cinebuzz-infra/scripts/deploy-frontend-ec2.sh   # if frontend changed
./cinebuzz-infra/scripts/deploy-backend-ec2.sh    # if backend changed

# verify
curl -sI http://<EC2_HOST>/                       # frontend
curl -sI http://<EC2_HOST>/cinebuzz/v3/api-docs   # backend
```

Then **hard refresh** the browser (`Cmd + Shift + R`).

## What "deploy" means here

There is **no CI/CD** wired up right now. Pushing to GitHub is just for source control — it does **not** update production. Deploys are run **from your Mac** using two shell scripts in `cinebuzz-infra/scripts/`.

## Frontend deploy — what happens step by step

```mermaid
sequenceDiagram
  autonumber
  participant Mac as Your Mac
  participant FE as Frontend repo
  participant EC2 as EC2
  participant N as Nginx

  Mac->>FE: npm ci
  Mac->>FE: VITE_API_BASE=... npm run build
  FE-->>Mac: dist/
  Mac->>Mac: tar -czf frontend-dist.tar.gz -C dist .
  Mac->>EC2: scp tarball → /tmp/
  Mac->>EC2: ssh: rm -rf /var/www/cinebuzz-frontend
  Mac->>EC2: ssh: tar -xzf into /var/www/cinebuzz-frontend
  Mac->>EC2: ssh: chown -R www-data:www-data
  Mac->>N: nginx -t && systemctl reload nginx
  N-->>Mac: serving new SPA
```

### Run it

**Mac (SSH must work):**

```bash
./cinebuzz-infra/scripts/deploy-frontend-ec2.sh
```

**EC2 Instance Connect (when office blocks SSH on port 22):**

```bash
cd ~/cinebuzz-frontend
git pull origin main
export VITE_API_BASE=http://54.173.215.201/cinebuzz
npm ci && npm run build
sudo rm -rf /var/www/cinebuzz-frontend/*
sudo cp -r dist/* /var/www/cinebuzz-frontend/
sudo chown -R www-data:www-data /var/www/cinebuzz-frontend
```

Full steps: [cinebuzz-infra frontend-redeploy.md](https://github.com/Cinebuzz-MovieMania/cinebuzz-infra/blob/main/docs/frontend-redeploy.md).

End of script prints `Done.` and reminds you to hard-refresh.

### Why hard refresh?

Vite output filenames look like `index-Dhn1XuAL.js`. New builds get new hashes, so cached JS/CSS expire automatically. **But `index.html` is referenced by name** — your browser's cached copy still points to the old hashes until you force a refresh.

## Backend deploy — what happens step by step

```mermaid
sequenceDiagram
  autonumber
  participant Mac as Your Mac
  participant BE as Backend repo
  participant EC2 as EC2
  participant SD as systemd

  Mac->>BE: ./mvnw -DskipTests clean package
  BE-->>Mac: target/cinebuzz-0.0.1-SNAPSHOT.jar
  Mac->>Mac: cp jar → cinebuzz-release.jar (stable filename)
  Mac->>EC2: scp jar → /tmp/cinebuzz-release.jar
  Mac->>EC2: ssh: mv → /home/ubuntu/app.jar
  Mac->>SD: systemctl restart cinebuzz
  SD-->>Mac: active (running)
```

### Run it

```bash
./cinebuzz-infra/scripts/deploy-backend-ec2.sh
```

### What's `cinebuzz.service` doing?

The unit (in `cinebuzz-infra/systemd/cinebuzz.service`) runs:

```text
ExecStart=/usr/bin/java -jar /home/ubuntu/app.jar
EnvironmentFile=/etc/cinebuzz.env
Restart=always
```

So restart = stop the JVM, start a new one with the new `app.jar`, with environment from `/etc/cinebuzz.env`.

## Decision: which script to run

| You changed | Run |
|-------------|-----|
| React components, CSS, routing | `deploy-frontend-ec2.sh` |
| Java code, controllers, services, entities | `deploy-backend-ec2.sh` |
| Both | Both — order doesn't matter |
| Nginx config (`cinebuzz-infra/nginx/cinebuzz.conf`) | `./cinebuzz-infra/scripts/sync-nginx-ec2.sh` (or manual copy + `nginx -t` + reload on EC2 via Instance Connect if SSH times out). |
| systemd unit, env file, server packages | Manual on server. See [First-time setup](first-time-setup.md). |

## Verifying after a deploy

### Backend

```bash
# Quick HTTP check
curl -sI http://<EC2_HOST>/cinebuzz/v3/api-docs
# Expect: HTTP/1.1 200 OK
```

### Frontend

Open `http://<EC2_HOST>/` and **hard refresh**.

### On the server (from SSH)

```bash
sudo systemctl is-active cinebuzz       # active
sudo journalctl -u cinebuzz -n 50       # last 50 log lines
ls -la /var/www/cinebuzz-frontend       # see the new asset hashes
```

## When something goes wrong

See the [Runbook](../operations/runbook.md). The most common gotchas:

- **`Permission denied (publickey)`** → wrong `DEPLOY_USER` (e.g. `ec2-user` for Amazon Linux instead of `ubuntu`).
- **SSH step hangs** → `sudo` is asking for a password on the server. Add the `NOPASSWD` rule (see [First-time setup](first-time-setup.md)).
- **SSH / scp timeout from office** → use EC2 Instance Connect to apply nginx/env changes, or deploy from a network that allows port 22. See [RDS & DBeaver](rds-and-dbeaver.md) for DB access without SSH.
- **Frontend deploys but old UI shows** → browser cache. Hard refresh.
- **Backend service won't start** → check `journalctl -u cinebuzz -n 200` for the cause.

## Why this is "good enough" for now

- **One artifact, one host** — the simplest possible deploy.
- **You own the deploy machine (your Mac)** — no shared CI environment, no secrets in third-party services.
- **Two scripts, ~120 lines total** — easy to understand and modify.

## Where to go when this isn't enough

- **Multiple developers deploying** → bring back GitHub Actions; secrets in repo settings, deploy on push.
- **Multiple EC2 instances / blue-green** → introduce a load balancer + per-instance deploy scripts, or move to containers.
- **Zero-touch rollback** → see the upgrade plan in [Rollback](rollback.md).
