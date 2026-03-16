## Part 1: Module Structure and Manifests

### Task 1: Verify prerequisites and create the module structure

<img width="559" height="314" alt="image" src="https://github.com/user-attachments/assets/f8420361-4f0e-4352-8bd2-59f488a7029f" />

> Note: we had to set the MODPATH based on our config location.

### Task 2: Write init.pp — the module entry point

<img width="563" height="286" alt="image" src="https://github.com/user-attachments/assets/bcf07a06-91e8-4db9-a4cb-06d6047eeede" />

### Task 3: Write install.pp

<img width="557" height="217" alt="image" src="https://github.com/user-attachments/assets/486e07bd-d6ce-41c8-b907-c28808bd2494" />

### Task 4: Write config.pp

### Task 5: Write service.pp

## Part 2: The Configuration File

### Task 6: Create the 50-server.cnf configuration file

## Part 3: Apply the Module

### Task 7: Add the mariadb module to db-x in site.pp

### Task 8: Run the Puppet agent on db-x

1. Which resources were applied and in what order? List them in sequence as they
appear in your agent run output.

2. The diff output in Figure ?? shows lines being added and removed from
50-server.cnf. What does this tell you about the file that was already on db-x before Puppet ran?

3. Run the agent a second time immediately. How many resources change? Why?

## Part 4: Verify the Installation

### Task 9: Verify the MariaDB service and version

1. What MariaDB version is installed on db-x?
2. What does sudo ss -tlnp | grep mariadb show? On which address and port is
MariaDB listening? Does this match the bind-address in the config?
3. Are there any errors or warnings in the log?

### Task 10: Connect to MariaDB and run verification queries

1. Paste the output of SHOW DATABASES;. What databases are present after a fresh
install? Which of these are system databases and which are potentially unsafe?
2. Paste the output of the SELECT user, host, plugin... query. How many user
accounts exist? Are there any anonymous (”) users?
3. What authentication plugin does the root account use? Why is unix_socket authentication more secure than a password for the root account in this context?

## Part 5: Test Desired State Enforcement

### Task 11: Simulate configuration drift and observe Puppet repair it

1. When you stopped the service and ran Puppet, what did the agent output show? Did
it restart the service?
2. When you changed max_connections, did Puppet restore the original value? Paste
the relevant agent output lines.
3. Did Puppet restart MariaDB after restoring the config? Which relationship in the
manifests caused this? Trace the chain: config file change → which arrow in init.pp? →
service refresh.
4. Consider a real-world scenario: a DBA manually increases max_connections to cope
with a load spike at 2 AM. The next Puppet run at 3 AM reverts it. What processes or
Puppet features would you use to prevent this while still managing the config file with
Puppet?

