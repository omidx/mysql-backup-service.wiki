# Configuration

The installed file is `/etc/mysql-backup-service/mysql-backup.conf`. Start from [mysql-backup.conf.example](https://github.com/omidx/mysql-backup-service/blob/main/mysql-backup.conf.example); keep the file and parent directory private.

## Source and scope

```ini
[mysql]
mode = native
defaults_extra_file = /etc/mysql-backup-service/mysql-client.cnf
include_databases = *
exclude_databases = information_schema,performance_schema,sys,mysql
```

Set `mode = docker`, `container`, `binlog_container`, `container_host` and `container_port` if the tools execute inside containers. Prefer a MySQL option file to inline passwords. The default `mysql` system-schema exclusion is intentional; restoring system tables is version sensitive.

## Schedule and retention

```ini
[schedule]
full = 0 2 * * *
diff = 0 * * * *

[retention]
full_days = 30
diff_days = 14
minimum_full_backups = 2
gfs_daily = 7
gfs_weekly = 4
gfs_monthly = 12
```

Use `[database:name]` for per-database schedules, retention and table selection. Excluding or schema-only dumping tables requires `diff_schedule = off` for that database. Diff requires source binlogging, a base Full, and normally `binlog_format = ROW`. Review the `gap_policy` behavior for expired binlogs.

## Encryption and remote storage

```ini
[encryption]
enabled = true
provider = age
age_recipient = age1REPLACE_WITH_PUBLIC_RECIPIENT
age_identity_file = /etc/mysql-backup-service/age.key

[remote]
enabled = true
backend = rclone
destination = minio:backups/server01
rclone_config = /root/.config/rclone/rclone.conf
```

The private identity and rclone credentials must stay out of Git and off the backup volume. The service stages compressed plaintext locally before encrypting final payloads. Remote uploads publish their manifest last; configure and test Object Lock separately if needed. `prune_with_local = false` leaves remote retention independent.

## Restore target and checks

```ini
[restore_target]
enabled = true
mode = native
host = 127.0.0.1
defaults_extra_file = /etc/mysql-backup-service/mysql-restore-client.cnf
```

When this section is disabled, `restore --yes` uses the source connection. Verify host, port and credentials before any restore. After editing run `config-test`, `doctor` and `schedule`.
