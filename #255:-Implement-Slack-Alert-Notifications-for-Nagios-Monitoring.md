## Step by step

### Direct to the puppet module path

**Description**: 

**Command**: `cd /etc/puppetlabs/code/modules`

***

### Create a folder 

**Description**: 

**Command**: `sudo mkdir -p slack_plugin/{manifests,files,templates}`

***

### direct to slack_plugin file

**Description**: 

**Command**: cd slack_plugin/files

***

### Install the Perl modules

**Description**: 

**Command**: 
`class your_module_name {`
  
  `# Install required Perl modules`
  `package { [`
    `'libwww-perl',`
    `'libcrypt-ssleay-perl',`
    `'liblwp-protocol-https-perl',`
  `]:`
    `ensure => installed,`
  `}`

`}`
***

### get the web

**Description**: 

**Command**: sudo wget https://raw.github.com/tinyspeck/services-examples/master/nagios.pl

***

### login to slack api and copy the token and server name

**Description**: 

![image](https://github.com/user-attachments/assets/e249ff93-4d0a-4ece-b181-ae0d37450d60)

***

### Edit the nagios.pl

**Description**: add the token and web server name 

![image](https://github.com/user-attachments/assets/5c1731b3-8000-430c-a1cc-5881a03dc42e)

***

### Copy file to /usr/lib/nagios/plugins/ and give it 0755

**Description**: 

**Command**: `sudo cp nagios.pl /usr/lib/nagios/plugins/`, `sudo chmod 0755 /usr/lib/nagios/plugins/nagios.pl`

***

### Create the Slack command config file

**Description**: 

**Command**: 
`define command {`
        `command_name notify-service-by-slack`
        `command_line /usr/lib/nagios/plugins/nagios.pl -field slack_channel=#group-c -field \`
        `HOSTALIAS="$HOSTNAME$" -field SERVICEDESC="$SERVICEDESC$" \`
        `-field SERVICESTATE="$SERVICESTATE$" -field SERVICEOUTPUT="$SERVICEOUTPUT$" \`
        `-field NOTIFICATIONTYPE="$NOTIFICATIONTYPE$"`
`}`

`define command {`
        `command_name notify-host-by-slack`
        `command_line /usr/lib/nagios/plugins/nagios.pl -field slack_channel=#group-c -field \`
        `HOSTALIAS="$HOSTNAME$" -field HOSTSTATE="$HOSTSTATE$" \`
        `-field HOSTOUTPUT="$HOSTOUTPUT$" \`
        `-field NOTIFICATIONTYPE="$NOTIFICATIONTYPE$"`
`}`

***

### 

**Description**: 

**Command**: 

***

### 

**Description**: 

**Command**: 

***

### 

**Description**: 

**Command**: 

***

### 

**Description**: 

**Command**: 

***

### 

**Description**: 

**Command**: 

***

## Challenges
Text

***
