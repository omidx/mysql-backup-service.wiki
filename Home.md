# MySQL Backup Service

Documentation for the Python 2.1 backup service for MySQL/MariaDB. The service creates per-database logical Full backups, binlog-derived Diff backups, optional point-in-time recovery, encrypted payloads, remote copies and retention policies. The [README](https://github.com/omidx/mysql-backup-service/blob/main/README.md) remains the source for exact defaults and examples; this Wiki is an operator guide.

## Start here

1. [Install and validate](https://github.com/omidx/mysql-backup-service/wiki/Installation) — prerequisites, file permissions and service startup.
2. [Configure](https://github.com/omidx/mysql-backup-service/wiki/Configuration) — source, schedules, encryption, remote storage and restore target.
3. [Operate](https://github.com/omidx/mysql-backup-service/wiki/Operations) — run backups, inspect status, verify and prune.
4. [Restore and recover](https://github.com/omidx/mysql-backup-service/wiki/Restore-and-recovery) — Full + Diff, PITR and isolated drills.
5. [Security and troubleshooting](https://github.com/omidx/mysql-backup-service/wiki/Security-and-troubleshooting) — boundaries, failure checks and responsible reporting.

## Recovery model

| Artifact | Purpose | Important limit |
| --- | --- | --- |
| Full SQL gzip with optional .age, .gpg or .enc suffix | Logical snapshot of one database | For transactional consistency, prefer InnoDB; account for nontransactional tables. |
| Diff `.sql.gz[...]` | One binlog replay interval from a specific Full | Requires continuous source binlogs and compatible row events. Apply only to its matching Full. |
| `.json` manifest | Metadata and completion marker | Metadata is not a signature; deep verify and restore test. |
| `.sha256` sidecar | Local corruption check, if enabled | An attacker able to replace both payload and checksum can forge it. |

Exact PITR reads surviving binary logs from the configured **source**. Full and Diff copies alone do not provide arbitrary second-level PITR after source binlogs are gone.

Repository: [omidx/mysql-backup-service](https://github.com/omidx/mysql-backup-service) · [Security policy](https://github.com/omidx/mysql-backup-service/blob/main/SECURITY.md).
