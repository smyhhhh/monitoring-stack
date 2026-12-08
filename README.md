# Linux & Docker Monitoring Stack

A self-hosted infrastructure monitoring solution built with Docker Compose, Prometheus, Grafana, Node Exporter, cAdvisor, and Alertmanager.

The project monitors Linux host resources and Docker containers, visualizes metrics through Grafana dashboards, and sends automated alerts to Telegram.

## Architecture

```text
                 Linux Host (Debian 13)
                         |
              +----------+----------+
              |                     |
        Node Exporter            cAdvisor
              |                     |
              +----------+----------+
                         |
                     Prometheus
                    /          \
                   /            \
              Grafana         Alertmanager
             Dashboards           |
                                  |
                             Telegram Bot
                                  |
                             Notifications
```

## Tech Stack

| Technology | Purpose |
|---|---|
| Debian 13 | Linux monitoring environment |
| Docker | Containerization |
| Docker Compose | Multi-container management |
| Prometheus | Metrics collection and storage |
| Node Exporter | Linux host metrics |
| cAdvisor | Docker container metrics |
| Grafana | Metrics visualization |
| Alertmanager | Alert management and routing |
| Telegram Bot API | Alert notifications |

## Features

### 1. Linux Host Monitoring

Node Exporter exposes system-level metrics, including:

- CPU utilization
- Memory usage
- Disk space
- Filesystem statistics
- Network activity

### 2. Docker Container Monitoring

cAdvisor provides container-level metrics, including:

- Container CPU usage
- Container memory consumption
- Network traffic
- Container resource utilization

### 3. Metrics Collection

Prometheus periodically scrapes metrics from configured targets.

Default configuration:

- Scrape interval: 15 seconds
- Evaluation interval: 15 seconds

Prometheus uses PromQL to query and analyze collected metrics.

### 4. Grafana Dashboards

Grafana is connected to Prometheus as a data source.

Dashboards provide visual monitoring of:

- CPU utilization
- RAM consumption
- Disk usage
- Network traffic
- Docker container resources

### 5. Automated Alerting

Five alert rules are configured in Prometheus:

| Alert | Description |
|---|---|
| InstanceDown | Detects unavailable monitoring targets |
| HighCPUUsage | Detects excessive CPU utilization |
| HighMemoryUsage | Detects high memory consumption |
| DiskSpaceLow | Detects low available disk space |
| ContainerDown | Detects unavailable containers |

Alert rules use the `for` parameter to avoid triggering alerts because of short-lived metric fluctuations.

### 6. Telegram Notifications

Alertmanager receives alerts from Prometheus and routes notifications to Telegram.

Implemented functionality:

- Alert notifications
- Resolved notifications
- Alert grouping
- Notification routing
- Configurable notification intervals

Telegram bot credentials are stored separately from the main configuration files.

## Project Structure

```text
monitoring/
├── docker-compose.yml
│
├── prometheus/
│   ├── prometheus.yml
│   └── alert_rules.yml
│
├── grafana/
│
├── alertmanager/
│   └── alertmanager.yml
│
├── secrets/
│   └── telegram_bot_token
│
├── screenshots/
│
└── .gitignore
```

## Getting Started

### Prerequisites

- Linux environment or virtual machine
- Docker Engine
- Docker Compose plugin
- Git

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd monitoring
```

### 2. Configure Telegram credentials

Create the secrets directory and token file:

```bash
mkdir -p secrets
nano secrets/telegram_bot_token
```

Paste your Telegram bot token into the file.

Restrict access to the token:

```bash
chmod 600 secrets/telegram_bot_token
```

If the container runs under a non-root user, configure file ownership and permissions according to its UID/GID.

**Never commit your Telegram bot token to Git.**

### 3. Start the monitoring stack

```bash
sudo docker compose up -d
```

### 4. Check container status

```bash
sudo docker compose ps
```

### 5. Check service logs

```bash
sudo docker compose logs -f
```

## Accessing Services

| Service | URL |
|---|---|
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| Alertmanager | http://localhost:9093 |
| Node Exporter | http://localhost:9100 |
| cAdvisor | http://localhost:8080 |

## Alert Testing

Alerts were tested by simulating service failures and observing Prometheus and Alertmanager behavior.

Example: testing the `InstanceDown` alert.

Stop Node Exporter:

```bash
sudo docker stop node-exporter
```

Prometheus detects that the target is unavailable. Its `up` metric becomes `0`.

Check the alerts:

```bash
curl -s http://localhost:9090/api/v1/alerts
```

Restore Node Exporter:

```bash
sudo docker start node-exporter
```

After Prometheus detects the recovery, the alert is resolved and Alertmanager can send a recovery notification to Telegram.

Additional alert conditions can be tested using controlled CPU workloads and monitoring current memory and disk utilization.

## Troubleshooting

Useful commands:

```bash
# Check running containers
sudo docker compose ps

# View logs
sudo docker compose logs -f prometheus
sudo docker compose logs -f alertmanager

# Restart a service
sudo docker compose restart alertmanager

# Check Prometheus targets
curl http://localhost:9090/api/v1/targets

# Check loaded alert rules
curl http://localhost:9090/api/v1/rules
```

## Security Considerations

- Telegram bot tokens are stored outside the Git repository.
- The `secrets/` directory is excluded through `.gitignore`.
- File permissions are configured to restrict access to credentials.
- cAdvisor privileged access should be reviewed and minimized in production environments.

## What I Learned

Through this project, I gained practical experience with:

- Linux administration and file permissions
- Docker and Docker Compose
- Container networking and volumes
- Prometheus metrics collection
- PromQL queries
- Grafana dashboards
- Alert rules and Alertmanager
- Telegram notification integration
- Troubleshooting container permissions
- Monitoring Linux infrastructure and Docker workloads

## Future Improvements

- Add Alertmanager notification channels.
- Configure persistent monitoring data backups.
- Add more infrastructure and container alert rules.
- Implement HTTPS and authentication for monitoring interfaces.
- Reduce container privileges according to the principle of least privilege.
- Add automated deployment using CI/CD.

---

**Project status:** Core monitoring stack implemented, alert rules configured, and Telegram notifications integrated.

**Purpose:** Hands-on DevOps learning project focused on Linux infrastructure monitoring, container observability, and automated alerting.
