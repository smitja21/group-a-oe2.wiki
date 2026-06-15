> [!NOTE]
> [Ticket #33: Deploy and Manage MariaDB using Puppet on db-x](https://request.op-bit.nz/Ticket/Display.html?id=33)

> Note: The module mariadb file has been uploaded in the repo

## Part 1: Module Structure and Manifests

### Task 1: Verify prerequisites and create the module structure

<img width="559" height="314" alt="image" src="https://github.com/user-attachments/assets/f8420361-4f0e-4352-8bd2-59f488a7029f" />

> Note: we had to set the MODPATH based on our config location.

### Task 2: Write init.pp — the module entry point

<img width="563" height="286" alt="image" src="https://github.com/user-attachments/assets/bcf07a06-91e8-4db9-a4cb-06d6047eeede" />

### Task 3: Write install.pp

<img width="557" height="217" alt="image" src="https://github.com/user-attachments/assets/486e07bd-d6ce-41c8-b907-c28808bd2494" />

### Task 4: Write config.pp

<img width="560" height="253" alt="image" src="https://github.com/user-attachments/assets/5d2ca626-c1e7-4fe3-9870-39fe48af5238" />

### Task 5: Write service.pp

<img width="559" height="205" alt="image" src="https://github.com/user-attachments/assets/890844f5-fa6e-4fe8-a130-72d3398076e6" />

## Part 2: The Configuration File

### Task 6: Create the 50-server.cnf configuration file

<img width="560" height="253" alt="image" src="https://github.com/user-attachments/assets/327ddf9f-c121-4816-bf20-daaf68bedb90" />

Downloaded config file, had to use sudo. Used ``sudo !!``

<img width="576" height="268" alt="image" src="https://github.com/user-attachments/assets/7c06cd99-3b92-480d-b5a8-e226716551cf" />

1. Paste the output of find $MODPATH/mariadb -type f | sort.

```
find $MODPATH/mariadb -type f | sort
/opt/puppetlabs/puppet/modules/mariadb/files/etc/mysql/mariadb.conf.d/50-server.cnf
/opt/puppetlabs/puppet/modules/mariadb/manifests/config.pp
/opt/puppetlabs/puppet/modules/mariadb/manifests/init.pp
/opt/puppetlabs/puppet/modules/mariadb/manifests/install.pp
/opt/puppetlabs/puppet/modules/mariadb/manifests/service.pp
```
Validate all four manifests:

<img width="793" height="388" alt="image" src="https://github.com/user-attachments/assets/df4f7913-ce3d-4bb4-81a0-f00fcf1a5984" />

We had an issue with install.pp had forgotten to include add an end quote 

## Part 3: Apply the Module

### Task 7: Add the mariadb module to db-x in site.pp

<img width="633" height="275" alt="image" src="https://github.com/user-attachments/assets/be8d8486-f42a-4cf3-bac6-e7dda37f4675" />

### Task 8: Run the Puppet agent on db-x

<img width="567" height="572" alt="image" src="https://github.com/user-attachments/assets/7ddf1be7-2037-4d13-b2c0-7d8b83074dbd" />

<img width="759" height="321" alt="image" src="https://github.com/user-attachments/assets/0c3d183c-87e7-46df-9fee-4333857627a4" />

Had issue config path contained 'myql' rather than 'mysql'.

Fixed issue and worked:

<img width="693" height="289" alt="image" src="https://github.com/user-attachments/assets/e344a161-bc8b-4fd6-aa26-3c80da65fe96" />

<img width="692" height="553" alt="image" src="https://github.com/user-attachments/assets/8121ddba-a7af-4b44-ac45-407b56fdbc5f" />

1. Which resources were applied and in what order? List them in sequence as they
appear in your agent run output.

1. mariadb:install
2. mariadb:config
3. mariadb:service

2. The diff output in Figure ?? shows lines being added and removed from
50-server.cnf. What does this tell you about the file that was already on db-x before Puppet ran?

That it contained existing config which some was kept while some was replaced

3. Run the agent a second time immediately. How many resources change? Why?

Done was changed, since nothing had been modified since the last apply.

## Part 4: Verify the Installation

### Task 9: Verify the MariaDB service and version

1. What MariaDB version is installed on db-x?

<img width="682" height="29" alt="image" src="https://github.com/user-attachments/assets/f16074ee-03ec-4f0c-a186-96545788a7fb" />

Ver 15.1

2. What does sudo ss -tlnp | grep mariadb show? On which address and port is
MariaDB listening? Does this match the bind-address in the config?

<img width="676" height="33" alt="image" src="https://github.com/user-attachments/assets/b37e7d85-9eef-4afc-86b3-e6f70fc30fa0" />

Listening on
127.0.0.1 (localhost), Port: 3306

Yes, it matches the config file:
<img width="462" height="269" alt="image" src="https://github.com/user-attachments/assets/696c4a91-05dc-4bc6-848d-a6b24f933bec" />

3. Are there any errors or warnings in the log?
No:

<img width="695" height="315" alt="image" src="https://github.com/user-attachments/assets/c3091ba8-3d08-4cc0-9e1a-47c6fd1768e5" />

### Task 10: Connect to MariaDB and run verification queries

<img width="558" height="129" alt="image" src="https://github.com/user-attachments/assets/f892cb9b-f236-4851-8a7d-2fc2679f0ca3" />

<img width="693" height="386" alt="image" src="https://github.com/user-attachments/assets/a8a0f7b3-17f6-4ff7-a4d3-0db1d4222e89" />

<img width="421" height="102" alt="image" src="https://github.com/user-attachments/assets/56ebe10f-7ad5-4357-8014-29174ca06552" />

1. Paste the output of SHOW DATABASES;. What databases are present after a fresh
install? Which of these are system databases and which are potentially unsafe?

<img width="239" height="136" alt="image" src="https://github.com/user-attachments/assets/227f36ba-7caa-4a47-a6c2-186bb1b22cfe" />

```
SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.001 sec)
```
information_schema, mysql, performance_schema and sys are databases present after a fresh install

Don't believe any are unsafe as they are required for operations. 

2. Paste the output of the SELECT user, host, plugin... query. How many user
accounts exist? Are there any anonymous (”) users?

```
SELECT user, host, plugin, authentication_string FROM mysql.user;
+-------------+-----------+-----------------------+-----------------------+
| User        | Host      | plugin                | authentication_string |
+-------------+-----------+-----------------------+-----------------------+
| mariadb.sys | localhost | mysql_native_password |                       |
| root        | localhost | mysql_native_password | invalid               |
| mysql       | localhost | mysql_native_password | invalid               |
+-------------+-----------+-----------------------+-----------------------+
```
3 user accounts, nothere are no anonymous users.

3. What authentication plugin does the root account use? Why is unix_socket authentication more secure than a password for the root account in this context?

Root uses mysql_native_password auth plugin. unix_socket is a lot more secure as if someone gaines access to the password for your root account they have access to all your databases. 

## Part 5: Test Desired State Enforcement

### Task 11: Simulate configuration drift and observe Puppet repair it

<img width="613" height="107" alt="image" src="https://github.com/user-attachments/assets/e8180395-4a80-4505-b11d-0dbed505db5e" />

<img width="613" height="107" alt="image" src="https://github.com/user-attachments/assets/27421c3f-a3ee-4aef-96d4-371f4c0c0bef" />

<img width="695" height="241" alt="image" src="https://github.com/user-attachments/assets/5c2f7687-4efb-4737-bd36-43c4fcff968b" />

<img width="610" height="93" alt="image" src="https://github.com/user-attachments/assets/9df00374-3692-4afa-ab00-bb4b1720ef91" />

<img width="565" height="59" alt="image" src="https://github.com/user-attachments/assets/9693478d-c676-4b2c-a018-696c8df7c218" />

<img width="694" height="345" alt="image" src="https://github.com/user-attachments/assets/1785ff57-3dea-4be7-ad04-bdecac9d1861" />


1. When you stopped the service and ran Puppet, what did the agent output show? Did
it restart the service?

```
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
Info: Applying configuration version '1773692697'
Notice: /Stage[main]/Mariadb::Service/Service[mariadb]/ensure: ensure changed 'stopped' to 'running  ' (corrective)
Info: /Stage[main]/Mariadb::Service/Service[mariadb]: Unscheduling refresh on Service[mariadb]
Notice: Applied catalog in 1.56 seconds
```
Yes, it started the service again: `changed 'stopped' to 'running  '`

2. When you changed max_connections, did Puppet restore the original value? Paste
the relevant agent output lines.

Yes it did

```
Notice: /Stage[main]/Mariadb::Config/File[/etc/mysql/mariadb.conf.d/50-server.cnf]/content: content   changed '{sha256}67db9de02360c843bfdd237e46173a12a6ca2ce284c5c927a2c5130bee6408c0' to '{sha256}5c9  64fe707c3ec74c1bd504ac9e060f6b983c45d525a52fabaef2cd22e54f22f' (corrective
```


3. Did Puppet restart MariaDB after restoring the config? Which relationship in the
manifests caused this? Trace the chain: config file change → which arrow in init.pp? →
service refresh.
```
        #Notification: when config changes, trigger a service refresh
        Class['mariadb::config']
        ~> Class['mariadb::service']
}
```
The config caused the service to reload

4. Consider a real-world scenario: a DBA manually increases max_connections to cope
with a load spike at 2 AM. The next Puppet run at 3 AM reverts it. What processes or
Puppet features would you use to prevent this while still managing the config file with
Puppet?

Edit the config on mgmt server so it is persistent so that puppet des not override the config. Manually changing the config is not advised. 