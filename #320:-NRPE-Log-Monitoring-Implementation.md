## Step by step

### Create the Custom Log Monitoring Script

**Description**: Write a script to detect ERROR, CRITICAL, and WARNING log entries from the past 5 minutes.

**Command**: `sudo nano /usr/lib/nagios/plugins/check_syslog_logs.sh`

```bash
#!/bin/bash

LOG_FILE="/var/log/syslog"
PATTERNS="ERROR|CRITICAL|WARNING"
THRESHOLD_WARNING=3
THRESHOLD_CRITICAL=10

# Get matching log lines
MATCHES=$(tail -n 100 "$LOG_FILE" | grep -E "$PATTERNS")
COUNT=$(echo "$MATCHES" | wc -l)

# Flatten log lines into one line
MATCHED_LOGS=$(echo "$MATCHES" | tr '\n' ' ')

if [ "$COUNT" -ge "$THRESHOLD_CRITICAL" ]; then
    echo "CRITICAL: $COUNT suspicious entries found - $MATCHED_LOGS"
    exit 2
elif [ "$COUNT" -ge "$THRESHOLD_WARNING" ]; then
    echo "WARNING: $COUNT suspicious entries found - $MATCHED_LOGS"
    exit 1
else
    echo "OK: Only $COUNT suspicious entries"
    exit 0
fi
```

**Code Explanation**: This script monitors the last 100 lines of /var/log/syslog for occurrences of the keywords ERROR, CRITICAL, or WARNING, counts how many times they appear, and returns an appropriate Nagios-compatible status—OK if fewer than 3 matches are found, WARNING if there are 3 to 9 matches, and CRITICAL if 10 or more matches are found.


***

### Make the Script Executable

**Description**: NRPE can execute the script under the nagios user.

**Command**: 
```bash
sudo chmod +x /usr/lib/nagios/plugins/check_syslog_logs.sh
sudo chown nagios:nagios /usr/lib/nagios/plugins/check_syslog_logs.sh
```

***

### Register Script in NRPE Config

**Description**: Add the custom command definition to the NRPE configuration file.

**Command**: 
```bash
sudo nano /etc/puppetlabs/code/modules/nrpe/files/nrpe.cfg
command[check_syslog_logs]=/usr/lib/nagios/plugins/check_syslog_logs.sh
```
![image](https://github.com/user-attachments/assets/8259f3cf-47df-4ce9-87b2-54cd2873f1bc)

***

### Restart NRPE Service

**Description**: Apply the configuration changes by restarting the NRPE service.

**Command**: `sudo systemctl restart nagios-nrpe-server`

***

### Test Script and Force Logs

**Description**: Verify the script works and simulate alerts using logger.

**Command**: 
```bash
logger "TEST ERROR: Simulated error for Nagios alert"
sudo -u nagios /usr/lib/nagios/plugins/check_syslog_logs.sh
```
![image](https://github.com/user-attachments/assets/68c640fc-4592-4b04-bf19-5da9911c7ad1)

***

### Run the check in db server

**Description**:

**Command**: `sudo /usr/lib/nagios/plugins/check_syslog_logs.sh`
![image](https://github.com/user-attachments/assets/080bbf5d-c471-4377-aa0d-84211a2efa3f)

***

### Configure check_syslog_logs Service in Nagios

**Description**: Defines a new Nagios service that monitors suspicious log entries on the db-c host using the custom check_syslog_logs NRPE command. It checks the logs every 5 minutes, alerts when the number of matches exceeds thresholds, and notifies the slackgroup contact group for real-time incident visibility

**Command**: 
```bash
nagios_service { 'syslog-alerts':
  service_description   => 'Syslog Log Alerts',
  host_name             => 'db-c',
  target                => '/etc/nagios4/conf.d/ppt_services.cfg',
  check_command         => 'check_nrpe!check_syslog_logs',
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
![image](https://github.com/user-attachments/assets/c33ad348-3721-41a7-a70b-fb33da8a3147)


### Apply Changes and Restart Nagios Services

**Description**: After defining the new service, these commands apply the Puppet configuration and restart both the NRPE and Nagios services to ensure the new check is recognized and functioning correctly

**Command**: 
```bash
sudo puppet agent --test
sudo systemctl restart nagios-nrpe-server
sudo systemctl restart nagios4.service
```
![image](https://github.com/user-attachments/assets/7b5d1d27-f35c-473c-9ec7-2805b26b0e53)

***

## Challenges
Text

***
