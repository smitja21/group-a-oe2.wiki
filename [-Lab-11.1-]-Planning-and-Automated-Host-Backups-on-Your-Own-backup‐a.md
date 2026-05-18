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
