# Jenkins + Prometheus + Grafana
## setup → metrics → dashboards → alerting → operations

## Project Architecture
![Architecture](images/architecture.png)

## Final result

### Jenkins Dashboards
![Dashboard1](images/dashboard1.png)
![Dashboard1](images/dashboard2.png)

### Jenkins controller
![Dashboard1](images/controller-metrics.png)

### Nodes Dashboards
![Dashboard1](images/node-metric-1.png)

### Alert Manager
![Dashboard1](images/alertmanager.png)

### Jenkins Down alert
![Dashboard1](images/stop-jenkins-controller.png)

### Slack alert
![Dashboard1](images/jenkins-down-slack-alert.png)


## Components

- EC2 #1 – Jenkins Controller
- EC2 #2 – Prometheus , Grafana (+ Alertmanager)
- EC2 Agents – Jenkins workers (static or auto-scaled)
- ALB / NLB – Optional, but recommended for Jenkins UI
- Security Groups – Tight, explicit access
- EBS – Persistent storage (critical)

![Dashboard1](images/aws-servers.png)

## Networking and Security

| Security group | Port | Source |
| ------ | ------ | ------ |
| Jenkins| 8080  | ALB
|  | 22  | Bastion
|  | 50000  | Agents 
|  | 9000  | Prometheus 
| Prometheus | 9090   | Grafana
| Grafana  | 3000    | CIDR (ORG)

## Components setup
### Jenkins server installation
ssh to jenkins EC2
```sh
ssh -i your-key.pem ec2-user@<EC2_IP>
```
```sh
sudo yum update -y
sudo yum install -y yum-utils curl wget git unzip
sudo hostnamectl set-hostname jenkins-prod      # Set hostname
```
Disable root SSH login
```sh
sudo sed -i 's/^#PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
sudo systemctl restart sshd
```
INSTALL JAVA Jenkins LTS requires Java 17.
```sh
sudo yum install -y java-17-amazon-corretto
```
INSTALL JENKINS (LTS – PROD SAFE)
```sh
sudo wget -O /etc/yum.repos.d/jenkins.repo \
https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
sudo yum install -y jenkins
```
Configure jenkins service
/etc/sysconfig/jenkins
```sh
JENKINS_JAVA_OPTIONS="-Djava.awt.headless=true \
-Xms2g -Xmx2g \
-XX:+UseG1GC \
-XX:+AlwaysPreTouch"
```

Start and enable jenkins service
```sh
sudo systemctl daemon-reexec
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins
```
Get admin password:
```
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
## Access: http://<EC2-IP>:8080

File permissions
```sh
sudo chown -R jenkins:jenkins /var/lib/jenkins
sudo chmod -R 700 /var/lib/jenkins
```
## Access jenkins : http://<EC2-IP>:8080 

## SSH-based EC2 Jenkins Agents setup
Controller initiates SSH. Agents do not expose Jenkins ports.
On the agent EC2
```sh
sudo adduser jenkins
sudo mkdir -p /home/jenkins/.ssh
sudo chown -R jenkins:jenkins /home/jenkins
sudo chmod 700 /home/jenkins/.ssh
```
SSH key management(On Jenkins Controller)
Create a dedicated SSH key just for agents:
```sh
ssh-keygen -t ed25519 -f ~/.ssh/jenkins-agent -C "jenkins-agent-key"
```
Copy public key to agent
On agent
```sh
sudo su - jenkins
vi ~/.ssh/authorized_keys
<contents of jenkins-agent.pub>
:wq
chmod 600 ~/.ssh/authorized_keys
```
Edit /etc/ssh/sshd_config
```sh
PermitRootLogin no
PasswordAuthentication no
AllowUsers jenkins
```
```sh
sudo systemctl restart sshd
```
Install Java on agent
```sh
sudo yum install -y java-17-amazon-corretto
java -version                            #Verify
```

## Create agent node in Jenkins Controller
### Jenkins UI
Manage Jenkins → Nodes → New Node
Choose:
•	Permanent Agent
•	Name: linux-agent-01
### Node configuration (production values)
| Setting  | Value |
| ------ | ------ | 
| Remote root directory| /home/jenkins/agent  | 
| Labels| linux   | 
| Usage| Only build jobs with label  | 
| Launch method | Launch via SSH   | 
| Host | Agent private IP / DNS  | 
| Credentials | SSH private key  | 
| Host Key Verification | Known hosts file  | 

### Install Prometheus 
On prometheus server
```sh
sudo useradd --no-create-home prometheus
cd /tmp
curl -LO https://github.com/prometheus/prometheus/releases/download/v2.49.1/prometheus-2.49.1.linux-amd64.tar.gz
tar -xvf prometheus-*.tar.gz
sudo mv prometheus-*/prometheus /usr/local/bin/
sudo mv prometheus-*/promtool /usr/local/bin/
```
Create directories:
```sh
sudo mkdir /etc/prometheus /var/lib/prometheus
sudo chown prometheus:prometheus /var/lib/prometheus
```
Prometheus config (jenkins + nodes)
```sh
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "jenkins"
    metrics_path: /prometheus
    static_configs:
      - targets:
          - <IP>:8080

  - job_name: "node-exporter"
    static_configs:
      - targets:
          - <IP>:9100
          - <IP>:9100
          - <IP>:9100
alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - localhost:9093

rule_files:
  - /etc/prometheus/rules/*.yml
```
Run Prometheus as systemd service
create /etc/systemd/system/prometheus.service
```sh
[Unit]
Description=Prometheus
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus

Restart=always

[Install]
WantedBy=multi-user.target

```

```sh
sudo systemctl daemon-reload
sudo systemctl enable prometheus
sudo systemctl start prometheus
```

### Node Exporter (Controller + Agents)
Install on every EC2
```sh
curl -LO https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz
tar -xvf node_exporter-*.tar.gz
sudo mv node_exporter-*/node_exporter /usr/local/bin/
```
Run node exporter as a service
/etc/systemd/system/node_exporter.service
```sh
[Unit]
Description=Node Exporter
[Service]
User=nobody
ExecStart=/usr/local/bin/node_exporter
[Install]
WantedBy=multi-user.target
```
```sh
sudo systemctl daemon-reload
sudo systemctl enable prometheus
sudo systemctl start prometheus
```
### verify: curl http://localhost:9100/metrics

## Install Grafana 
```sh
sudo yum install -y https://dl.grafana.com/oss/release/grafana-10.3.1-1.x86_64.rpm
sudo systemctl enable grafana-server
sudo systemctl start grafana-server
```
Access: http://<PROMETHEUS-SERVER-IP>:3000

### Add Prometheus datasource
Settings → Data Sources → Prometheus  http://prometheus:9090
| Dashboard  | Grafana ID |
| ------ | ------ | 
| Jenkins Performance | 9964  | 
| Node Exporter Full | 1860   | 

### Setup Alerting
Install Alertmanager 
```sh
cd /tmp
curl -LO https://github.com/prometheus/alertmanager/releases/download/v0.27.0/alertmanager-0.27.0.linux-amd64.tar.gz
tar -xvf alertmanager-*.tar.gz
sudo mv alertmanager-*/alertmanager /usr/local/bin/
sudo mv alertmanager-*/amtool /usr/local/bin/
```
```sh
sudo mkdir /etc/alertmanager /var/lib/alertmanager
```
Alertmanager configuration
/etc/alertmanager/alertmanager.yml
```sh
global:
  resolve_timeout: 5m

route:
  receiver: "slack-notifications"
  group_by: ["alertname", "instance"]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

receivers:
- name: "slack-notifications"
  slack_configs:
  - api_url: "https://hooks.slack.com/services/T000/B000/XXXX"
    channel: "#jenkins-alerts"
    title: "{{ .CommonAnnotations.summary }}"
    text: >-
      {{ range .Alerts }}
      *Description:* {{ .Annotations.description }}
      *StartsAt:* {{ .StartsAt }}
      {{ end }}
```
Run Alertmanager as a service
/etc/systemd/system/alertmanager.service
```sh
[Unit]
Description=Alertmanager
After=network.target

[Service]
ExecStart=/usr/local/bin/alertmanager \
  --config.file=/etc/alertmanager/alertmanager.yml \
  --storage.path=/var/lib/alertmanager

Restart=always

[Install]
WantedBy=multi-user.target
```
```sh
sudo systemctl daemon-reload
sudo systemctl enable alertmanager
sudo systemctl start alertmanager
```
http://<alertmanager-ip>:9093 # verify

### Create Jenkins alert rules 
Create directory:
```sh
sudo mkdir /etc/prometheus/rules
```
### Jenkins alert rules file
/etc/prometheus/rules/jenkins-alerts.yml
```sh
groups:
- name: jenkins-alerts
  rules:

  - alert: JenkinsDown
    expr: up{job="jenkins"} == 0
    for: 1m
    labels:
      severity: critical
    annotations:
      summary: "Jenkins is DOWN"
      description: "Jenkins controller is not reachable"

  - alert: JenkinsHighQueue
    expr: jenkins_queue_size > 10
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "Jenkins build queue is high"
      description: "Queue size > 10 for more than 5 minutes"

  - alert: JenkinsAgentOffline
    expr: jenkins_node_online == 0
    for: 3m
    labels:
      severity: critical
    annotations:
      summary: "Jenkins agent offline"
      description: "One or more Jenkins agents are offline"

  - alert: JenkinsHighExecutorUsage
    expr: jenkins_executor_in_use / jenkins_executor_total > 0.9
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "Jenkins executors nearly exhausted"
      description: "Executor usage > 90%"
```
### Load rules in Prometheus config
Add to prometheus.yml:
```sh
rule_files:
  - /etc/prometheus/rules/*.yml
```
```sh
sudo systemctl restart prometheus
```
### Infrastructure alerts 
Example: Disk space -  Add this to a node-alerts.yml.
```sh
- alert: DiskAlmostFull
  expr: (node_filesystem_free_bytes / node_filesystem_size_bytes) < 0.15
  for: 5m
  labels:
    severity: critical
  annotations:
    summary: "Disk almost full"
    description: "Less than 15% disk space remaining"
```
### Dry-run rules
```sh
promtool check rules /etc/prometheus/rules/*.yml
```

