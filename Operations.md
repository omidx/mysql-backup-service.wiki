# Operations

## Daily commands

```bash
sudo mysql-backup-service doctor
sudo mysql-backup-service schedule
sudo mysql-backup-service status --json
sudo mysql-backup-service list
sudo mysql-backup-service backup --type full --database appdb
sudo mysql-backup-service backup --type diff --database appdb
sudo mysql-backup-service verify --database appdb
sudo mysql-backup-service prune --database appdb --dry-run
sudo journalctl -u mysql-backup-service -n 100 --no-pager
```

`verify` checks checksums and processes the decrypted gzip stream; `--quick` skips the deep stream check. A successful verify is useful but does not prove SQL can be restored. `prune` without `--dry-run` deletes local artifacts according to the configured age/GFS policy; remote deletion occurs only with `prune_with_local = true` and can be refused by Object Lock.

## Monitor

Track the latest successful Full and Diff per selected database, last error, free disk space, remote manifest publication, file permissions and restore-test state. Alerts can be sent through the configured webhook; keep its URL private. A Full completed this morning does not prove the next Diff will be valid after binlog expiration.

## Maintenance

- Use a test database and separate restore server before changing client tools, MySQL major versions or retention.
- Inspect `doctor` after a server restart: missing `mysqlbinlog` in Docker images, disabled `log_bin` or non-ROW format prevent the intended Diff chain.
- Before changing encryption keys, preserve the old key for every retained artifact. A manifest describes which encryption provider was used.
- Download a remote bundle periodically and verify it locally; remote size checks alone cannot prove content identity.

See [Restore and recovery](https://github.com/omidx/mysql-backup-service/wiki/Restore-and-recovery) and [Security and troubleshooting](https://github.com/omidx/mysql-backup-service/wiki/Security-and-troubleshooting).
