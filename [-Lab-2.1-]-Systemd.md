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
