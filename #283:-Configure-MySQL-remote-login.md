Link to the ticket: https://rt.dataraster.com/Ticket/Display.html?id=283&results=5bae38b3d5970489595c370358c2e8f5

## Step by step

### Log into MySQL

**Description**: On the database sever login to MySQL

**Command**: sudo mysql -u root -p
***

### Create a database for ownCloud

**Description**: Create a dedicated database for ownCloud to use

**Command**:

CREATE DATABASE owncloud;

CREATE USER ’owncloud’@’app-c’ IDENTIFIED BY ’secure_password_123’;

GRANT ALL PRIVILEGES ON owncloud.* TO ’owncloud’@’app-c’;

FLUSH PRIVILEGES;

EXIT;
***

### Go to application sever

**Description**: Install MySQL client

**Command**: 

sudo apt install mysql-client-core-8.0

sudo apt install mysql-client
***

### Test remote database connection

**Description**: Run commands

**Command**: 

sudo mysql -u owncloud -h db-c -p

Enter password: secure_password_123

Verify connection: STATUS;

Exit: EXIT;

***