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

### Add rule 1 in /usr/local/bin/prometheus

**Description**: This step defines two Prometheus rule groups: a recording rule to calculate free memory percentage, and an alerting rule to detect when an instance is down for more than 1 minute.

**Command**: 
```yaml
groups:
  - name: record-rules
    interval: 30s
    rules:
      - record: node_memory_MemFree_in_percent
        expr: 100 - (100 * node_memory_MemFree_bytes / node_memory_MemTotal_bytes)
        labels:
          team: backend

  - name: alert-rules
    interval: 30s
    rules:
      - alert: InstanceDown
        expr: instance:up == 0
        for: 1m
        labels:
          severity: warning
          team: infrastructure
        annotations:
          summary: "Instance [{{ $labels.instance }}] down"
          description: "[{{ $labels.instance }}] of [{{ $labels.job }}] has been down for more than 1 minute."
```

***

### Add Rule 2 

**Description**: This rule group includes a recording rule to summarize HTTP in-progress requests by job, and an alerting rule that triggers if CPU usage exceeds 85% for 10 minutes.

**Command**: 
```yaml
groups:
  - name: example-rules
    interval: 30s
    rules:
      - record: job:http_inprogress_requests:sum
        expr: sum(http_inprogress_requests) by (job)
        labels:
          team: backend

      - alert: HighCPULoad
        expr: instance:node_cpu_utilization:rate5m > 0.85
        for: 10m
        labels:
          severity: warning
          team: infrastructure
        annotations:
          summary: "High CPU load on {{ $labels.instance }}"
          description: "CPU usage is above 85% for more than 10 minutes."

```

***

### Validate Rules

**Description**: Ensure the Prometheus rule files (rule1.yml and rule2.yml) are syntactically correct before applying them.

**Command**: `sudo ./promtool check rules rule1.yml` and `sudo ./promtool check rules rule2.yml`
![image](https://github.com/user-attachments/assets/0f212f6c-5f11-4c12-b4af-6a5508781b35)

***

### Add the rule to prometheus.yml file

**Description**: Link the rule files in the main Prometheus configuration so they are loaded on startup.

**Command**: 
<pre>
rule_files:
- "rule1.yml"
- "rule2.yml"
</pre>
![image](https://github.com/user-attachments/assets/b41a05fd-bd7c-434f-90e9-927f522162c3)

***

### Restart Prometheus

**Description**: Reload Prometheus system configurations and apply the new rule files.

**Command**: 
<pre>
sudo systemctl daemon-reload
sudo systemctl restart prometheus
</pre>
![image](https://github.com/user-attachments/assets/a6b02ae2-cc24-4f1e-9801-4ad6bab91d55)

***

### Install Grafana

**Description**: Set up Grafana to visualize metrics and alerts from Prometheus.

**Command**: 
<pre>
# Install dependencies
sudo apt-get install -y apt-transport-https software-properties-common
# Add Grafana GPG key
sudo wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
# Add Grafana APT repository
sudo echo "deb https://packages.grafana.com/oss/deb stable main" \
| sudo tee -a /etc/apt/sources.list.d/grafana.list
# Update package list
sudo apt-get update
# Install Grafana
sudo apt-get install grafana
sudo systemctl start grafana-server
</pre>
![image](https://github.com/user-attachments/assets/0d5c447c-201e-4194-a6f7-4971be494b96)

***

### Start and Enable Grafana

**Description**: Enable Grafana to start at boot and allow web access through port 3000.

**Command**: 
<pre>
sudo systemctl enable --now grafana-server
sudo systemctl start grafana-server
sudo systemctl status grafana-server
sudo ufw allow 3000/tcp
</pre>
![image](https://github.com/user-attachments/assets/24fc958f-849a-4b18-a870-8c7341e82478)

Website Link: [Grafana Webpage](http://13.75.232.244:3000/login)
Usernanme: admin
Password: GreenClassroom2025
![image](https://github.com/user-attachments/assets/5405175f-042f-4764-bfc9-3e74b0f983b7)

***

### Configure Grafana with Prometheus

**Description**: To connect Prometheus, go to Connections, choose Data Sources, and click Add a data source. Select Prometheus from the list, enter the Prometheus server's IP address, and then click Save & Test to confirm the connection is working.

**Command**: 
![image](https://github.com/user-attachments/assets/7dec67ac-a8d3-41e9-88bf-c39fd59d7dca)
![image](https://github.com/user-attachments/assets/76600bb6-3de0-45dc-95a4-8228cdb94400)

***

### Import Node Exporter Dashboard

**Description**: In Grafana, click the + icon and select Import, then enter the dashboard ID **1860** and click Load. After click load, select Prometheus as the data source, and click import to load the dashboard. Vertify both of the prometheus and grafana server is up.

**Command**: 
![image](https://github.com/user-attachments/assets/a823684c-a25b-4c32-afba-0d8e49cd1ddc)
![image](https://github.com/user-attachments/assets/8a8495d8-2528-46b6-a1f8-4b5c8d2b2684)
![image](https://github.com/user-attachments/assets/bbb93383-760a-4ae7-8c0e-c8b825e2c6c4)

***

## Challenges
No Challenges

***
