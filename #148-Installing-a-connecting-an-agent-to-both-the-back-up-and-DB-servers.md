## Step by step

link to the ticket: https://rt.dataraster.com/Ticket/Display.html?id=148

**Description**: Install puppet package

**Command**:
wget https://apt.puppet.com/puppet7-release-jammy.deb
sudo dpkg -i puppet7-release-jammy.deb
sudo apt update

sudo apt install puppet-agent -y

***

**Description**: Edit the config files

**Command**: sudo nano /etc/puppetlabs/puppet/puppet.conf

***