> [!NOTE]
> [#91: TICKET-A2T2: Automate OwnCloud User Account Provisioning via Puppet.](https://request.op-bit.nz/Ticket/Display.html?id=91)

### Module Structure
  modules/owncloud_users/
  |-- manifests/
  |   |-- init.pp
  |   `-- config.pp
  |-- files/
  |   `-- create_oc_users.sh
  `-- templates/
      `-- user_list.csv.erb
