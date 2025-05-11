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