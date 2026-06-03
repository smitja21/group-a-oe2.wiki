# DRILL #1

## MGMT

With rsync, the current/hosts/ content from content-a is copied to mgmt-

<img width="1088" height="43" alt="image" src="https://github.com/user-attachments/assets/44eea6b1-63b4-4002-8d42-8ff5ba82c6f6" /> \
<img width="471" height="101" alt="image" src="https://github.com/user-attachments/assets/4650175c-c111-4ca7-a64c-b6ec3139e824" />

validating the test folder \
<img width="613" height="289" alt="image" src="https://github.com/user-attachments/assets/a8cdaef8-c7d0-499b-95f2-5e779ddf83f5" />

T0 \
<img width="269" height="40" alt="image" src="https://github.com/user-attachments/assets/01dafc20-d19d-4f3b-a987-0c8b7f6e54e7" />


T_break \
<img width="971" height="57" alt="image" src="https://github.com/user-attachments/assets/324d668d-0fcb-418b-b883-0b8e0a6dd119" /> \
<img width="266" height="46" alt="image" src="https://github.com/user-attachments/assets/3e8cc698-c9e1-48af-9612-1d32e745aa8b" />

T_detect \
<img width="1329" height="72" alt="image" src="https://github.com/user-attachments/assets/6f7e264c-69b1-424d-a82d-7fc6d2dee629" />

verify down \
<img width="342" height="23" alt="image" src="https://github.com/user-attachments/assets/f04444b5-a9b7-44c6-ab81-9417b286a4e5" />

recovery \
<img width="747" height="20" alt="image" src="https://github.com/user-attachments/assets/253e6dc7-b418-4732-b8ef-dd8280a975b0" /> \
<img width="469" height="18" alt="image" src="https://github.com/user-attachments/assets/55471798-282d-463a-bd08-154e77f779f8" /> \
<img width="404" height="16" alt="image" src="https://github.com/user-attachments/assets/ca9ec244-6070-46e8-bf4a-af580a3ef8fd" />

verify recovery \
<img width="669" height="113" alt="image" src="https://github.com/user-attachments/assets/2cfcea36-5091-450e-8ae0-c1abbff876e3" /> \
T_done \
<img width="267" height="44" alt="image" src="https://github.com/user-attachments/assets/a846ec02-2a1f-458c-9734-4d38df1c51b5" />

# DRILL #2

T0 \
<img width="287" height="42" alt="image" src="https://github.com/user-attachments/assets/280f092e-ab6f-4274-9e49-9ed6f97ebeb0" />


verify on backup \
<img width="677" height="290" alt="image" src="https://github.com/user-attachments/assets/f9e05537-f09d-400e-8ec9-b5afb485827b" />

verify test folder is empty
<img width="408" height="46" alt="image" src="https://github.com/user-attachments/assets/ff02053f-7142-45a1-9c70-c2dc0ef9ce5b" />

copy from backup \
<img width="935" height="195" alt="image" src="https://github.com/user-attachments/assets/f03e78f9-b1f9-4419-8c70-0f238fed7bbb" />

verify is there \
<img width="617" height="327" alt="image" src="https://github.com/user-attachments/assets/120e666c-7c59-4824-a6f1-04af57f48831" />

<img width="940" height="121" alt="image" src="https://github.com/user-attachments/assets/f96031d6-7afc-40d4-aa55-78febf62560b" />

verify missing \
<img width="303" height="53" alt="image" src="https://github.com/user-attachments/assets/52e0f8a2-cb7b-415d-a0d9-d2fc6949fa97" />


<img width="763" height="57" alt="image" src="https://github.com/user-attachments/assets/c6c8c25e-ec89-4782-a5de-1d7c7e192d20" />
t_detect

recovery /
<img width="772" height="61" alt="image" src="https://github.com/user-attachments/assets/f2d3ee20-3dfe-4f09-b717-8603a4e1f6fd" />

verify recovery /
<img width="430" height="157" alt="image" src="https://github.com/user-attachments/assets/4e84d156-f45d-4be1-bef8-52c2dc30c68c" /> \
<img width="697" height="121" alt="image" src="https://github.com/user-attachments/assets/d9896192-33b9-43e5-9fa6-3e79098076ff" />

t_done /
<img width="291" height="49" alt="image" src="https://github.com/user-attachments/assets/fb110363-2b0c-4256-9385-1d345ec15b3d" />

**Outline**

T0 - Verify
```
date
cat /home/backup/mgmt-a/network-identity/current/hosts
ls /var/tmp/restore-test/
```

```
sudo rsync -av group-a@backup-a:/home/backup/mgmt-a/network-identity/current/hosts /var/tmp/restore-test/network-identity/
cat /var/tmp/restore-test/network-identity/hosts
```

T_break
```
sudo mv /etc/hosts /etc/hosts.broken && echo "INVALID HOST CONFIG | sudo tee /etc/hosts
date
getent hosts #verify missing
```

recovery
```
sudo cp /var/tmp/restore-test/network-identity/hosts /etc/hosts
sudo chown 644 root:root /etc/hosts
sudo chmod 644 /etc/hosts
```
***

## APP-a

# DRILL #1

T0 preconditions \
> note: need to cut out the T0 because i left to do work

<img width="281" height="42" alt="image" src="https://github.com/user-attachments/assets/c135c1a9-288a-4ca2-87c8-8208f04e4def" /> \
<img width="790" height="313" alt="image" src="https://github.com/user-attachments/assets/3678b971-b978-4a9f-a538-bb09e84153a9" /> \
<img width="775" height="198" alt="image" src="https://github.com/user-attachments/assets/a6992243-b0b3-4310-877b-6cfc8b59e917" />

<img width="627" height="39" alt="image" src="https://github.com/user-attachments/assets/9ef82a11-f8aa-43c5-8c4b-ec80e1dc4167" />


prepping test location \
<img width="651" height="41" alt="image" src="https://github.com/user-attachments/assets/0a4f8835-1f65-4f50-84ef-43048a67bc10" />

<img width="947" height="367" alt="image" src="https://github.com/user-attachments/assets/63435985-58b3-4efd-8a46-a20a74ff1438" />

t_break
<img width="712" height="58" alt="image" src="https://github.com/user-attachments/assets/72f63e13-5bac-4ffe-9136-3492dd3261b1" />

<img width="932" height="193" alt="image" src="https://github.com/user-attachments/assets/b8a8aa09-9f63-4fd3-8768-ed3cafce49ca" />


