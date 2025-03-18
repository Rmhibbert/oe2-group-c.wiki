Link to ticket: https://rt.dataraster.com/Ticket/Display.html?id=210&results=0836e74e5a0cf44f72cac717b03f453a

## Step by step for Install class

### Text Change directories

**Description**: Change into the modules directory

**Command**: /etc/puppetlabs/code/modules
***

### Create the module set up

**Description**: 

![](https://github.com/user-attachments/assets/e7f76750-069a-4635-89f0-9020e8f02184)


**Command**: To create folder sudo mkdir nagios, To create file sudo touch init.pp
***

### Nagios install class

**Description**: the install class installs the nagios package

**Command**: 
class nagios::install {
package { "nagios4":
ensure => present,
require => User["nagios"],
}
user { "nagios":
ensure => present,
comment => "Nagios user",
gid => "nagios",
shell => "/bin/false",
require => Group["nagios"],
}
group { "nagios":
ensure => present,
}
}

***

### Create combine class in init.pp file

**Description**: add the install class to init.pp

**Command**: class nagios {include nagios::install}
***

### Apply the module

**Description**: Add the module to site.pp

**Command**: cd /etc/puppetlabs/code/environments/production/manifests 

then add include nagios under mgmt server
***

### Apply the module

**Description**: Run Puppet Agent on the Node

**Command**: sudo puppet agent --test

![](https://github.com/user-attachments/assets/22239cff-7ca0-4109-bab8-16eb8807c45d)


***

### Update install.pp

**Description**: Add in a nagios plugin to my install file 

**Command**:

 exec { "nagios_plugin":
        command => '/opt/puppetlabs/bin/puppet module install puppetlabs-nagios_core',
        creates => '/etc/puppetlabs/code/enviroments/production/modules/nagios_core',
        require =>  Package['nagios4'],
 }

***


