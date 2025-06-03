Link to ticket: https://rt.dataraster.com/Ticket/Display.html?id=354

## Step by step

### Find passwords for 01 and 03

**Description**: Locate file that holds passwords for owncloud users so we know what to change it to

**Command**: sudo cat /var/www/owncloud/user_list.csv | grep -E "ocuser01|ocuser03"

![image](https://github.com/user-attachments/assets/f3b361ed-0da8-438d-b46f-dc5b73243be8)

***

### List backups from the range 30 May – 3 July:

**Description**: On the DB server find the backups 

**Command**: ls -lh /opt/backups | grep 'db-owncloudsql'

![image](https://github.com/user-attachments/assets/17669207-7716-4389-bba5-3dd564169f55)

***