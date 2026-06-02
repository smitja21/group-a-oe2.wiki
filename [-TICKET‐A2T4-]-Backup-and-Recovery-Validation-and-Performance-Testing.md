> [!NOTE]
> [#108: TICKET-A2T4: Backup and Recovery Validation and Performance Testing](https://request.op-bit.nz/Ticket/Display.html?id=108)

# Service to Test

**RPO** - 
**RTO**-

## Host Configuration

### Network Identity (MGMT-a)
```
<img width="" height="" alt="image" src="https://github.com/user-attachments/assets/12b1802b-0c4f-4a60-b6bd-2970276e5934" />
<img width="" height="" alt="image" src="https://github.com/user-attachments/assets/0b6c77d8-bfb0-479b-be3a-25a89a270640" /> 
```

#### 1. Scope
_mgmt-a network identity_

#### 2. Preconditions

**Current time** \
<img width="285" height="42" alt="image" src="https://github.com/user-attachments/assets/cbbf255b-4cf5-48c2-a8e4-ba28e6808aed" />

**service state** \
<img width="557" height="288" alt="image" src="https://github.com/user-attachments/assets/9a85045a-e0b1-485e-a888-062e1ed50a62" />

**latest backup** \
<img width="699" height="180" alt="image" src="https://github.com/user-attachments/assets/d057087d-95e3-4c2e-afb7-757c1f33ad98" />

####3. Inject failure
I have moved the /etc/hosts folder to /etc/hosts.broken

<img width="937" height="136" alt="image" src="https://github.com/user-attachments/assets/4022ae7f-46dd-40d1-83ab-f4f31a1c1730" />

<img width="273" height="45" alt="image" src="https://github.com/user-attachments/assets/e3fd041d-007f-4110-9814-5563f133a5ac" />

<img width="765" height="589" alt="image" src="https://github.com/user-attachments/assets/bca85d5e-7dbc-4b8f-88a2-b889cd0a4f4a" />

<img width="686" height="63" alt="image" src="https://github.com/user-attachments/assets/51730001-a65f-4e42-b751-18cca082bfe6" />

I moved it back before I could recover. I will have to restart the drill.

attempt 2:

<img width="410" height="230" alt="image" src="https://github.com/user-attachments/assets/bd268748-7713-4fe1-ab8d-9a66b61fd5dd" />

make test folders on mgmt \
<img width="334" height="38" alt="image" src="https://github.com/user-attachments/assets/1b892a64-7f20-4077-8708-bd30ba627ae8" />

cannot write to the folder \
<img width="573" height="42" alt="image" src="https://github.com/user-attachments/assets/ac576d63-d9f6-4274-a954-fb8f26458220" />

had to change permissions to be able to write to folder \
<img width="640" height="42" alt="image" src="https://github.com/user-attachments/assets/78acb594-9141-4545-8c4a-9d1de59d74e8" />
