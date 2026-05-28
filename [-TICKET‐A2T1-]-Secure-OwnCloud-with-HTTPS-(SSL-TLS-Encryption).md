Check certbert is installed by going `sudo certbot` \
<img width="303" height="23" alt="image" src="https://github.com/user-attachments/assets/0f3a45d3-f20e-4b2f-95e3-77abd6c0fc2e" />

```
sudo ln -s /snap/bin/certbot /usr/local/bin/certbot
sudo certbot --apache
```
<img width="863" height="301" alt="image" src="https://github.com/user-attachments/assets/44c62751-cd14-4895-afc6-6c01b4eb62b7" />
Installing Certbot

Because there is no https port yet.
<img width="941" height="214" alt="image" src="https://github.com/user-attachments/assets/5b0c9db0-292e-41f4-8417-9ff1910dec3c" />

***

<img width="941" height="148" alt="image" src="https://github.com/user-attachments/assets/80bccd40-f535-45f1-ad4a-3235d6586852" /> \
<img width="882" height="288" alt="image" src="https://github.com/user-attachments/assets/15a98ded-83f8-4c11-8f21-e9edcfe3eeb6" />
I selected to renew and replace the certificate.

***


In `/etc/apache2/sites-available/owncloud.conf` under the port 80 virtual host block, make one for 443.
<img width="730" height="159" alt="image" src="https://github.com/user-attachments/assets/7571e139-3cd6-4237-a8db-fda9edd270b6" />

Then, in the port 80 block, `Redirect permanent / https://owncloud-a.op-bit.nz/`
> Note: Ensure this is above/outside of the <Directory /var/www/owncloud> block, otherwise this line is invalid and the redirect won't work.

<img width="529" height="100" alt="image" src="https://github.com/user-attachments/assets/54ae2592-535a-401a-9c1e-ef5af3ff608d" />



<img width="722" height="809" alt="image" src="https://github.com/user-attachments/assets/5b1338e4-6bb2-4cc8-87e3-2b98cf17deb5" />
_Owncloud works on HTTPS_

<img width="668" height="848" alt="Recording 2026-05-28 113837" src="https://github.com/user-attachments/assets/885fed45-f9b5-4d53-989a-d6769c1d706c" />


***




***

Listing existing certificates
<img width="743" height="256" alt="image" src="https://github.com/user-attachments/assets/c8833a0c-2fe9-42ca-bed1-a7383ff81993" />
