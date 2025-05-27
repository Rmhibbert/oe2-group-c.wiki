## Step by step

### Create a folder for system_update and create init.pp file

**Description**: This module ensures all servers regularly update their package lists and apply security patches automatically. It installs unattended-upgrades and configures it to run daily.

**Command**: 
```bash
sudo mkdir -p /etc/puppetlabs/code/environments/production/modules/system_update/manifests
sudo nano /etc/puppetlabs/code/environments/production/modules/system_update/manifests/init.pp
```

Content inside

```bash
class system_update {
  # Update package index
  exec { 'apt_update':
    command => '/usr/bin/apt-get update',
    path    => ['/usr/bin', '/usr/sbin'],
  }

  # Upgrade packages
  exec { 'apt_upgrade':
    command     => '/usr/bin/apt-get upgrade -y',
    refreshonly => true,
    subscribe   => Exec['apt_update'],
    path        => ['/usr/bin', '/usr/sbin'],
  }

  # Ensure unattended-upgrades is installed and enabled
  package { 'unattended-upgrades':
    ensure => installed,
  }

  file { '/etc/apt/apt.conf.d/20auto-upgrades':
    ensure  => file,
    content => "APT::Periodic::Update-Package-Lists \"1\";\nAPT::Periodic::Unattended-Upgrade \"1\";\n",
    mode    => '0644',
  }

  service { 'unattended-upgrades':
    ensure => running,
    enable => true,
  }
}
```

![image](https://github.com/user-attachments/assets/77108f86-2b61-4e09-85a5-4239fed631f6)

**Code Explanation**

| **Code Snippet**                                              | **Explanation**                                                                 |
|---------------------------------------------------------------|---------------------------------------------------------------------------------|
| `class system_update {`                                       | Declares a new Puppet class named `system_update`.                            |
| `exec { 'apt_update': ... }`                                  | Defines a resource to run `apt-get update` to refresh package lists.           |
| `command => '/usr/bin/apt-get update'`                        | Specifies the exact command to be executed.                                    |
| `path => ['/usr/bin', '/usr/sbin']`                           | Ensures Puppet can find the command in these directories.                      |
| `exec { 'apt_upgrade': ... }`                                 | Defines a resource to upgrade installed packages using `apt-get upgrade -y`.   |
| `refreshonly => true`                                         | Runs this upgrade only if the `apt_update` command makes a change.             |
| `subscribe => Exec['apt_update']`                             | Subscribes to the `apt_update` exec, creating a dependency link.               |
| `package { 'unattended-upgrades': ... }`                      | Ensures the `unattended-upgrades` package is installed.                        |
| `file { '/etc/apt/apt.conf.d/20auto-upgrades': ... }`         | Creates/overwrites config file to enable automatic daily updates.              |
| `content => "...APT::Periodic..."`                            | Sets daily auto-update and auto-upgrade with correct configuration lines.      |
| `mode => '0644'`                                              | File permissions: readable by all, writable by root.                           |
| `service { 'unattended-upgrades': ... }`                      | Makes sure the service is running and enabled to start on boot.                |
| `ensure => running`                                           | Starts the service immediately if not already running.                         |
| `enable => true`                                              | Enables the service to start automatically on system boot.                     |
| `}`                                                           | Ends the class declaration.                                                    |

***

### Apply the Module in site.pp for all puppet agent node

**Description**: Included the system_update class in each agent node’s configuration. This ensures the update process is applied across all relevant servers through centralized control.

**Command**: `include system_update`

![image](https://github.com/user-attachments/assets/ead5a71b-0cd7-45d3-aba3-941e1a808c7b)

***

### Run Puppet Agent to Apply System Update

**Description**: Triggered Puppet agent runs on each node to apply the system_update module. This executed the apt-get update and apt-get upgrade commands automatically.

**Command**: `sudo puppet agent -test`

***

### Check System Package Update + Auto Updates

**Description**: Used apt list --upgradable to confirm no pending updates. An empty list confirmed that all packages were successfully upgraded.

**Command**: `apt list --upgradable`

![image](https://github.com/user-attachments/assets/004907a0-dd9f-4448-9145-12415227e67c)
![image](https://github.com/user-attachments/assets/bf4b8799-52ef-4c61-b0a8-ef5ba048a306)
![image](https://github.com/user-attachments/assets/41d5c618-9732-4978-a829-676900897403)

This screenshot **Listing... Done** this mean that all of the system have been fully updated

***

### Create SSH Hardening Module

**Description**: Created a module to secure SSH access by Disabling root login, Reducing login grace time, and Limiting failed authentication attempts.

**Command**: 
```bash
sudo mkdir -p /etc/puppetlabs/code/environments/production/modules/ssh_hardening/manifests
sudo nano /etc/puppetlabs/code/environments/production/modules/ssh_hardening/manifests/init.pp
```

Content inside

```bash 
class ssh_hardening {
  file_line { 'Disable root login':
    path  => '/etc/ssh/sshd_config',
    line  => 'PermitRootLogin no',
    match => '^PermitRootLogin',
  }

  file_line { 'Set LoginGraceTime':
    path  => '/etc/ssh/sshd_config',
    line  => 'LoginGraceTime 30',
    match => '^LoginGraceTime',
  }

  file_line { 'Set MaxAuthTries':
    path  => '/etc/ssh/sshd_config',
    line  => 'MaxAuthTries 3',
    match => '^MaxAuthTries',
  }

  service { 'ssh':
    ensure     => running,
    enable     => true,
    subscribe  => File_line['Disable root login'],
  }
}
```

![image](https://github.com/user-attachments/assets/e68f71ab-54b9-48ca-ab20-4e76d974854f)

**Code Explanation** 

| **Code Snippet**                                             | **Explanation**                                                                 |
|--------------------------------------------------------------|---------------------------------------------------------------------------------|
| `class ssh_hardening {`                                      | Declares a new Puppet class called `ssh_hardening`.                            |
| `file_line { 'Disable root login': ... }`                    | Ensures the line `PermitRootLogin no` exists in the SSH config file.           |
| `path => '/etc/ssh/sshd_config'`                             | Specifies the path to the SSH configuration file.                              |
| `line => 'PermitRootLogin no'`                               | The line to be added/ensured in the file.                                      |
| `match => '^PermitRootLogin'`                                | Replaces the line if it already exists, instead of duplicating.                |
| `file_line { 'Set LoginGraceTime': ... }`                    | Ensures the `LoginGraceTime 30` setting is present in SSH config.              |
| `match => '^LoginGraceTime'`                                 | Replaces existing `LoginGraceTime` line if found.                              |
| `file_line { 'Set MaxAuthTries': ... }`                      | Limits the number of allowed SSH authentication attempts.                      |
| `match => '^MaxAuthTries'`                                   | Replaces an existing `MaxAuthTries` line if present.                           |
| `service { 'ssh': ... }`                                     | Manages the SSH service to ensure it's running and enabled.                    |
| `ensure => running`                                          | Starts the SSH service if it isn't already running.                            |
| `enable => true`                                             | Enables the SSH service to start on system boot.                               |
| `subscribe => File_line['Disable root login']`              | Restarts SSH if the `Disable root login` setting changes.                      |
| `}`                                                          | Ends the class declaration.                                                    |


***

### Install puppetlabs-stdlib on the Puppet Master

**Description**: Installed a required module to use file_line resources in Puppet, allowing modification of specific lines in SSH config files.

**Command**: `sudo puppet module install puppetlabs-stdlib`

***

### Apply the Module in site.pp for all puppet agent node

**Description**: Included the ssh_hardening class in all Puppet agent nodes to automate enforcement of secure SSH configurations.

**Command**: `include ssh_hardening`

![image](https://github.com/user-attachments/assets/be7d0846-d1d3-4573-8ff7-db437bff732f)

***

### Run Puppet Agent to Apply SSH Hardening for each agent

**Description**: Applied the hardening policies to each agent, updating /etc/ssh/sshd_config and restarting the SSH service as needed.

**Command**: `sudo puppet agent -test`

![image](https://github.com/user-attachments/assets/ce5d75a1-7b50-4287-8949-aa0851e02ba0)
![image](https://github.com/user-attachments/assets/d83c49f3-0de4-480a-8527-469bc581c044)
![image](https://github.com/user-attachments/assets/1eb14959-26a7-4e3a-95bc-de2cb6052314)

***

### Confirm that SSH setting changed

**Description**: Used grep to verify that PermitRootLogin, LoginGraceTime, and MaxAuthTries were correctly modified in each server’s SSH configuration.

**Command**: `grep -Ei 'PermitRootLogin|LoginGraceTime|MaxAuthTries' /etc/ssh/sshd_config`

![image](https://github.com/user-attachments/assets/b37ac624-577a-49df-a539-3e0cc16dcbea)
![image](https://github.com/user-attachments/assets/6c6143cf-80e7-404b-910e-43e54403be10)
![image](https://github.com/user-attachments/assets/3cd71b2d-3314-4ece-be10-0f55679cb726)

***

### Create fail2ban Puppet Module, and jail.local config

**Description**: Designed a Puppet module to install and configure Fail2Ban, which helps defend against SSH brute-force attacks by banning IPs after repeated failed logins.

**Command**: 
```bash
sudo mkdir -p /etc/puppetlabs/code/environments/production/modules/fail2ban/{manifests,files}
sudo nano /etc/puppetlabs/code/environments/production/modules/fail2ban/files/jail.local
```

Content inside

```bash
[sshd]
enabled = true
port    = ssh
filter  = sshd
logpath = /var/log/auth.log
maxretry = 4
bantime  = 1800
findtime = 900
```

**Code Explanation**

| **Directive**        | **Value**             | **Explanation**                                                                 |
|----------------------|-----------------------|---------------------------------------------------------------------------------|
| `[sshd]`             | —                     | Defines a jail named `sshd` for monitoring SSH login attempts.                  |
| `enabled`            | `true`                | Activates this jail so that Fail2Ban monitors SSH.                             |
| `port`               | `ssh`                 | Specifies the port to monitor (uses default SSH port, typically 22).           |
| `filter`             | `sshd`                | Uses the built-in `sshd` filter to detect failed login patterns in logs.       |
| `logpath`            | `/var/log/auth.log`   | File to monitor for suspicious SSH login attempts.                             |
| `maxretry`           | `4`                   | IP gets banned after 4 failed login attempts within the `findtime` window.     |
| `bantime`            | `1800` (seconds)      | Banned IP stays blocked for 30 minutes (1800 seconds).                         |
| `findtime`           | `900` (seconds)       | Time window (15 minutes) to count the `maxretry` attempts.                     |

***

### Create Puppet Manifest to Install and Configure Fail2Ban

**Description**: Defined SSH-specific ban rules in jail.local, including a 30-minute ban time and detection window of 15 minutes for 4 failed login attempts.

**Command**: `sudo nano /etc/puppetlabs/code/environments/production/modules/fail2ban/manifests/init.pp`

Content inside

```bash
class fail2ban {
  package { 'fail2ban':
    ensure => installed,
  }

  file { '/etc/fail2ban/jail.local':
    ensure  => file,
    source  => 'puppet:///modules/fail2ban/jail.local',
    owner   => 'root',
    group   => 'root',
    mode    => '0644',
    notify  => Service['fail2ban'],
  }

  service { 'fail2ban':
    ensure => running,
    enable => true,
  }
}
```

![image](https://github.com/user-attachments/assets/2213fc7b-1982-4a05-b200-aae7285e0783)

**Code Explanation**

| **Resource Type** | **Title/Field**                  | **Value**                                   | **Explanation**                                                                 |
|-------------------|----------------------------------|---------------------------------------------|---------------------------------------------------------------------------------|
| `class`           | `fail2ban`                       | —                                           | Declares a class to manage Fail2Ban installation and configuration.            |
| `package`         | `'fail2ban'`                     | `ensure => installed`                       | Ensures that the `fail2ban` package is installed on the system.                |
| `file`            | `'/etc/fail2ban/jail.local'`     | `source => puppet:///modules/fail2ban/jail.local`<br>`owner => 'root'`<br>`group => 'root'`<br>`mode => '0644'`<br>`notify => Service['fail2ban']` | Manages the `jail.local` file:<br>– pulls from the Puppet master<br>– ensures correct permissions<br>– triggers a restart of `fail2ban` if the file changes. |
| `service`         | `'fail2ban'`                     | `ensure => running`<br>`enable => true`     | Makes sure Fail2Ban is running and enabled at boot time.                      |


***

### Apply the Module in site.pp for all puppet agent node

**Description**: Ensured every agent server includes the fail2ban class so the intrusion prevention system is deployed consistently.

**Command**: `include fail2ban`

![image](https://github.com/user-attachments/assets/9fc6977e-db06-4512-b982-a96574488f1a)

***

### Run Puppet Agent to Apply Fail2Ban for each agent

**Description**: Triggered the installation and configuration of Fail2Ban on each node using Puppet, ensuring automated and repeatable deployment.

**Command**: `sudo puppet agent --test`

![image](https://github.com/user-attachments/assets/0f152387-8451-4ef3-aee2-0a2f903cbef0)
![image](https://github.com/user-attachments/assets/92cae3a1-8af3-47db-a68c-277c0fe912ae)
![image](https://github.com/user-attachments/assets/c764ca2c-95c4-43cc-b082-adaef1541c19)

***

### Check Fail2Ban if it running 

**Description**: Used systemctl status to check that the Fail2Ban service is active and enabled on all agent nodes.

**Command**: `sudo systemctl status fail2ban`

![image](https://github.com/user-attachments/assets/d068e8b4-0aa0-451c-9c2f-c8650170ce3b)
![image](https://github.com/user-attachments/assets/81fe5856-618c-4d91-858e-71ad5dc34129)
![image](https://github.com/user-attachments/assets/95f7a261-1864-4a7b-b5e8-fcfe8b804097)

***

### Check the SSH jail is active

**Description**: Verified that the SSH jail is monitoring /var/log/auth.log and is capable of banning IPs on failed login attempts using fail2ban-client.

**Command**: `sudo fail2ban-client status sshd`

![image](https://github.com/user-attachments/assets/ba5f4625-60a7-4a65-95a9-b76cedaa1b70)
![image](https://github.com/user-attachments/assets/d585f2e9-3ed2-4815-8601-d005305f58f7)
![image](https://github.com/user-attachments/assets/90db0fbf-2617-4b3a-b006-0e6255792e46)

***

### Create a module folder and script for ssh monitor 

**Description**: Wrote a custom Nagios plugin (check_auth_failures.sh) that scans for recent SSH login failures in the log. Alerts are triggered based on thresholds defined in the script.

**Command**: 

```bash
sudo mkdir -p /etc/puppetlabs/code/environments/production/modules/ssh_monitor/files
sudo nano /etc/puppetlabs/code/environments/production/modules/ssh_monitor/files/check_auth_failures.sh
```

Content inside

```bash
#!/bin/bash

count=$(grep "Failed password" /var/log/auth.log | grep "$(date --date='5 min ago' '+%b %e %H')" | wc -l)

if [ "$count" -ge 5 ]; then
  echo "CRITICAL: $count failed SSH login attempts in the last 5 minutes."
  exit 2
elif [ "$count" -ge 1 ]; then
  echo "WARNING: $count failed SSH login attempts in the last 5 minutes."
  exit 1
else
  echo "OK: No recent failed SSH logins."
  exit 0
fi
```

![image](https://github.com/user-attachments/assets/3ad9eede-cbb3-4fe0-a27a-63c06521b28f)

**Code Explanation**

| **Line / Block**                                             | **Purpose / Explanation**                                                                 |
|--------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| `#!/bin/bash`                                                | Declares the script as a Bash script (shebang).                                           |
| `count=$(...)`                                               | Counts failed SSH login attempts in the last 5 minutes using `grep` and `date`.           |
| `grep "Failed password"`                                     | Filters lines from `/var/log/auth.log` that mention failed SSH login attempts.            |
| `grep "$(date --date='5 min ago' '+%b %e %H')"`              | Further filters for entries within the last 5 minutes (based on timestamp).               |
| `wc -l`                                                      | Counts the number of matching lines (i.e. failed attempts).                               |
| `if [ "$count" -ge 5 ]; then`                                | If 5 or more failures → trigger CRITICAL alert (Nagios exit code 2).                     |
| `elif [ "$count" -ge 1 ]; then`                              | If 1–4 failures → trigger WARNING alert (Nagios exit code 1).                             |
| `else`                                                       | If 0 failures → return OK (Nagios exit code 0).                                           |
| `echo "..."; exit N`                                         | Prints appropriate message and returns the corresponding Nagios exit code.                |

***

### Create the Puppet manifest for ssh_monitor

**Description**: Created a Puppet manifest to deploy the plugin and register it as a monitoring command in NRPE automatically — reducing manual errors and ensuring idempotency.

**Command**: 
```bash
sudo mkdir manifests
sudo nano /etc/puppetlabs/code/environments/production/modules/ssh_monitor/manifests/init.pp
```

Content inside

```bash
class ssh_monitor {
  file { '/usr/lib/nagios/plugins/check_auth_failures.sh':
    ensure  => file,
    source  => 'puppet:///modules/ssh_monitor/check_auth_failures.sh',
    owner   => 'root',
    group   => 'root',
    mode    => '0755',
  }

  file_line { 'add_auth_log_check_to_nrpe':
    path  => '/etc/nagios/nrpe.cfg',
    line  => 'command[check_auth_failures]=/usr/lib/nagios/plugins/check_auth_failures.sh',
    match => '^command\[check_auth_failures\]=',
    notify => Service['nagios-nrpe-server'],
  }
}
```

![image](https://github.com/user-attachments/assets/91afe5af-c7a7-46f9-b30b-5c6433b172a6)

**Code Explanation**

| Line/Block | Resource | Explanation |
|------------|----------|-------------|
| `class ssh_monitor {` | Class Declaration | Defines a new Puppet class called `ssh_monitor`. |
| `file { '/usr/lib/nagios/plugins/check_auth_failures.sh':` | `file` resource | Manages the plugin script file used to check SSH login failures. |
| `ensure  => file,` | Attribute | Ensures that the file exists on the target node. |
| `source  => 'puppet:///modules/ssh_monitor/check_auth_failures.sh',` | Attribute | Specifies the source file from the Puppet fileserver within the `ssh_monitor` module. |
| `owner   => 'root',` | Attribute | Sets the owner of the file to `root`. |
| `group   => 'root',` | Attribute | Sets the group of the file to `root`. |
| `mode    => '0755',` | Attribute | Gives the file executable permissions for owner, group, and others. |
| `file_line { 'add_auth_log_check_to_nrpe':` | `file_line` resource | Ensures a specific command line is present in the NRPE configuration file. |
| `path  => '/etc/nagios/nrpe.cfg',` | Attribute | Points to the file to be edited (`nrpe.cfg`). |
| `line  => 'command[check_auth_failures]=/usr/lib/nagios/plugins/check_auth_failures.sh',` | Attribute | The line to be inserted/ensured in the file. |
| `match => '^command\[check_auth_failures\]=',` | Attribute | If a matching line exists, it will be replaced. Prevents duplication. |
| `notify => Service['nagios-nrpe-server'],` | Attribute | Restarts the NRPE service if the line is changed. |
| `}` | Closing Block | Ends the `file_line` resource declaration. |
| `}` | Closing Block | Ends the `ssh_monitor` class. |

***

### Apply the Module in site.pp for all puppet agent node

**Description**: Included the ssh_monitor module for each server to ensure log monitoring is configured consistently via Puppet.

**Command**: `include ssh_monitor`

![image](https://github.com/user-attachments/assets/3a319ba6-def4-454b-b8a0-74fef89c02be)

***

### Run Puppet Agent to Apply SSH_Monitoring for each agent

**Description**: Executed Puppet agent on each node to deploy the plugin script and update the NRPE config, linking it to the Nagios system.

**Command**: `sudo puppet agent --test`

![image](https://github.com/user-attachments/assets/72cdeb03-c769-46b9-bc29-3032cf9b112e)
![image](https://github.com/user-attachments/assets/09fb5fd6-9d68-41de-bf00-9b77bd2f7324)
![image](https://github.com/user-attachments/assets/9fd01ece-40df-47c9-9ea6-a484ed9ff7be)

***

### Check log for SSH login fail

**Description**: Tested the plugin directly to confirm it detects SSH login failures and returns the correct status (OK, WARNING, or CRITICAL).

**Command**: sudo /usr/lib/nagios/plugins/check_auth_failures.sh

![image](https://github.com/user-attachments/assets/fb95a6d2-c57a-4cf3-92f0-1f7e6072921f)
![image](https://github.com/user-attachments/assets/a20095ed-75ea-469f-9171-505a78e54214)
**DB server screenshot**

You can also verify the warning directly from the management server using the following command:
```bash
/usr/lib/nagios/plugins/check_nrpe -H db-c -c check_auth_failures
```
This confirms that the DB server recorded 3 failed SSH login attempts, triggered by intentionally entering the wrong password during testing.

![image](https://github.com/user-attachments/assets/40ec1570-5125-4395-a9cd-ca16c0535e77)

***

### Added the service to nagios config

**Description**: Defined a new Nagios service using Puppet to run the check_auth_failures plugin across the core-servers hostgroup. This enabled central monitoring for SSH brute-force attempts.

**Command**: `sudo nano /etc/puppetlabs/code/modules/nagios/manifests/config.pp`

Content inside

```bash
nagios_service { 'ssh-login-failures-core':
  service_description   => 'SSH Login Failures',
  hostgroup_name        => 'core-servers',
  target                => '/etc/nagios4/conf.d/ppt_services.cfg',
  check_command         => 'check_nrpe!check_auth_failures',
  max_check_attempts    => 3,
  retry_interval        => 1,
  check_interval        => 5,
  check_period          => '24x7',
  notification_interval => 30,
  notification_period   => '24x7',
  notification_options  => 'w,u,c',
  contact_groups        => 'slackgroup',
  mode                  => '0644',
}
```

***

### Apply the nagios service

**Description**: Ran Puppet on the Nagios master to apply the new service definition and ensure it gets written into the proper configuration files.

**Command**: `sudo puppet agent --test`

![image](https://github.com/user-attachments/assets/74d75812-f874-415d-9fef-e90db75d66c5)

***

### Restart nagios monitoring service

**Description**: Restarted the Nagios service to load the new SSH login failure checks, making them live in the monitoring system.

**Command**: `sudo systemctl restart nagios`

***

As demonstrated, the db server triggered a warning status in the Nagios web UI after intentionally entering incorrect SSH credentials. This confirms that the SSH login monitoring is working correctly — detecting failed login attempts and reporting them through the alert system.

![image](https://github.com/user-attachments/assets/85cbf661-9e4c-4692-9bc0-44a92d0813e6)

## Challenges
None

***
