# Incident response

### Trigger/Root Cause(s):
The error message is Can't connect to MySQL server on 'db-c:3306' (111)
Which means connection refused

### - Impact:
DB Servers Service on host db-c

### - Detection:
It was identified via our slack notifications 

![image](https://github.com/user-attachments/assets/53a807fc-f218-44be-a286-14ac3f5eed76)

### - Resolution Steps:

* I logged into my db server and ran this command sudo systemctl status mysql
* This told me I had an issue 2025-05-25 20:38:42 0 [Warning] Can't create test file '/var/lib/mysql/db-c.lower-test'
* Which I assume means MariaDB cannot write to /var/lib/mysql so its a permission issue
* This was wrong as it had the correct permission 
* I ran df -h, now I know the issue /dev/root is full 100%
* using this sudo du -sh /* 2>/dev/null I can identify large top-level directories /var is using 27 GB out of your 29 GB total disk space
* I then run sudo du -sh /var/* 2>/dev/null and see that /var/tmp is using 26 GB 
* It's intended for temporary files so should be good to clean up
* I have found the issue after running sudo find /var/tmp -type f -exec du -h {} + | sort -rh | head -n 20 this finds large files
* ![image](https://github.com/user-attachments/assets/18bf8a90-9968-41c4-8f3d-eefee93ab598)
* Delete the diskbomb directory to free space sudo rm -rf /var/tmp/diskbomb
* I the used df -h again and I can now see my /dev/root only uses 14%
* Make sure permissions are correct again then start mariadb
* sudo find /var/lib/mysql -type d -exec chmod 750 {} \; sudo find /var/lib/mysql -type f -exec chmod 660 {} \; sudo chown -R mysql:mysql /var/lib/mysql
* sudo systemctl start mariadb
* then restart and test sudo systemctl restart mariadb sudo systemctl status mariadb
* still having issues so I ran this command to see if mariaDB was running ps aux | grep mariadb
* That is when I discovered this file sim_mariadb_attack.sh the then looked at its location /usr/local/bin/tmp$ ls and discovered the other script sim_disk_attack.sh
* I removed them, using shred rather than rm as it overwrites it first to stop recovery of the scripts 
* sudo shred -u /usr/local/bin/tmp/sim_disk_attack.sh
* sudo shred -u /usr/local/bin/tmp/sim_mariadb_attack.sh


### - Correspondence with Affected Parties:
Include communication with the reporting Operations team member and the manager
- Before and After Evidence:
Screenshots, logs, or command outputs showing system state before and after remediation.

### - Sub Tickets (if any):

https://rt.dataraster.com/Ticket/Display.html?id=342&results=711977685d3f11b73a32fdefd855742d

### - Time Taken:
Total time spent investigating and resolving the issue.

### - Lessons Learned:
Key takeaways or process improvements identified from this incident.

### - Tools/Action Items:
List any tools, scripts, or configurations used .
