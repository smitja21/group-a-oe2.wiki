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

<img width="" height="" alt="image" src="https://github.com/user-attachments/assets/6342cd3c-b905-4b78-814e-6558db941627" /> \
Generating a key on mgmt-a and then copying it over to backup-a.

<img width="801" height="67" alt="image (1)" src="https://github.com/user-attachments/assets/d672f025-15bd-4dfc-a7a0-63edb1415729" /> \
The key was copied to the wrong folder because it was copied with the group-a user.

<img width="" height="" alt="image" src="https://github.com/user-attachments/assets/8f67ce35-ce27-44e3-ba37-40e3ef1914f8" /> \
Setting a temporary password on the backup user to copy keys into the right home folder and then return the user to passwordless.

<img width="991" height="280" alt="image (2)" src="https://github.com/user-attachments/assets/6d04fc9f-3ca3-4103-bf1e-ceff9984a7f7" /> \
Copying it to backup-a.

<img width="767" height="63" alt="image" src="https://github.com/user-attachments/assets/e7904ef1-3d86-4388-a23c-113955fd377b" /> \
The authorized keys are in the correct home directory now.



With the temporary password in place, SSH keys can now be generated for each directory.

<img width="" height="400" alt="image" src="https://github.com/user-attachments/assets/fd2e5241-464d-458d-9e1e-b9a109da43ad" /> \
db-a

<img width="" height="400" alt="image" src="https://github.com/user-attachments/assets/2417ea7d-f199-46e0-90e6-7b0536233d96" /> \
app-a

<img width="773" height="96" alt="image" src="https://github.com/user-attachments/assets/dcaac297-85ed-497a-bcdc-3a2df4106b50" /> \
All three keys added.

<img width="777" height="139" alt="image" src="https://github.com/user-attachments/assets/d245f560-29b7-4a26-bc94-f075502e9da6" /> \
Removing the password from the user.

<img width="777" height="224" alt="image" src="https://github.com/user-attachments/assets/db7266f1-c5e0-4170-9bd2-9e54173df531" /> \
backup of keys before locking them down.

### Task 5: Lock each key to rsync-only in authorized_keys

<img width="800" height="" alt="image" src="https://github.com/user-attachments/assets/bd8e308d-e05e-4110-bea3-1f7bc0aeea55" />

