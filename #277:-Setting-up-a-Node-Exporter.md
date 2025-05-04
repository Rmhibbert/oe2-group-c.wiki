## Step by step

### Install Node Exporter on Backup Server

**Description**: Download the Node Exporter binary package from the official Prometheus GitHub repository. This package includes the precompiled binary necessary to expose system metrics for Prometheus to collect.

**Command**: `wget https://github.com/prometheus/node_exporter/releases/download/v1.9.1/`
`node_exporter-1.9.1.linux-amd64.tar.gz`

![image](https://github.com/user-attachments/assets/6da1b8e4-d6b3-43f1-a31f-df2a34689107)

***

### Extract the tarball file and cd into the file

**Description**: Unpack the downloaded tar.gz archive to extract the Node Exporter executable and other files. Then, change into the extracted directory to access the binary.

**Command**: `tar -xvf node_exporter-1.9.1.linux-amd64.tar.gz`
`cd node_exporter-1.9.1.linux-amd64`

![image](https://github.com/user-attachments/assets/8b99f482-3764-4925-96a0-384269a2121b)

***

### run this comand 

**Description**: Start Node Exporter manually to confirm it runs correctly. This command launches the exporter, which begins exposing system metrics on port 9100

**Command**: `./node_exporter`
![image](https://github.com/user-attachments/assets/f28ce8b2-c2ed-4df9-b6ff-beb5093818bd)
![image](https://github.com/user-attachments/assets/40ec0e30-02b7-43c0-bd79-8eaf4b89f448)

***

### Copy the node_exporter into /usr/local/bin/

**Description**: Move the Node Exporter binary to /usr/local/bin/ so it is accessible system-wide and can be managed via a systemd service.

**Command**: `sudo cp node_exporter /usr/local/bin/`

***

### Create a systemd file for node_exporter, and add the following code

**Description**: Create a new systemd service unit file for Node Exporter, allowing it to be managed like other background services. This configuration ensures Node Exporter runs under the prometheus user and starts automatically at boot.

**Command**: `sudo nano /etc/systemd/system/node_exporter.service`

```ini
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```

***

### Now start and enable the node exporter

**Description**: Reload systemd to recognize the new service file, then start and enable Node Exporter so it runs now and automatically on every system reboot. The firewall is also configured to allow traffic on port 9100.

**Command**: 
```bash
sudo systemctl daemon-reload
sudo systemctl start node_exporter
sudo systemctl enable node_exporter
sudo ufw allow 9100/tcp
```

*** 

### Check the status of node_exporter

**Description**: Verify that Node Exporter is running correctly and listening on the expected port. This confirms that the service is active and there are no issues with the configuration.

**Command**: `sudo systemctl status node_exporter.service`
![image](https://github.com/user-attachments/assets/631da8c4-3dc0-4cf9-a6b1-2aa55bd69cf5)

***

### Edit the prometheus.yml file

**Description**: Update Prometheus’s configuration file to add the Node Exporter as a scrape target. This allows Prometheus to collect system metrics from the Backup server.

**Command**: `sudo nano /usr/local/bin/prometheus/prometheus.yml` and `sudo nano prometheus-2.53.4.linux-amd64/prometheus.yml`
```yaml
- job_name: 'node-exporter'
  static_configs:
    - targets: ['localhost:9100']
```

***

## Challenges
Text

***
