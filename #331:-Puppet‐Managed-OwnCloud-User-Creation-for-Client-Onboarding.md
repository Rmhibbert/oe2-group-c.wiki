## Step by step

### Create module for owncloud users

**Description**: go to module folder on mgmt server

**Command**: cd /etc/puppetlabs/code/modules
***

**Description**: Create the structure

**Command**: sudo mkdir -p owncloud_users/manifests owncloud_users/files owncloud_users/templates
***

**Description**: Create the files in manifest

**Command**: cd manifests then sudo touch init.pp and sudo touch config.pp
***

**Description**: Create the file in files

**Command**: cd files then sudo touch create_oc_users.sh
***

**Description**: Create the file in templates

**Command**: cd templates then sudo touch user_list.csv.erb
***

### Adding file content

**Description**: sudo nano /etc/puppetlabs/code/modules/owncloud_users/manifests/init.pp

**Command**:

 class owncloud_users {
   include owncloud_users::config
 }
***

**Description**: sudo nano /etc/puppetlabs/code/modules/owncloud_users/manifests/config.pp

**Command**:

class owncloud_users::config {

  file { '/usr/local/bin/create_oc_users.sh':
    ensure  => 'file',
    mode    => '0755',
    owner   => 'root',
    group   => 'root',
    source  => 'puppet:///modules/owncloud_users/create_oc_users.sh',
  }

  exec { 'create-owncloud-users':
    command     => '/usr/local/bin/create_oc_users.sh',
    path        => ['/usr/bin', '/usr/sbin', '/bin', '/sbin'],
    logoutput   => true,
    refreshonly => false,
    unless      => 'test -f /tmp/user_list.csv',  # Only runs once
  }
}
***

**Description**: sudo nano /etc/puppetlabs/code/modules/owncloud_users/files/create_oc_users.sh

**Command**:

#!/bin/bash

OCC_CMD="sudo -u www-data php /var/www/owncloud/occ"
CSV_FILE="/tmp/user_list.csv"

generate_password() {
  while true; do
    PASS=$(tr -dc 'A-Za-z0-9' </dev/urandom | head -c12)
    [[ "$PASS" =~ [A-Z] ]] && [[ "$PASS" =~ [a-z] ]] && [[ "$PASS" =~ [0-9] ]] && break
  done
  echo "$PASS"
}

echo "Username,Password" > $CSV_FILE

for i in $(seq -w 1 20); do
  USER="ocuser$i"
  PASS=$(generate_password)

  $OCC_CMD user:add --password-from-env "$USER" <<< "$PASS"
  $OCC_CMD user:setting "$USER" login force_password_reset true

  echo "$USER,$PASS" >> $CSV_FILE
done
***