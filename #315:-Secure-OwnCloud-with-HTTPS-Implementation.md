## Step by step

### Install certbot

**Description**: Use commands

**Command**:

sudo apt update
sudo apt install certbot python3-certbot-apache -y

***

### Register email

**Description**: Register email for first-time login

**Command**:

sudo certbot register --agree-tos --email hibbrm1@student.op.ac.nz

***

### Create Let’s Encrypt’s Config Files

**Description**: Create files and set permission

**Command**:

cd /etc/letsencrypt
sudo touch cli.ini list.sh renew.sh renew-cron.sh delete.sh group-c.op-bit.nz.sh

sudo chmod +x *.sh

***

### Create Let’s Encrypt’s Config Files

**Description**: Create files and set permission

**Command**:

cd /etc/letsencrypt
sudo touch cli.ini list.sh renew.sh renew-cron.sh delete.sh group-c.op-bit.nz.sh

sudo chmod +x *.sh

***

### Edit the contents of the files

**Description**: cli.ini

**Command**:

rsa-key-size = 4096
email = hibbrm1@student.op.ac.nz
agree-tos = True
authenticator = webroot
# post-hook = service apache2 reload
***

**Description**: list.sh

**Command**: 

#!/bin/bash

LE_PATH="/usr/bin"
LE_CB="certbot"

"$LE_PATH/$LE_CB" certificates

***

**Description**: renew.sh

**Command**:

#!/bin/bash

LE_PATH="/usr/bin"
LE_CB="certbot"

"$LE_PATH/$LE_CB" renew

***

**Description**: renew-cron.sh

**Command**:

#!/bin/bash

LE_PATH="/usr/bin"
LE_CB="certbot"

"$LE_PATH/$LE_CB" renew --no-self-upgrade --noninteractive

***

**Description**: delete.sh

**Command**:

#!/bin/bash

LE_PATH="/usr/bin"
LE_CB="certbot"

function get_certificate_names()
{
  "$LE_PATH/$LE_CB" certificates | grep -iE "certificate name" | awk -F: '{gsub(/\s+/, "", $2); printf("- %s\n", $2)}'
}

echo "Available Certificates:"

get_certificate_names
echo

read -p "Which certificate do you want to delete: " -r -e answer
if [ -n "$answer" ]; then
  "$LE_PATH/$LE_CB" delete --cert-name "$answer"
fi

***

**Description**: group-c.op-bit.nz.sh

**Command**:

#!/bin/bash
LE_PATH="/usr/bin"
LE_CB="certbot"

# Replace example.com with your domain name(s)
export DOMAINS="-d group-c.op-bit.nz"

"$LE_PATH/$LE_CB" certonly --config /etc/letsencrypt/cli.ini "$DOMAINS"

***

### Create an SSL certificate

**Description**: This does not work

**Command**:

sudo /etc/letsencrypt/group-c.op-bit.nz.sh

***