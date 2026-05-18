## Inventory

| Host       | Data path                               | Why it matters                     | Tag                        |
|------------|------------------------------------------|------------------------------------|----------------------------|
| `mgmt-a`   | `/opt/puppetlabs/`                      | Source of truth for config          | `[rsync-safe]`             |
| `mgmt-a`   | `/etc/puppetlabs/`                      | Source of truth for site.pp config  | `[rsync-safe]`             |
| `mgmt-a`   | `/var/log/remote/`                      | Audit trail (Lab 4.2)              | `[rsync-safe]`             |
| `db-a`     | `/etc/mysql/`                           | DB tuning, replication config      | `[rsync-safe]`             |
| `db-a`     | `/var/lib/mysql/`                       | MariaDB data files                 | `[needs-special-handling]` |
| `app-a`    | `/var/www/owncloud/config/`             | App config including DB credentials| `[rsync-safe]`             |
| `app-a`    | `/var/www/owncloud/data/`               | User uploads, with live writes     | `[needs-special-handling]` |
| `backup-a` | `/etc/prometheus/`, `/etc/grafana/`     | Stack configs from Lab 10.2        | `[rsync-safe]`             |

