> [!NOTE]
> [#108: TICKET-A2T4: Backup and Recovery Validation and Performance Testing](https://request.op-bit.nz/Ticket/Display.html?id=108)

---

# Backup Recovery Validation Report

## Host Configuration – Network Identity (mgmt-a)

**RPO** -
**RTO** -

### 1. Scope
_mgmt-a network identity_

### 2. Preconditions

**Current time**

<img width="285" height="42" alt="image" src="https://github.com/user-attachments/assets/cbbf255b-4cf5-48c2-a8e4-ba28e6808aed" />

**Service state**

<img width="557" height="288" alt="image" src="https://github.com/user-attachments/assets/9a85045a-e0b1-485e-a888-062e1ed50a62" />

**Latest backup**

<img width="699" height="180" alt="image" src="https://github.com/user-attachments/assets/d057087d-95e3-4c2e-afb7-757c1f33ad98" />

### 3. Inject Failure

I have moved the /etc/hosts folder to /etc/hosts.broken

<img width="937" height="136" alt="image" src="https://github.com/user-attachments/assets/4022ae7f-46dd-40d1-83ab-f4f31a1c1730" />

<img width="273" height="45" alt="image" src="https://github.com/user-attachments/assets/e3fd041d-007f-4110-9814-5563f133a5ac" />

<img width="765" height="589" alt="image" src="https://github.com/user-attachments/assets/bca85d5e-7dbc-4b8f-88a2-b889cd0a4f4a" />

<img width="686" height="63" alt="image" src="https://github.com/user-attachments/assets/51730001-a65f-4e42-b751-18cca082bfe6" />

I moved it back before I could recover. I will have to restart the drill.

Attempt 2:

<img width="410" height="230" alt="image" src="https://github.com/user-attachments/assets/bd268748-7713-4fe1-ab8d-9a66b61fd5dd" />

Make test folders on mgmt

<img width="334" height="38" alt="image" src="https://github.com/user-attachments/assets/1b892a64-7f20-4077-8708-bd30ba627ae8" />

Cannot write to the folder

<img width="573" height="42" alt="image" src="https://github.com/user-attachments/assets/ac576d63-d9f6-4274-a954-fb8f26458220" />

Had to change permissions to be able to write to the folder

<img width="640" height="42" alt="image" src="https://github.com/user-attachments/assets/78acb594-9141-4545-8c4a-9d1de59d74e8" />

---

## Backup Recovery Validation Report: MariaDB (SQL)

### 1. Backup and Recovery Architecture Summary

MariaDB on `db-a` is backed up using a cron-driven Puppet-managed script (`backup-db-a.sh.erb`) that runs `mysqldump --single-transaction` to generate a consistent logical dump. The dump is stored locally at `/var/backups/mysql/all-databases.sql` and then transferred to `backup-a` using `rsync` over SSH with restricted key-based authentication. On `backup-a`, backups are stored under `/home/backup/db-a/mysql/current/` with timestamped rotation.

Recovery is performed by importing the SQL dump into a fresh MariaDB instance using:
```bash
sudo sh -c 'mysql -u root -p < /home/backup/db-a/mysql/current/all-databases.sql'
```

---

### 2. Test Methodology
* **Service Tested:** MariaDB Logical Database Engine on `db-a` (simulated target execution on `backup-a`).
* **Drill Cadence:** Ideally Three (3) independent recovery drills conducted across a window of at least 24 hours to capture an accurate mean time.
* **Operator Rotation:** Drills ideally should be done across both team members to validate complete team recovery capabilities.
* **Definition of Success:** A drill is marked successful if:
  1. The database schema completely populates and a post-flight `SELECT 1;` check succeeds.
  2. Database matches what's on db-a within the last 24 hours.

---

### 3. Drill Records

#### Drill 1 Record
* **Operator:** Joshua Smith
* **Stage 1: Scope:** MariaDB Recovery Drill 1
* **Stage 2: Pre-conditions ($T_0$):** 2026-06-02 20:00:00 | Fresh MariaDB test instance deployed. Using backup `/home/backup/db-a/mysql/current/all-databases.sql` (created 2026-06-02 06:15:01).
* **Stage 3: Inject Failure ($T_{break}$):** N/A – validation drill performed on disposable test database on backup.
* **Stage 4: Detect ($T_{detect}$):** N/A – planned recovery exercise.
* **Stage 5: Recover:**
  * **Operator Start ($T_{start}$):** 2026-06-02 20:15:25
  * **Service Restored ($T_{done}$):** 2026-06-02 20:16:28
* **Stage 6: Measure:**
  * **Measured RTO:** 1 minute 3 seconds

---

#### Drill 2 Record
* **Operator:** Joshua Smith
* **Stage 1: Scope:** MariaDB Recovery Drill 2
* **Stage 2: Pre-conditions ($T_0$):** 2026-06-03 14:40:00 | MariaDB DB OwnCloud Database Removed. Using backup `/home/backup/db-a/mysql/current/all-databases.sql` (created 2026-06-03 00:15:00).
* **Stage 3: Inject Failure ($T_{break}$):** N/A – validation drill performed on disposable test database on backup.
* **Stage 4: Detect ($T_{detect}$):** N/A – planned recovery exercise.
* **Stage 5: Recover:**
  * **Operator Start ($T_{start}$):** 2026-06-03 14:43:21
  * **Service Restored ($T_{done}$):** 2026-06-03 14:43:36
* **Stage 6: Measure:**
  * **Measured RTO:** 15 seconds

---

#### Drill 3 Record
* **Operator:** Joshua Smith
* **Stage 1: Scope:** MariaDB Recovery Drill 3
* **Stage 2: Pre-conditions ($T_0$):** 2026-06-03 17:52:00 | MariaDB DB OwnCloud Database Removed. Using backup `/home/backup/db-a/mysql/current/all-databases.sql` (created 2026-06-03 00:15:00).
* **Stage 3: Inject Failure ($T_{break}$):** N/A – validation drill performed on disposable test database on backup.
* **Stage 4: Detect ($T_{detect}$):** N/A – planned recovery exercise.
* **Stage 5: Recover:**
  * **Operator Start ($T_{start}$):** 2026-06-03 17:54:30
  * **Service Restored ($T_{done}$):** 2026-06-03 17:54:38
* **Stage 6: Measure:**
  * **Measured RTO:** 8 seconds

> **Note:** Operator rotation across both team members was intended per the drill methodology. Due to team availability constraints during this testing window, all drills were conducted by the same operator. This will be addressed in future drill cycles.

---

### 4. Expected vs. Actual Comparison

Unfortunately, we lacked planning for the SQL restore in Lab 11.1. This was due to the automatic backup being implemented after the planning stage, and the planning was not updated to reflect the addition of this backup. It was found through the drills that the more you perform them, the faster the recovery becomes. Since these drills are simulations tested against a disposable database, it is likely that a real restore would take longer, as verifying OwnCloud was functioning correctly on the restored database would also be required.

---

### 5. Evidence Appendix

#### Drill 1

##### Installing MariaDB on Backup Server

The drill for the db-a MariaDB Server was completed the on-backup server using a throwaway MariaDB Server

<img width="486" height="83" alt="image" src="https://github.com/user-attachments/assets/c132f399-c7c5-4d97-9ace-9980b17d9545" />

Installing the server

<img width="759" height="101" alt="image" src="https://github.com/user-attachments/assets/cd939396-0473-4d91-82fd-ed14c3222e74" />

Enabled and started

<img width="669" height="163" alt="image" src="https://github.com/user-attachments/assets/8fb08730-8463-44eb-97f3-7922f03d89b7" />

Logged into the server

##### Restoring sql file on server

<img width="791" height="140" alt="image" src="https://github.com/user-attachments/assets/c2d3ceeb-ed71-47eb-ac4f-55f81bf85fb0" />

##### Confirming the restore

<img width="253" height="106" alt="image" src="https://github.com/user-attachments/assets/f69328c8-3ba8-4cbf-8a31-34afa3102047" />

<img width="746" height="449" alt="image" src="https://github.com/user-attachments/assets/768f3e1e-6709-4038-9866-3e3dfd22686c" />

Verifying data to make sure tables aren't empty

#### Drill 2

<img width="912" height="478" alt="image" src="https://github.com/user-attachments/assets/db1251a9-debb-4eab-8c84-31d9dffd930c" />

Dropping the previous restore of Owncloud database on backup

```
sudo mysql
DROP DATABASE owncloud;
```

<img width="809" height="57" alt="image" src="https://github.com/user-attachments/assets/90a2d9eb-502c-4ad3-9f68-9af836492f37" />

Checking db backup creation date

<img width="821" height="103" alt="image" src="https://github.com/user-attachments/assets/f136e226-ef7e-431e-b2ed-de239a2b9278" />

Database restore

<img width="604" height="293" alt="image" src="https://github.com/user-attachments/assets/d1653c7b-15d5-4170-b85a-811d1c522b4b" />

OwnCloud database has been restored

<img width="679" height="423" alt="image" src="https://github.com/user-attachments/assets/ae132a0a-0e6a-4cb5-8fbf-28aee4e74703" />

Showing users to prove real data

#### Drill 3

<img width="779" height="667" alt="image" src="https://github.com/user-attachments/assets/985a86c3-19dd-4971-b3bc-89420626f024" />

Dropped the ownCloud database, ready for the backup to be restored. 

<img width="830" height="386" alt="image" src="https://github.com/user-attachments/assets/f4ea2a18-0fe1-418c-80e2-20362ac591b3" />

Restored was much quicker than the others. I think the more you do it, the quicker it becomes.

---

## Backup Recovery Validation Report: OwnCloud User Data (app-a)

### 1. Backup and Recovery Architecture Summary

OwnCloud user data on `app-a` is backed up using a cron-driven Puppet-managed rsync job (`owncloud`) that transfers the OwnCloud web root at `/var/www/owncloud/` to `backup-a` over SSH with restricted key-based authentication. Backups are stored under `/home/backup/app-a/owncloud/current/` with timestamped rotation.

Recovery is performed by rsyncing the backup back to a target directory using:
```bash
sudo rsync -avz --numeric-ids \
    -e "ssh -i /root/.ssh/id_ed25519_backup_app-a" \
    backup@backup-a:/home/backup/app-a/owncloud/current/ \
    /var/tmp/restore-test/
```

Post-flight success is confirmed by verifying the admin's uploaded file is present:
```bash
sudo ls /var/tmp/restore-test/data/admin/files/johnpork.jpg
```

---

### 2. Test Methodology
* **Service Tested:** OwnCloud User Data on `app-a` (restored to `/var/tmp/restore-test/` on `backup-a` to avoid disrupting live data).
* **Drill Cadence:** Three (3) independent recovery drills conducted across a window of at least 24 hours to capture an accurate mean time.
* **Operator Rotation:** Due to team availability constraints (university network firewall blocking OwnCloud access for second team member), all drills were conducted by the same operator. This will be addressed in future drill cycles.
* **Definition of Success:** A drill is marked successful if:
  1. The OwnCloud data directory is restored intact to `/var/tmp/restore-test/`.
  2. Post-flight check confirms `johnpork.jpg` is present at `/var/tmp/restore-test/data/admin/files/johnpork.jpg`, confirming admin user data was recovered.

---

### 3. Drill Records

#### Drill 1 Record
* **Operator:** Joshua Smith
* **Stage 1: Scope:** OwnCloud User Data Recovery Drill 1
* **Stage 2: Pre-conditions ($T_0$):** 2026-06-03 15:40:00 | `/var/tmp/restore-test/` confirmed empty on `backup-a`. Backup confirmed present at `/home/backup/app-a/owncloud/current/` (created 2026-06-03 00:30:01).
* **Stage 3: Inject Failure ($T_{break}$):** N/A – non-destructive restore drill to `/var/tmp/restore-test/`.
* **Stage 4: Detect ($T_{detect}$):** N/A – planned recovery exercise.
* **Stage 5: Recover:**
  * **Operator Start ($T_{start}$):** 2026-06-03 15:46:40
  * **Service Restored ($T_{done}$):** 2026-06-03 15:47:15
* **Stage 6: Measure:**
  * **Measured RTO:** 35 seconds

---

#### Drill 2 Record
* **Operator:** Joshua Smith
* **Stage 1: Scope:** OwnCloud User Data Recovery Drill 2
* **Stage 2: Pre-conditions ($T_0$):** 2026-06-03 17:27:00 | `/var/tmp/restore-test/` confirmed empty on `backup-a`. Backup confirmed present at `/home/backup/app-a/owncloud/current/` (created 2026-06-03 00:30:01).
* **Stage 3: Inject Failure ($T_{break}$):** N/A – non-destructive restore drill to `/var/tmp/restore-test/`.
* **Stage 4: Detect ($T_{detect}$):** N/A – planned recovery exercise.
* **Stage 5: Recover:**
  * **Operator Start ($T_{start}$):** 2026-06-03 17:28:19
  * **Service Restored ($T_{done}$):** 2026-06-03 17:28:59
* **Stage 6: Measure:**
  * **Measured RTO:** 40 seconds

---

#### Drill 3 Record
* **Operator:** Joshua Smith
* **Stage 1: Scope:** OwnCloud User Data Recovery Drill 3
* **Stage 2: Pre-conditions ($T_0$):** 2026-06-03 19:19:03 | `/var/tmp/restore-test/` confirmed empty on `backup-a`. Backup confirmed present at `/home/backup/app-a/owncloud/current/` (created 2026-06-03 06:30:01).
* **Stage 3: Inject Failure ($T_{break}$):** N/A – non-destructive restore drill to `/var/tmp/restore-test/`.
* **Stage 4: Detect ($T_{detect}$):** N/A – planned recovery exercise.
* **Stage 5: Recover:**
  * **Operator Start ($T_{start}$):** 2026-06-03 19:20:12
  * **Service Restored ($T_{done}$):** 2026-06-03 19:20:38
* **Stage 6: Measure:**
  * **Measured RTO:** 26 seconds

> **Note:** Operator rotation across both team members was intended per the drill methodology. Due to university network firewall restrictions preventing the second team member from accessing OwnCloud, all drills were conducted by the same operator. This will be addressed in future drill cycles.

---

### 4. Expected vs. Actual Comparison

Unfortunately, similar to the MariaDB testing, there were no plans in place beforehand, as the backups were implemented after the planning stage, and we did not retroactively go back and update the plans. The restorations were very quick; however, a real restore would likely take longer as OwnCloud would need to be taken offline, the files restored, and the service brought back online before validating it was functioning correctly. In these drills, we were only copying files to a temporary location, which requires significantly less validation than a full production restore.
---

### 5. Evidence Appendix

#### Backup Verification (Pre-Drill)

<img width="990" height="82" alt="image" src="https://github.com/user-attachments/assets/cc69d934-e1a1-4849-9ccd-ff2ecc505c55" />

Confirmed backup present at `/home/backup/app-a/owncloud/current/` on `backup-a`:

<img width="553" height="52" alt="image" src="https://github.com/user-attachments/assets/6ce1e0bb-8cf7-43a0-b716-2faf1b0bfdb0" />

Confirmed `johnpork.jpg` present in live `data/admin/files/` on `app-a` as recovery reference point:

#### Drill 1

<img width="469" height="67" alt="image" src="https://github.com/user-attachments/assets/e7d20f24-4c04-4388-89a9-910075b3a515" />

Cleared previous restore from `/var/tmp/restore-test/`

<img width="1200" height="63" alt="image" src="https://github.com/user-attachments/assets/656bc351-d2fe-46c7-90d5-56a44f39ac86" />

Started data restore

<img width="606" height="102" alt="image" src="https://github.com/user-attachments/assets/b8cd080b-6299-40c7-8d36-f5bacdaf3a60" />

Completed data restore

<img width="805" height="62" alt="image" src="https://github.com/user-attachments/assets/638f84d4-6cb3-464e-83e5-1c48bae3ef3e" />

Verified that the image was copied `sudo ls -lisa /var/tmp/restore-test/data/admin/files/johnpork.jpg`

#### Drill 2

<img width="1018" height="160" alt="image" src="https://github.com/user-attachments/assets/85adfd22-00a7-4891-8653-b09bc8bd5ea4" />

Cleared restore-test file

<img width="857" height="121" alt="image" src="https://github.com/user-attachments/assets/3d64432e-c610-447c-b83f-b271a3c857be" />

Ran the same command to restore the backup as Drill 1, verified by checking if the image exists

#### Drill 3

<img width="835" height="77" alt="image" src="https://github.com/user-attachments/assets/9bc2d435-bba1-4050-b2e7-be3fc385078b" />

Viewing the date of the backup, it's changed since Drill 2.

<img width="1005" height="142" alt="image" src="https://github.com/user-attachments/assets/09f6c4ab-872c-4e60-82cf-9995ac418556" />

Clear the temp folder, ready to run the restore. 

<img width="632" height="102" alt="image" src="https://github.com/user-attachments/assets/34296d94-5f0a-45d6-acc2-2e4177f65ab8" />

Date before the restore

<img width="587" height="101" alt="image" src="https://github.com/user-attachments/assets/6a13b661-b197-4fae-8bb3-b819b087efd0" />

Showing the time after the restore is completed

<img width="830" height="65" alt="image" src="https://github.com/user-attachments/assets/1f489946-e944-412e-9d02-ce8b58bbf91e" />

Validating it was a success

---

# Metrics Table

| Service | Target RPO | Measured RPO (Worst) | Target RTO | Measured MTTR (Average RTO) | Pass / Fail |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Host Configuration – Network Identity (mgmt-a)** | N/A | [Insert Max Observed] | N/A | [Insert Average RTO] | N/A |
| **MariaDB (SQL) – db-a** | N/A | ~17 hours *(backup age at worst drill)* | N/A | 28.67 seconds *(avg of 3 drills: 63s, 15s, 8s)* | N/A |
| **OwnCloud User Data – app-a** | N/A | ~13 hours *(backup age at worst drill)* | N/A | 33.67 seconds *(avg of 3 drills: 35s, 40s, 26s)* | N/A |

> **Note:** Formal RPO and RTO targets were not defined in the original backup plan (Lab 11.1). As a result, Pass/Fail assessments cannot be made at this stage. The measured values above serve as a baseline for setting targets in future planning cycles. Defining explicit RPO and RTO targets per service is recommended as a follow-up action.

---

# General Comments

## Risks and Weaknesses

1. There is only a single backup server, creating a single point of failure. If this server fails or data is lost, recovery would be significantly impacted. A mitigation is to introduce a secondary backup target (hot standby or replicated backup server) that periodically synchronises backup data and can be brought online quickly if the primary backup server fails.

2. Uncompressed backups with no retention policy create a risk of disk exhaustion on `backup-a` as data accumulates over time. This could cause backup jobs to fail once storage is full and increase unnecessary network transfer load. A mitigation is to implement a retention policy that automatically deletes backups older than a defined period (e.g., 20 days) and to enable compression (e.g., gzip/tar) during backup creation to reduce storage usage and transfer size.

3. Recovery procedures for MariaDB and OwnCloud were not included in the original backup planning (Lab 11.1), as both backups were implemented after the planning stage, and the plans were never updated retroactively. This means there are no documented RPO or RTO targets for these services, making it impossible to formally assess whether recovery performance is acceptable. A mitigation is to retroactively update the backup plan to include recovery procedures, expected timings, and defined RPO and RTO targets for all services, ensuring future drills have a clear baseline for comparison.


## Recommendations

1. **Implement a backup retention policy** — Add automated deletion of backups older than a defined threshold (e.g., 20 days) to prevent disk exhaustion on `backup-a`. This can be achieved with a short cron-driven script using `find ... -mtime +20 -delete`. Estimated effort: **low (1–2 hours)**.

2. **Enable backup compression** — Modify the rsync and mysqldump jobs to compress output (e.g., gzip for SQL dumps, `--compress` for rsync transfers). This reduces both storage usage and transfer time over the network. Estimated effort: **low (1–2 hours)**.

3. **Introduce a secondary backup target** — Configure a second backup destination (e.g., a replicated or offsite server) to eliminate the single point of failure that `backup-a` currently represents. Snapshots could be periodically synchronised using rsync. Estimated effort: **medium (4–8 hours)** depending on infrastructure availability.

4. **Automate post-backup integrity checks** — Add a post-job verification step that confirms the backup completed and the output is non-zero in size. For MariaDB, this could check if the SQL dump is valid; for OwnCloud, confirm key files such as `johnpork.jpg` or `owncloud.log` are present. Estimated effort: **low–medium (2–4 hours)**.

5. **Schedule regular drill cycles with both operators** — Current drills were limited to a single operator due to access constraints. Once firewall issues are resolved, schedule joint drill sessions to ensure both team members can independently execute recovery procedures. Estimated effort: **ongoing, low overhead**.

6. **Retroactively update backup planning documentation** — Go back and add recovery procedures, RPO and RTO targets, and post-flight check steps for MariaDB and OwnCloud to the Lab 11.1 planning document. This will provide a formal baseline for future drill comparisons. Estimated effort: **low (1–2 hours)**.