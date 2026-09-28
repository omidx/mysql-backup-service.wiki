# Security and troubleshooting

Read the repository [SECURITY.md](https://github.com/omidx/mysql-backup-service/blob/main/SECURITY.md) for private vulnerability reporting and the deployment trust model. Report exploits privately through GitHub's **Security → Report a vulnerability** when available.

## Protect the chain

- Keep configuration, source/restore option files, encryption identities, rclone credentials and backup volumes private; use `0600` for secret files.
- Use different source and restore accounts/hosts. Never assume `--yes` is safe: it permits destructive restore, and the source is the default target unless you enable `[restore_target]`.
- Local plaintext staging exists even with final encryption. Prefer age/GPG recipient encryption, protected storage and separate key custody.
- SHA-256 and the JSON manifest detect corruption, but neither authenticates against an attacker who can replace all files. Test remote download and restore.
- Restrict Docker socket access. Avoid FTP for sensitive data. Test Object Lock on the bucket and monitor remote manifest publication.

## Common symptoms

| Symptom | Check |
| --- | --- |
| `doctor` reports no binlog | Enable source `log_bin`, check account privileges and `binlog_format = ROW`. |
| Docker Diff cannot find `mysqlbinlog` | Supply a client-tools container with `binlog_container`. |
| Diff falls back to Full | Base binlog expired or base Full missing; review retention and gap policy. |
| Restore fails decryption | Recover the historical identity/passphrase used for that manifest. |
| Remote backup missing | Inspect rclone destination/config, permissions, staged objects and final JSON manifest. |
| Disk fills despite remote prune | `prune_with_local` and Object Lock affect remote deletion separately; check staging and free-space thresholds. |

For incident response, stop distribution of affected backups, rotate exposed credentials, preserve relevant logs and snapshots, then recover on an isolated target.
