## Step by step

### Login to mysql, and create a user

**Description**: A dedicated backup user is created in MySQL to allow mysqldump to safely extract data from the owncloud database. The user has minimal privileges, enhancing security by avoiding use of the root account during automated backups.

**Command**: `sudo mysql -u root -p`
```bash
CREATE USER 'backup_user'@'localhost' IDENTIFIED BY 'StrongPassword123!';
GRANT SELECT, LOCK TABLES, SHOW VIEW ON owncloud.* TO 'backup_user'@'localhost';
FLUSH PRIVILEGES;
```
![image](https://github.com/user-attachments/assets/aa9175b8-0556-40f5-9e7f-b9d3f7b3c73b)

***

### Update backup-db.sh

**Description**: The backup script is updated to support both daily and weekly backups, with file naming based on the current day. It stores backups in /opt/backups, uses rsync to securely transfer files to a remote server, and deletes older backups based on a retention policy (7 days for daily, 21 days for weekly).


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

**Code Explination**
| Line / Section                                                                 | What It Does                                                                                       |
|--------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| `#!/bin/bash`                                                                  | Specifies that the script should run using the Bash shell.                                         |
| `TIMESTAMP=$(date +%F_%H-%M)`                                                  | Generates a timestamp in the format `YYYY-MM-DD_HH-MM` for naming the backup file.                |
| `DAY_OF_WEEK=$(date +%u)`                                                     | Gets the day of the week (1 = Monday, ..., 7 = Sunday) to determine if the backup is daily/weekly. |
| `BACKUP_DIR="/opt/backups"`                                                   | Sets the local directory where backups will be stored.                                             |
| `mkdir -p "$BACKUP_DIR"`                                                      | Creates the backup directory if it doesn't already exist.                                          |
| `if [ "$DAY_OF_WEEK" -eq 7 ]; then TYPE="weekly"; else TYPE="daily"; fi`      | Determines if the backup is `weekly` (Sunday) or `daily` (other days).                            |
| `FILENAME="db-owncloudsql-$TYPE-$TIMESTAMP.sql"`                              | Creates a filename that includes the type and timestamp.                                           |
| `BACKUP_PATH="$BACKUP_DIR/$FILENAME"`                                         | Combines the backup directory and filename into a full path.                                       |
| `mysqldump -u backup_user -p'StrongPassword123!' --single-transaction owncloud > "$BACKUP_PATH"` | Dumps the `owncloud` MySQL database to the backup file using consistent snapshot mode.             |
| `#gpg --symmetric --cipher-algo AES256 "$BACKUP_PATH"`                        | *(Optional)* Encrypts the backup using GPG with AES-256 (commented out by default).               |
| `#BACKUP_PATH="$BACKUP_PATH.gpg"`                                             | *(Optional)* Updates the backup path to point to the encrypted `.gpg` file.                        |
| `rsync -avz -e "ssh -i ~/.ssh/id_rsa" "$BACKUP_PATH" group-c@20.40.64.18:/home/group-c/storage/db/` | Transfers the backup securely to a remote server using `rsync` over SSH.                           |
| `find "$BACKUP_DIR" -name "db-owncloudsql-daily-*.sql" -mtime +7 -delete`     | Deletes daily backups older than 7 days.                                                           |
| `find "$BACKUP_DIR" -name "db-owncloudsql-weekly-*.sql" -mtime +21 -delete`   | Deletes weekly backups older than 21 days.                                                         |

***

### Edit the init file

**Description**: The Puppet init.pp file is edited to schedule the backup script to run at 2 AM, but only for the DB server. This ensures backups are automated without affecting other server roles (app/mgmt).

**Command**: `'db'   => ['2'], `
![image](https://github.com/user-attachments/assets/3bb043f7-3d97-46ef-8538-c35a4b3bb185)

***

### Deploy the Script to Your DB Node

**Description**: Test the Db server, and run the backup script manaully

**Command**: 
```bash
sudo puppet agent -t
/opt/scripts/backup.sh
```

***

![image](https://github.com/user-attachments/assets/4b434451-8444-4c83-adbb-acffc7cdf906)

The backup script correctly produces daily backups. Weekly backups have not appeared yet because the script only generates them on Sundays. This behavior is intentional, following the logic built into the script based on the day of the week.

## Challenges
Text

***
