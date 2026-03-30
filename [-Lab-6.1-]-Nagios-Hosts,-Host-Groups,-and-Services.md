> [!NOTE] 
> [#57: Nagios Hosts, Host Groups, and Services](https://request.op-bit.nz/Ticket/Display.html?id=57)


## Part 1: Complete the Host Inventory

### Task 1: Verify your current host state

<img width="555" height="360" alt="image" src="https://github.com/user-attachments/assets/13abe91b-ff62-4ac2-9d32-cfa7bc5d64f6" />

Checking what nagios_host resources are already in config.pp

<img width="561" height="453" alt="image" src="https://github.com/user-attachments/assets/0cdfcffc-a8b9-4603-aeec-c02b307baf36" />

What has Puppet already written to the hosts file


<img width="562" height="157" alt="image" src="https://github.com/user-attachments/assets/ecb96943-a6b0-44a4-bde2-3a4b523bfa1a" />

How many hosts does Nagios currently know about

How many hosts are currently defined? List their names: Which hosts are missing from Nagios monitoring?

There are 3 hosts - localhost, mgmt-a.oe2.org.nz, db-a.oe2.org.nz

We are missing, backup-a and app-a

### Task 2: Add all four hosts to config.pp

Look at the four nagios_host blocks above. Every one is identical except for the hostname
and alias. In software engineering this violates the DRY (Don’t Repeat Yourself)
principle. What problems could arise if you had 20 hosts and needed to change
notification_interval from 30 to 15?

It would be hard to maintain. A lot of donkey work and repeated code to have to edit. You would have to edit that value 20 times. 

### Task 3: Refactor with a Puppet defined type

<img width="518" height="491" alt="image" src="https://github.com/user-attachments/assets/4b57549d-ac89-4964-bfb1-dbd2d4683218" />

refactored config.pp

<img width="536" height="358" alt="image" src="https://github.com/user-attachments/assets/dd6715d5-bd82-4a0f-a59c-86b5d9be1789" />

defined resource type in monitored_host.pp

<img width="562" height="599" alt="image" src="https://github.com/user-attachments/assets/0d71d27e-5e07-4c03-9f53-c6df3f9f8e90" />

Validated .pp files changed and applied puppet conifg

<img width="559" height="135" alt="image" src="https://github.com/user-attachments/assets/61cd56e7-2bf8-4a6a-a180-29ded6da1558" />

all 4 hosts appear

<img width="567" height="726" alt="image" src="https://github.com/user-attachments/assets/598edde2-90e1-4019-a5b5-79536245d6bb" />

Validate Nagios understands the config
