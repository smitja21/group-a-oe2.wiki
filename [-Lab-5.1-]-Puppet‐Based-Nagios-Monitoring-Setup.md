> [!NOTE]
> [Ticket #38: Centralised Logging with Puppet](https://request.op-bit.nz/Ticket/Display.html?id=45)

# Part 1: Install the Puppet Nagios Plugin

## Task 1: Install the Puppet Nagios Core module on mgmt-a

Task 1: Install the Puppet Nagios Core module on mgmt-a

<img width="561" height="134" alt="image" src="https://github.com/user-attachments/assets/4b5a773b-5dd2-4d74-8a94-b5a0852137e9" />

<img width="373" height="165" alt="image" src="https://github.com/user-attachments/assets/e7baa175-9c12-412e-95e2-708e9da6a977" />

## Task 2: Create the module directory structure

<img width="535" height="138" alt="image" src="https://github.com/user-attachments/assets/87bf18f6-f01b-4887-8a75-4280f4432dfb" />

## Task 3: Write init.pp

<img width="513" height="235" alt="image" src="https://github.com/user-attachments/assets/f30c7f9a-8652-4583-8412-e373d12ceb86" />

## Task 4: Write install.pp

<img width="545" height="577" alt="image" src="https://github.com/user-attachments/assets/da54dd0d-ea4b-433f-a41b-4dca3e5d25b5" />

## Task 5: Apply the install class and verify

<img width="271" height="82" alt="image" src="https://github.com/user-attachments/assets/7145fbcc-3f97-455e-b744-bf6e9eddb4bd" />

Had an error was include was spelt with an s. Was resolved and worked as expected after

<img width="1038" height="314" alt="image" src="https://github.com/user-attachments/assets/677bb54a-749a-4d6d-84c5-3bdb309ad537" />

<img width="213" height="150" alt="image" src="https://github.com/user-attachments/assets/1df296e7-d48d-4107-94f2-6fa37f5a4ad7" />

Service and Config was yet to be setup, it needed to be commented out

<img width="213" height="150" alt="image" src="https://github.com/user-attachments/assets/12849b83-472f-487a-a471-050e86e057ab" />

<img width="854" height="59" alt="image" src="https://github.com/user-attachments/assets/43b66f71-5985-4fff-938b-0431303d8acb" />

1. Paste the output of id nagios. What UID was assigned? Note that Puppet did not
create this user — which command confirms that?

group-a@mgmt-a:~$ id nagios
uid=116(nagios) gid=126(nagios) groups=126(nagios)

UID stands for unique identifier

group-a@mgmt-a:~$ getent passwd nagios
nagios:x:116:126::/var/lib/nagios:/usr/sbin/nologin
group-a@mgmt-a:~$


Shows the user was created independently

2. Can you access http://<your-server-ip>/nagios4 in a browser? What do you
see? (You cannot log in yet — the password file does not exist.)

Was able to access but was required to skip ahead to task 8 and edit config to un restrict the ip

3. Was the a2enmod cgi exec resource applied? How can you tell from the agent run
output?

Was shown in logs when agent was ran. Where is shows that is was executed successfully

# 3.2 Phase 2: Config Class

## Task 6: Create the htpasswd.users file for the web interface

<img width="674" height="94" alt="image" src="https://github.com/user-attachments/assets/7d706409-8c83-40d2-be19-1da621274479" />

## Task 7: Copy the Nagios default config into the module

<img width="662" height="75" alt="image" src="https://github.com/user-attachments/assets/dc1c35da-2f1d-41db-bade-47e3d443fac3" />

## Task 8: Write config.pp

<img width="660" height="249" alt="image" src="https://github.com/user-attachments/assets/86cbcfaa-e156-4627-8e39-f14b0c71df4a" />

Task 9: Apply the config class and diagnose errors

<img width="1248" height="381" alt="image" src="https://github.com/user-attachments/assets/e9e1c086-4a25-4a98-b0f6-e88e20d720a5" />

After commenting out references to the service in the config.pp it then worked

<img width="528" height="32" alt="image" src="https://github.com/user-attachments/assets/1840d8eb-c1e7-419c-897e-163272e20cb0" />

<img width="458" height="31" alt="image" src="https://github.com/user-attachments/assets/265e1eb6-e55c-4c8b-9021-105a34f313a0" />

<img width="503" height="213" alt="image" src="https://github.com/user-attachments/assets/5d453f07-4a4e-44af-9840-22fcb4b5c96b" />

<img width="747" height="672" alt="image" src="https://github.com/user-attachments/assets/482e9dad-26af-4ae1-a432-1f082f257aec" />

Permission errors fixed above, by giving correct perms and adding nagios to the puppet group

sudo usermod -aG puppet nagios

1. Document the output of cat /etc/nagios4/conf.d/ppt_hosts.cfg. What did
Puppet generate? Does the syntax look like standard Nagios host definition format?

2. Run sudo nagios4 -v /etc/nagios4/nagios.cfg. This validates the Nagios configuration
without starting the daemon. Paste the final summary lines. Are there any
errors?

3. Why does the conf.d directory have group puppet rather than nagios or www-data?
Who writes files into this directory, and why does that determine the group ownership?

## Task 10: Write service.pp

<img width="669" height="180" alt="image" src="https://github.com/user-attachments/assets/235b228d-fc70-4dc1-bff6-94167f1bc3b5" />

## Task 11: Apply the complete module and verify

<img width="734" height="272" alt="image" src="https://github.com/user-attachments/assets/da0b631d-03d4-4877-be63-d59d6ae4d4c0" />

<img width="654" height="69" alt="image" src="https://github.com/user-attachments/assets/54a83205-ad72-4fd7-8b7d-5b2a20e57456" />





