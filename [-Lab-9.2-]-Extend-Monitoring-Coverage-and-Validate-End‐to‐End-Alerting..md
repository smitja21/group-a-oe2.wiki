> [!NOTE]
> [#76: Extend Monitoring Coverage and Validate End-to-End Alerting.](https://request.op-bit.nz/Ticket/Display.html?id=76)

Services : `modules/nagios/manifests/config.pp` \
Check Commands : `/opt/puppetlabs/puppet/modules/nrpe/templates$`

Inside of `modules/nagios/manifests/config.pp` contains a line called `check_command` for each service. For users, we wanted to know what exactly we were checking for. To find all of the checks with warnings and critical states, the file is located in `/opt/puppetlabs/puppet/modules/nrpe/templates$`