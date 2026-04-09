> [!NOTE] 
> [#63: NRPE Remote Nagios Check](https://request.op-bit.nz/Ticket/Display.html?id=63)

Nagios Remote Plugin Executor (NRPE) is used for monitoring local system metrics like disk, load, users on remote infrastructure nodes.

## Part 1: Build the NRPE Puppet Module

### Task 1: Identify the correct disk device on each agent node

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/9237b16a-e2cd-434b-9f4e-ee20b1eb4890" />

**Run `df -h /` on db-a**
```
group-a@db-a:~$ df -hT
Filesystem     Type      Size  Used Avail Use% Mounted on
/dev/root      ext4       29G  2.7G   26G  10% /
tmpfs          tmpfs     2.0G     0  2.0G   0% /dev/shm
tmpfs          tmpfs     784M  1.0M  783M   1% /run
tmpfs          tmpfs     5.0M     0  5.0M   0% /run/lock
efivarfs       efivarfs  128M   26K  128M   1% /sys/firmware/efi/efivars
/dev/sda16     ext4      881M  115M  704M  15% /boot
/dev/sda15     vfat      105M  6.2M   99M   6% /boot/efi
/dev/sdb1      ext4      7.8G   28K  7.4G   1% /mnt
tmpfs          tmpfs     392M   12K  392M   1% /run/user/1001
group-a@db-a:~$
```

**Run `df -h /` on backup-a**

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/8750a0ba-afe7-46fa-8f36-415baacaec2d" />

**Check with ssh ap-a df -h  from mgmt-a**

```
group-a@mgmt-a:~$ ssh app-a df -h
group-a@app-a's password:
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        29G  2.4G   26G   9% /
tmpfs           2.0G     0  2.0G   0% /dev/shm
tmpfs           784M 1008K  783M   1% /run
tmpfs           5.0M     0  5.0M   0% /run/lock
efivarfs        128M   26K  128M   1% /sys/firmware/efi/efivars
/dev/sda16      881M  115M  704M  15% /boot
/dev/sda15      105M  6.2M   99M   6% /boot/efi
/dev/sdb1       7.8G   28K  7.4G   1% /mnt
tmpfs           392M   12K  392M   1% /run/user/1001
group-a@mgmt-a:~$
```
### Task 2: Create the NRPE module director structure

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/e4dfdaad-7c5a-4e3e-ad7a-b260c9b5b880" />


### Task 3: Write the install class

`sudo nano $MODPATH/nrpe/manifests/install.pp`

<img width="565" height="355" alt="image" src="https://github.com/user-attachments/assets/d3d8fc98-8966-404a-83cc-4eae9f13d3b0" />

### Task 4: Create the NRPE ERB configuration template

NRPE's configuration file `/etc/nagios/nrpe.cfg` must be managed by Puppet for consistent deployment across ndoes.

1. Download the base configuration file

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/e10a6c1a-418e-47dc-a34b-1658f5a9766e" />

2. Inspect the base file before modifying it

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/46a0ae07-4962-42f2-9eeb-de08fd312941" />

**_What value does `allowed_hosts` have in the downloaded file?_** \
The value in `allowed_hosts`are 127.0.01 and mgmt-a (mgmt-x in this image because it is a template)

**_What `command[]` entries already exist, and which ones are missing or need to be added?_** \
Missing partition sda15 and sda16

3. Copy the file into the module and convert it to a template


***


#### Change 1: Add a Puppet-managed header at the very top of the file

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/0b7d6d3c-7184-475d-8e2c-384eb2edffd0" />

#### Change 2: Update `allowed_hosts` to accept requests from mgmt-a only:

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/48441d98-7f61-4712-9fbb-fa49d0a936ff" />

#### Change 3: Confirm `dont_blame_nrpe` is set to 0

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/372b91ac-e24a-464c-af9f-365e715be817" />

#### Change 4: Confirm SSL is enabled (add if not already present)

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/5afa18dd-a0c7-4b5d-8dab-89357d1e53fa" />

#### Change 5: Add or update the four required command[] entries.

<img width="608" height="134" alt="image" src="https://github.com/user-attachments/assets/5f25d9dd-93a2-462f-9444-047c7704e593" />

***

4. Validate your template

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/677d8910-86e9-4c4c-8978-d6b4cb149cec" />





**_The template sets `dont_blame_nrpe=0`. Look up what happens when this is set to 1. What attack becomes possible? Why is keeping it 0 a security best practice even though it limits what Nagios can pass to check commands?_** \
According to the Nagios Support Knowledgebase, setting `dont_blame_nrpe` to 1 allows arguments to be received by external plugins. This is a security risk "due to possibilities of a malicious user finding a weakness and exploiting that weakness" [_NRPE - Configuring NRPE Commands To Accept Arguments_](https://support.nagios.com/kb/article/nrpe-configuring-nrpe-commands-to-accept-arguments-759.html)

**_The ERB header uses `<%= @facts['networking']['hostname'] %>`. When Puppet applies the template to db-a and then to app-a, what will this line produce in each generated nrpe.cfg? Why is this useful for auditing which server a config file came from?_** \



### Task 5: Write the config class

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/e0a34c35-8cd5-4b4c-8e5a-3064c89db42f" />
_NRPE configuration file (nrpe.cfg) may contain sensitive information, which is why the mode is 0640. Owner (root) rw, group (nagios) read only because the NRPE daemon process needs to read it, others have no access_

### Task 6: Write the service class

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/1abd4673-7519-4ca4-a69e-f23a5b77bcd5" />

### Task 7: Write init.pp

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/e663224b-9528-443f-ad91-d23c8e7c4c6a" />

### Task 8: Apply the NRPE module to the agent nodes
Do not include this in mgmt

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/1f3e2ce8-7f71-4173-8983-0a5253d2ee32" />

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/e2c24a91-2daf-4b0b-8750-582da40ee1b4" />
_After running `sudo puppet agent --no-daemonize --verbose --onetime` on db-a_

**_Paste the output of `sudo ss -tlnp | grep 5666_** \
```
group-a@db-a:~$ sudo ss -tlnp | grep 5666
LISTEN 0      5            0.0.0.0:5666      0.0.0.0:*    users:(("nrpe",pid=408361,fd=4))
LISTEN 0      5               [::]:5666         [::]:*    users:(("nrpe",pid=408361,fd=5))
group-a@db-a:~$
```

**_Run `sudo puppet agent --test --noop` on db-a. Does Puppet report any drift?_** \
```
group-a@db-a:~$ sudo puppet agent --test --noop
Info: Refreshing CA certificate
Info: CA certificate is unmodified, using existing CA certificate
Info: Refreshing CRL
Info: CRL is unmodified, using existing CRL
Info: Using environment 'production'
Info: Retrieving pluginfacts
Info: Retrieving plugin
Info: Loading facts
Notice: Requesting catalog from mgmt-a.oe2.org.nz:8140 (10.2.0.4)
Notice: Catalog compiled by mgmt-a.oe2.org.nz
Info: Applying configuration version '1775689859'
Notice: Applied catalog in 0.65 seconds
```

## Part 2: Test NRPE Connectivity Before Configuring Nagios
Always test a check manually before declaring it in Puppet

### Task 9: Install the NRPE client plugin on mgmt-a and open the firewall

1. Install the check_nrpe plugin
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/22111881-6a47-456a-8157-4d61d50268dd" />

2. Verify the plugin is available
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/672d9b00-6d9c-4e3e-8b47-8ea49bd72e60" />

### Task 10: Test each NRPE command from mgmt-a

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/fa26eee7-ab03-41ac-ad47-a7bbcb420273" />

**_Document the output of all four check_nrpe commands against db-a. Which checks returned OK? Did any fail?_**
Yes, at first. 

## Part 3: Add NRPE Service Checks to the Nagios Module

### Task 11: Add the NRPE host group and service checks to config.pp

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/95fd0e8e-e91c-4d01-8a16-afcb3e57c0a8" />

### Task 12: Apply and validate the full Nagios configuration

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/07886b77-1486-460f-b74a-1f9254a5ea1e" />

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/2c9b5970-26df-44bc-9a46-b30e39719ad2" />

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/106b835c-e4c1-4d7f-b73d-9a9946c03d7d" />
