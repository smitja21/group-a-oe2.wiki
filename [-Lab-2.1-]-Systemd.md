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



## Task A: Your First Service — Hello World

<img width="446" height="175" alt="image" src="https://github.com/user-attachments/assets/ea9d1b64-2de8-4ede-8765-7b142c04d3f6" />

Testing output of script

<img width="745" height="457" alt="image" src="https://github.com/user-attachments/assets/617d3a20-2fc2-4eb5-a23f-84b202e53ab3" />

(a) Loaded — what does this line tell you? Where the service is located/that it exists and was loaded. If it's enabled or disabled on start up. The preset tells what the status should be by default. 

(b) Active — what state is the service in and since when? Active since Mon 2026-03-02 20:06:21 UTC

(c) Main PID — what is the process ID of hello.sh? 51581

(d) The log lines at the bottom — what do they show? That the hello word script is running if it is logging the systemd hello world message. 