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