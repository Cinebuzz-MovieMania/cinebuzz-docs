# RDS and DBeaver

Production MySQL runs on **AWS RDS** (not on the EC2 box). Full setup, security groups, and connection settings:

→ [cinebuzz-infra/docs/rds-and-dbeaver.md](https://github.com/Cinebuzz-MovieMania/cinebuzz-infra/blob/main/docs/rds-and-dbeaver.md)

## Quick reference

| Item | Value |
|------|--------|
| RDS endpoint | `cinebuzz-db.csfgq2ecqa5b.us-east-1.rds.amazonaws.com` |
| Database name | **`cinebuzzdb`** (no hyphen — RDS `--db-name` rule) |
| JDBC on EC2 | `jdbc:mysql://cinebuzz-db.csfgq2ecqa5b.us-east-1.rds.amazonaws.com:3306/cinebuzzdb` |
| EC2 app SG | `sg-061aa64011d2e8f26` → RDS SG port 3306 |
| DBeaver from Mac | RDS **public** + your Mac IP `/32` on RDS SG; **SSH off** |

After RDS recreate, update `/etc/cinebuzz.env` and `sudo systemctl restart cinebuzz`.
