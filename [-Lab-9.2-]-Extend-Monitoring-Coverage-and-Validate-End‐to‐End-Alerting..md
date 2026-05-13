> [!NOTE]
> [#76: Extend Monitoring Coverage and Validate End-to-End Alerting.](https://request.op-bit.nz/Ticket/Display.html?id=76)

Services File: `/opt/puppetlabs/puppet/modules/nagios/manifests/config.pp` \
Check Commands : `/opt/puppetlabs/puppet/modules/nrpe/templates`

### User check:

Inside of `modules/nagios/manifests/config.pp` contains a line called `check_command` for each service. For users, we wanted to know what exactly we were checking for. To find all of the checks with warnings and critical states, the file is located in `/opt/puppetlabs/puppet/modules/nrpe/templates`

### Memory Check (plugin installation):

In `/usr/lib/nagios/plugin` we were missing `mem_check` so one solution we tried was installing `nagios-plugins-contrib`

<img width="973" height="488" alt="image" src="https://github.com/user-attachments/assets/25f8bd5f-7e52-4503-9fc0-494bc43a27b2" />

This included more checks, but not the one we needed.

Our next attempt was using a plugin from a GitHub repository solely for check_mem: `curl -L -o check_mem.pl https://raw.githubusercontent.com/justintime/nagios-plugins/master/check_mem/check_mem.pl` \
into\
`/opt/puppetlabs/puppet/modules/nrpe/files`

On Agent:

<img width="497" height="40" alt="image" src="https://github.com/user-attachments/assets/c7980ad5-ebc0-4f37-adfb-64c9194ed2ac" />

<img width="974" height="555" alt="image" src="https://github.com/user-attachments/assets/f9a59c01-7f5a-46de-8aa4-dcfe89320995" />

--

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/4c041aae-05e3-4739-916a-0cacb2b78893" />

<img width="362" height="26" alt="image" src="https://github.com/user-attachments/assets/1250c43f-32a1-4597-b3dc-c3fcb1ee6094" />
The agents did not like the pathway to the mem_check, so to alleviate this issue, /file/ needed to be removed because it is automatically appended.

--

On Management Server:

group-a@mgmt-a:/etc/puppetlabs/code/environments/production/manifests$ /usr/lib/nagios/plugins/check_nrpe -H db-a -c check_mem
OK - 36.0% (1445552 kB) free-percentage.|TOTAL=4011320KB;;;; USED=2565768KB;3810754;3971207;; FREE=1445552KB;;;; CACHES=2006584KB;;;;
group-a@mgmt-a:/etc/puppetlabs/code/environments/production/manifests$

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/4b1c4caa-d6c0-465a-82ee-81a3e55c6e25" />

The package needs to be manually installed in the plugins folder on management because it doesn't have nrpe installed.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/51ec1efe-cae8-472e-877c-7ba6943a96e3" />

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/601b5247-9b89-466f-81fc-f519a1c12bab" />

The permissions for the plugin must also be set manually to match the configuration in nrpe.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/2b67a7f6-fb0f-4a70-8f63-5ad5b77eac03" />

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/81e2f252-f7d3-4ab0-ad8f-08252149da5a" /> \
db-a

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/11a4ed98-7a89-42e0-ba85-b671343d07e1" /> \
mgmt-a

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/d4ea8f7f-b8e0-46a1-b0bc-9bc245717e88" /> \
app-a

<img width="auto" height="auto " alt="image" src="https://github.com/user-attachments/assets/4355563e-7cb9-4c82-b988-658294b2f738" />
backup-a

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/6d2e1385-3f95-41d1-b40e-9a76040ae56a" /> \
Nagios service dashboard with memory check for each agent

### Local & MGMT-a Memory Check

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/65a6e5f4-325c-4c4d-a8aa-272fed34677c" /> \
The manual test to match what is in nrpe.cfg.erb (`/usr/lib/nagios/plugins/check_mem.pl -f -w 5 -c 1`) is used in the "Nagios command definition" to create the `check_mem_local` command which is then used in the local memory service.

