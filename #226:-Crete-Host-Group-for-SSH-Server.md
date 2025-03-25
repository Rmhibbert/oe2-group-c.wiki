### Direct to config.pp

**Description**: Direct your directory to config.pp 

**Command**: `cd /etc/puppetlabs/code/modules/nagios/manifest` then `sudo nano config.pp`

***

### Add the ssh server host group

**Description**: Create a host group for all servers running SSH

**Command**: 
nagios_hostgroup { "my-ssh-servers":
target => "/etc/nagios4/conf.d/ppt_hostgroups.cfg",
mode => "0644",
alias => "My SSH Servers",
members => "db-x.oe2.org.nz, app-x.oe2.org.nz, backup-x.oe2.org.nz",
}

***

### Add the database server host group

**Description**: Create a host group for DB server

**Command**: 
nagios_hostgroup { "my-database-server":
    target => "/etc/nagios4/conf.d/ppt_hostgroups.cfg",
    mode => "0644",
    alias => "My DB Server",
    members => "db-c",
  }

***



