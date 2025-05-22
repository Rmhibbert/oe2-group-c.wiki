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
<%# modules/owncloud_users/templates/user_list.csv.erb %>
<%# ERB template for generating OwnCloud user credentials CSV %>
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

**Command**:

#!/bin/bash

# Set the path to the occ command
OCC_CMD="/var/www/owncloud/occ"

# Loop through 1 to 20 to create users
for i in $(seq -w 1 20); do
    username="ocuser$i"
    password=$(openssl rand -base64 12)

    echo "Creating user: $username"

    # Export OC_PASS correctly and run the user:add command
    sudo -u www-data env OC_PASS="$password" php "$OCC_CMD" user:add --password-from-env "$username"

    # Force password reset
    sudo -u www-data php "$OCC_CMD" user:setting "$username" core force_password_change --value "true"

    # Output credentials (for your records or further processing)
    echo "$username:$password"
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

I haven't showed passwords but they are there
***

### Update NRPE config 

**Description**: Inside sudo nano /etc/nagios/nrpe.cfg add this command

**Command**: command[check_apache_http]=/usr/lib/nagios/plugins/check_http -H localhost

then sudo systemctl restart nagios-nrpe-server
***

### Update /usr/local/bin/create_oc_users.sh in apps 

**Description**: copy of my mgmt create_oc_users.sh

**Command**:  

#!/bin/bash

OCC_CMD="/var/www/owncloud/occ"
CSV_PATH="/tmp/user_list.csv"

# Header for CSV file
echo "username,password" > "$CSV_PATH"

# Function to generate compliant passwords
generate_password() {
  local password=""
  while true; do
    password=$(</dev/urandom tr -dc 'A-Za-z0-9' | head -c12)
    if [[ "$password" =~ [A-Z] && "$password" =~ [a-z] && "$password" =~ [0-9] ]]; then
      echo "$password"
      return
    fi
  done
}

for i in $(seq -w 1 20); do
  username="ocuser$i"
  password=$(generate_password)

  echo "Creating user: $username"

  if sudo -u www-data php "$OCC_CMD" user:add --password-from-env "$username" 2>&1 | grep -q "already exists"; then
    echo "User $username already exists. Skipping creation."
  else
    sudo -u www-data env OC_PASS="$password" php "$OCC_CMD" user:add --password-from-env "$username"
  fi

  # Apply force password reset
  sudo -u www-data php "$OCC_CMD" user:setting "$username" core force_password_change --value "true"

  # Log to CSV
  echo "$username,$password" >> "$CSV_PATH"
done

echo "User creation complete. CSV saved to $CSV_PATH"

***


### Create the users

**Description**: Run the script

**Command**:  sudo /usr/local/bin/create_oc_users.sh

![image](https://github.com/user-attachments/assets/4c4b0068-1c91-49f7-a7c2-d9740f427235)

check the passwords cat /tmp/user_list.csv

***

### Testing in owncloud web 

**Description**: login with ocuser20 http://group-c.op-bit.nz/owncloud

![image](https://github.com/user-attachments/assets/e3c909d1-983b-4b55-b3b5-7dd7c7b0423e)  

***

It is not forcing me to change my password