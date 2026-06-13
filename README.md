# Prometheus + Grafana Monitoring Stack

A production-grade monitoring stack built from scratch using Docker Compose,
featuring Prometheus for metrics collection, Grafana for visualization,
Node Exporter for system metrics, and Alertmanager for alert routing.

## Architecture

Node Exporter (port 9100)

└── exposes system metrics (CPU, memory, disk, network)

↓ (scrapes every 15s)

Prometheus (port 9090)

└── stores time-series metrics

└── evaluates alert rules

↓

Alertmanager (port 9093)        Grafana (port 3000)

└── routes alerts              └── visualizes metrics

└── deduplicates               └── live dashboards

## Tech Stack

- **Orchestration:** Docker Compose
- **Metrics collection:** Prometheus
- **System metrics:** Node Exporter
- **Alerting:** Alertmanager
- **Visualization:** Grafana (Dashboard ID: 1860)

## Services

| Service | Port | Purpose |
|---|---|---|
| Prometheus | 9090 | Metrics storage and alerting |
| Node Exporter | 9100 | System metrics exposure |
| Alertmanager | 9093 | Alert routing and deduplication |
| Grafana | 3000 | Metrics visualization |

## Alert Rules

| Alert | Threshold | Severity |
|---|---|---|
| HighCPUUsage | CPU > 80% for 1 min | Warning |
| HighMemoryUsage | Memory > 80% for 1 min | Warning |
| HighDiskUsage | Disk > 85% for 1 min | Critical |

## Quick Start

### Prerequisites
- Docker Desktop installed and running
- Docker Compose v3.8+

### Launch the stack

```bash
# Clone the repo
git clone https://github.com/vibhorethareja/prometheus-grafana-monitoring.git
cd prometheus-grafana-monitoring

# Start all containers in background
docker-compose up -d

# Verify all containers are running
docker-compose ps
```

### Access the UIs

| Service | URL | Credentials |
|---|---|---|
| Grafana | http://localhost:3000 | admin / admin123 |
| Prometheus | http://localhost:9090 | — |
| Alertmanager | http://localhost:9093 | — |
| Node Exporter | http://localhost:9100/metrics | — |

### Import Grafana Dashboard

1. Grafana → Dashboards → New → Import
2. Enter dashboard ID: `1860`
3. Select Prometheus as data source
4. Click Import

### Stop the stack

```bash
docker-compose down
```

### Stop and remove all data

```bash
docker-compose down -v
```

## Project Structure

prometheus-grafana-monitoring/

├── docker-compose.yml              # Orchestrates all 4 containers

├── prometheus/

│   ├── prometheus.yml              # Scrape config + alert rules reference

│   └── alert_rules.yml            # CPU, memory, disk alert definitions

├── alertmanager/

│   └── alertmanager.yml           # Alert routing configuration

└── screenshots/                   # Architecture proof screenshots

## Screenshots

### Grafana Live Dashboard
![Dashboard](screenshots/dashboard.png)

### Prometheus Targets — All UP
![Targets](screenshots/prometheus-targets.png)

### Prometheus Alert Rules
![Alerts](screenshots/prometheus-alerts.png)

### Alertmanager UI
![Alertmanager](screenshots/alertmanager.png)

### All Containers Running
![Containers](screenshots/containers.png)

### Node Exporter Raw Metrics
![Node Exporter](screenshots/node-exporter.png)

## Key Concepts Demonstrated

- Docker Compose multi-container orchestration
- Prometheus scrape configuration and target management
- PromQL alert rule expressions for CPU, memory, and disk
- Alertmanager routing and inhibition rules
- Grafana data source configuration and dashboard import
- Production monitoring stack architecture
- Container networking with a dedicated bridge network
- Persistent volumes for metrics and dashboard data