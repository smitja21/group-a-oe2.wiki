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

The following things were added to the nagios config: `/opt/puppetlabs/puppet/modules/nagios/manifests/config.pp`

```
define command{
  command_name check_ssh_bruteforce
  command_line /usr/lib/nagios/plugins/check_ssh_bruteforce.sh -w 6 -c 15 -t 5 -l /var/log/remote
}
```

<img width="544" height="391" alt="image" src="https://github.com/user-attachments/assets/7e61b72e-8d31-48a3-93e1-5f77e6ece830" />

```
# --- Deploy SSH brute-force plugin ---
file { '/usr/lib/nagios/plugins/check_ssh_bruteforce.sh':
  ensure  => file,
  owner   => 'root',
  group   => 'nagios',
  mode    => '0755',
  source  => 'puppet:///modules/nagios/check_ssh_bruteforce.sh',
  require => Package['nagios4'],
}

# --- SSH brute-force detection service ---
nagios_service { 'ssh-bruteforce':
  service_description   => 'SSH Brute-Force Detection',
  hostgroup_name        => 'my-mgmt-servers',
  target                => '/etc/nagios4/conf.d/ppt_services.cfg',
  check_command         => 'check_ssh_bruteforce',
  max_check_attempts    => 1,
  check_interval        => 5,
  retry_interval        => 1,
  check_period          => '24x7',
  notification_interval => 5,
  notification_period   => '24x7',
  notification_options  => 'w,u,c,r',
  contact_groups        => 'slackgroup',
}
```

Added the block to copy the file into the correct path and created service.

<img width="1063" height="37" alt="image" src="https://github.com/user-attachments/assets/d237a11b-bc54-4996-9e90-8badf71bbadb" />

Config validation

<img width="1280" height="471" alt="image" src="https://github.com/user-attachments/assets/dc0356e1-d90d-43c6-b88b-c160072f50c6" />

Applying config

<img width="1724" height="121" alt="image" src="https://github.com/user-attachments/assets/3595dacc-f93b-4abb-af02-7757dc599db0" />

The check has appeared but displaying `UNKNOWN - Log directory not readable: /var/log/remote` I'm guessing it's a permissions issue.

<img width="1535" height="34" alt="image" src="https://github.com/user-attachments/assets/4d52edd8-8981-4bd5-9826-69028aaa9ad5" />
028aaa9ad5" />

After trying different things, I got the perms issue sorted. 

<img width="1157" height="36" alt="image" src="https://github.com/user-attachments/assets/86fe4b62-099d-415f-9696-d9d434054e2e" />

Now my issue is that the script is timing out.

Likely due to how long it takes to process each line, currently it's processing the whole file. 

I'll change it to have a tail where relevant.  

`done < <(tail -n 500 "${logfile}")`

<img width="984" height="116" alt="image" src="https://github.com/user-attachments/assets/bff99b04-fa03-4989-a3c3-d3b16b35be4d" />

Manual test, it's a lot faster!

<img width="1731" height="127" alt="image" src="https://github.com/user-attachments/assets/8774b716-9d23-43ad-8e2b-607d5f2fc887" />

Check now showing as Ok after fix

<img width="821" height="413" alt="image" src="https://github.com/user-attachments/assets/172f0a09-3e1c-42c3-a811-649b09b6d172" />

<img width="821" height="413" alt="image" src="https://github.com/user-attachments/assets/ff5e884a-cbd0-4ea7-a3c3-2aee03391880" />

## Testing

<img width="948" height="482" alt="image" src="https://github.com/user-attachments/assets/81bbfe6b-b095-4dd4-b41b-567a32bff791" />

`CRITICAL - 40 failed SSH logins from 10.99.99.99 across 1 host in the last 5 minutes`

Manual testing!!

Worked using the script:

```
NOW=$(date '+%b %e %H:%M:%S')
for i in $(seq 1 20); do
    echo "${NOW} app-a sshd[1234]: Failed password for root from 10.99.99.99 port 5000${i} ssh2" \
    | sudo tee -a /var/log/remote/app-a/sshd.log
done
```

<img width="737" height="409" alt="image" src="https://github.com/user-attachments/assets/8daab663-5baf-4b30-91f1-e16948022a1b" />

Alert showing in the gui

<img width="925" height="51" alt="image" src="https://github.com/user-attachments/assets/b8ccd691-f7ae-48ea-9453-4569f446a40c" />

Showing that proof of cooldown is working

<img width="925" height="245" alt="image" src="https://github.com/user-attachments/assets/9a408996-8558-4dd0-8eb6-a8dd6cb2dae2" />

Modified the test loop to simulate a warning message

<img width="819" height="101" alt="image" src="https://github.com/user-attachments/assets/1db6ca0c-bd65-4045-b44d-93cc76c188fd" />

Warning message in slack

<img width="1709" height="722" alt="image" src="https://github.com/user-attachments/assets/e91cfb53-108b-489f-945b-793d588857cd" />

Warning in gui

## Further Testing

<img width="1086" height="455" alt="image" src="https://github.com/user-attachments/assets/b2634b2b-ce8c-447b-a2df-c145551aeb1c" />

I had got Claude to create a script for ssh but when I did this it found a flaw in the script. `OK - No suspicious SSH activity detected (highest: 2 attempts from 10.2.0.4)` It only showed this because the script wasn't looking for `Invalid user fakeuser14`.

To fix this I changed this line: `echo "${line}" | grep -qE "Failed password" || continue` to `echo "${line}" | grep -qE "Failed password|Invalid user" || continue`

<img width="948" height="503" alt="image" src="https://github.com/user-attachments/assets/2f74e734-c616-44d7-95ef-3523460a76c9" />

It worked, after changing that line so an invalid login is either with the wrong password or username

### Verifying failed password again
```
for i in $(seq 1 20); do
    sshpass -p "wrongpassword" ssh \
        -o StrictHostKeyChecking=no \
        -o ConnectTimeout=3 \
        group-a@app-a.oe2.org.nz 2>/dev/null || true
done
```
Claude suggested using sshpass to trigger the message as other methods for scripting didn't cause a failed password

<img width="955" height="221" alt="image" src="https://github.com/user-attachments/assets/6d128234-c3c4-46a9-96c7-651d6493d6a6" />

It did end up working!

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

## Deliverables

### Nagios config snippets (commands.cfg, services.cfg)

<img width="844" height="327" alt="image" src="https://github.com/user-attachments/assets/f3c871bb-ee54-4d92-b7f8-d1c74663ffd8" />

<img width="821" height="236" alt="image" src="https://github.com/user-attachments/assets/ba5e1f9b-5174-4b93-959b-775975cf155d" />

From /etc/nagios4/conf.d/ppt_services.cfg

Plugin can be found here: https://github.com/smitja21/group-a-oe2/blob/main/Labs/%5B%20TICKET%E2%80%90103%20%5D%20SSH%20Brute%E2%80%90Force%20Detection%20for%20Centralized%20Logs/nagios/files/check_ssh_bruteforce.sh