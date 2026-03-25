> [!NOTE] 
> [#51: Nagios Troubleshooting & HTTPS](https://request.op-bit.nz/Ticket/Display.html?id=51)

## Part 1: Systematic Diagnostic Workflow

### Task 1: Establish a working baseline before making changes

1. Check the service states

<img width="687" height="91" alt="image" src="https://github.com/user-attachments/assets/c4d1ac96-fea6-47a5-bc00-3fecfdf4c3a7" />

2. Check the current file permissions in `/etc/nagios4/`

<img width="562" height="204" alt="image" src="https://github.com/user-attachments/assets/64ab103a-db0b-449d-b36e-dad73cafefbd" />

3. Check the puppet module state

<img width="790" height="172" alt="image" src="https://github.com/user-attachments/assets/0f7ffb34-a377-48e9-bd0c-d41a35033016" />

4. Check apache modules loaded

<img width="636" height="159" alt="image" src="https://github.com/user-attachments/assets/3dc13116-0307-483f-ab2a-acbb1cf74b93" />

Output of `ls -la /etc/nagios4/` 

Root has both read and write permissions as the owner, but group and others only have read permissions for the apache.conf, cgi.cfg, nagios.cfg.

nagios has read and write permissions as the owner, but only group can read, and others have no access to htdigest.users. Same applies for www-data but for httpasswd.users.

```
group-a@mgmt-a:~$ ls -la /etc/nagios4/.
total 104
drwxr-xr-x   5 root     root      4096 Mar 23 20:41 .
drwxr-xr-x 118 root     root     12288 Mar 23 20:47 ..
-rw-r--r--   1 root     root      1952 Jul 29  2024 apache2.conf
-rw-r--r--   1 root     root     13704 Jul 29  2024 cgi.cfg
drwxrwxr-x   2 root     puppet    4096 Mar 23 21:13 conf.d
-rw-r-----   1 nagios   www-data     0 Mar 23 19:57 htdigest.users
-rw-r-----   1 www-data www-data    50 Mar 23 20:34 htpasswd.users
-rw-r--r--   1 root     root     45997 Jul 29  2024 nagios.cfg
drwxr-xr-x   2 root     root      4096 Mar 23 19:57 objects
-rw-r-----   1 root     nagios    1308 Jul 29  2024 resource.cfg
drwxr-xr-x   2 root     root      4096 Mar 23 19:57 stylesheets
group-a@mgmt-a:~$
```

Does the current sudo puppet agent -test -noop produce any errors? \
<img width="857" height="340" alt="image" src="https://github.com/user-attachments/assets/2520ff49-506c-47b1-873b-0211d8294a7c" /> \
_No errors_

### 1.3 Enforce Authentication for All Access

<img width="937" height="870" alt="image" src="https://github.com/user-attachments/assets/20914ff8-8f45-4dd6-aeec-860aef0d087f" />

Authtype Digest will hash the credentials (both user and password) for added security.

### 1.4 Enable Nagios Internal Authentication

Edit CGI configuration file in `/etc/nagios4/cgi.cfg` and set `use_authetication=`

<img width="941" height="789" alt="image" src="https://github.com/user-attachments/assets/525a704a-fb7a-484d-9a86-5baa3409c460" />

1.5 Apply the changes

<img width="1080" height="2400" alt="image" src="https://github.com/user-attachments/assets/463c529a-febe-4afe-a3eb-8780b402a2fb" /> \
_Shows that the authentication is working if the website is accessed without verifying credentials/login_

## Part 2: Expanding Monitoring with Service Checks

### Task 2: Add SSH and HTTP service checks for db-a

1. In config.pp for nagios, inside of the nagios::config class and after nagios_host

<img width="943" height="945" alt="image" src="https://github.com/user-attachments/assets/60566f65-30e3-4562-9b69-4509357ea45d" />

| nagios_service attribute | explaination |
|:---:|:---:|
| host_name | which host this service belongs to |
| service_description| label shown in Nagios web |
| target | the file that writes the service definition into |
| check_command => 'check_ssh' | runs against the host |
| notification_options => 'w,c,r' | w = warning, c = critical, r = recovery |

2.  Apply the updated module and verify

<img width="935" height="621" alt="image" src="https://github.com/user-attachments/assets/91ba47ab-4cec-4a1e-a07a-b70501bd89b4" />

3. Validate the complete Nagios config

<img width="935" height="991" alt="image" src="https://github.com/user-attachments/assets/2ee4d7ea-3ec1-42c5-8075-a9fa59dab3b1" />

4. Manually test the SSH check plugin

<img width="736" height="73" alt="image" src="https://github.com/user-attachments/assets/b84a433c-5504-4ce4-b38e-601718b29495" />

Stop SSH on db-a `sudo systemctl stop ssh`

<img width="1080" height="2400" alt="image" src="https://github.com/user-attachments/assets/a257914d-1215-45d9-a9f8-8db779746e13" />

## Part 4: Securing the Web Interface with HTTPS

In HTTP, the nagiosadmin password is transmitted in cleartext on every request.

### Task 3: Verify your group domain resolves to your server

1. Paste the output of dig group-a.op-bit.nz +short and curl -s ifconfig.me. Do the IP addresses match?
`group-a@mgmt-a:~$ dig $GROUP_DOMAIN +short
20.211.30.149
group-a@mgmt-a:~$ curl -s ifconfig.me
20.211.30.149group-a@mgmt-a:~$
`
Yes, they match.

#### Task 4: Configure Apache with your group ServerName 
Apache must know the canonical hostname.

1. Ensure the puppetlabs-stdlib module is installed

<img width="652" height="145" alt="image" src="https://github.com/user-attachments/assets/53be7b7a-3fda-43a9-8b95-8e52c0c918e9" />

2. Add the ServerName to config.pp

<img width="919" height="354" alt="image" src="https://github.com/user-attachments/assets/78189231-e536-4c2f-891b-2bdf23af4fe7" />

3. Apply and verify

<img width="666" height="106" alt="image" src="https://github.com/user-attachments/assets/d3e73a8c-78e8-4b73-9c91-52adbd800dbc" />

### Task 5: Install certbot and test with a dry run 
Let's encrypt enforces a rate limit of 5 failed certificate requests per domain per hour. Staging dry-run uses a rate limited environment.

1. First, check if it's installed

<img width="305" height="54" alt="image" src="https://github.com/user-attachments/assets/cb8148c9-b125-4316-a4c7-9eb08adf1c76" />

2. Dry run against Let's Encrypt staging server

<img width="698" height="381" alt="image" src="https://github.com/user-attachments/assets/48669d02-5a8f-4d74-adfc-1ea0a4621747" />

### Task 6: Obtain the certificate and enable HTTPS
Apache plugin configures Apache's virtual host automatically

<img width="641" height="118" alt="image" src="https://github.com/user-attachments/assets/73bb5f9a-9edd-4e83-8ab5-1abe25e9fc3b" />

[https://group-a.op-bit.nz/nagios4](https://group-a.op-bit.nz/nagios4)

### Task 7: Enforce certificate renewal via Puppet

1. Inside of nagios::service 

<img width="946" height="335" alt="image" src="https://github.com/user-attachments/assets/c704900e-84bf-4540-b4e5-bd40c8580770" />


