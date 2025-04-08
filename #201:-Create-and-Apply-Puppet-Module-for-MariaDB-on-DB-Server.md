## Step by step

### Setup a folder in management server

**Description**: Create a standard Puppet module structure for MariaDB in the /etc/puppetlabs/code/modules directory on your Puppet master.

**Command**: To create folder `sudo mkdir mariadb`, To create file `sudo touch init.pp` 

![image](https://github.com/user-attachments/assets/143bc034-611b-42c9-9642-35251851dac3)

***

### Configuration 50-server.cnf

**Description**: Configuration 50-server.cnf file for MariaDB, which you can find in here: https://github.com/OlayinkaOP/OE2/blob/main/50-server.cnf

**Command**: `sudo nano 50-server.cnf`

***

### Install MariaDB class

**Description**: Install class handles the installation of MariaDB and its dependencies, and put the code in install.pp files

**Command**: `class mariadb::install {
package { "mariadb-server":
ensure => present,
require => User["mysql"],
}
user { "mysql":
ensure => present,
comment => "MariaDB user",
gid => "mysql",
shell => "/bin/false",
require => Group["mysql"],
}
group { "mysql":
ensure => present,
}
}`

***

### Config Class

**Description**: Config class manage the config of MariaDB, paste this code into config.pp

**Command**: `class mariadb::config {
file { "/etc/mysql/mariadb.conf.d/50-server.cnf":
ensure => present,
source => "puppet:///modules/mariadb/50-server.cnf",
mode => "0444",
owner => "root",
group => "root",
require => Class["mariadb::install"],
notify => Class["mariadb::service"],
}
}`

***

### Service class

**Description**: Config the service class to ensure that the MariaDB service is running and enabled to start on boot, paste this config into service.pp file

**Command**: `class mariadb::service {
service { "mysql":
ensure => running,
hasstatus => true,
hasrestart => true,
enable => true,
require => Class["mariadb::config"],
}
}`

*** 

### Combine all class together

**Description**: Combine all the MariaDB class together, paste this code into init.pp file

**Command**: `class mariadb {
include mariadb::install, mariadb::config, mariadb::service
}`

***

### Apply the Module

**Description**: Apply the module to a node, an include the maria server into the DB node

**Command**: `include mariadb`

***

### Apply the module

**Description**: Run Puppet Agent on the Node

**Command**: `sudo puppet agent --test`

***

### Check MariaDB Service Status

**Description**: Ensure the service is running properly

**Command**: `sudo systemctl status mysql` if it not running run this code `sudo systemctl start mysql`
![image](https://github.com/user-attachments/assets/692e79d2-ef39-463b-8bf8-5db11a7578bc)

***

### Test MariaDB Connection

**Description**: Try logging in to MariaDB

**Command**: `sudo mysql -u root -p`
![image](https://github.com/user-attachments/assets/ec54aa1c-95b2-4fe9-9cd2-ac68c3704c19)

***

## Challenges
I encountered an issue while running the test agent to apply the module to the Nagios server. The error was caused by a problem in the disk setup code.

***
