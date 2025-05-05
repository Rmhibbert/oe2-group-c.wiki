## Step by step

### Create configuration file

**Description**: This step creates a new Apache virtual host configuration file specifically for OwnCloud. This file will define how Apache serves the OwnCloud application.

**Command**: <pre>sudo nano /etc/apache2/sites-available/owncloud.conf</code></pre>

***

### Add this secure configuration

**Description**: Add a secure virtual host configuration that sets the domain, document root, permissions, and necessary Apache environment variables for OwnCloud. This ensures proper URL routing and disables unwanted features like WebDAV.

**Command**: 
```apache
<VirtualHost *:80>
    ServerName group-c.op-bit.nz
    DocumentRoot /var/www/owncloud

    <Directory /var/www/owncloud>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
        DirectoryIndex index.php
        FallbackResource /index.php

        <IfModule mod_dav.c>
            Dav off
        </IfModule>

        SetEnv HOME /var/www/owncloud
        SetEnv HTTP_HOME /var/www/owncloud
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
![image](https://github.com/user-attachments/assets/33ec0037-8db1-43dc-86c2-53c1a6e35a5c)

***

### Install required Apache modules

**Description**: Enable necessary Apache modules required by OwnCloud to work correctly. These modules handle things like URL rewriting, environment variables, and content negotiation.

**Command**: <pre>sudo a2enmod ssl headers env rewrite dir mime setenvif</code></pre>

***

### Enable site and restart Apache

**Description**: Disable the default Apache site and enable the newly created OwnCloud configuration. Restart Apache to apply the changes.

**Command**:
<pre>
# Disable default site
sudo a2dissite 000-default.conf
# Enable owncloud config
sudo a2ensite owncloud.conf
# Restart Apache
sudo systemctl restart apache2
</code></pre>

***

### Set proper permissions

**Description**: Ensure that Apache (www-data user) has the correct ownership and permissions for the OwnCloud directory. This prevents permission errors and improves security by restricting file access.

**Command**:
<pre>
sudo chown -R www-data:www-data /var/www/owncloud/
sudo find /var/www/owncloud/ -type d -exec chmod 755 {} \;
sudo find /var/www/owncloud/ -type f -exec chmod 640 {} \;
</code></pre>

***

## Challenges
Text

***
