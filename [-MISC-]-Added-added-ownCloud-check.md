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

  check_command => 'check_http!-H app-a.oe2.org.nz -u /status.php -s installed',

  ...
}
````

Added the check itself