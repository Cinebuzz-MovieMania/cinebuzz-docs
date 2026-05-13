# Logs and monitoring

## Where logs live (on EC2)

| Service | Command |
|---------|---------|
| Backend (Spring Boot via systemd) | `sudo journalctl -u cinebuzz -f` |
| Backend last 200 lines | `sudo journalctl -u cinebuzz -n 200 --no-pager` |
| Nginx access | `tail -f /var/log/nginx/access.log` |
| Nginx errors | `tail -f /var/log/nginx/error.log` |
| Redis | `sudo journalctl -u redis-server -f` |
| Kernel / system | `sudo journalctl -xe`, `sudo dmesg -T` |

## Useful filters

```bash
# Errors only from the backend
sudo journalctl -u cinebuzz | grep -E "ERROR|Caused by"

# Recent OTP / mail activity
sudo journalctl -u cinebuzz | grep -iE "otp|mail"

# 5xx responses from Nginx
grep -E ' 5[0-9]{2} ' /var/log/nginx/access.log | tail -50
```

## Monitoring

Nothing automated yet. Realistic next steps:

- **CloudWatch agent** on the EC2 host to ship `journalctl` and Nginx logs.
- **CloudWatch alarms** on:
    - EC2 instance CPU + status checks
    - RDS connections + free storage
- **Uptime check** (Better Uptime, Healthchecks.io, etc.) hitting `http://<host>/cinebuzz/v3/api-docs` once a minute.

Until that's in place: spot-check via the [Runbook](runbook.md) commands.
