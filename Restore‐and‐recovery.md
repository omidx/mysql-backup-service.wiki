# Restore and recovery

**Restore can overwrite a database.** Set `[restore_target] enabled = true` and confirm its host, account and isolated environment before `--yes`. The default disabled target falls back to the backup source.

## Prepare

1. Secure the backup payload, matching `.json` and optional `.sha256`; preserve the needed age/GPG identity or OpenSSL passphrase.
2. Inspect `mysql-backup-service list` and run `verify --database appdb`.
3. Take an independent snapshot of the target; identify the desired Full and any Diff based on the Full's base reference.
4. Run the restore on an isolated target and validate schema, critical rows, application behavior and time range.

## Latest compatible Full + Diff

```bash
sudo mysql-backup-service restore --database appdb --latest --yes
```

For an explicit chain, provide `--full PATH --diff PATH`. Do not apply a Diff to an unrelated Full. A Full with `add_drop_database = true` can drop and recreate the target database. The MySQL `mysql` system schema requires its own carefully tested procedure.

## Exact point in time

```bash
sudo mysql-backup-service restore --database appdb --latest --to-time "2026-09-20 14:37:12" --yes
```

This replays **source binary logs** from the selected Full coordinate up to the requested second using a fixed current binlog snapshot. If a required source binlog is missing, the command fails. Full/Diff backup archives do not independently archive every original binary log. Check timezone interpretation if source tools run inside Docker.

## Repeatable drills

Enable `[restore_test] enabled = true` only after reviewing Docker socket access and the selected image; run `sudo mysql-backup-service restore-test --database appdb`. It starts a disposable MySQL container and runs configured validation SQL. This does not replace a separate disaster recovery test with your application.
