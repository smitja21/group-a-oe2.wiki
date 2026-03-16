> [!NOTE]
> [Ticket #21: Deploy Puppet Infrastructure and Implement Initial Configuration](https://request.op-bit.nz/Ticket/Display.html?id=21) \
> Referred to by: \
> [Ticket #27: Configuring puppet on mgmt server](https://request.op-bit.nz/Ticket/Display.html?id=27)

> [!IMPORTANT] 
> This page needs formatting.

## Section 1

1. Verify Ubuntu Version
<img width="239" height="89" alt="image" src="https://github.com/user-attachments/assets/6f44ea35-bbbb-4f48-b50b-617d0fda2d48" />

<img width="340" height="114" alt="image" src="https://github.com/user-attachments/assets/6b909eb5-9309-44a8-8721-e4f080f08033" />

db-a on Ubuntu 24.04.3 LTS

<img width="241" height="88" alt="image" src="https://github.com/user-attachments/assets/21bb5810-5d77-43a7-835b-4212071cbe71" />

<img width="243" height="87" alt="image" src="https://github.com/user-attachments/assets/4e39fcf6-db4d-4d08-ad24-77ca4870bc18" />


Task 2: Verify and Set Hostnames

<img width="519" height="115" alt="image" src="https://github.com/user-attachments/assets/250b867c-2da8-4e9e-90f3-fb35eaa891c1" />

Set hostname on mgmt server

<img width="515" height="150" alt="image" src="https://github.com/user-attachments/assets/b97fa71a-88ef-4526-9af7-7d88e0e36064" />

Set hostname on db server

<img width="530" height="133" alt="image" src="https://github.com/user-attachments/assets/d1c7a773-3c2a-4953-bb0d-9a98fe851473" />

Set hostname on backup server

<img width="527" height="109" alt="image" src="https://github.com/user-attachments/assets/26f786f0-afc4-44e8-9737-66b2802ea3e8" />

Set hostname on app server


***


## Section 2: Installing and Configuring the Puppet Server

Installed putty

<img width="757" height="166" alt="image" src="https://github.com/user-attachments/assets/bfcf92d2-e8d5-45f6-9715-ed7031bee566" />

<img width="762" height="277" alt="image" src="https://github.com/user-attachments/assets/918a971d-b365-4b39-af29-a94929013612" />

Had to set a symbolic link to allow the command to be able to be ran. 

Setup config:

<img width="814" height="330" alt="image" src="https://github.com/user-attachments/assets/f3240141-48af-4914-ac90-0bc631f55c2f" />

### Task 8: Create the Initial site.pp Manifest

<img width="699" height="175" alt="image" src="https://github.com/user-attachments/assets/1023e4ab-ead1-4dd4-8ff3-fd80bf951a58" />

Run ls-laR /etc/puppetlabs/code/environments/production/ and document the
directory structure. What is the purpose of the environments/production/ path?
What does the word “production” signify in Puppet’s environment model?

<img width="529" height="417" alt="image" src="https://github.com/user-attachments/assets/96ba1c30-52c9-4c72-be5c-c097dd7120cd" />

The purpose of the path is where we will save the production config, production is the default location for the config. 

### Task 9: Start and Enable the Puppet Server

<img width="830" height="493" alt="image" src="https://github.com/user-attachments/assets/f9d1609d-f525-49d9-997a-05ce42b60b94" />

Appears to be working fine

### Task 10: Test the Server’s Local Agent
<img width="560" height="168" alt="image" src="https://github.com/user-attachments/assets/d071ce65-e696-4c6c-9a7c-5b0209d20d4f" />

I did have issues due to a copy and paste issue but was fine after typed out command

a line with the SSL key and CSR lines didn't appear below shows the certificate, and this time we signed the db-a cert.

<img width="835" height="123" alt="image" src="https://github.com/user-attachments/assets/5789c5f9-967c-4128-ae09-eac513aa49a9" />


***


## Section 3

11. Install the Puppet Agent on the db-x Server

<img width="497" height="108" alt="image" src="https://github.com/user-attachments/assets/7ec28447-274e-49a8-94ac-98b8ca675ca7" />

12. Configure the db-a Agent

<img width="483" height="200" alt="image" src="https://github.com/user-attachments/assets/73536f67-8b7b-4705-ba4c-d471c6898e01" />

13. Trigger the First Agent Run and Generate the Certificate Signing Request

<img width="560" height="206" alt="image" src="https://github.com/user-attachments/assets/c1eb6072-eca0-40e2-8acf-eb9a2a3e34cb" />

14. Sign the Agent Certificate on the Management Server

<img width="560" height="238" alt="image" src="https://github.com/user-attachments/assets/56c85366-337b-4b8f-b18c-7270e7942fd2" />

15. Verify the Agent Connects Successfully

<img width="561" height="266" alt="image" src="https://github.com/user-attachments/assets/d848e256-417c-42ed-8992-cf22bfe5ae71" />

- Explain in your own words what happens between the agent generating a private key and the first successful catalog application. What is the role of the Puppet CA?
  - The agent will generate the private key and sends a request (certificate signing request) to the server with its FQDN.
  - Either manually through a human's action or the autosign policy on the master, the request will be verified before it is signed.
  - The Puppet CA (certificate authority) authorises certificates.
- Why does the puppet require manual certificate signing by default? What are the risks of enabling autosigning for all agents?
  - It is a security precaution. The person can verify the certificate request by the fingerprint as an extra precaution, in case an attacker has a legitimate certname, where autosigning would overlook this as it is only verifying the certname.
- What command would you run to revoke the certificate of a node that has been decommissioned? Why is revoking (not just deleting) the certificate important?
  - sudo puppetserver ca revoke --certname [certname]
  - Revoking returns that certname back to no longer trusted


16. Connect remaining agents

<img width="560" height="180" alt="image" src="https://github.com/user-attachments/assets/98d2b47f-2116-4eb1-8968-da2ed2de9429" />

## Section 4: Writing Your First Manifest — Package Management

Removed Vim on db-a

<img width="569" height="360" alt="image" src="https://github.com/user-attachments/assets/ac9f273a-291d-44f7-a910-1db0fa9a4820" />

<img width="807" height="200" alt="image" src="https://github.com/user-attachments/assets/3c5be611-367e-4f00-b1e1-f5c83e09ca1d" />

Installed Vim:

<img width="604" height="229" alt="image" src="https://github.com/user-attachments/assets/1c64bea7-a5d7-4b5d-a95a-ed91d925f4e9" />

(a) Run the agent a second time on db-x without removing vim again. Paste the
output. How many resources were changed? What does this tell you about idempotency
in Puppet?

Didn't change any resources, means it must know that vim is already installed so doesn't install it again

<img width="527" height="169" alt="image" src="https://github.com/user-attachments/assets/568024ed-cf4c-46f8-9e26-86fe7acf104d" />


(b) What happens if you manually remove vim again between agent runs? Does Puppet
detect and correct this without any human intervention? Demonstrate this.

<img width="666" height="603" alt="image" src="https://github.com/user-attachments/assets/cedfd033-4ec0-4807-a70b-0abacc29461b" />


Yes, after removing vim and rerunning the command, it syncs the catalogue and adds vim back after it is removed. 