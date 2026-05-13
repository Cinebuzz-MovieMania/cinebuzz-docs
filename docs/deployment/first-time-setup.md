# First-time setup

The full one-time bootstrap (install Nginx, systemd, env file, NOPASSWD sudo, smoke test) lives next to the templates it uses, in the **infra repo**:

→ [cinebuzz-infra/docs/ec2-setup.md](https://github.com/Cinebuzz-MovieMania/cinebuzz-infra/blob/main/docs/ec2-setup.md)

When you're ready to consolidate, copy that page here and update the link.

## Summary of what it does

1. Provisions an Ubuntu EC2 with the right security group (22, 80, 443).
2. Installs Java 21, Nginx, Redis.
3. Writes `/etc/cinebuzz.env` from the template, chmod 600.
4. Installs the systemd unit (`cinebuzz.service`) and enables it.
5. Installs the Nginx site (`/cinebuzz/` → 8010, `/` → static SPA).
6. Creates `/var/www/cinebuzz-frontend`.
7. Adds a `NOPASSWD` sudoers rule so deploy scripts don't hang on a password prompt.
8. Smoke-tests `curl` against the public IP.
