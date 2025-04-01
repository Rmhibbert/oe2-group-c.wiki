Link to the ticket: https://rt.dataraster.com/Ticket/Display.html?id=244&results=5193d32cbc6cb93fdb9010ad9c5c5728

## Install the NRPE server

### install the nagios-nrpe-server

**Description**: On the DB server download nagios-nrpe-server

**Command**: sudo apt-get install nagios-nrpe-server

***

## NRPE Server configuration

### edit the config file 

**Description**: nano into the config file 

**Command**: sudo nano /etc/nagios/nrpe.cfg


### edit the allowed hosts 

**Description**: In the config file add the allowed hosts

**Command**: allowed_hosts=127.0.0.1,::1,db-c



### edit the disk check

**Description**: In the config file change the command so it checks the correct disk

**Command**: check_sda1=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /dev/sda1

### Restart

**Description**: Restart the system 

**Command**: sudo systemctl restart nagios-nrpe-server

***

## Nagios Server Configuration

### Install plugin

**Description**: install the nagios-nrpe-plugin package

**Command**: sudo apt-get install nagios-nrpe-plugin

### Create a new host group 

**Description**: Create a Remote Disks host group to put DB-c in

**Command**: 

#create new hostgroup for db
  nagios_hostgroup { "remote-disks":
    target => "/etc/nagios4/conf.d/ppt_hostgroups.cfg",
    mode => "0644",
    alias => "Remote Disks",
    members => "db-c",
  }

### Create a new service

**Description**: create a new service that performs the disk check via NRPE

**Command**:   
  nagios_service { "remote-disks":
    service_description => "Remote Disks",
    hostgroup_name => "remote-disks",
    target => "/etc/nagios-plugins/config/check_nrpe.cfg",
    check_command => "check_sda1",
    max_check_attempts => 3,
    retry_check_interval => 1,
    normal_check_interval => 5,
    check_period => "24x7",
    notification_interval => 30,
    notification_period => "24x7",
    notification_options => "w,u,c",
    contact_groups => "admins",
    mode => "0644",
  }


***



