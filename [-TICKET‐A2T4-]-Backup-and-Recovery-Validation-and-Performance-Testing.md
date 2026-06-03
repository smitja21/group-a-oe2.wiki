> [!NOTE]
> [#108: TICKET-A2T4: Backup and Recovery Validation and Performance Testing](https://request.op-bit.nz/Ticket/Display.html?id=108)

---

The host configuration tree I have decided to test the recovery procedure on is network-identity as it is a very integral part of the entire server hosting.

## DRILL #1

### 1. Scope
Network identity on mgmt-a (/etc/hosts)

### 2. Pre-conditions (T0)
<img width="269" height="40" alt="image" src="https://github.com/user-attachments/assets/01dafc20-d19d-4f3b-a987-0c8b7f6e54e7" /> \
<img width="613" height="289" alt="image" src="https://github.com/user-attachments/assets/a8cdaef8-c7d0-499b-95f2-5e779ddf83f5" />

<img width="1088" height="43" alt="image" src="https://github.com/user-attachments/assets/44eea6b1-63b4-4002-8d42-8ff5ba82c6f6" /> \
<img width="471" height="101" alt="image" src="https://github.com/user-attachments/assets/4650175c-c111-4ca7-a64c-b6ec3139e824" />

### 3. Inject Failure (T_break)
<img width="971" height="57" alt="image" src="https://github.com/user-attachments/assets/324d668d-0fcb-418b-b883-0b8e0a6dd119" /> \
<img width="266" height="46" alt="image" src="https://github.com/user-attachments/assets/3e8cc698-c9e1-48af-9612-1d32e745aa8b" />

### 4. Detect (T_detect)
<img width="1329" height="72" alt="image" src="https://github.com/user-attachments/assets/6f7e264c-69b1-424d-a82d-7fc6d2dee629" />

verify down \
<img width="342" height="23" alt="image" src="https://github.com/user-attachments/assets/f04444b5-a9b7-44c6-ab81-9417b286a4e5" />

### 5. Recovery (T_start / T_done)
<img width="747" height="20" alt="image" src="https://github.com/user-attachments/assets/253e6dc7-b418-4732-b8ef-dd8280a975b0" /> \
<img width="469" height="18" alt="image" src="https://github.com/user-attachments/assets/55471798-282d-463a-bd08-154e77f779f8" /> \
<img width="404" height="16" alt="image" src="https://github.com/user-attachments/assets/ca9ec244-6070-46e8-bf4a-af580a3ef8fd" />

verify recovery \
<img width="669" height="113" alt="image" src="https://github.com/user-attachments/assets/2cfcea36-5091-450e-8ae0-c1abbff876e3" /> \
T_done \
<img width="267" height="44" alt="image" src="https://github.com/user-attachments/assets/a846ec02-2a1f-458c-9734-4d38df1c51b5" />

### 6. Measure (RPO, RTO)

| T0 | T_break | T_detect | T_start | T_done | RPO (T_break - T0) | RTO (T_done - T_start) |
| --- | --- | --- | --- | --- | --- | --- |
| 8:25:47pm | 8:30:12pm | 8:30:46pm | 8:31:37pm | 8:33:02pm | 4m:25s | 1m:25s |

## DRILL #2

### 1. Scope
Network identity on mgmt-a (/etc/hosts)

### 2. Pre-conditions (T0)
<img width="287" height="42" alt="image" src="https://github.com/user-attachments/assets/280f092e-ab6f-4274-9e49-9ed6f97ebeb0" />

verify on backup \
<img width="677" height="290" alt="image" src="https://github.com/user-attachments/assets/f9e05537-f09d-400e-8ec9-b5afb485827b" />

verify test folder is empty \
<img width="408" height="46" alt="image" src="https://github.com/user-attachments/assets/ff02053f-7142-45a1-9c70-c2dc0ef9ce5b" />

copy from backup \
<img width="935" height="195" alt="image" src="https://github.com/user-attachments/assets/f03e78f9-b1f9-4419-8c70-0f238fed7bbb" />

verify is there \
<img width="617" height="327" alt="image" src="https://github.com/user-attachments/assets/120e666c-7c59-4824-a6f1-04af57f48831" />

### 3. Inject Failure (T_break)
<img width="940" height="121" alt="image" src="https://github.com/user-attachments/assets/f96031d6-7afc-40d4-aa55-78febf62560b" />

verify missing \
<img width="303" height="53" alt="image" src="https://github.com/user-attachments/assets/52e0f8a2-cb7b-415d-a0d9-d2fc6949fa97" />

### 4. Detect (T_detect)
<img width="763" height="57" alt="image" src="https://github.com/user-attachments/assets/c6c8c25e-ec89-4782-a5de-1d7c7e192d20" />

### 5. Recovery (T_start / T_done)
<img width="772" height="61" alt="image" src="https://github.com/user-attachments/assets/f2d3ee20-3dfe-4f09-b717-8603a4e1f6fd" />

verify recovery \
<img width="430" height="157" alt="image" src="https://github.com/user-attachments/assets/4e84d156-f45d-4be1-bef8-52c2dc30c68c" /> \
<img width="697" height="121" alt="image" src="https://github.com/user-attachments/assets/d9896192-33b9-43e5-9fa6-3e79098076ff" />

t_done \
<img width="291" height="49" alt="image" src="https://github.com/user-attachments/assets/fb110363-2b0c-4256-9385-1d345ec15b3d" />

### 6. Measure (RPO, RTO)
| T0 | T_break | T_detect | T_start | T_done | RPO (T_break - T0) | RTO (T_done - T_start) |
| --- | --- | --- | --- | --- | --- | --- |
| 9:24:56am | 9:29:38am | 9:29:51 | 9:30:32 | 9:33:14am | 4m:42s | 2m:42s |

### 1. Scope
Network identity on mgmt-a (/etc/hosts)

### 2. Pre-conditions (T0)
<img width="301" height="41" alt="image" src="https://github.com/user-attachments/assets/e37ea1d0-ab33-441a-86cf-6e3b46b4257a" /> \
<img width="686" height="285" alt="image" src="https://github.com/user-attachments/assets/7c0cb9ab-e3b7-4470-b878-0a002f378668" /> \
<img width="789" height="173" alt="image" src="https://github.com/user-attachments/assets/b26fb9e6-c3c0-4d07-bf1c-2d3ba84a99a6" /> \
<img width="1101" height="170" alt="image" src="https://github.com/user-attachments/assets/067a455c-ecbf-4bb4-b16f-90f24b2ee833" /> \
<img width="618" height="283" alt="image" src="https://github.com/user-attachments/assets/f113f711-dc9f-4771-a2b7-9b22d04895da" />

### 3. Inject Failure (T_break)
<img width="969" height="80" alt="image" src="https://github.com/user-attachments/assets/103342aa-5b91-48f2-a928-5ed6adfd9f9a" />

### 4. Detect (T_detect)
<img width="1298" height="45" alt="image" src="https://github.com/user-attachments/assets/788cbe9a-f602-4491-8ebe-4786ebeac02f" /> \
<img width="288" height="35" alt="image" src="https://github.com/user-attachments/assets/7a52ae04-72f9-4b0c-92d1-b34ecc03089c" />

### 5. Recovery (T_start / T_done)
<img width="746" height="21" alt="image" src="https://github.com/user-attachments/assets/5c170572-cf9a-4722-8f6d-8cfc16e7b80b" /> \
<img width="533" height="282" alt="image" src="https://github.com/user-attachments/assets/6d6dfd57-8312-4c99-bfa2-0cf70b89fe8c" /> \
<img width="720" height="51" alt="image" src="https://github.com/user-attachments/assets/962f0ce6-4350-4792-8f76-f9fef294d94c" /> \
<img width="266" height="45" alt="image" src="https://github.com/user-attachments/assets/de4f2bab-d0d1-4f51-a90d-2ca02a014058" />

### 6. Measure (RPO, RTO)

| T0 | T_break | T_detect | T_start | T_done | RPO (T_break - T0) | RTO (T_done - T_start) |
| --- | --- | --- | --- | --- | --- | --- |
| 8:23:27pm | 8:32:52pm | 8:32:49pm | 8:33:57 | 8:35:41pm | 9m:25 | 1:44 |

> I would like to point out that T_detect comes before T_break. Nagios refreshes every 90s, so there is a likely chance that while I was typing `date` on the command line, Nagios refreshed just before I could hit enter.

## Conclusion

| Drill | T0 | T_break | T_detect | T_start | T_done | RPO (T_break - T0) | RTO (T_done - T_start) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #1 June 2 | 8:25:47pm | 8:30:12pm | 8:30:46pm | 8:31:37pm | 8:33:02pm | 4m:25s | 1m:25s |
| #2 June 3 | 9:24:56am | 9:29:38am | 9:29:51 | 9:30:32 | 9:33:14am | 4m:42s | 2m:42s |
| #3 June 3 | 8:23:27pm | 8:32:52pm | 8:32:49pm | 8:33:57 | 8:35:41pm | 9m:25 | 1m:44s |

**MTTR - 1m 57s**

Because the drill procedures were expected and planned out, the recovery time is short. This does not mean that in an unexpected event, there will be a similar outcome. One of the things that may slow down recovery is access permission to directories. The length of time between my T0 and T_break times was when I was setting up rsync from the backup to the mgmt-a recovery test directory. In an event that host networks disappear from the management server, the more troubleshooting means longer down-time. I think a way to mitigate this is to look into the directories and which groups are able to read, write, and execute into them and ensure the right permissions are given for recovery.

To add onto this, manual recovery is something that is not efficient. We cannot expect a person to be consistently monitoring Nagios and waiting for the hosts to go down. Manually copying and pasting the backup into the main directory is also not ideal and causes variation in execution time as well as the risk of human error when typing long pathways. A way to mitigate this might be to use documentation, like this wiki page! Step-by-step instructions and commands that are ready-to-go and can be copy and pasted.

As I mentioned in the third drill, Nagios refreshes every 90 seconds. A real event of something going wrong could happen right before a refresh, or immediately after, causing the service to be down until Nagios can refresh again. 90 seconds is very minimal down-time (unless it is something important or time-sensitive), but for this test where I am actively waiting for Nagios to detect the issue, as well as applying recovery protocols, the time will add up. We have many notifications set up so that if something goes down, we can be notified when it is at a critical or warning level. As soon as Nagios refreshes and there is an issue with the hosts, we can be notified when it happens and get started as soon as possible.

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