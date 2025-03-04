## Add the Puppet repository

**Description**: Download and install the Puppet 7 repository package on the database server. This step ensures that Puppet can be installed and updated using apt.

**Command**:
* `wget https://apt.puppet.com/puppet7-release-jammy.deb`
* `sudo dpkg -i puppet7-release-jammy.deb`
* `sudo apt update`

***

## Install the Puppet agent package

**Description**: Install the Puppet agent package, which allows the server to communicate with the Puppet master.

**Command**: `sudo apt install puppet-agent -y`

***

## Configure the Puppet agent

**Description**: Modify the Puppet agent configuration file to specify the Puppet server and certificate name.

**Command**: `sudo nano /etc/puppetlabs/puppet/puppet.conf`
**Added the following line under main**


***

**Description**:

**Command**:
***


**Description**:

**Command**:
***


**Description**:

**Command**:
***