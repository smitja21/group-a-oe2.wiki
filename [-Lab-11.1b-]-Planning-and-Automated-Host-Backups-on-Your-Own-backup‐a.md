# Lab 11.2b — Restore Procedures

Backups are only useful if we can restore from them. This page documents how to restore every job defined in our backup scripts, organises them by host, and notes the few jobs that need special handling beyond a plain `rsync` reversal.

> **Read this before you start a restore**
> - Identify the snapshot you want. On `backup-a`, snapshots live at `/home/backup/<source-host>/<job-name>/<timestamp>/` and the latest successful snapshot is always symlinked as `current`.
> - Restores are run **on the source host**, pulling from `backup-a` over SSH using the same backup key the host already has at `/root/.ssh/id_ed25519_backup_<hostname>`. Because the key lives in `/root/.ssh/`, all restore commands must be run with `sudo`.
> - Stop the relevant service **before** overwriting live data files (especially `mysql`, `grafana`, `prometheus`). Restart it after.
> - Test restores to a temp directory (e.g. `/tmp/restore-test/`) before writing to the real destination.

---

## Restore command reference

The general pattern is the backup command with source and destination swapped. Run on the **source host** (e.g. `app-a`), pulling from `backup-a` using the host's own backup key:

```bash
# Dry run (always do this first):
sudo rsync -avz --dry-run --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_$(hostname -s)" \
    backup@backup-a:/home/backup/$(hostname -s)/<job>/current/ \
    <target-path>/

# Restore from latest snapshot:
sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_$(hostname -s)" \
    backup@backup-a:/home/backup/$(hostname -s)/<job>/current/ \
    <target-path>/

# Restore from a specific snapshot:
sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_$(hostname -s)" \
    backup@backup-a:/home/backup/$(hostname -s)/<job>/<timestamp>/ \
    <target-path>/
```

`sudo` is required because the backup key lives in `/root/.ssh/` and is not readable by normal users. The `--delete` flag is **omitted** on restores by default so you don't accidentally wipe files that exist on the target but are absent from the snapshot. Add it back deliberately only when you want a full clobber.

---

## mgmt-a

All restores below are run **on `mgmt-a`** (or pushed from `backup-a` to `mgmt-a`).

### puppet-opt — `/opt/puppetlabs/`

Puppet agent binaries, modules, and facts installed under `/opt`.

```bash
# On mgmt-a:
systemctl stop puppet

sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_mgmt-a" \
    backup@backup-a:/home/backup/mgmt-a/puppet-opt/current/ \
    /opt/puppetlabs/

systemctl start puppet
```

> Stopping the Puppet agent before overwriting its own binaries avoids file-in-use errors. After restore, run `puppet agent --test` to confirm it comes up cleanly.

---

### puppet-etc — `/etc/puppetlabs/`

Puppet `site.pp`, environment config, and agent settings.

```bash
systemctl stop puppet

sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_mgmt-a" \
    backup@backup-a:/home/backup/mgmt-a/puppet-etc/current/ \
    /etc/puppetlabs/

systemctl start puppet
puppet agent --test
```

---

### nagios-plugins — `/usr/lib/nagios/plugins/`

Custom and installed Nagios plugins.

```bash
sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_mgmt-a" \
    backup@backup-a:/home/backup/mgmt-a/nagios-plugins/current/ \
    /usr/lib/nagios/plugins/

# Restore executable bits explicitly — rsync -a preserves them, but confirm:
chmod +x /usr/lib/nagios/plugins/*
```

No service restart required unless the monitoring daemon itself is restarted.

---

### remote-logs — `/var/log/remote/`

Centralised remote log tree collected from all hosts (Lab 4.2). This is an audit trail, not a live service dependency, so no service stop is needed.

```bash
sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_mgmt-a" \
    backup@backup-a:/home/backup/mgmt-a/remote-logs/current/ \
    /var/log/remote/
```

---

## db-a

### mysql-config — `/etc/mysql/`

MariaDB tuning, replication, and custom option files.

```bash
# On db-a:
systemctl stop mariadb

sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_db-a" \
    backup@backup-a:/home/backup/db-a/mysql-config/current/ \
    /etc/mysql/

systemctl start mariadb
systemctl status mariadb
```

> After restoring config, check `journalctl -u mariadb -n 50` for any option-file parse errors before declaring success.

---

### mysql-data — `/var/lib/mysql/` `[needs-special-handling]`

> ⚠️ **Live MariaDB data files cannot be restored with a plain rsync.** The backup script intentionally excludes `/var/lib/mysql/` from the rsync job because copying a running InnoDB data directory produces an inconsistent snapshot. Restoring such a snapshot risks table corruption.

The correct restore path (to be documented in the next backup lab) uses a logical dump (`mariabackup` or `mysqldump`) for both backup and restore. Until that procedure is in place:

1. If you need to recover individual tables, consult the DBA and use `mysqldump`/`mariabackup` from the most recent logical backup.
2. If no logical backup exists yet, escalate — do not attempt to rsync `/var/lib/mysql/` onto a running or recently-stopped instance.

---

### ufw — `/etc/ufw/`

UFW firewall rules.

```bash
# On db-a — disable UFW first to avoid locking yourself out mid-restore:
ufw disable

sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_db-a" \
    backup@backup-a:/home/backup/db-a/ufw/current/ \
    /etc/ufw/

ufw enable
ufw status verbose
```

---

## backup-a (monitoring host)

Because `backup-a` is both the backup destination and a source host for its own monitoring config, restores here are a pull from `backup-a`'s own snapshot tree into the same host. You can do this locally.

### prometheus-config — `/usr/local/bin/prometheus/` and `/var/lib/prometheus/`

Prometheus scrape config, alerting rules, and recording rules.

```bash
# On backup-a:
systemctl stop prometheus

rsync -avz --numeric-ids \
    /home/backup/backup-a/prometheus-config/current/ \
    /   # restores into /usr/local/bin/prometheus/ and /var/lib/prometheus/ preserving paths

systemctl start prometheus
```

> **Note:** `/var/lib/prometheus/` holds the TSDB data. The backup captures it with rsync, but a running TSDB can be mid-write. Restored TSDB data is best-effort — Prometheus will repair its WAL on startup, but some recent samples may be lost. This is acceptable for config recovery; a separate TSDB-consistent snapshot strategy will be documented in the next lab.

---

### grafana-config — `/etc/grafana/` and `/var/lib/grafana/`

Grafana provisioning, dashboards, and datasource config.

```bash
systemctl stop grafana-server

rsync -avz --numeric-ids \
    /home/backup/backup-a/grafana-config/current/ \
    /

systemctl start grafana-server
systemctl status grafana-server
```

> `/var/lib/grafana/grafana.db` is a SQLite file. The rsync backup captures it between writes, so it may be slightly stale (up to 6 hours). Grafana will open it on start; check the UI to confirm dashboards are intact.

---

## All hosts — common jobs

These jobs run identically on every host (`mgmt-a`, `db-a`, `app-a`, `backup-a`). Substitute `<host>` with the short hostname of the machine you are restoring.

### systemd — `/etc/systemd/`

Custom unit overrides and drop-ins.

```bash
sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_<host>" \
    backup@backup-a:/home/backup/<host>/systemd/current/ \
    /etc/systemd/

systemctl daemon-reload
```

> Only reload the daemon. Do not blindly restart services — review what units changed first.

---

### ssh-config — `/etc/ssh/`

SSH host keys and `sshd` configuration.

```bash
# Disconnect risk: test with a second open session before closing your current one.
sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_<host>" \
    backup@backup-a:/home/backup/<host>/ssh-config/current/ \
    /etc/ssh/

sshd -t          # syntax check
systemctl restart ssh
```

> Restoring host keys changes the server's identity. Any client that has previously connected will see a host-key-changed warning. Update `known_hosts` on connecting machines after the restore.

---

### root-ssh — `/root/.ssh/`

Root's authorised keys and `known_hosts`.

```bash
sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_<host>" \
    backup@backup-a:/home/backup/<host>/root-ssh/current/ \
    /root/.ssh/

chmod 700 /root/.ssh
chmod 600 /root/.ssh/authorized_keys 2>/dev/null || true
```

---

### network-identity — `/etc/hosts` and `/etc/resolv.conf`

Static host mappings and DNS resolver config.

```bash
sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_<host>" \
    backup@backup-a:/home/backup/<host>/network-identity/current/etc/hosts \
    /etc/hosts

sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_<host>" \
    backup@backup-a:/home/backup/<host>/network-identity/current/etc/resolv.conf \
    /etc/resolv.conf
```

> These are single files, not directories. The trailing path component matters. Verify connectivity after: `ping -c2 mgmt-a`.

---

### cron — `/etc/crontab`, `/etc/cron.d/`, `/etc/cron.daily/`, etc.

Scheduled jobs.

```bash
sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_<host>" \
    backup@backup-a:/home/backup/<host>/cron/current/ \
    /etc/

# Confirm cron picks up the restored files:
systemctl restart cron
crontab -l
```

---

### accounts — `/etc/passwd`, `/etc/group`, `/etc/shadow`

Local accounts and service users.

```bash
# On the target host — extremely sensitive, triple-check the snapshot first.
sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_<host>" \
    backup@backup-a:/home/backup/<host>/accounts/current/etc/passwd \
    /etc/passwd

sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_<host>" \
    backup@backup-a:/home/backup/<host>/accounts/current/etc/group \
    /etc/group

sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_<host>" \
    backup@backup-a:/home/backup/<host>/accounts/current/etc/shadow \
    /etc/shadow

chmod 640 /etc/shadow
```

> ⚠️ Restoring these files overwrites the current user database. If accounts were added or passwords changed after the snapshot, those changes will be lost. Cross-check the snapshot against the live files with `diff` before committing.

---

### sudoers — `/etc/sudoers`, `/etc/sudoers.d/`

Administrative delegation config.

```bash
sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_<host>" \
    backup@backup-a:/home/backup/<host>/sudoers/current/ \
    /etc/

# Always validate after restore:
visudo -c
```

> Never skip `visudo -c`. A syntax error in `sudoers` locks out all `sudo` access.

---

## Selecting a snapshot

To list available snapshots for a job:

```bash
# On backup-a:
ls /home/backup/<host>/<job>/
```

Example output:
```
2025-04-10_00-00-01/
2025-04-10_06-00-01/
2025-04-10_12-00-01/
current -> 2025-04-10_12-00-01
```

To preview what a restore would change before running it for real, use `--dry-run`:

```bash
rsync -avz --dry-run --numeric-ids \
    backup@backup-a:/home/backup/<host>/<job>/<timestamp>/ \
    <target-path>/
```

---

## Restore drill log

### 2026/05/25 — network-identity on app-a

**Job:** `network-identity` (`/etc/hosts`, `/etc/resolv.conf`)
**Source host:** `app-a`
**Destination:** `/tmp/restore-test/network-identity/` (temp, non-destructive)
**Key used:** `/root/.ssh/id_ed25519_backup_app-a`

**Test Restore for app-a**

![Test restore for app-a](https://github.com/user-attachments/assets/5e3e547e-a20b-477e-9a3f-36bf94f56dbb)

Created temp destination and ran dry run (confirmed `hosts` and `resolv.conf` symlink would be restored):

![Create temp dir and dry run output](https://github.com/user-attachments/assets/71197683-7e85-4f52-9c1d-4c76d0e0f122)

Real restore and diff verification (files matched live — backup confirmed good):

![Restore and verified files](https://github.com/user-attachments/assets/5b0e3922-510b-46fa-b8b6-52eec85b40af)

<img width="631" height="392" alt="image" src="https://github.com/user-attachments/assets/7e74ec72-c343-4e49-b56c-1ab5926a9a0f" />

**Outcome:** ✅ Success. Both files restored intact. `diff` against live files confirmed no unexpected differences.

**Lesson learned:** `sudo` is required — the backup key at `/root/.ssh/` is not readable by normal users. All restore commands in this wiki use `sudo` accordingly.

---

## Restore drill checklist

Per the lab instructions, each team member should run a restore drill at least once per week for the rest of the semester.

- [ ] Pick a job and snapshot at random.
- [ ] Use `backup-a` as the restore target to avoid disrupting production hosts.
- [ ] Run the restore command.
- [ ] Verify at least one file was written correctly (`md5sum`, `diff`, or service smoke-test).
- [ ] Log the drill: date, job, snapshot timestamp, who performed it, outcome.