> [!NOTE]
> [#103: SSH Brute-Force Detection for Centralized Logs](https://request.op-bit.nz/Ticket/Display.html?id=103)


## Implementing Script

For the script itself, I got Claude to help generate the plugin.

<img width="913" height="635" alt="image" src="https://github.com/user-attachments/assets/7a3c2ff6-1de8-42cf-a624-d1fecfdb055e" />

Putting the script in the home directory

<img width="883" height="100" alt="image" src="https://github.com/user-attachments/assets/a6a18c01-ed47-4365-af2c-63688e8c1db0" />

Copying the file into the nagios files directory

<img width="520" height="49" alt="image" src="https://github.com/user-attachments/assets/7636d812-c639-4843-850c-5b89b9d31e1d" />

Verifying it's been copied.

<img width="733" height="479" alt="image" src="https://github.com/user-attachments/assets/a9825181-3a1f-4820-8346-6cf39c315347" />

```
define command{
  command_name check_ssh_bruteforce
  command_line /usr/lib/nagios/plugins/check_ssh_bruteforce.sh -w 6 -c 15 -t 5 -l /var/log/remote
}
```
Copied in command block in `/opt/puppetlabs/puppet/modules/nagios/manifests/config.pp`

## Design Decisions

### Time window: 5 Minutes

5 minutes time window will be used. This is important because SSH brute force attacks normally within a saw period. Any shorter might leave to false positives from users who may mistyped their passwords multiple times. A possible problem is that if someone was doing a slow attack over a long period, it's unlikely that's detected.

### Warning threshold: 6 failed attempts

I've picked 6 failed attempts as 6 failed attempts across all hosts within 5 minutes is beginning to look more like an attack rather than a user failing to login. Hopefully the threshold also reduces the likelihood of false positives compared to a lower value like 3, while providing earlier visibility than more conservative thresholds such as 8. 

### Critical threshold: 15 failed attempts

15 was primary chosen as it's part of the acceptance criteria "15 failed SSH attempts within the window (e.g. 5 mins) from one IP ,  gives CRITICAL" 15 is a good pick as it's unlikely to be caused by normal users, including forgotten passwords or occasional typing mistakes.  

### Aggregation method across hosts

Failed SSH login attempts will be aggregated by the source IP address across all monitored hosts within the detection window.

This means any distributed attacks on multiple systems are detected as a single security incident.

### Log parsing approach and assumptions

The plugin will analyse centralised SSH logs on mgmt-a located under:

`/var/log/remote/<hostname>/sshd.log`

The script will search for log entries containing `Failed password` and extract the timestamp, source IP address, and hostname. Failed login attempts from the same source IP will then be aggregated across all hosts within the configured time window.

The plugin assumes all managed hosts forward SSH logs to `mgmt-a` and that log entries follow a consistent format. Successful logins and other SSH messages will be ignored to reduce false positives.

Repeated log messages such as:

`Jun  1 22:15:48 mgmt-a sshd[1922946]: message repeated 5 times: [ Failed password for group-a from 202.49.0.118 port 54527 ssh2]`

will be counted as a single failed login attempt to keep the plugin lightweight and efficient.