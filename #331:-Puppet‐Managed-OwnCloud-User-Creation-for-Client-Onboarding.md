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
      ensure  => file,
      source  => 'puppet:///modules/owncloud_users/create_oc_users.sh',
      mode    => '0755',
      owner   => 'root',
      group   => 'root',
    }

    file { '/var/www/owncloud/user_list.csv':
      ensure  => file,
      mode    => '0640',
      owner   => 'root',
      group   => 'www-data',
      content => template('owncloud_users/user_list.csv.erb'),
      replace => false,
    }

    exec { 'create-owncloud-users':
      command     => '/usr/local/bin/create_oc_users.sh',
      path        => ['/usr/bin', '/usr/sbin', '/bin', '/sbin'],
      refreshonly => true,
      logoutput   => true,
      subscribe   => [ File['/usr/local/bin/create_oc_users.sh'], File['/var/www/owncloud/user_list.csv'] ],
      require     => [ File['/usr/local/bin/create_oc_users.sh'], File['/var/www/owncloud/user_list.csv'] ],
    }
    }

***

**Description**: sudo nano /etc/puppetlabs/code/modules/owncloud_users/templates/user_list.csv.erb

This file generates 20 usernames and matching unique passwords 

**Command**:

    <%# modules/owncloud_users/templates/user_list.csv.erb %>
    username,password
    <%
    # Function to generate secure password meeting policy requirements
    def generate_secure_password(length = 12)
      # Character sets (no special characters per client requirement)
      uppercase = ('A'..'Z').to_a
      lowercase = ('a'..'z').to_a
      numbers = ('0'..'9').to_a

      # Ensure at least one from each required set
      password = []
      password << uppercase.sample
      password << lowercase.sample
      password << numbers.sample

      # Fill remaining length with random characters from all sets
      all_chars = uppercase + lowercase + numbers
      (length - 3).times do
        password << all_chars.sample
      end

      # Shuffle the password array and join
      password.shuffle.join
    end

    # Generate 20 users (ocuser01 to ocuser20)
    (1..20).each do |i|
      username = sprintf("ocuser%02d", i)
      password = generate_secure_password(12)
    -%>
    <%= username %>,<%= password %>
    <% end -%>

***
**Description**: sudo nano /etc/puppetlabs/code/modules/owncloud_users/files/create_oc_users.sh

This script reads the usernames and passwords from the CSV file and them creates them in owncloud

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

        if [[ "$username" == "username" || -z "$username" ]]; then
          continue
        fi

        log "Processing user: $username"

        if sudo -u www-data php "$OCC_CMD" user:info "$username" &>/dev/null; then
            log "User $username already exists, skipping."
        else
           if sudo -u www-data env OC_PASS="$password" php "$OCC_CMD" user:add --password-from-env "$username"; then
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

![image](https://github.com/user-attachments/assets/fbf7d357-c7b6-4abd-88a9-6a193f9d2cc6)

***

### Force password reset upon first login this was done through the admin user settings in the UI

**Description**: Make sure password policy is active in the apps section of admin settings

![image](https://github.com/user-attachments/assets/e3c45d1c-5042-4fd3-a069-026fce597a71)

**Description**: "Force users to change their password on first login" is ticked in the security section of admin settings

![image](https://github.com/user-attachments/assets/a23942fb-a82f-4f46-b8a7-7c514416dd66)

***

### Change to apps server

**Description**: Run puppet to deploy and run script

**Command**: sudo puppet agent -t --debug

***

**Description**: Testing if the users are created in the csv

**Command**: sudo cat /var/www/owncloud/user_list.csv

![image](https://github.com/user-attachments/assets/1d180633-b76d-4b51-a1b1-41341978ee2f)

![image](https://github.com/user-attachments/assets/8bb72b57-0b2e-4672-b2ff-feba74eca321)

***

### Testing in owncloud web 

**Description**: login with ocuser20 http://group-c.op-bit.nz/owncloud

![image](https://github.com/user-attachments/assets/e3c909d1-983b-4b55-b3b5-7dd7c7b0423e) 

![image](https://github.com/user-attachments/assets/c0712ab3-a900-44a6-bd13-9181ecf436dd)

![image](https://github.com/user-attachments/assets/e5938a2e-034e-4236-aa59-88d48c9979a7) 

***