> [!NOTE]
> [Ticket #38: Centralised Logging with Puppet](https://request.op-bit.nz/Ticket/Display.html?id=38)

If an issue occurs on a server, each machine holds its own system logs. Centralised logging allows us to avoid SSHing into each machine by moving it to a single server as they log.

# Part 1: Module Structure and Manifests

### Task 1: Verify prerequisites and create the module structure.

<img width="706" height="327" alt="image" src="https://github.com/user-attachments/assets/0cee6fa0-3e13-4615-9ad7-e80afd950bc1" />

_On mgmt-a, what is the current rsyslog version?_

```
group-a@mgmt-a:~$ rsyslogd -v | head -2
rsyslogd  8.2112.0 (aka 2021.12) compiled with:
        PLATFORM:                               x86_64-pc-linux-gnu

 
version: 8.2112.0 
```

_Is rsyslog already listening on any ports? Run sudo ss -ulnp | grep rsyslog and
paste the output. (Expected: nothing — it does not yet listen for remote logs.)_

`group-a@mgmt-a:~$ sudo ss -ulnp | grep rsyslog`

No output showing it's not running

### Task 2: Write init.pp - the module entry point

`sudo nano $MODPATH/logging/manifests/init.pp`

```
# modules/logging/manifests/init.pp
# Manages centralised rsyslog configuration.
# mgmt-x acts as the log server; all other nodes are clients.
class logging {
contain logging::config
contain logging::service
# config must be applied before the service starts/restarts
Class['logging::config'] -> Class['logging::service']
# any config change triggers a service restart
Class['logging::config'] ~> Class['logging::service']
}
```

<img width="800" height="236" alt="image" src="https://github.com/user-attachments/assets/9c38953e-dada-4990-befd-4390aae456ca" />

> [!NOTE]
> rsyslog is pre-installed on Ubuntu 22.04 and 24.04, but adding the `ensure => present` for rsyslong is good practice in case it is uninstalled.
> <img width="927" height="812" alt="image" src="https://github.com/user-attachments/assets/2c092cf9-26eb-4db8-86aa-7d31e17be391" />

### Task 3: Write config.pp

`sudo nano $MODPATH/logging/manifests/config.pp`

```
# modules/logging/manifests/config.pp
# Deploys the rsyslog drop-in configuration file.
# Uses an ERB template to configure the node as either a server or client
# based on whether it is mgmt-x (the Puppet/log server).
class logging::config (String $log_server = 'mgmt-x',) {
# Determine this node's role from its hostname fact
$is_server = ($facts['networking']['hostname'] == $log_server)
# On the server only: ensure the remote log directory exists
# Clients do not need this directory
if $is_server {
file { '/var/log/remote':
ensure => directory,
owner => 'syslog',
group => 'adm',
mode => '0750',
}
}
# Deploy the rsyslog drop-in config via ERB template
# This file is placed in rsyslog.d/ so it does not overwrite
# the main rsyslog.conf (which contains Ubuntu's own defaults)
file { '/etc/rsyslog.d/90-puppet-managed.conf':
ensure => file,
owner => 'root',
group => 'root',
mode => '0644',
content => template('logging/rsyslog.conf.erb'),
}
# On the server only: open port 514 in the firewall
# The 'unless' guard makes this idempotent
if $is_server {
exec { 'allow_syslog_tcp':
command => '/usr/sbin/ufw allow proto tcp from any to any port 514',
unless => '/usr/sbin/ufw status | grep -q "514/tcp"',
path => ['/usr/sbin', '/usr/bin', '/bin'],
}
}
}
```

<img width="927" height="812" alt="image" src="https://github.com/user-attachments/assets/b68de1cb-cbdd-42db-9ea5-d0602ceb5c53" />


### Task 4: Write service.pp

`sudo nano $MODPATH/logging/manifests/service.pp`

```
# modules/logging/manifests/service.pp
# Ensures the rsyslog service is running and enabled at boot.
# The ~> arrow in init.pp handles restart-on-config-change.
class logging::service {
service { 'rsyslog':
ensure => running,
enable => true,
}
```

<img width="935" height="214" alt="image" src="https://github.com/user-attachments/assets/bfd7662d-2851-49d9-ad90-95162f8b9d0f" />

## Part 2: The ERB Template

### Task 5: Write the rsyslog ERB template

A different output dependent if the log is from a client (eg. db-a, app-a) or log server (mgmt-a)

`sudo nano $MODPATH/logging/templates/rsyslog.conf.erb``

<img width="870" height="843" alt="image" src="https://github.com/user-attachments/assets/b6229701-2c2e-4001-b9f5-151397df4736" />

1. Which lines will appear in 90-puppet-managed.conf on mgmt-x that will NOT
appear on db-x?

group-a@mgmt-a:~$ cat /etc/hosts
127.0.0.1 localhost
10.2.0.4 mgmt-a.oe2.org.nz mgmt-a
10.2.0.5 app-a.oe2.org.nz app-a
10.2.0.6 backup-a.oe2.org.nz backup-a
10.2.0.7 db-a.oe2.org.nz db-a
 
# The following lines are desirable for IPv6 capable hosts
::1 ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
ff02::3 ip6-allhosts
127.0.1.1    mgmt-a
group-a@mgmt-a:~$

2. What does the target line in the client block resolve to? The template uses
@log_server, which comes from the $log_server class parameter in config.pp. What
is its default value, and how does /etc/hosts (configured in Lab 2.2) make this short
hostname resolvable without requiring a DNS server?

because we have this set it doesn't require dns:
 
10.2.0.4 mgmt-a.oe2.org.nz mgmt.-a

3. Why is TCP preferred over UDP for log forwarding in a monitoring context? What
happens to UDP log messages if the server is temporarily unavailable?
 
TCP checks if the message is delivered while UDP just sends the message and isn't worried if it's revived. If the server is unavailable the message will be lost

## Part 3: Apply the Module and Verify

### Task 6: Add the module to site.pp

<img width="931" height="181" alt="image" src="https://github.com/user-attachments/assets/d2c6626b-bc22-4503-912c-6bd714bb1c2f" />

### Task 7: Apply to mgmt-a first, then all agents

1. Configuration for mgmt-a

<img width="941" height="453" alt="image" src="https://github.com/user-attachments/assets/3f67d954-f07b-4fcb-8660-e3ed1d100eb6" />

2. Refreshing certificates for client servers.

db-a: \
<img width="560" height="330" alt="image" src="https://github.com/user-attachments/assets/91eb76a0-274d-4e1b-aede-946b8ac7a185" />

app-a: \
<img width="722" height="304" alt="image" src="https://github.com/user-attachments/assets/3cfeca6d-bc5e-4cfc-9021-7a170a68f984" />

backup-a: \
<img width="556" height="316" alt="image" src="https://github.com/user-attachments/assets/ea6ca55e-3d7b-4fb3-9380-9866c14352c8" />

3. Send a test log from the client server

<img width="529" height="18" alt="image" src="https://github.com/user-attachments/assets/7992cb0c-7a5e-4620-9954-7e095688b868" />

4. Logs should forward to mgmt-a

<img width="734" height="98" alt="image" src="https://github.com/user-attachments/assets/d93b2ca2-5ee7-4eaf-8592-f147d4b7b40a" />

### Task 8: Verify live log forwarding between nodes

<img width="1079" height="557" alt="image" src="https://github.com/user-attachments/assets/470fa695-ae84-4527-be1b-9c51167eecbf" />

<img width="490" height="619" alt="image" src="https://github.com/user-attachments/assets/a334463b-06c8-402f-a278-9b7f5a1b066d" />

## Part 4: Interpreting Aggregated Logs

### Task 9: Read and interpret real log entries from multiple nodes

<img width="706" height="440" alt="image" src="https://github.com/user-attachments/assets/0d7ad878-58ae-46cf-95a0-a59fcd5e012b" />

<img width="982" height="994" alt="image" src="https://github.com/user-attachments/assets/a843c48f-a530-463c-931d-34224faa3bcf" />

<img width="605" height="41" alt="image" src="https://github.com/user-attachments/assets/f1f4f128-1e01-4206-b123-0e4d9297d1f2" />

<img width="865" height="174" alt="image" src="https://github.com/user-attachments/assets/4d62f25e-f7e6-4a21-a4e3-9e0c3c288253" />


***

1. On db-x, manually delete the rsyslog drop-in config:

<img width="554" height="108" alt="image" src="https://github.com/user-attachments/assets/cc96508e-a180-43b1-a5c2-56b2cd2adb5f" />

<img width="706" height="64" alt="image" src="https://github.com/user-attachments/assets/c712eaf0-2aab-4c12-85db-461c6b6a016c" />

2. Run the Puppet agent on db-a:

<img width="574" height="326" alt="image" src="https://github.com/user-attachments/assets/9e21c072-0c55-49f0-864a-b8160bab0d2a" />

<img width="618" height="75" alt="image" src="https://github.com/user-attachments/assets/4572a0be-c08d-411c-9398-d229d2ccd3a8" />

3. Verify forwarding is restored:

<img width="741" height="77" alt="image" src="https://github.com/user-attachments/assets/b038cf7a-4085-43ac-ae2a-3a63fd72b9f9" />

***

````
1. When you deleted the config file and ran Puppet, what did the agent output show?
Did it recreate the file and restart rsyslog?

group-a@db-a:~$ sudo puppet agent --no-daemonize --verbose --onetime
Info: Refreshing CA certificate
Info: CA certificate is unmodified, using existing CA certificate
Info: Refreshing CRL
Info: CRL is unmodified, using existing CRL
Info: Using environment 'production'
Info: Retrieving pluginfacts
Info: Retrieving plugin
Notice: Requesting catalog from mgmt-a.oe2.org.nz:8140 (10.2.0.4)
Notice: Catalog compiled by mgmt-a.oe2.org.nz
Info: Caching catalog for db-a.oe2.org.nz
Info: Applying configuration version '1773873205'
Notice: /Stage[main]/Logging::Config/File[/etc/rsyslog.d/90-puppet-managed.conf]                            /ensure: defined content as '{sha256}eff9cdfc92d26580b7496a069cf3f2d89dbd729a852                            88eec9fd76c884a364ae4' (corrective)
Info: Class[Logging::Config]: Scheduling refresh of Class[Logging::Service]
Info: Class[Logging::Service]: Scheduling refresh of Service[rsyslog]
Notice: /Stage[main]/Logging::Service/Service[rsyslog]: Triggered 'refresh' from                             1 event
Notice: Applied catalog in 0.85 seconds

2. In a real production environment with 50 servers, a sysadmin might delete the forwarding
config on one machine to “temporarily stop log noise”. Without Puppet, how
would you discover this had happened? With Puppet, what happens automatically?

3. How does having all logs centralised on mgmt-x change the way you would investigate
an incident compared to SSHing into each node separately?

````

```
1. Module tree — output of find $MODPATH/logging -type f.

group-a@mgmt-a:~$ find $MODPATH/logging -type f
/opt/puppetlabs/puppet/modules/logging/templates/rsyslog.conf.erb
/opt/puppetlabs/puppet/modules/logging/manifests/config.pp
/opt/puppetlabs/puppet/modules/logging/manifests/init.pp
/opt/puppetlabs/puppet/modules/logging/manifests/service.pp

2. All manifests — contents of init.pp, config.pp, service.pp.

3. ERB template — contents of templates/rsyslog.conf.erb.

4. Rendered configs — cat /etc/rsyslog.d/90-puppet-managed.conf from mgmt-a
and from db-a side by side, showing the server vs client difference.

```

<img width="1566" height="529" alt="image" src="https://github.com/user-attachments/assets/db7ad5d0-b310-4635-b700-1e8786bfa7df" />
