## Step by step

### Login to mysql, and create a user

**Description**:

**Command**: `sudo mysql -u root -p`
```bash
CREATE USER 'backup_user'@'localhost' IDENTIFIED BY 'StrongPassword123!';
GRANT SELECT, LOCK TABLES, SHOW VIEW ON owncloud.* TO 'backup_user'@'localhost';
FLUSH PRIVILEGES;
```
![image](https://github.com/user-attachments/assets/aa9175b8-0556-40f5-9e7f-b9d3f7b3c73b)

***

### Update backup-db.sh

**Description**: 

**Command**: 
```bash
#!/bin/bash

TIMESTAMP=$(date +%F_%H-%M)
DAY_OF_WEEK=$(date +%u)  # 1 = Monday, 7 = Sunday

# Local backup directory
BACKUP_DIR="/opt/backups"
mkdir -p "$BACKUP_DIR"

# Determine backup type
if [ "$DAY_OF_WEEK" -eq 7 ]; then
    TYPE="weekly"
else
    TYPE="daily"
fi

# Backup file naming
FILENAME="db-owncloudsql-$TYPE-$TIMESTAMP.sql"
BACKUP_PATH="$BACKUP_DIR/$FILENAME"

# Perform the MySQL dump
mysqldump -u backup_user -p'StrongPassword123!' --single-transaction owncloud > "$BACKUP_PATH"

# Optional: Encrypt the backup
#gpg --symmetric --cipher-algo AES256 "$BACKUP_PATH"
#BACKUP_PATH="$BACKUP_PATH.gpg"

# Transfer backup to remote server via rsync + SSH
rsync -avz -e "ssh -i ~/.ssh/id_rsa" "$BACKUP_PATH" group-c@20.40.64.18:/home/group-c/storage/db/

# Retention policy: Delete old backups
find "$BACKUP_DIR" -name "db-owncloudsql-daily-*.sql" -mtime +7 -delete
find "$BACKUP_DIR" -name "db-owncloudsql-weekly-*.sql" -mtime +21 -delete

```
![image](https://github.com/user-attachments/assets/6edc366b-9d00-4c22-9804-ef32fa15ea18)


***

### Edit the init file

**Description**: 

**Command**: `'db'   => ['2'], `
![image](https://github.com/user-attachments/assets/3bb043f7-3d97-46ef-8538-c35a4b3bb185)

***

### Deploy the Script to Your DB Node

**Description**: 

**Command**: 
```bash
sudo puppet agent -t
/opt/scripts/backup.sh
```

***

![image](https://github.com/user-attachments/assets/4b434451-8444-4c83-adbb-acffc7cdf906)

The daily back up is running, but the weekly is not, because i have sent the weekly backup to once a week

## Challenges
Text

***
