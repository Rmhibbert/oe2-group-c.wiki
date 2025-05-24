Link to ticket: https://rt.dataraster.com/Ticket/Display.html?id=331&results=469fc156845348696f7c1340f415b573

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

![image](https://github.com/user-attachments/assets/46bcc1f5-50eb-4ae8-a699-c6dbc5b51e45)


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

**Description**: sudo nano /etc/puppetlabs/code/modules/owncloud_users/templates/user_list.csv.erb

**Command**:

***
**Description**: sudo nano /etc/puppetlabs/code/modules/owncloud_users/files/create_oc_users.sh

**Command**:

    #!/bin/bash
    # Shell script to create users from CSV file

    OCC_CMD="/var/www/owncloud/occ"
    CSV_FILE="/var/www/owncloud/user_list.csv"

    if [[ ! -f "$CSV_FILE" ]]; then
        log "ERROR: CSV file not found at $CSV_FILE"
        exit 1
    fi

    tail -n +2 "$CSV_FILE" | while IFS=',' read -r username password || [[ -n "$username" ]]; do
        username=$(echo "$username" | tr -d '\r')
        password=$(echo "$password" | tr -d '\r')
        log "Processing user: $username"

        if sudo -u www-data php "$OCC_CMD" user:info "$username" &>/dev/null; then
            log "User $username already exists, skipping."
        else
            if sudo -u www-data env OC_PASS="$password" php "$OCC_CMD" user:add --password-from-env 
         "$username"; then
            log "User $username created successfully."
            else
                log "ERROR: Failed to create user $username"
            fi
        fi
      done
***

### Add the module to site.pp apps-c.oe2.org.nz

**Description**: sudo nano /etc/puppetlabs/code/environments/production/manifests/site.pp

**Command**: include owncloud_users
***

### Change to apps server

**Description**: Run puppet to deploy and run script

**Command**: sudo puppet agent -t --debug

***

### Check for users 

**Description**: Check that the user_list.csv was generated

**Command**: cat /tmp/user_list.csv

![image](https://github.com/user-attachments/assets/f2a946f2-36aa-4d0b-9c23-4fdcac398086)

***

### Update NRPE config 

**Description**: Inside sudo nano /etc/nagios/nrpe.cfg add this command

**Command**: command[check_apache_http]=/usr/lib/nagios/plugins/check_http -H localhost

then sudo systemctl restart nagios-nrpe-server
***

### Testing in owncloud web 

**Description**: login with ocuser20 http://group-c.op-bit.nz/owncloud

![image](https://github.com/user-attachments/assets/e3c909d1-983b-4b55-b3b5-7dd7c7b0423e)  

***