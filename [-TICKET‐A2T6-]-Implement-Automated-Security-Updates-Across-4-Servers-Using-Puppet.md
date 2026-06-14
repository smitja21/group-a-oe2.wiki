> [!NOTE]
> [TICKET-A2T6: Implement Automated Security Updates Across 4 Servers Using Puppet](https://request.op-bit.nz/Ticket/Display.html?id=124&results=c28527b7008118feecbe195689d658ca)

```
/etc/puppetlabs/code/environments/production/modules/
└── system_updates/
    ├── manifests/
    │   └── init.pp
    ├── files/
    │   └── apt_update.sh
    ├── templates/
    └── metadata.json
```

> `system_updates` does NOT live within `$MODPATH`

1. Make the parent directory called `system_updates` within `etc/puppet` \
`<img width="934" height="141" alt="image" src="https://github.com/user-attachments/assets/166fc732-30d8-4fe6-95ec-8632dd5826f7" />` \
<img width="359" height="42" alt="image" src="https://github.com/user-attachments/assets/0f403d9c-5c2f-4fa6-bdb9-6dbc9ced6565" />

2. Edit `system_updates/manifests/init.pp`
   - Later on in this page, I end up changing the `hour=*/48` line in the cron job to `day=*/2` because cron jobs don't recognise hours longer than 23 hours (because then it becomes days) 
<img width="624" height="562" alt="image" src="https://github.com/user-attachments/assets/d40026a0-47da-4dc0-925e-9a70bcd94305" />

3. Edit `system_updates/files/apt_update.sh`
   - Later in this page, I change `apt update` to `apt-get update` for reasons: 1. It was in the instructions of the ticket 2. Possibly the version of our server 3. The warning message given if it tried apt update
<img width="612" height="271" alt="image" src="https://github.com/user-attachments/assets/18636622-9436-425a-acdc-12effb156389" />

4. `sudo nano metadata.json` \
<img width="536" height="211" alt="image" src="https://github.com/user-attachments/assets/5fcf8aa7-46ab-455e-ade8-9201ee5731aa" />

### Troubleshooting / Housekeeping

When checking cron jobs, it must be with `sudo` because it runs as root. \
<img width="759" height="180" alt="image" src="https://github.com/user-attachments/assets/1bc717d9-dab2-4465-b5ef-aaabb5276963" />

Accidentally made it in files/ so i moved it back \
<img width="858" height="140" alt="image" src="https://github.com/user-attachments/assets/d30d701f-d952-4700-8f2b-01c82b7099b8" />

Renamed the job \
<img width="789" height="550" alt="image" src="https://github.com/user-attachments/assets/dd9f6c61-600c-4ae8-934a-c502e491e734" />

I have changed it to every hour for testing purposes \
<img width="443" height="143" alt="image" src="https://github.com/user-attachments/assets/3c492e14-f3b0-4950-b305-5da177261b05" /> \
<img width="933" height="331" alt="image" src="https://github.com/user-attachments/assets/e9e450a8-6b20-45a3-9265-bd62fd505d7e" />

<img width="931" height="498" alt="image" src="https://github.com/user-attachments/assets/d826c0ce-113e-4f40-b991-07d1d17c9d70" />

Changed it to apt-get to avoid the warning \
<img width="681" height="307" alt="image" src="https://github.com/user-attachments/assets/5fcf4918-708a-4a6e-9f82-5c0573cfebc4" />

Changed to 5 minutes for testing \
<img width="526" height="185" alt="image" src="https://github.com/user-attachments/assets/c518cd9f-d71b-4154-a3dc-fccd667d8d24" />

Nothing new was happening in `/var/log/system_updates`, so puppet must be reading from /etc/ 

after running `sudo puppet agent -t` \
<img width="937" height="362" alt="image" src="https://github.com/user-attachments/assets/1f6cdc21-ff6e-49b4-8ed5-9071540cb865" /> \

Here I copied it over to the `/etc/` path. \
<img width="938" height="165" alt="image" src="https://github.com/user-attachments/assets/15e2b2c8-e064-4190-a3a9-6db7657d67e0" /> \

`sudo crontab -l` showed both 5min and 48h
<img width="939" height="193" alt="image" src="https://github.com/user-attachments/assets/598d6b7a-207a-45ac-9edb-996243f8db90" />

Had to sudo crontab -e and remove the cron job. Reran puppet to push changes \
<img width="936" height="191" alt="image" src="https://github.com/user-attachments/assets/7e771740-3b94-41cb-8e45-4b5af1561e58" />

5min test was successful!
<img width="939" height="86" alt="image" src="https://github.com/user-attachments/assets/12776359-06a7-4bd2-9072-0859c71f7d17" />

Day does not exist as 48 hours exceeds the hour limit (23). monthday.
<img width="924" height="98" alt="image" src="https://github.com/user-attachments/assets/63bba31a-4b2e-4ec3-b4f1-1e858425f4d6" />

Final cronjob check!
<img width="383" height="45" alt="image" src="https://github.com/user-attachments/assets/94973628-d4b6-45ed-b2a0-6cb2ac3d5a89" />

### Using Puppet to apply changes on remaining servers.

5. db-a

<img width="" height="" alt="image" src="https://github.com/user-attachments/assets/ecd0a91c-ad08-4996-b5c5-afb3f48856de" />

6. app-a

<img width="1093" height="609" alt="image" src="https://github.com/user-attachments/assets/3c799971-4c53-445d-b488-fc6bc62ba711" />

<img width="785" height="192" alt="image" src="https://github.com/user-attachments/assets/b1d05557-b5aa-4bcf-9b6a-f168c4730378" />

7. backup-a
<img width="908" height="610" alt="image" src="https://github.com/user-attachments/assets/d17f0c1f-f945-4985-b565-e17d20e86480" />

<img width="764" height="173" alt="image" src="https://github.com/user-attachments/assets/67ab9e7c-4b39-4844-ab73-9a4050f71b7e" />
