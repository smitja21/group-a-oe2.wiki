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


# Part 2: Understanding Templates -- From Static to Dynamic

1. Run sudo facter

> This will need a symbolic link for the command to work

<img width="857" height="777" alt="image" src="https://github.com/user-attachments/assets/5d53dc1b-3a68-469a-bdfa-20884468a5db" />

_This provides information/facts about the mode to the puppet server_

<img width="375" height="167" alt="image" src="https://github.com/user-attachments/assets/0156a834-a013-4f42-97b8-b6199c6a5970" />

_Facts in puppet code use dot notation in facter_

## Task 5: Explore facts on the agent nodes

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

