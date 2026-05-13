# Rollback

There is no automated rollback yet. Two manual paths work today, listed in order of preference.

## 1. You still have the previous artifact locally

**Frontend:**

```bash
scp -i KEY previous-dist.tar.gz ubuntu@HOST:/tmp/cinebuzz-frontend-dist.tar.gz
ssh -i KEY ubuntu@HOST '
  sudo rm -rf /var/www/cinebuzz-frontend &&
  sudo mkdir -p /var/www/cinebuzz-frontend &&
  sudo tar -xzf /tmp/cinebuzz-frontend-dist.tar.gz -C /var/www/cinebuzz-frontend &&
  sudo chown -R www-data:www-data /var/www/cinebuzz-frontend &&
  sudo nginx -t && sudo systemctl reload nginx'
```

**Backend:**

```bash
scp -i KEY previous-app.jar ubuntu@HOST:/tmp/app.jar
ssh -i KEY ubuntu@HOST '
  sudo mv /tmp/app.jar /home/ubuntu/app.jar &&
  sudo systemctl restart cinebuzz'
```

## 2. You don't have the artifact — rebuild from the previous commit

```bash
git log --oneline                      # find the last good commit SHA
git checkout <good-sha>                # detached HEAD
./cinebuzz-infra/scripts/deploy-frontend-ec2.sh   # or backend
git checkout main                      # back to your working branch
```

## Planned improvement

Modify the deploy scripts to keep one previous artifact on the server before overwriting:

- Frontend: copy current `/var/www/cinebuzz-frontend` to `/var/www/cinebuzz-frontend.previous` before swap.
- Backend: copy current `/home/ubuntu/app.jar` to `/home/ubuntu/app.jar.previous` before replace.

Then add a `rollback.sh` that swaps `.previous` back into place and reloads / restarts the relevant service. Until that exists, follow the manual paths above.
