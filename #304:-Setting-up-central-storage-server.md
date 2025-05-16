link to the ticket: https://rt.dataraster.com/Ticket/Display.html?id=304&results=266d64f4e0aede42d3285211cf44d408

## Step by step

### Connect to offsite server 20.40.64.18

**Description**: change the password to group-c password

**Command**: passwd
***

### Setting Up SSH Keys

**Description**: generate an SSH key pair for each of my servers

**Command**: ssh-keygen -t rsa -b 4096 -C "hibbrm1@student.op.ac.nz"
***

**Description**: Add your public key to the authorized keys each of the servers

**Command**: cat ~/.ssh/id_rsa.pub | ssh group-c@20.40.64.18 "cat >> ~/.ssh/authorized_keys"
***

### Configuring Backup Jobs

**Description**: For management

**Command**: 
sudo rsync -avz -e "ssh -i ~/.ssh/id_rsa" /etc/puppetlabs/ group-c@20.40.64.18:/home/group-c/storage/

sudo rsync -avz -e "ssh -i ~/.ssh/id_rsa" /etc/hosts/ group-c@20.40.64.18:/home/group-c/storage/

sudo rsync -avz -e "ssh -i ~/.ssh/id_rsa" /etc/default/puppetserver/ group-c@20.40.64.18:/home/group-c/storage/

sudo rsync -avz -e "ssh -i ~/.ssh/id_rsa" /etc/nagios4/ group-c@20.40.64.18:/home/group-c/storage/

sudo rsync -avz -e "ssh -i ~/.ssh/id_rsa" /usr/lib/nagios/ group-c@20.40.64.18:/home/group-c/storage/

sudo rsync -avz -e "ssh -i ~/.ssh/id_rsa" /etc/nagios/ group-c@20.40.64.18:/home/group-c/storage/

sudo rsync -avz -e "ssh -i ~/.ssh/id_rsa" /var/lib/prometheus/ group-c@20.40.64.18:/home/group-c/storage/

sudo rsync -avz -e "ssh -i ~/.ssh/id_rsa" /usr/local/bin/ group-c@20.40.64.18:/home/group-c/storage/

***

Need to check were these go next class

### Backup_apps.sh

**Description**: Create a backup script for apps

**Command**: `sudo nano backup-apps.sh`
```bash
#!/bin/bash
TIMESTAMP=$(date +%F_%H-%M)
rsync -avz -e "ssh -i ~/.ssh/id_rsa" /var/www/html/owncloud/ group-c@20.40.64.18:/home/group-c/storage/app/app-owncloud-$TIMESTAMP/
rsync -avz -e "ssh -i ~/.ssh/id_rsa" /etc/apache2/ group-c@20.40.64.18:/home/group-c/storage/app/app-apache2-$TIMESTAMP/
```

***

### Backup_db.sh

**Description**: Create a backup script for db

**Command**: `sudo nano backup-db.sh`
```bash
#!/bin/bash
TIMESTAMP=$(date +%F_%H-%M)
mysqldump -u root -p'[your_password]' owncloud > /tmp/owncloud.sql
rsync -avz -e "ssh -i ~/.ssh/id_rsa" /tmp/owncloud.sql group-c@20.40.64.18:/home/group-c/storage/db/db-owncloudsql-$TIMESTAMP.sql
```

***

### Backup_mgmt.sh

**Description**: Create a backup script for mgmt

**Command**: `sudo nano backup-mgmt.sh`
```bash
#!/bin/bash
TIMESTAMP=$(date +%F_%H-%M)
mysqldump -u root -p'[your_password]' owncloud > /tmp/owncloud.sql
rsync -avz -e "ssh -i ~/.ssh/id_rsa" /tmp/owncloud.sql group-c@20.40.64.18:/home/group-c/storage/db/db-owncloudsql-$TIMESTAMP.sql
```

***

### Create a init.pp inside manifest file

**Description**: 

**Command**: 
```puppet
class backup (
  String $role,
) {

  # Select script based on server role
  $script_file = $role ? {
    'app'  => 'backup-app.sh',
    'db'   => 'backup-db.sh',
    'mgmt' => 'backup-mgmt.sh',
    default => fail("Unknown role: ${role}"),
  }

  # Ensure /opt/scripts directory exists
  file { '/opt/scripts':
    ensure => directory,
    owner  => 'root',
    group  => 'root',
    mode   => '0755',
  }

  # Deploy the appropriate backup script
  file { '/opt/scripts/backup.sh':
    source => "/etc/puppetlabs/code/modules/backup/files/${script_file}",
    owner  => 'root',
    group  => 'root',
    mode   => '0755',
  }

  # Set up cron job for automated backup
  cron { 'backup-cron':
    command => '/opt/scripts/backup.sh',
    user    => 'root',
    hour    => $role ? {
      'app'  => ['0', '6', '12', '18'],
      'db'   => ['1', '7', '13', '19'],
      'mgmt' => ['2', '8', '14', '20'],
    },
    minute  => '0',
    ensure  => present,
  }

}
```

***

### add the class in site.pp

**Description**: 

**Command**: 
```puppet
class { 'backup':
  role => 'app',
}
```

```puppet
class { 'backup':
  role => 'db',
}
```

```puppet
class { 'backup':
  role => 'mgmt',
}
```

*** 

### Apply the Puppet module

**Description**: Test the agent on each server 

**Command**: `sudo puppet agent -t`

***

### Check for cron job, and run the nbackup script

**Description**: 

**Command**: `sudo crontab -l` `sudo /opt/scripts/backup.sh`

***