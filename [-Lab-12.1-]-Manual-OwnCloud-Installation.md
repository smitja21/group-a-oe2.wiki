# Part 1: Prepare the Database on db-a

<img width="649" height="178" alt="image" src="https://github.com/user-attachments/assets/7a06595a-c043-491e-87c3-9dd2e17a2c1b" />

Create database

## Task 2: Make sure MariaDB listens for app-a, not just localhost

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

### Part 1 verification

<img width="258" height="173" alt="image" src="https://github.com/user-attachments/assets/19c1cd00-08b5-4fde-9bb0-f4d78352e3a4" />

<img width="514" height="127" alt="image" src="https://github.com/user-attachments/assets/18a52398-d3cc-48a9-9e9f-aac825fd87b5" />

<img width="677" height="469" alt="image" src="https://github.com/user-attachments/assets/65da076d-6458-43ab-8cd5-77385f22da3b" />

# Part 2: Install PHP 8.2 and Apache

<img width="522" height="200" alt="image" src="https://github.com/user-attachments/assets/a5200323-61fc-4512-bda2-08c461b331ad" />

Added PHP repo was followed by `sudo apt update`

## Task 4: Install PHP 7.4 with all extensions OwnCloud requires

<img width="800" height="253" alt="image" src="https://github.com/user-attachments/assets/f4775dca-cc54-43f9-a662-a3011f5312b7" />

### 3.3 Set PHP 7.4 as the default

<img width="515" height="137" alt="image" src="https://github.com/user-attachments/assets/5740e3d1-08fc-4648-a574-a253c56d4bcf" />

## Task 5: Adjust PHP memory, upload, and post limits for OwnCloud

<img width="510" height="107" alt="image" src="https://github.com/user-attachments/assets/9a207a61-d82b-4ff3-9b8e-08e92da4abbb" />

## Task 6: Install Apache and enable required modules

<img width="736" height="347" alt="image" src="https://github.com/user-attachments/assets/533009d6-ebc9-433c-a276-33824d78657f" />

### Part 2 verification

<img width="477" height="93" alt="image" src="https://github.com/user-attachments/assets/99ab3acd-ec1c-4a95-88aa-076452645e75" />

<img width="258" height="63" alt="image" src="https://github.com/user-attachments/assets/3e8f0c40-69ff-4929-bae9-6e36c3ece0d2" />

<img width="619" height="60" alt="image" src="https://github.com/user-attachments/assets/96eef7c7-fb63-4538-8079-e866a0f7dbc3" />

<img width="887" height="409" alt="image" src="https://github.com/user-attachments/assets/78de8d05-7862-4a5c-a64b-087387b0cd28" />

# Part 3: Install OwnCloud

## Task 7: Add the repository and its signing key

<img width="800" height="98" alt="image" src="https://github.com/user-attachments/assets/4189a3a5-15d4-4570-ac82-f1bc55ae51e1" />

### 4.2 Install OwnCloud
<img width="427" height="122" alt="image" src="https://github.com/user-attachments/assets/4ca83578-2f6c-4889-9d40-3c11c2b69eb8" />

## Task 8: Create the OwnCloud virtual host configuration

<img width="646" height="291" alt="image" src="https://github.com/user-attachments/assets/4ba6a8cb-c786-4dd5-8a65-ee660b8e99cd" />

### 4.4 Enable the virtual host

<img width="365" height="185" alt="image" src="https://github.com/user-attachments/assets/6c8ed901-67dc-4b16-bd7f-0c7b36ab6e2e" />

## Task 9: Ensure the web server owns all OwnCloud files

<img width="543" height="63" alt="image" src="https://github.com/user-attachments/assets/6e2c2e11-9177-455e-b874-4100b6c971b4" />

### Part 3 verification

<img width="465" height="225" alt="image" src="https://github.com/user-attachments/assets/18500288-42a5-408c-ac4d-7ac4a05ab024" />

<img width="381" height="71" alt="image" src="https://github.com/user-attachments/assets/8a141888-a664-4955-ad96-4359afa3128c" />

<img width="932" height="826" alt="image" src="https://github.com/user-attachments/assets/d0704b7c-606e-4882-93b3-eea3b279cc14" />

## Task 10: Open OwnCloud and complete the wizard

<img width="554" height="589" alt="image" src="https://github.com/user-attachments/assets/1cddc684-fc02-4899-9312-60c5be755def" />

<img width="587" height="914" alt="image" src="https://github.com/user-attachments/assets/19b6fa36-a114-4a73-935b-e281c4a4d327" />

<img width="949" height="544" alt="image" src="https://github.com/user-attachments/assets/7bf953b8-dab1-4cc2-8cff-ded0d4cfc001" />

Task 11: Check the installation using OwnCloud’s command-line tool

<img width="610" height="136" alt="image" src="https://github.com/user-attachments/assets/fccccf89-77d9-4d12-9372-35dcdcab3e58" />

Task 12: Verify the installation works end-to-end

<img width="949" height="984" alt="image" src="https://github.com/user-attachments/assets/7d91306a-39c3-484f-a3a3-37eda6567ca7" />

Uploaded johnpork.jpg

<img width="564" height="188" alt="image" src="https://github.com/user-attachments/assets/eaa63e78-bc13-48e2-899e-b4d76d15ccb8" />

Appears there
