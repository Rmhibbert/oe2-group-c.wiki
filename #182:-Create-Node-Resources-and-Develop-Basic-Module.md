## Step by step

### Creating the module

**Description**: Navigate to the Puppet modules directory on your management server.

**Command**: `cd /etc/puppetlabs/code/modules`

***

### Creating Required Directories

**Description**: Create the necessary directory structure for the sudo module.

**Command**: `mkdir -p sudo/files sudo/templates sudo/manifests`

***

### Creating the init.pp Manifest File

**Description**: Every Puppet module requires an init.pp file inside the manifests directory.

**Command**: `cd manifests` then `sudo touch init.pp`

***

### Editing init.pp

**Description**: Open init.pp in a text editor and add the following Puppet class definition.

**Command**: `nano sudo/manifests/init.pp`

Content of init.pp

`class sudo {
  package { 'sudo':
    ensure => present,
  }
  file { '/etc/sudoers':
    owner  => 'root',
    group  => 'root',
    mode   => '0440',
    source => 'puppet:///modules/sudo/etc/sudoers',
    require => Package['sudo'],
  }
}`

***

### 

**Description**: 

**Command**: 

***

### 

**Description**: 

**Command**: 

***

### 

**Description**: 

**Command**: 

***

### 

**Description**: 

**Command**: 

***

### 

**Description**: 

**Command**: 

***


## Challenges


***
