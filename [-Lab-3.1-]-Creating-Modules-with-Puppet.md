> [!NOTE]
> [Ticket #28: Deploy Puppet Modules for Sudo and MOTD Configuration](https://request.op-bit.nz/Ticket/Display.html?id=28)

# Build the sudo Module

## Task 1: Verify prerequisites

<img width="820" height="342" alt="image" src="https://github.com/user-attachments/assets/0c3134b6-9a91-4b53-93ec-d5dfee4508d7" />

_everything is functional_

sudo puppet config print modulepath

```group-a@mgmt-a:~$ sudo puppet config print modulepath
/etc/puppetlabs/code/environments/production/modules:/etc/puppetlabs/code/modules:/opt/puppetlabs/puppet/modules
group-a@mgmt-a:~$
```

<img width="408" height="47" alt="image" src="https://github.com/user-attachments/assets/02eeece1-f4d5-42a3-a501-dc276673a5d1" />

## Task 2: Create the module directory structure

<img width="858" height="240" alt="image" src="https://github.com/user-attachments/assets/c14374fa-5fdb-4aaf-827d-a53a22210af6" />

## Task 3: Write the init.pp manifest

<img width="844" height="363" alt="image" src="https://github.com/user-attachments/assets/6a545e91-0192-41c6-8cc5-36eca2681882" />


## Task 4:

1. Copy the current sudoers file from the server

<img width="930" height="961" alt="image" src="https://github.com/user-attachments/assets/3bc2dacc-c683-4969-b0d1-0931992018ed" />

_Puppet originally has only permission to read._

2. Allow the puppet agent to read and write but not execute 

<img width="580" height="177" alt="image" src="https://github.com/user-attachments/assets/8ba1eb6d-733b-42a4-bef4-3234a49435fc" />

<img width="946" height="618" alt="image" src="https://github.com/user-attachments/assets/d5131180-6272-4564-9116-e34d97b3926b" />

3. Run `find $MODPATH/sudo`

```
group-a@mgmt-a:~$ find $MODPATH/sudo
/opt/puppetlabs/puppet/modules/sudo
/opt/puppetlabs/puppet/modules/sudo/templates
/opt/puppetlabs/puppet/modules/sudo/manifests
/opt/puppetlabs/puppet/modules/sudo/manifests/init.pp
/opt/puppetlabs/puppet/modules/sudo/files
/opt/puppetlabs/puppet/modules/sudo/files/etc
/opt/puppetlabs/puppet/modules/sudo/files/etc/sudoers
group-a@mgmt-a:~$
```

4. Open site.pp and inlude sudo

<img width="800" height="184" alt="image" src="https://github.com/user-attachments/assets/28ea3a64-c5f2-4616-af1c-fe069660b090" />

5. on the database server, manual agent run

<img width="609" height="278" alt="image" src="https://github.com/user-attachments/assets/0a6eef22-e065-4d9a-b4da-30ad68959fd1" />


***


## Part 2: Understanding Templates -- From Static to Dynamic

1. Run sudo facter

> This will need a symbolic link for the command to work

<img width="857" height="777" alt="image" src="https://github.com/user-attachments/assets/5d53dc1b-3a68-469a-bdfa-20884468a5db" />

_This provides information/facts about the mode to the puppet server_

<img width="375" height="167" alt="image" src="https://github.com/user-attachments/assets/0156a834-a013-4f42-97b8-b6199c6a5970" />

_Facts in puppet code use dot notation in facter_

### Task 5: Explore facts on the agent nodes

1. SSH into db-a and run facter
> pipe to less for shortened information `sudo facter | less`

2. Record the values of some facts from db-a
```
db-a
networking.hostname = db-a
networking.fqdn = db-a.oe2.org.nz
networking.ip = 10.2.0.7
os.distro.description = Ubuntu 24.04.4 LTS
processors.count = 2
```

3. `sudo facter` on app-a. Are the `networking.hostname` and `networking.ip` facts different? What about `os.distro.description`?

For the facter command to be functional, each server needs the symbolic link: `sudo ln -s /opt/puppetlabs/bin/facter /usr/local/bin/facter`

on app-a:
networking.hostname, is app-a - Different.

networking.ip, is 10.2.0.5 - Different 
 
While the os.distro,description is the same as db-a: Ubuntu 24.04.4 LTS 

### Task 6: Create the motd module using an ERB template

1. Create the module structure then create the ERB template

<img width="800" height="245" alt="image" src="https://github.com/user-attachments/assets/35c992e1-916b-4779-991e-35255b5d131b" />

2. Create init.pp for the motd module

<img width="910" height="314" alt="image" src="https://github.com/user-attachments/assets/04fe35f9-d361-4452-9179-3959b1421548" />


### Task 7: Apply the motd module to all nodes

1. `inlude motd` to every node in `site.pp`

<img width="800" height="394" alt="image" src="https://github.com/user-attachments/assets/c426dc10-4363-469d-a37f-76a663e85ff2" />


2. Trigger manual agent run on db-a and app-a

<img width="984" height="248" alt="image" src="https://github.com/user-attachments/assets/bf2c4050-0bf1-48ca-83cd-15d1835acb84" />

<img width="650" height="290" alt="image" src="https://github.com/user-attachments/assets/37b16b4d-a309-4206-bfbb-56cd265bb18e" />

3.1. What is the difference between content of `etc/motd` db-a and app-a

```
group-a@db-a:~$ cat /etc/motd
########################################################
# db-a
# IP Address : 10.2.0.7
# OS : Ubuntu 24.04.4 LTS
#
# This system is managed by Puppet.
# Unauthorised access is prohibited.
# Do not edit /etc/motd manually - changes will be
# overwritten on the next Puppet run.
########################################################
group-a@db-a:~$
```


```group-a@app-a:~$ cat /etc/motd
########################################################
# app-a
# IP Address : 10.2.0.5
# OS : Ubuntu 24.04.4 LTS
#
# This system is managed by Puppet.
# Unauthorised access is prohibited.
# Do not edit /etc/motd manually - changes will be
# overwritten on the next Puppet run.
########################################################
group-a@app-a:~$
```


Difference is hostname and IP address

3.2


```group-a@db-a:~$ sudo puppet agent --no-daemonize --verbose --onetime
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
Info: Applying configuration version '1773088411'
Notice: /Stage[main]/Motd/File[/etc/motd]/content: content changed '{sha256}b5209a74f1c3e0797f17f8126f533972e842e41df157efdda4783acc87812421' to '{sha256}ebce86c4b9a5652775e0f3d77894b5e9aecf45b0fd31d54cb72a450efad52ed6' (corrective)
Notice: Applied catalog in 0.53 seconds
group-a@db-a:~$
```

 
Has reapplied config:


```group-a@db-a:~$ cat /etc/motd
########################################################
# db-a
# IP Address : 10.2.0.7
# OS : Ubuntu 24.04.4 LTS
#
# This system is managed by Puppet.
# Unauthorised access is prohibited.
# Do not edit /etc/motd manually - changes will be
# overwritten on the next Puppet run.
########################################################
group-a@db-a:~$
```


3.3. What does this say about how puppet enforces the desired state?

It dynamically checks the system and correcting any differences between the config and its current state

***

## Part 3: Expand to All Nodes

### Task 8: Register all agents with the Puppet Server

1. Ensure certificates requests have been signed between agents to allow for communication.

<img width="555" height="332" alt="image" src="https://github.com/user-attachments/assets/e2b55fee-4509-4f0b-a003-d32ab794afb3" />

### Task 9: Add the sudo module to remaining Linux nodes

1. Apply the `include sudo` on each node in site.pp

<img width="692" height="612" alt="image" src="https://github.com/user-attachments/assets/25e8d8de-cabe-4692-9e39-d99ffe4d5e3a" />

2. Complete this table after running on all four nodes:

| Node | Sudo Applied | MOTD Applied | Errors |
|:---:|:---:|:---:|:---:|
| db-a | Applied | Applied | N/A |
| app-a | Applied | Applied | N/A |
| backup-a | Applied | Applied | N/A |
| mgmt-a | Applied | Applied | N/A |

### Task 10: Deliberately break and repair a managed resource

1. Manually corrupt the sudoers file by simulating a misconfiguration of permissions
2. Run puppet agent again
3. Check permissions again

<img width="677" height="484" alt="image" src="https://github.com/user-attachments/assets/67740edc-cce1-42a7-b47b-e615b1797fcb" />

1. What did puppet do to the sudoers file


```
group-a@db-a:~$ sudo puppet agent --no-daemonize --verbose --onetime
sudo: /etc/sudoers is world writable
sudo: error initializing audit plugin sudoers_audit
group-a@db-a:~$ sudo puppet agent --no-daemonize --verbose --onetime
[sudo] password for group-a:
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
Info: Applying configuration version '1773094334'
Notice: Applied catalog in 0.45 seconds
group-a@db-a:~$ ls -l /etc/sudoers
-r--r----- 1 root root 1671 Mar  9 19:59 /etc/sudoers
group-a@db-a:~$
```

2. Try a different break on db-a

<img width="729" height="461" alt="image" src="https://github.com/user-attachments/assets/6b557641-d337-46fd-b227-006377bc11bf" />

3. When might this behaviour be useful and when might it be problematic?

It would be useful in scenarios where unintentional changes are made in other servers like db-a which are then overwritten. In other scenarios, when a change was required and they had no permission/access to the management server, it would be problematic because their changes would be overwritten.

## Part 4: Refactor with a Default Node and Common Class

### Task 11: Use a common class to group shared modules

1. in init.pp, add a module

<img width="653" height="173" alt="image" src="https://github.com/user-attachments/assets/87c50f27-4652-4fd1-b9bc-a528313ef8c5" />

2. in site.pp the nodes can be simplified by only including the common module that contains the other modules

<img width="703" height="621" alt="image" src="https://github.com/user-attachments/assets/4a61d2cf-d1e4-4443-8478-11466d496d75" />

3. Run the agent on all nodes again 

<img width="854" height="682" alt="image" src="https://github.com/user-attachments/assets/46aa5484-5bae-417f-922f-6da7beff2b32" />

> [!IMPORTANT]
> `$MODPATH` only saves for the current session, so put it in `.bashrc` so `$MODPATH` transfers between sessions.

<img width="769" height="280" alt="image" src="https://github.com/user-attachments/assets/aeb69050-f373-412b-8bdd-a5151a7f579b" />
<img width="752" height="816" alt="image" src="https://github.com/user-attachments/assets/63142831-3cf9-43ba-8452-2c481df35528" />

_The issue was that without `$MODPATH`, the common module was saved in the wrong directory_

1. If you needed to add a new module (e.g. include ntp) to every node, how many files do you need to edit with the refactored structure vs the original?

In the original it would be four nodes (five if you include the default). Using the efficient refactored structure, only one node (the common module) needs the include ntp because the other nodes already use include common.

2. What is the purpose of node default in site.pp? Under what circumstances would a node match the default block?

If a node is not manually specified, then it will still use common module.

3. What potential risk exists in automatically applying the default node definition to every unknown node? How might you mitigate this in a production environment?

For example, if `include sudo` is included in a module and then is applied in the default node, then any unknown node will now have superuser permissions. 


