> [!NOTE]
> [#76: Extend Monitoring Coverage and Validate End-to-End Alerting.](https://request.op-bit.nz/Ticket/Display.html?id=76)

Services : `modules/nagios/manifests/config.pp` \
Check Commands : `/opt/puppetlabs/puppet/modules/nrpe/templates`

### User check:

Inside of `modules/nagios/manifests/config.pp` contains a line called `check_command` for each service. For users, we wanted to know what exactly we were checking for. To find all of the checks with warnings and critical states, the file is located in `/opt/puppetlabs/puppet/modules/nrpe/templates`

### Memory Check:

In `/usr/lib/nagios/plugin` we were missing `mem_check` so one solution we tried was installing `nagios-plugins-contrib`

<img width="973" height="488" alt="image" src="https://github.com/user-attachments/assets/25f8bd5f-7e52-4503-9fc0-494bc43a27b2" />

This included more checks, but not the one we needed.

Our next attempt was using a plugin from a GitHub repository solely for check_mem: `curl -L -o check_mem.pl https://raw.githubusercontent.com/justintime/nagios-plugins/master/check_mem/check_mem.pl` into `/opt/puppetlabs/puppet/modules/nrpe/files`

<img width="497" height="40" alt="image" src="https://github.com/user-attachments/assets/c7980ad5-ebc0-4f37-adfb-64c9194ed2ac" />

<img width="974" height="555" alt="image" src="https://github.com/user-attachments/assets/f9a59c01-7f5a-46de-8aa4-dcfe89320995" />

<img width="362" height="26" alt="image" src="https://github.com/user-attachments/assets/1250c43f-32a1-4597-b3dc-c3fcb1ee6094" />
File was taken out because it is automatically appended



