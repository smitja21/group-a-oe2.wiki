# Task 2: Fill in a recovery-targets table

## Inventory

Recovery targets

| Host       | Data path                               | Why it matters                     | Tag                        |
|------------|------------------------------------------|------------------------------------|----------------------------|
| `mgmt-a`   | `/opt/puppetlabs/`                      | Source of truth for config          | `[rsync-safe]`             |
| `mgmt-a`   | `/etc/puppetlabs/`                      | Source of truth for site.pp config  | `[rsync-safe]`             |
| `mgmt-a`   | `/usr/lib/nagios/plugins`               | Nagios Plugins                      | `[rsync-safe]`             |
| `mgmt-a`   | `/var/log/remote/`                      | Audit trail (Lab 4.2)              | `[rsync-safe]`             |
| `db-a`     | `/etc/mysql/`                           | DB tuning, replication config      | `[rsync-safe]`             |
| `db-a`     | `/var/lib/mysql/`                       | MariaDB data files                 | `[needs-special-handling]` |
| `db-a`     | `/etc/ufw/`                             | UFW rules                          | `[rsync-safe]`             |
| `backup-a` | `/usr/local/bin/prometheus/`, `/var/lib/prometheus` | Prometheus data files  | `[rsync-safe]`             |
| `backup-a` | `/etc/grafana/`, `/var/lib/grafana/`    | Grafana config and database        | `[rsync-safe]`             |
| `all`      | `/etc/systemd/`                         | Custom unit overrides/startup config | `[rsync-safe]` |
| `all`      | `/etc/ssh/`                             | Host SSH keys and daemon config   | `[rsync-safe]` |
| `all`      | `/root/.ssh/`                           | Administrative access keys        | `[rsync-safe]` |
| `all`      | `/etc/hosts`, `/etc/resolv.conf`        | Network identity/DNS              | `[rsync-safe]` |
| `all`      | `/etc/crontab`, `/etc/cron.*`           | Scheduled jobs                    | `[rsync-safe]` |
| `all`      | `/etc/passwd`, `/etc/group`, `/etc/shadow` | Local accounts/service users   | `[rsync-safe]` |
| `all`      | `/etc/sudoers`, `/etc/sudoers.d/`       | Administrative delegation         | `[rsync-safe]` |

## Part 3: Set Up backup-a and SSH Keys

### Task 3: Add a dedicated user on backup-a

1. Creating a dedicated, unprivileged user on backup-a
   - The backup in /home/backup is the user's home directory which then the subdirectories are made within that. 

<img width="" height="" alt="image" src="https://github.com/user-attachments/assets/8ca3ea13-9e1e-443f-8f00-53411ebc47cd" />
<img width="" height="" alt="image" src="https://github.com/user-attachments/assets/67a141b8-c97c-4cff-b01e-cc4067277a99" />


2. Creating a subdirectory for each source host.

<img width="353" height="135" alt="image" src="https://github.com/user-attachments/assets/3121e0a3-2b28-4f04-a9c0-5f1f335509c4" />

## Task 4: Generate a separate ed25519 key on each source host

