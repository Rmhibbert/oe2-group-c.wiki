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
rsync -avz -e "ssh -i ~/.ssh/id_rsa" /etc/puppetlabs/ group-c@20.40.64.18:/home/group-c/storage/mgmt/mgmt-puppetlabs-$TIMESTAMP/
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
rsync -avz -e "ssh -i ~/.ssh/id_rsa" /etc/puppet/ group-e@20.40.64.18:/home/group-e/storage/mgmt/mgmt-puppet-$TIMESTAMP/
rsync -avz -e "ssh -i ~/.ssh/id_rsa" /opt/scripts/ group-e@20.40.64.18:/home/group-e/storage/mgmt/mgmt-scripts-$TIMESTAMP/
```

***

### Create a init.pp inside manifest file

**Description**: This Puppet manifest defines a backup class that automatically configures backup jobs based on the server's role (app, db, or mgmt). It sets up the /opt/scripts directory, deploys the correct backup script, and schedules a cron job to run it four times daily at staggered intervals to balance load.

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

**Description**: Assign the backup class to each node in your site.pp, specifying the correct role (app, db, or mgmt) so Puppet knows which script and schedule to apply.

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

**Description**: Run the Puppet agent on each server to fetch and apply the configuration, including script deployment and cron setup.

**Command**: `sudo puppet agent -t`

***

### Check for cron job, and run the backup script

**Description**: Verify that the backup cron job is installed and that the script works by executing it manually. This helps confirm that your rsync commands and database dumps are configured correctly.

**Command**: `sudo crontab -l` `sudo /opt/scripts/backup.sh`
![image](https://github.com/user-attachments/assets/1db0e18d-1530-4a11-b3f6-312d1a06432b)
![image](https://github.com/user-attachments/assets/51a0d70c-885c-4b60-8654-088356e226f4)
![image](https://github.com/user-attachments/assets/2b990110-d52b-46c8-81eb-93b9fa875af0)

***

Here the back up file inside the offsite server
![image](https://github.com/user-attachments/assets/3e2536e7-623c-490a-9982-b9570bb7d56c)
