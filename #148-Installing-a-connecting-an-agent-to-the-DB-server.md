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

![](https://github.com/user-attachments/assets/cf748d4a-6de1-43d5-9d7f-110852bbde32)

**Command**: sudo nano /etc/puppetlabs/puppet/puppet.conf

***

**Description**: Start and enable puppet

**Command**: 
sudo systemctl start puppet
sudo systemctl enable puppet

***

**Description**: Verify if the puppet is running

![](https://github.com/user-attachments/assets/f6630ae0-b22f-4645-9921-9d573d7c5dea)

**Command**: sudo systemctl status puppet

***

**Description**: Connect your agent to the puppet server

**Command**: sudo puppet agent --server=mgmt-c --no-daemonize --verbose --onetime

***

**Description**: we signed the certificate on management and now its connected

**Command**: 
![](https://github.com/user-attachments/assets/eca27a77-e095-476e-b321-01f159afd2b5)

***




