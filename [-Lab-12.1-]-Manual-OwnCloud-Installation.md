## Part 1: Prepare the Database on db-a

<img width="649" height="178" alt="image" src="https://github.com/user-attachments/assets/7a06595a-c043-491e-87c3-9dd2e17a2c1b" />

Create database

## Task 2: Make sure MariaDB listens for app-x, not just localhost

<img width="479" height="51" alt="image" src="https://github.com/user-attachments/assets/bdf6a7c8-949f-43a8-934f-7fdca2bd7e19" />

Was already completed and done in the puppet config

## Task 3: Prove app-a can reach the database before touching the web tier

<img width="365" height="18" alt="image" src="https://github.com/user-attachments/assets/8ff3b769-b320-4551-a657-2a329f1b4403" />

Installing MariaDB client on app-a

<img width="420" height="194" alt="image" src="https://github.com/user-attachments/assets/ec34b19f-d8bf-42d2-b133-61ed8c15f1d1" />

Currently have a ufw rule on db-a which only allows inbound db traffic from the mgmt-a. 

<img width="426" height="48" alt="image" src="https://github.com/user-attachments/assets/76a4b839-8ebe-4d29-b678-4a4d2b082af7" />

Connection timed out because it being blocked

<img width="487" height="234" alt="image" src="https://github.com/user-attachments/assets/b4a779ef-c6f0-47b0-81bf-4d135504fb3a" />

Added rule to allow app-a to access db-a db

<img width="647" height="118" alt="image" src="https://github.com/user-attachments/assets/0e7f7407-fb5e-4066-9cc6-9dcbe5894b7b" />

Is connecting on `app-a.oe2.org.nz' rather than `app-a` which is what's defined as the host

<img width="895" height="372" alt="image" src="https://github.com/user-attachments/assets/29c82b49-efcf-4615-ab86-992daf805cfa" />

added 2nd user with the full host name

<img width="417" height="46" alt="image" src="https://github.com/user-attachments/assets/290817c3-05f7-43dd-874c-b44b5665c57b" />

Now works
