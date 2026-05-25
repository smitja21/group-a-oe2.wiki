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
| `app-a`    | `/var/www/owncloud`                     | OwnCloud data files                | `[rsync-safe]`             |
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

The key can only run a single specific command.

`from=` restricts which IP can use the key. \
`command=` forces every connection that uses that key to run `rsync -server -daemon` \
If the client tries to issue any other command, then it is ignored.

<img width="800" height="" alt="image (1)" src="https://github.com/user-attachments/assets/111e8b06-55fa-4022-96ce-b66fff49273b" />

### Task 6: Confirm the plumbing works 🚽

A test file will be sent to its own subdirectory `/home/backup/` on backup-a from each node. \
Use the dedicated key with `rsync -avz -e "ssh -i /root/.ssh/id_ed25519_backup..."`

<img width="800" height="" alt="image" src="https://github.com/user-attachments/assets/6b3620dd-9b1e-4a1c-9608-d1dd983e548f" /> \
The error here appears to be the **z flag**.

<img width="800" height="" alt="image" src="https://github.com/user-attachments/assets/6c6654fc-108a-49fd-b4a0-58c8cea98e3f" />

<img width="386" height="82" alt="image" src="https://github.com/user-attachments/assets/61f9c2dc-0817-4350-ba24-912b91a5d6e6" /> \
backup.txt shows... But in the wrong directory.

<img width="800" height="auto" alt="image (2)" src="https://github.com/user-attachments/assets/faadaabe-ac39-485c-afe6-53b711448c8a" /> \
When first fixing the restriction by removing the -z flag, accidentally in our configuration when locking the key to rsync only, an extra period was added. The command was interpreted as an extra directory back—like it was reading it as `../`.

<img width="" height="" alt="image" src="https://github.com/user-attachments/assets/6acb30db-eeb7-4c1e-8236-8cb8558c3f7a" /> \
Removing the extra periods resolve the issue and backup.txt is created in the right folder. Test the sudo rsync command again.

**Test on db-a** \
<img width="" height="" alt="image" src="https://github.com/user-attachments/assets/52c644d8-4edf-4ebe-b936-e11118e20cb4" /> \
<img width="" height="" alt="image" src="https://github.com/user-attachments/assets/5c4f4730-0cdc-4b8f-b183-ede27630807c" />


**Test on app-a** \
<img width="" height="" alt="image" src="https://github.com/user-attachments/assets/f080b1f1-5544-4bdd-a612-a3f3b0638228" /> \
<img width="" height="" alt="image" src="https://github.com/user-attachments/assets/98695221-0165-4197-aefe-fb9bb68ff364" />

***

### Part 3: Verification
1. `getend passwd backup` on backup-a
<img width="495" height="58" alt="image" src="https://github.com/user-attachments/assets/01e3c413-5578-461a-90a2-d683a2c7a7a2" />

2. Each source host has a private key at /root/.ssh/id_ed25519_backup (see task 4)

5. Trying `ssh -i ... backuo@backup-a echo hi` from a source node does __not__ print "hi" since the key refuses anything other than rsync.
<img width="756" height="38" alt="image" src="https://github.com/user-attachments/assets/294f9e91-6b10-44eb-a918-bfe359898ee0" />

### Part 3: Evidence
1. Document one redacted line from /home/backup/ .ssh/authorized_keys showing `from=` and `command=`
<img width="1727" height="94" alt="image (2)" src="https://github.com/user-attachments/assets/5a20b52b-8e39-4219-895c-9589a5661408" />

2. Document the last four lines of a successful rsync smoke-test from one source node.
```
sent 64 bytes  received 12 bytes  50.67 bytes/sec
total size is 5  speedup is 0.07
```

3. In one sentence: what does the `command=` clause prevent if an attacker steals the key file?
   -  It prevents them from issuing any command remotely to the backup server.

## Part 4: Write the Backup Scripts

### Task 7: Write rsync-to-backup.sh

1. `/usr/local/lib/backup/rsync-to-backup.sh` call it as: `rsync-to-backup.sh JOB_NAME SOURCE_PATH [MORE_SOURCE_PATHS ...]`

<img width="1293" height="756" alt="image" src="https://github.com/user-attachments/assets/e5caa10c-4435-4c3d-ae5d-e9aee715cee2" />



