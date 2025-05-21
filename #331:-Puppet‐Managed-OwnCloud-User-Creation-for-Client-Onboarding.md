## Step by step

### Create module for owncloud users

**Description**: go to module folder on mgmt server

**Command**: cd /etc/puppetlabs/code/modules

***

**Description**: Create the structure

**Command**: sudo mkdir -p owncloud_users/manifests owncloud_users/files owncloud_users/templates
***

**Description**: Create the files

**Command**: cd manifests then sudo touch init.pp and sudo touch config.pp
***