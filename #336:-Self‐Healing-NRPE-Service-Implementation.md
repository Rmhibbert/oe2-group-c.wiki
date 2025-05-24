## Step by step

### Text

**Description**:

**Command**: `sudo nano /usr/local/nagios/libexec/eventhandlers/restart_nrpe.sh`

```bash
#!/bin/bash

HOST="$1"
LOGFILE="/var/log/nagios/nrpe_recovery.log"

sudo -u group-d ssh -o StrictHostKeyChecking=no "$HOST" "sudo /usr/bin/systemctl restart nagios-nrpe-server"

if [ $? -eq 0 ]; then
    echo "$(date): Successfully restarted NRPE on $HOST" >> "$LOGFILE"
else
    echo "$(date): FAILED to restart NRPE on $HOST" >> "$LOGFILE"
    exit 2
fi

```

***

### Text

**Description**: 

**Command**: `sudo chmod +x /usr/local/nagios/libexec/eventhandlers/restart_nrpe.sh`

***

### Text

**Description**:

**Command**: `sudo nano /etc/nagios4/conf.d/event_handler_nrpe.cfg`

```bash
define command {
    command_name    restart-nrpe
    command_line    /usr/local/nagios/libexec/eventhandlers/restart_nrpe.sh $HOSTADDRESS$
}

```

***

### Add the service

**Description**:

**Command**: sudo nano /etc/puppetlabs/code/modules/nagios/manifests/config.pp

```bash
nagios_service { "check-nrpe-server":
  use                     => "generic-service",
  hostgroup_name          => "core-servers",
  service_description     => "NRPE Server Health",
  check_command           => "check_nrpe!check_users",
  max_check_attempts      => 4,
  check_interval          => 1,
  retry_interval          => 1,
  check_period            => "24x7",
  notification_interval   => 30,
  notification_period     => "24x7",
  notification_options    => "w,u,c,r",
  contact_groups          => "slackgroup",
  event_handler           => "restart-nrpe",
  event_handler_enabled   => 1,
  target                  => "/etc/nagios4/conf.d/ppt_services.cfg",
  mode                    => "0644",
}
```

***

### Apply the module and restart nrpe and nagios

**Description**:

**Command**: 

```bash
sudo puppet agent --test
sudo systemctl restart nagios-nrpe-server.service
sudo systemctl restart nagios4.service
```

***

### Text

**Description**:

**Command**:

***

### Text

**Description**:

**Command**:

***

### Text

**Description**:

**Command**:

***

## Challenges
Text

***
