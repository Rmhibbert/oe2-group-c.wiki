# Prepare the server for Management server and App server

## Step by step

### Updated all the server

**Description**: Ensured that all servers were updated and had proper network connectivity.

**Command**: `sudo apt update && sudo apt upgrade`
***

### Navigate to etc folder

**Description**: Navigate to the /etc directory and open the hosts file.

**Command**: `sudo nano hosts`
***

### Add host entries

**Description**: Add the private IP and server hostname entries of all other servers to the hosts file, excluding the server you are currently on.

**Command**: 
* 10.2.0.5 mgmt-c
* 10.2.0.4 db-c
* 10.2.0.6 backup-c
* 10.2.0.7 apps-c

![image](https://github.com/user-attachments/assets/3a150390-9940-45c0-bfaf-aa2631680db6)
![image](https://github.com/user-attachments/assets/3da66e84-7c6a-4144-ab6d-195da797ff8b)
***

### Ping other server

**Description**: After adding the private IP addresses of the other servers, ping the management server from the app server to verify connectivity.

**Command**: `ping mgmt-c`

![image](https://github.com/user-attachments/assets/860c78fc-85ee-4c94-bbc1-38b877dbd919)
***

## Challenges
None

***
