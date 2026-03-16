> [!NOTE]
> [Ticket #11: Deploy and Validate Custom Systemd Services](https://request.op-bit.nz/Ticket/Display.html?id=11) \
> [Ticket #16: Deploy and Validate Custom Systemd Services](https://request.op-bit.nz/Ticket/Display.html?id=16)

## Task 1: Observe the Process Tree (pstree -p)

What is PID 1? List three services you can see in the tree that are direct or indirect children
of systemd. What does this tell you about how Linux manages running processes?

PID 1, is process id 1. ModemManager, agetty and chronyd is a direct child. systemd is the first process to be started by the linux kernel, seen by the process is set to 1. All running processes are given ids and children from systemd. 

## Task 2: Explore Existing Units

- How many service unit files are installed on your server?
  - 247 out of 405 files are service unit files.

- Look at ssh.service. What does the After= directive do? What unit does ssh depend on?
  - The service cannot execute until the units in After= are reached. For example, ssh.service cannot execute until after network.target is reached.
- What is the difference between enabled, disabled, and static in the unit file listing?
  - 



## Task A: Your First Service — Hello World

<img width="446" height="175" alt="image" src="https://github.com/user-attachments/assets/ea9d1b64-2de8-4ede-8765-7b142c04d3f6" />

Testing output of script

<img width="745" height="457" alt="image" src="https://github.com/user-attachments/assets/617d3a20-2fc2-4eb5-a23f-84b202e53ab3" />

(a) Loaded — what does this line tell you? Where the service is located/that it exists and was loaded. If it's enabled or disabled on start up. The preset tells what the status should be by default. 

(b) Active — what state is the service in and since when? Active since Mon 2026-03-02 20:06:21 UTC

(c) Main PID — what is the process ID of hello.sh? 51581

(d) The log lines at the bottom — what do they show? That the hello word script is running if it is logging the systemd hello world message. 
<img width="730" height="19" alt="image" src="https://github.com/user-attachments/assets/6a6d9c06-7131-4176-9f7a-197d0eee2b34" />


4.4 Step 4: Explore the Logs

(a) What does the SyslogIdentifier= directive in your unit file do? Try changing it
to MyFirstService, reloading, and restarting. What changes in the journal output?

The SyslogIdentifier is the tag/prefix used for logs sent to syslog, journal or kmsg. 
<img width="730" height="19" alt="image" src="https://github.com/user-attachments/assets/d4b513b6-3391-44e4-b7e6-b7d480c4bd4b" />
Before

<img width="734" height="36" alt="image" src="https://github.com/user-attachments/assets/a4b133dc-7020-4e20-bb77-7bc795945cae" />
After

Can see that the prefix has changed in the log

(b) Where is the output of echo in hello.sh being sent? Why does it appear in the
journal even though you did not configure any log file?

Because echo outputs to the standard output which systemd‑journald is capturing. 

4.5 Step 5: Control the Service
<img width="727" height="470" alt="image" src="https://github.com/user-attachments/assets/42ed2e77-83ae-4d2e-97a1-491114a52a06" />

(a) What is the difference between systemctl start and systemctl enable? Can a
service be started but not enabled? Can it be enabled but not currently started? Give
an example of when each situation would occur in practice.

Starting the service just starts the service but once the machine is restarted it won't automatically restart. While if it's enabled it will start automatically. It can be enabled if it not currently started. You would want to enable and start if you would like it to run after the next restart. Where if you weren't worried if it doesn't need to start itself on boot you don't need to enable it. 

(b) After running systemctl enable hello.service, check what changed on the
filesystem:
What did systemd create, and why?
<img width="880" height="44" alt="image" src="https://github.com/user-attachments/assets/cbd4c346-02df-4e6c-b342-aee72ed57290" />

It created a symbolic link /etc/systemd/system/hello.service, so the system automatically the service up. 

## Task B: Creating a Production-Style Service
_Setting up a monitoring agent that checks disk usage every 30 seconds and writes a structured log entry_

1. Write the monitoring script

Expected output:

<img width="627" height="135" alt="image" src="https://github.com/user-attachments/assets/c67c8fa4-a6ff-4a5d-ba86-e816766ae048" />

2. Create a Dedicated Service User

<img width="601" height="119" alt="image" src="https://github.com/user-attachments/assets/2e41b446-824d-46f3-b794-a20f39c8ff45" />

3. Create environment file

<img width="465" height="103" alt="image" src="https://github.com/user-attachments/assets/507bca56-f626-44a2-a663-c32b3a4c9a1a" />

4. Write production unit file

<img width="623" height="642" alt="image" src="https://github.com/user-attachments/assets/28ac7866-d358-416a-9cca-9a819eac53aa" />

An error `Mar 02 22:51:56 backup-a systemd[1]: /etc/systemd/system/diskmon.service:3: Failed to resolve unit specifiers in '[https://github.com/smitja21/group-a-oe2/wiki/%5B-Lab-2.1-%5D-Systemd'](https://github.com/smitja21/group-a-oe2/wiki/%5B-Lab-2.1-%5D-Systemd%27), ignoring: I>` was caused by the link to this Github documentation page and the `%` symbol.
<img width="598" height="31" alt="image" src="https://github.com/user-attachments/assets/223fc40e-6c10-4d2a-bc2f-e108a3b87e27" />


5. Enable, Start and Verify the Service

<img width="915" height="329" alt="image" src="https://github.com/user-attachments/assets/abc19405-9515-4aad-9546-e09a12f9c064" />

Verify it working:

<img width="916" height="238" alt="image" src="https://github.com/user-attachments/assets/7b73bb03-9559-4886-84d3-23365aee7a18" />

6. Test the restart policy

find pid

<img width="880" height="44" alt="image" src="https://github.com/user-attachments/assets/2398e2a5-b182-4517-9200-ae173adffef2" />

<img width="916" height="112" alt="image" src="https://github.com/user-attachments/assets/beb2852c-57ac-47c6-86cb-26c8673f4dbf" />

(a) How long did it take for systemd to restart the service after the kill?

Took around 10 seconds

(b) What would happen if you changed Restart=on-failure to Restart=always?
When would each be the better choice?

on-failure: only restarts if he service exits with a non zero status or the user kills the process. Better for services that are expected to stop, ie. nightly backup.

always: restarts the service regardless of the exit code. Better for things that should always be running like a web server.

(c) What is the purpose of RestartSec=10s? Why not set it to 0?

Defines how long it waits before attempting to restart after a crash, if the service was failing over and over it would be restarting every second if no restartsec was set. This could flood the CPU and logs. 

## Task D aka Task C: Mastering journalctl

1. Show all logs from diskmon since it started
sudo journalctl -u diskmon.service --since "30 minutes ago"

<img width="1116" height="375" alt="image" src="https://github.com/user-attachments/assets/d111edf3-5f30-4b2f-8af8-88dce569e8c3" />

Shows me disk usage from the last 30mins

2. Show only WARNING entries from any service in the last boot
sudo journalctl -b -p warning -e

<img width="1327" height="456" alt="image" src="https://github.com/user-attachments/assets/97a242df-8759-46cd-b47a-b9caf5326c94" />

<img width="1592" height="206" alt="image" src="https://github.com/user-attachments/assets/2398fa72-5b82-4c92-a942-c785d10360b0" />

Found that had an issue with formatting in one of the services, which we then fixed. 

3. Count how many error-level entries occurred in the last hour
sudo journalctl --since "1 hour ago" -p err --no-pager | wc -l

<img width="843" height="98" alt="image" src="https://github.com/user-attachments/assets/7885a3a9-ca39-4361-a097-885e19c51a64" />

4. Show kernel messages from the current boot (useful for hardware issues)
sudo journalctl -b -k -e
<img width="1601" height="456" alt="image" src="https://github.com/user-attachments/assets/f0aa3081-77df-4068-841c-d60f29706a4d" />

5. View journal entries in JSON format for a single diskmon entry
sudo journalctl -u diskmon.service -n 1 -o json-pretty
<img width="1451" height="631" alt="image" src="https://github.com/user-attachments/assets/81e0f8d2-4a21-4c8c-8b72-9a3773a3b4e4" />

6. Show all boots recorded in the journal
sudo journalctl --list-boots
<img width="943" height="97" alt="image" src="https://github.com/user-attachments/assets/8e3813be-843f-425e-bf31-bd26c96d526e" />


7. Check how much disk space the journal is using
sudo journalctl --disk-usage
<img width="754" height="67" alt="image" src="https://github.com/user-attachments/assets/ebe55cf4-a167-486c-a0b2-88645be562f9" />

(a) How many error-level entries occurred in the last hour on your server? What services
generated them? 12, issues in the diskmon service, caused it. 

(b) Examine the JSON output for one diskmon entry. List five metadata fields besides
the message text that the journal captures automatically.

_HOSTNAME, _BOOT_ID, _EXE, _CMDLINE, PRIORITY

(c) How many boots does your server’s journal have recorded? How much disk space is
the journal using?

Only 1 boot and the journal Has taken up 54.8M

## Teardown

### Step 1 — Stop and disable the diskmon service

sudo systemctl disable --now diskmon.service

sudo systemctl status diskmon.service

<img width="831" height="368" alt="image" src="https://github.com/user-attachments/assets/e4ab137f-16aa-4d45-8801-10c8cca4c536" />
"Mar 02 23:35:30 backup-a systemd[1]: diskmon.service: Deactivated successfully."

### Step 2 — Remove the unit files

sudo rm -f /etc/systemd/system/diskmon.service
sudo rm -f /etc/systemd/system/hello.service

<img width="660" height="115" alt="image" src="https://github.com/user-attachments/assets/43614c2e-5b6c-4fa7-b014-e334bf471075" />

### Step 3 — Remove the boot symlinks

ls /etc/systemd/system/multi-user.target.wants/ | grep -E "diskmon|hello"
<img width="934" height="58" alt="image" src="https://github.com/user-attachments/assets/b1caa1d0-c3a9-4570-8d1a-911a8a30285d" />

### Step 4 — Remove scripts, directories, and config files

sudo rm -rf /opt/diskmon
sudo rm -f /etc/diskmon.env
sudo rm -f ~/hello.sh

<img width="545" height="85" alt="image" src="https://github.com/user-attachments/assets/eafd449e-8fc4-46f3-8e87-40edbfc8e46a" />

### Step 5 — Remove the service user

sudo userdel --remove diskmon

id diskmon


<img width="295" height="97" alt="image" src="https://github.com/user-attachments/assets/589d8b7d-3e12-42d1-bf02-e64d638ff726" />


### Step 6 — Final verification

No diskmon or hello units should appear
systemctl list-unit-files | grep -E "diskmon|hello"

No diskmon processes should be running
ps aux | grep diskmon

Confirm the service user no longer exists
grep diskmon /etc/passwd

<img width="895" height="137" alt="image" src="https://github.com/user-attachments/assets/f814532d-b3c8-4d1b-a679-b94b534f3498" />

