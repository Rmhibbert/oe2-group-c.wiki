## Step by step

### Access ownCloud in browser

**Description**: After completing the server setup, open your browser and navigate to the ownCloud installation page using the provided URL. This interface will allow you to complete the initial configuration.

**Command**: URL: http://group-c.op-bit.nz/owncloud

***

### Change the group name in the link to group-c

**Description**: If you're using a different group (e.g., group-c instead of group-f), update the URL in your browser accordingly to reflect your own domain setup. This ensures you're accessing your group's instance of ownCloud.

**Command**: 
![image](https://github.com/user-attachments/assets/78f4f984-ef67-48c7-8ea0-83c9fdbd3ffe)

***

### Create admin account and configure the database

**Description**: Set up your admin account and connect to the database. This step finalizes your ownCloud installation by establishing the credentials and data storage required for the application.

**Command**: 
![image](https://github.com/user-attachments/assets/82575167-962d-4d1d-9ebb-abcdcf9ca1ee)

***

### Configure trusted domains

**Description**: OwnCloud restricts access to only trusted domains for security reasons. You need to manually add your domain (group-c.op-bit.nz) to the trusted domains list using the occ command-line tool. This ensures OwnCloud will allow access from your configured URL.

**Command**: <pre>sudo -u www-data php /var/www/owncloud/occ config:system:set trusted_domains 1 --\ \
value=group-c.op-bit.nz </code></pre>
![image](https://github.com/user-attachments/assets/15dfe3e6-5b43-4d9e-92f9-2915a23231bd)

***

### Login to the owncloud server using admin login

**Description**: Once setup is complete, log in to ownCloud with the admin account you created to begin managing files, users, and settings.

**Command**: 
![image](https://github.com/user-attachments/assets/cdbf4add-af14-43fc-b224-9f0c9000df52)

***

## Challenges
No Challenges

***
