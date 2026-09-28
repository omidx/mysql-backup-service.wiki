# Installation

## Requirements

- Linux, Python 3.8+, MySQL-compatible `mysql`, `mysqldump`, and `mysqlbinlog`; systemd for continuous scheduling.
- Source DB account permitted to dump the selected databases and inspect binary log status/events when Diff/PITR is enabled. Verify actual grants against your server version.
- Sufficient local space for a compressed plaintext staging file and final encrypted file at the same time.
- Optional: Docker for source tools or restore tests; age/GPG/OpenSSL for encryption; rclone for remote storage; AWS CLI for Object Lock.

In Docker source mode, make sure `mysqlbinlog` is installed in the chosen `binlog_container`. The included `docker/mysql-tools/Dockerfile` shows a companion tools container for minimal server images.

## Install

```bash
git clone https://github.com/omidx/mysql-backup-service.git
cd mysql-backup-service
sudo ./install.sh
sudoedit /etc/mysql-backup-service/mysql-backup.conf
sudoedit /etc/mysql-backup-service/mysql-client.cnf
sudo chmod 600 /etc/mysql-backup-service/mysql-backup.conf /etc/mysql-backup-service/mysql-client.cnf
sudo mysql-backup-service config-test
sudo mysql-backup-service doctor
sudo mysql-backup-service schedule
sudo systemctl start mysql-backup-service
sudo systemctl status mysql-backup-service
```

The installer preserves an existing configuration. Check the example file for newly added options before an upgrade. Do not start a daemon with example passwords. If using a separate restore target, create a distinct `mysql-restore-client.cnf` with mode `0600`.

## Initial acceptance

Run a Full backup for a test database, check `list`, `status` and `verify`, and restore it to an isolated server. Only then enable unattended schedules and optional remote publication. `config-test` parses the configuration without connecting; `doctor` checks live tools, storage and database access.

See [Configuration](https://github.com/omidx/mysql-backup-service/wiki/Configuration) and [Restore and recovery](https://github.com/omidx/mysql-backup-service/wiki/Restore-and-recovery).
