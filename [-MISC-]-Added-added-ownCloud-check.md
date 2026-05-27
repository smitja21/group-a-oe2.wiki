I wanted to have a check to make sure ownCloud is online before starting the oe2 2nd assessment.

The following was added to: /opt/puppetlabs/puppet/modules/nagios/manifests/config.pp

```
nagios_hostgroup { 'my-app-servers':
  target  => '/etc/nagios4/conf.d/ppt_hostgroups.cfg',
  alias   => 'Application Servers',
  members => 'app-a.oe2.org.nz',
}
```

Creating a host group

```
nagios_service { 'owncloud-http':
    service_description => 'ownCloud Web Interface',
    hostgroup_name      => 'my-app-servers',
    target              => '/etc/nagios4/conf.d/ppt_services.cfg',
    check_command => 'check_http!-H app-a.oe2.org.nz -u /status.php -s installed',
    max_check_attempts => 3,
    check_interval => 5,
    retry_interval => 1,
    check_period => '24x7',
    notification_interval => 30,
    notification_period => '24x7',
    notification_options => 'w,u,c,r',
    contact_groups => 'slackgroup',
}
````

Added the check itself

<img width="1140" height="30" alt="image" src="https://github.com/user-attachments/assets/a578db70-ddc4-4fca-b9f4-f3b43a281c69" />

I got this issue

<img width="297" height="91" alt="image" src="https://github.com/user-attachments/assets/6fa2a8b6-d87c-495f-9bcd-b63ced038e2e" />

Needed to add the domain used in the check to the trusted list in `/var/www/owncloud/config/config.php`

Had unneeded owncloud-x...

replaced with `app-a.oe2.org.nz`since that's the domain I was checking it with

<img width="292" height="92" alt="image" src="https://github.com/user-attachments/assets/e05a7948-4e9c-4cd0-988d-39a79cc82a58" />

<img width="356" height="30" alt="image" src="https://github.com/user-attachments/assets/69049568-fdc0-4d2e-ba21-53d5aa191def" />

Then I restarted the apache2 service

These were added in the end:

```
define command{
  command_name check_owncloud_http
  command_line /usr/lib/nagios/plugins/check_http -H app-a.oe2.org.nz -u /status.php
}
```


```
nagios_service { 'owncloud-http':
  service_description => 'ownCloud Web Interface',
  hostgroup_name      => 'my-app-servers',
  target              => '/etc/nagios4/conf.d/ppt_services.cfg',
  check_command => 'check_owncloud_http',
  max_check_attempts  => 3,
  check_interval      => 5,
  retry_interval      => 1,
  check_period        => '24x7',
  notification_interval => 30,
  notification_period => '24x7',
  notification_options => 'w,u,c,r',
  contact_groups      => 'slackgroup',
}
```

<img width="818" height="34" alt="image" src="https://github.com/user-attachments/assets/a8d82ccf-b2c1-49d5-b78c-890e9c508cc3" />

It working

<img width="631" height="328" alt="image" src="https://github.com/user-attachments/assets/f2ae24ce-fc3b-4e3d-ac2a-fe33db385058" />

Worked, I ran `sudo systemctl stop apache2` to test
