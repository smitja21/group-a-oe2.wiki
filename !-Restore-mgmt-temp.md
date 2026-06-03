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

**Outline**

T0 - Verify
```
date
cat /home/backup/mgmt-a/network-identity/current/hosts
ls /var/tmp/restore-test/
```

```
sudo rsync -av group-a@backup-a:/home/backup/mgmt-a/network-identity/current/hosts /var/tmp/restore-test/network-identity/
cat /var/tmp/restore-test/network-identity/hosts
```

T_break
```
sudo mv /etc/hosts /etc/hosts.broken && echo "INVALID HOST CONFIG | sudo tee /etc/hosts
date
getent hosts #verify missing
```

recovery
```
sudo cp /var/tmp/restore-test/network-identity/hosts /etc/hosts
sudo chown 644 root:root /etc/hosts
sudo chmod 644 /etc/hosts
```

## DRILL #3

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

Attempt 2:

<img width="410" height="230" alt="image" src="https://github.com/user-attachments/assets/bd268748-7713-4fe1-ab8d-9a66b61fd5dd" />

Make test folders on mgmt

<img width="334" height="38" alt="image" src="https://github.com/user-attachments/assets/1b892a64-7f20-4077-8708-bd30ba627ae8" />

Cannot write to the folder

<img width="573" height="42" alt="image" src="https://github.com/user-attachments/assets/ac576d63-d9f6-4274-a954-fb8f26458220" />

Had to change permissions to be able to write to the folder

<img width="640" height="42" alt="image" src="https://github.com/user-attachments/assets/78acb594-9141-4545-8c4a-9d1de59d74e8" />
