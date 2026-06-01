# Runbook

What to do when production misbehaves. Each entry: **symptom → cause → fix**.

!!! tip "How to use this page"
    Search (top-right) is faster than scrolling. Look for the error message you're seeing.

## Quick health check

From your Mac:

```bash
curl -sI http://<EC2_HOST>/                       # frontend → 200 OK
curl -sI http://<EC2_HOST>/cinebuzz/v3/api-docs   # backend → 200 OK
```

From the server:

```bash
sudo systemctl is-active cinebuzz                  # → active
sudo systemctl is-active nginx                     # → active
sudo systemctl is-active redis-server              # → active
sudo journalctl -u cinebuzz -n 50 --no-pager
```

If all three are `active` and curl returns 200, the system is up.

---

## Backend down

### Symptom: `502 Bad Gateway` on the site

Nginx is up, but the upstream JAR isn't responding.

```bash
sudo systemctl status cinebuzz
sudo journalctl -u cinebuzz -n 200 --no-pager
```

| What you see in the log | Meaning | Fix |
|--------------------------|---------|-----|
| `Unknown database 'cinebuzz'` / `cinebuzz-db` | Wrong JDBC path or invalid RDS `--db-name` | Use database **`cinebuzzdb`** (alphanumeric). See [RDS & DBeaver](../deployment/rds-and-dbeaver.md). |
| `Communications link failure` to MySQL | Network / SG / RDS down | Check RDS status; check EC2 SG can reach RDS port. |
| `Illegal base64 character '\n'` for JWT | `JWT_SECRET` has a newline | Edit `/etc/cinebuzz.env`, put on one line, restart. |
| `Failed to create connection pool` | Wrong `SPRING_DATASOURCE_*` | Fix env, restart. |
| `Address already in use: 8010` | Old JVM didn't die | `sudo systemctl restart cinebuzz`; if still failing, find PID with `sudo lsof -i :8010` and kill. |

After any env fix:

```bash
sudo systemctl restart cinebuzz
sudo systemctl is-active cinebuzz
```

### Symptom: `cinebuzz` keeps restarting

`Restart=always` in the unit means systemd loops forever if startup fails.

```bash
sudo journalctl -u cinebuzz -n 500 --no-pager | grep -E "ERROR|Caused by"
```

Stop the loop while you debug:

```bash
sudo systemctl stop cinebuzz
```

Fix the underlying issue, then `start` again.

---

## Frontend issues

### Symptom: Old UI even after deploy

Browser cache.

1. Hard refresh: `Cmd + Shift + R` (Mac) / `Ctrl + Shift + R` (Win).
2. Confirm a new build is on the server:

   ```bash
   ssh ubuntu@<EC2_HOST> "ls -la /var/www/cinebuzz-frontend/assets"
   ```

   The `index-<hash>.js` filename should match what you just built locally.
3. If the file is identical → the build wasn't really new. Re-run `./cinebuzz-infra/scripts/deploy-frontend-ec2.sh`.

### Symptom: API calls go to `localhost:8010` from production

`VITE_API_BASE` wasn't set when building.

1. Open `cinebuzz-infra/env/deploy.env` and set `VITE_API_BASE=http://<EC2_HOST>/cinebuzz`.
2. Re-run the frontend deploy script.

### Symptom: Deep links (e.g. `/admin/movies/3`) return 404

Nginx isn't falling back to `index.html`.

Check `/etc/nginx/sites-enabled/cinebuzz` has:

```nginx
location / {
  root /var/www/cinebuzz-frontend;
  try_files $uri $uri/ /index.html;
}
```

If missing, copy from `cinebuzz-infra/nginx/cinebuzz.conf`, then:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

---

## Auth issues

### Symptom: Users get logged out unexpectedly

Their JWT was rejected. The frontend's `onUnauthorized` handler clears `localStorage.cinebuzz_user` on any `401`.

Likely causes:

| Cause | How to confirm | Fix |
|-------|----------------|-----|
| `JWT_SECRET` rotated | All users affected at once | Expected — they re-login. Avoid rotating without need. |
| Server clock drift | Only some users | `timedatectl` on the server; ensure NTP is on. The app already has `clock-skew-seconds: 120` tolerance. |
| Token actually expired (24h) | Time-of-day pattern | Expected — they re-login. |

### Symptom: Admin pages 403 even after login

Their `role` in `localStorage.cinebuzz_user` is `ROLE_USER`. Confirm in DevTools → Application → Local Storage. Promote them via the **Admin Users** page (super admin only) or directly in MySQL on the `users` table.

### Symptom: OTP / password reset emails not arriving

```bash
sudo journalctl -u cinebuzz -n 200 --no-pager | grep -i mail
```

| Cause | Fix |
|-------|-----|
| Wrong `SPRING_MAIL_PASSWORD` (Gmail App Password required) | Update `/etc/cinebuzz.env`, restart service. |
| Gmail account doesn't have 2FA on | App Passwords require 2FA. Enable on the Gmail account. |
| Email landed in spam | Tell the user to check; consider switching to a transactional provider (SES, Postmark) for production. |

### Symptom: OTP service rate-limit hits

```text
RateLimitException: Too many OTP requests
```

Expected — protective guard in `RegistrationOtpService` / `PasswordResetService`. Wait, then retry. If it's blocking a real user often, raise the limit in the service code.

---

## Redis issues

### Symptom: Registration / forgot-password fail with "code expired" immediately

Redis isn't running or the app can't connect.

```bash
sudo systemctl is-active redis-server
redis-cli ping     # → PONG
```

If `redis-cli` says `Could not connect`, restart:

```bash
sudo systemctl restart redis-server
```

Then re-test the OTP flow. The rest of the app keeps working without Redis.

---

## Database (MySQL / RDS)

### Symptom: All API calls return 500

Check connectivity from the EC2 host:

```bash
mysql -h <RDS_ENDPOINT> -u <USER> -p
```

If that hangs / errors, it's network or credentials, not the app.

| Cause | Fix |
|-------|-----|
| RDS security group doesn't allow EC2's SG on 3306 | Add inbound rule on the RDS SG. |
| Password rotated | Update `SPRING_DATASOURCE_PASSWORD` in `/etc/cinebuzz.env`, restart service. |
| RDS instance stopped | Start it from the AWS console. |

### Symptom: Slow queries

Use RDS Performance Insights. Common culprits:

- Missing index on a foreign key.
- N+1 from a JPA association loaded EAGER. Switch to LAZY + explicit fetch.

---

## Cloudflare R2

### Symptom: Movie poster upload fails

**Browser shows 413 Request Entity Too Large** — Nginx default body limit is 1 MB. Add `client_max_body_size 10M;` under `location /cinebuzz/` in `/etc/nginx/sites-available/cinebuzz` (see `cinebuzz-infra/nginx/cinebuzz.conf`), then `sudo nginx -t && sudo systemctl reload nginx`. Spring allows up to 5 MB.

```bash
sudo journalctl -u cinebuzz | grep -i "r2\|s3"
```

| Error fragment | Cause | Fix |
|----------------|-------|-----|
| `403 SignatureDoesNotMatch` | Wrong `R2_SECRET_KEY` | Re-issue keys in R2 dashboard; update env. |
| `NoSuchBucket` | Wrong `R2_BUCKET` | Fix env. |
| `UnknownHost` | Wrong `R2_ENDPOINT` | Fix env (form: `https://<account>.r2.cloudflarestorage.com`). |

### Symptom: Posters return 404 from the browser

Existing posters are served via `R2_PUBLIC_URL`, not via the API. If the public URL changed (R2 dev URL rotated), all old posters break. Fix: set up a permanent public bucket URL or custom domain.

---

## Deploy script failures

### `Permission denied (publickey)`

| Cause | Fix |
|-------|-----|
| Wrong user for AMI | Use `ubuntu` for Ubuntu, `ec2-user` for Amazon Linux. Update `DEPLOY_USER`. |
| Key has wrong perms | `chmod 600 ~/.ssh/your-key.pem` |
| Key isn't on this Mac | `find ~ -name "*.pem" 2>/dev/null` to locate. |

### Script hangs at SSH step

`sudo` is prompting for a password. Set up `NOPASSWD` for the deploy commands; see [First-time setup](../deployment/first-time-setup.md).

### `nginx: [emerg] ...` on reload

Bad Nginx config — the failed reload is **safe**, the old config keeps serving. Fix the file on the server:

```bash
sudo nano /etc/nginx/sites-enabled/cinebuzz
sudo nginx -t
sudo systemctl reload nginx
```

---

## Where logs live

| Service | Where |
|---------|-------|
| Backend (Spring Boot) | `sudo journalctl -u cinebuzz -f` |
| Nginx access | `/var/log/nginx/access.log` |
| Nginx errors | `/var/log/nginx/error.log` |
| Redis | `sudo journalctl -u redis-server -f` |
| Kernel / system | `sudo dmesg -T`, `sudo journalctl -xe` |

---

## Manual rollback (no automation yet)

If a deploy broke production and you have the **previous** artifact locally:

```bash
# Frontend
scp -i KEY previous-dist.tar.gz ubuntu@HOST:/tmp/cinebuzz-frontend-dist.tar.gz
ssh -i KEY ubuntu@HOST '
  sudo rm -rf /var/www/cinebuzz-frontend &&
  sudo mkdir -p /var/www/cinebuzz-frontend &&
  sudo tar -xzf /tmp/cinebuzz-frontend-dist.tar.gz -C /var/www/cinebuzz-frontend &&
  sudo chown -R www-data:www-data /var/www/cinebuzz-frontend &&
  sudo nginx -t && sudo systemctl reload nginx'

# Backend
scp -i KEY previous-app.jar ubuntu@HOST:/tmp/app.jar
ssh -i KEY ubuntu@HOST 'sudo mv /tmp/app.jar /home/ubuntu/app.jar && sudo systemctl restart cinebuzz'
```

If you don't have the previous artifact: rebuild from the previous commit.

```bash
git log --oneline                    # find the last good commit
git checkout <good-sha>              # detached HEAD
./cinebuzz-infra/scripts/deploy-backend-ec2.sh    # or frontend
git checkout main                    # back to where you were
```

A future improvement is captured in [Rollback](../deployment/rollback.md).

---

## Escalation

If none of the above fixes it within 15 minutes:

1. **Stop digging in production.** Restore the previous artifact (above).
2. Capture logs (`journalctl > /tmp/diag.log`).
3. Reproduce in local dev with the same data shape.

The system is small enough that "restore previous artifact" is almost always the right first move.
