> [!NOTE]
> [#91: TICKET-A2T2: Automate OwnCloud User Account Provisioning via Puppet.](https://request.op-bit.nz/Ticket/Display.html?id=91)

---
### [Lab Files → owncloud_users](https://github.com/smitja21/group-a-oe2/tree/main/Labs/%5B%20TICKET%E2%80%90A2T2%20%5D%20Automate%20OwnCloud%20User%20Account%20Provisioning%20via%20Puppet/owncloud_users)
---

## Module Structure
```text
modules/owncloud_users/
├── manifests/
│   ├── init.pp
│   └── config.pp
├── files/
│   └── create_oc_users.sh
└── templates/
    └── user_list.csv.erb
```

## Setting up the module structure

<img width="571" height="122" alt="image" src="https://github.com/user-attachments/assets/50f46f69-509e-437e-8734-3432c2da5716" />

Creating module folder

<img width="457" height="58" alt="image" src="https://github.com/user-attachments/assets/9a89a66d-8ef3-46f6-9774-439bd4475edb" />

Creating template 

## Creating csv of users

### Generating passwords

<img width="878" height="425" alt="image" src="https://github.com/user-attachments/assets/8c644f14-e24a-4fae-8728-9be964ba45fe" />

To generate the passwords, for each user I'm using https://passwords-generator.org

<img width="273" height="429" alt="image" src="https://github.com/user-attachments/assets/b18aaaa6-ac0e-4228-a204-5d5e1fabe22d" />

Contents of CSV

<img width="406" height="256" alt="image" src="https://github.com/user-attachments/assets/1679e90b-86bf-49d6-bbce-ed02b7786e52" />

Used winscp to copy the csv onto the machine

<img width="858" height="26" alt="image" src="https://github.com/user-attachments/assets/f49b82ff-cf42-4c19-af68-b0c185b06aa1" />

Moved into the templates folder for the module

<img width="802" height="353" alt="image" src="https://github.com/user-attachments/assets/430f03f4-bdc2-4940-9dbf-11f4060ddadf" />

Verified content

## User creation script

<img width="1166" height="599" alt="image" src="https://github.com/user-attachments/assets/3078ffc7-12a8-4413-aecc-e57a6a37069f" />

copied script in

## Manifests

<img width="573" height="56" alt="image" src="https://github.com/user-attachments/assets/171c9b4e-53ec-4b08-b079-126967e773f7" />

I created both init.pp and config.pp

## Editing site.pp

<img width="258" height="159" alt="image" src="https://github.com/user-attachments/assets/7b4f7ec1-01af-41ed-9742-8fa92d5dca33" />

included `owncloud_users`

## Running the script

<img width="1296" height="85" alt="image" src="https://github.com/user-attachments/assets/0acdedbd-91f1-41e2-8900-b5d9fbf1a2f9" />

<img width="1297" height="460" alt="image" src="https://github.com/user-attachments/assets/5f47d310-f09a-4e3e-88f3-3cee514bbd6a" />

The script seemed to run but failed to create the users

<img width="546" height="670" alt="image" src="https://github.com/user-attachments/assets/e3812dc1-f333-4bbc-83be-9605a0b6c569" />

It appears it failed because I didn't pass the password while trying to create the users

<img width="406" height="217" alt="image" src="https://github.com/user-attachments/assets/d2109166-6a35-4f58-99ef-e133fcaf98f2" />

AI suggested passing on using an export as sudo was causing issues with how it was before.

<img width="1437" height="904" alt="image" src="https://github.com/user-attachments/assets/03f7dfea-c70e-45f2-b4b6-f57094f204bc" />

This time the user creation worked but I'm getting an error regarding the force password reset

<img width="1902" height="857" alt="image" src="https://github.com/user-attachments/assets/973803a5-9dda-4bdb-ad5c-96b9ea11a8c3" />

Created users

<img width="853" height="66" alt="image" src="https://github.com/user-attachments/assets/ec87cb85-92a5-4a05-a2dc-0584cf186c39" />

AI suggested that the current command was incorrect as it was positional argument rather than being passed flags

After running `group-a@app-a:~$ sudo puppet agent -t --debug` again no errors were detected

### Rerunning, after getting Claude to fix an issue with one of my variables I rean the script

<img width="1202" height="692" alt="image" src="https://github.com/user-attachments/assets/7115e40b-17e8-4307-83b9-c0de1ab54942" />

Appears to have worked with forcing password reset

****It didn't end up working, using the `user:expire-password` function from documentation I read did end up working. This was then implemented into the script. ***

## Before

<img width="1353" height="213" alt="image" src="https://github.com/user-attachments/assets/fccdf73c-0456-4d72-975e-4b42049a516b" />

## Validation

### Logging in as ocuser20

<img width="481" height="553" alt="image" src="https://github.com/user-attachments/assets/8a436391-219d-4e83-b633-ae366623f385" />


<img width="1174" height="826" alt="image" src="https://github.com/user-attachments/assets/e4c9d25e-f25e-46ea-907b-bd95a1e7c8ff" />

Password change prompt is shown

<img width="1668" height="873" alt="image" src="https://github.com/user-attachments/assets/1d84ab8f-7199-401e-a231-ba2fca9fe0c0" />

Changing the password, allows the user to login

## How It Works

### `create_oc_users.sh`
1. Reads credentials from `/tmp/oc_user_list.csv` (generated by Puppet from the ERB template)
2. Enables the `password_policy` app via `occ` and configures **90-day password expiration** — satisfying the post-onboarding rotation requirement
3. Loops through each row in the CSV, skipping users that already exist — making it safe to rerun
4. Creates each user via `occ user:add --password-from-env`, passing the password through `OC_PASS` as an environment variable (required to cross the `sudo` boundary)
5. Immediately expires each password via `occ user:expire-password`, forcing a reset on first login
6. Logs every action to `/var/log/owncloud_provisioning.log`