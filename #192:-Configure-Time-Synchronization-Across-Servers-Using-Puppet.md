link to ticket: https://rt.dataraster.com/Ticket/Display.html?id=192

## Step by step

### Module setup

**Description**: change directory to /etc/puppetlabs/code/modules

![](https://github.com/user-attachments/assets/1c3611be-bbe6-484a-9275-b266492cb5e3)

**Command**: cd /etc/puppetlabs/code/modules
***
**Description**: create the modules directory

![](https://github.com/user-attachments/assets/9be7add6-62a1-4404-aabf-502057bf032c)

**Command**: sudo mkdir -p ntp_service/files ntp_service/templates ntp_service/manifests
***

**Description**: Create an init.pp in the manifests subdirectory

![](https://github.com/user-attachments/assets/297a4c84-9d12-4d23-b0ff-2edd61b96173)

**Command**: cd ntp_service/manifests then sudo touch init.pp
***

### NTP Module Manifest

**Description**: Edit innit.pp file

**Command**: sudo nano init.pp
***

**Description**: Enter the following code

**Command**: 

class ntp_service {
        include ntp_service::install, ntp_service::config, ntp_service::service
}

class ntp_service::install {
        package { "ntp":
                ensure => present,
        }
}

class ntp_service::config {
        if $hostname == "mgmt-c" {
                $restrict = "restrict 10.25.0.0 mask 255.255.0.0 nomodify notrap"
                $server = "server 127.127.1.0"
                $fudge = "127.127.1.0 stratum 10"
        } else {
                $restrict = ""
                $server = "server mgmt-c prefer"
                $fudge = ""
        }
        file { "/etc/ntp.conf":
                ensure => present,
                owner => "root",
                group => "root",
                mode => "0444",
                content => template("ntp_service/ntp.conf.erb"),
        }
}

class ntp_service::service {
        service { "ntp":
                ensure => running,
                enable => true,
        }
}

***

## Templates

**Description**: Create a ntp.conf.erb file in templates

**Command**: cd templates then sudo touch ntp.conf.erb

***

**Description**: Edit the content of the file

**Command**: sudo nano ntp.conf.erb and enter the following code from this file https://github.com/OlayinkaOP/OE2/blob/main/ntp.conf.erb

***

## Applying the Module

**Description**: Apply the module to each line in node definitions 

**Command**: sudo nano /etc/puppetlabs/code/environments/production/manifests/site.pp
then 
include ntp_service

![](https://github.com/user-attachments/assets/c301bb81-a346-4008-bbdd-7ac6243d8896)

***

