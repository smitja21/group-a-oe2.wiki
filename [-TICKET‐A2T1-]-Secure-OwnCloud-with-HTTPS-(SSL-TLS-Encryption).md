> [!NOTE]
> [#96: TICKET-A2T1: Secure OwnCloud with HTTPS (SSL/TLS Encryption)](https://request.op-bit.nz/Ticket/Display.html?id=96)

I have decided to use Let's Encrypt for configuring SSL certificates. The manager who issued this request linked a guide for the certificates: https://doc.owncloud.com/server/next/admin_manual/installation/letsencrypt/using_letsencrypt.html

Before SSL, there is a "not secure" warning on the website when loading. Before opening port 443, trying to load OwnCloud with HTTPS does not load the correct page and instead throws an error.

<img width="357" height="29" alt="image" src="https://github.com/user-attachments/assets/96e5c1ad-8028-41e2-8cee-10813924d79e" />


### HTTPS (443)

It is important to add port 443 to avoid issues later on when adding SSL certificates with certbot.

In `/etc/apache2/sites-available/owncloud.conf` under the port 80 virtual host block, make one for 443.
<img width="730" height="159" alt="image" src="https://github.com/user-attachments/assets/7571e139-3cd6-4237-a8db-fda9edd270b6" />

Then, in the port 80 block, `Redirect permanent / https://owncloud-a.op-bit.nz/`
> Note: Ensure this is above/outside of the <Directory /var/www/owncloud> block, otherwise this line is invalid and the redirect won't work.

<img width="529" height="100" alt="image" src="https://github.com/user-attachments/assets/54ae2592-535a-401a-9c1e-ef5af3ff608d" />

<img width="722" height="809" alt="image" src="https://github.com/user-attachments/assets/5b1338e4-6bb2-4cc8-87e3-2b98cf17deb5" />

_Owncloud works on HTTPS_

<img width="668" height="848" alt="Recording 2026-05-28 113837" src="https://github.com/user-attachments/assets/885fed45-f9b5-4d53-989a-d6769c1d706c" />

_HTTP redirects to HTTPS_

## Installing Certbot.

Certbot was not initially installed on our app server, luckily the guide includes instructions for certbot: https://certbot.eff.org/instructions (WS = Apache, OS = LINUX(SNAP) https://certbot.eff.org/instructions?ws=apache&os=snap). Follow the official instructions for replication, but for the commands that included options in the output, I have added what choice I have made.

- Check certbert is installed by going `sudo certbot`.
<img width="303" height="23" alt="image" src="https://github.com/user-attachments/assets/0f3a45d3-f20e-4b2f-95e3-77abd6c0fc2e" />

```
sudo ln -s /snap/bin/certbot /usr/local/bin/certbot
sudo certbot --apache
``` 
<img width="863" height="301" alt="image" src="https://github.com/user-attachments/assets/44c62751-cd14-4895-afc6-6c01b4eb62b7" /> \

<img width="941" height="148" alt="image" src="https://github.com/user-attachments/assets/80bccd40-f535-45f1-ad4a-3235d6586852" /> \
<img width="882" height="288" alt="image" src="https://github.com/user-attachments/assets/15a98ded-83f8-4c11-8f21-e9edcfe3eeb6" />

I selected to renew and replace the certificate.


### Troubleshooting

<img width="941" height="214" alt="image" src="https://github.com/user-attachments/assets/5b0c9db0-292e-41f4-8417-9ff1910dec3c" />

I mentioned earlier that it is important to open 443 to prepare for certbot and this is the reason. I tried running the certbot first and encountered this issue.

***

`/etc/apache2/sites-available/owncloud.conf`

### Enable HSTS header

<img width="868" height="207" alt="image" src="https://github.com/user-attachments/assets/8c726d1d-b10c-4d28-830c-a18e3afd890f" />

### Disable TLS 1.0 and 1.1

<img width="868" height="270" alt="image" src="https://github.com/user-attachments/assets/11947a7e-710a-4715-adce-cb4304e2fa56" />

### Verify Connection

<img width="645" height="215" alt="image" src="https://github.com/user-attachments/assets/93604cbe-9078-40e0-bda3-ee521468d2ce" />


***

### Trusted domains

<img width="" height="" alt="image" src="https://github.com/user-attachments/assets/769d69a2-8245-4d30-8995-6562f94fca00" />


***


### Listing existing certificates

<img width="743" height="256" alt="image" src="https://github.com/user-attachments/assets/c8833a0c-2fe9-42ca-bed1-a7383ff81993" /> \

### Cron Job for Cert Renewal

`sudo crontab -e`

<img width="764" height="162" alt="image" src="https://github.com/user-attachments/assets/6c58f381-9295-47bd-a61a-5af63320a0a6" />

## Browser compatibility
### Google Chrome

<img width="1000" height="" alt="image" src="https://github.com/user-attachments/assets/29566610-2837-47b2-9de2-281dabe0612b" />

### Firefox

<img width="1000" height="" alt="image" src="https://github.com/user-attachments/assets/41a0a763-3362-4b6d-bbb7-3537c19217ae" />

### Microsoft Edge

<img width="1000" height="" alt="image" src="https://github.com/user-attachments/assets/eb834771-9e4b-4b43-924e-ee26726fd255" />

### Safari

<img width="1000" height="" alt="image" src="https://github.com/user-attachments/assets/172c1477-cbed-43be-95bd-245d36764db8" />


