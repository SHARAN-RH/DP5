# End-to-End Monitoring Stack — Practical Guide

This repository delivers a cross-platform monitoring environment for a sample Flask application, runnable on Windows, macOS, and Linux. You’ll learn how to capture metrics, visualize them, analyze logs, and trigger alerts using Prometheus, Grafana, the ELK stack, and Alertmanager.

## What’s Included

A fully wired monitoring setup for a Flask app featuring:

- Flask application: a simple web service to monitor.
- Prometheus: metrics collection and storage.
- Grafana: dashboards and visualizations.
- ELK Stack (Elasticsearch, Logstash, Kibana): centralized log management and search.
- Alertmanager: alert routing and notifications.

## Skills You’ll Build

- Exposing and collecting application metrics
- Building and reading dashboards
- Indexing and querying logs
- Defining alert rules and routing alerts
- Observability-driven performance monitoring
- Troubleshooting using metrics and logs

## High-Level Flow

```
Flask App → Prometheus → Grafana (Metrics & Dashboards)
    ↓
Filebeat → Logstash → Elasticsearch → Kibana (Logs)
    ↓
Alertmanager → Slack/PagerDuty (Alerts)
```

## Prerequisites

1. Docker: https://docker.com
2. Docker Compose: typically bundled with Docker
3. Minimum 8GB RAM
4. Ensure these ports are free: 3000, 5000, 5601, 9090, 9093, 9200

## Step-by-Step Setup

### 1) Download and initialize

```bash
git clone https://github.com/auspicious27/metrics.git
cd metrics
```

Run the setup:

```bash
./setup.sh
```

You should see a cross-platform setup check (OS, Docker/Compose presence, Docker running, required ports availability, etc.).

### 2) Start the stack

Recommended:

```bash
./start.sh
```

This brings up all services (Prometheus, Grafana, Elasticsearch, Logstash, Filebeat, Alertmanager, Flask app, Kibana). Give it 2–3 minutes to fully initialize.

Manual alternatives:

```bash
# Legacy Compose
docker-compose up -d

# Newer Compose
docker compose up -d
```

### 3) Verify health

Check status:

```bash
./status.sh
```

You’ll see container states and a quick health summary for:

- Flask App: http://localhost:5000
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000
- Kibana: http://localhost:5601
- Alertmanager: http://localhost:9093

### 4) Open the UIs

- Flask App: http://localhost:5000  
  Value: the sample app we’re monitoring.
- Prometheus: http://localhost:9090  
  Value: raw metrics querying and exploration.
- Grafana: http://localhost:3000 (admin/admin)  
  Value: dashboards for your metrics.
- Kibana: http://localhost:5601  
  Value: log search, filtering, and analysis.
- Alertmanager: http://localhost:9093  
  Value: alert visibility and routing.

## Try the Flask Endpoints

Basic checks:
```bash
# Health
curl http://localhost:5000/health
```

**Expected Output**:
```json
{
  "status": "healthy",
  "timestamp": "2024-01-15T10:30:45.123456"
}
```

```bash
# Status snapshot
curl http://localhost:5000/status
```

**Expected Output**:
```json
{
  "active_connections": 0,
  "total_requests": 5,
  "error_count": 0,
  "error_rate": 0.0,
  "timestamp": "2024-01-15T10:30:45.123456"
}
```

```bash
# Generate logs at multiple levels
curl http://localhost:5000/generate-logs
```

**Expected Output**:
```json
{
  "message": "Generated logs at various levels",
  "timestamp": "2024-01-15T10:30:45.123456"
}
```

Error simulation and latency:
```bash
# Intentionally slow and sometimes fails
curl http://localhost:5000/may-fail
```

**Expected Output** (Success):
```json
{
  "message": "Success!",
  "timestamp": "2024-01-15T10:30:45.123456",
  "failure_rate": 0.1
}
```

**Expected Output** (Failure):
```json
{
  "error": "Simulated failure",
  "timestamp": "2024-01-15T10:30:45.123456"
}
```

```bash
# This will be slow
curl http://localhost:5000/slow
```

**Expected Output**:
```json
{
  "message": "Slow response after 2.0s",
  "timestamp": "2024-01-15T10:30:47.123456"
}
```

Each endpoint returns JSON with a timestamp. Use these to drive metrics, logs, and alert scenarios.

## Prometheus: Queries to Explore

1. **Go to**: http://localhost:9090
2. **Click on "Graph" tab**
3. **Try these queries**:

• Request rate
```
rate(http_requests_total[5m])
```
• Error rate

**Query 2: Error Rate**
```
rate(http_requests_total{status=~"5.."}[5m])
```
• 95th percentile latency

**Query 3: Response Time**
```
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
```
• Active connections

**Query 4: Active Connections**
```
active_connections
```
• Error rate percentage

**Query 5: Error Rate Percentage**
```
error_rate
```
## Grafana: Build a Dashboard

1. Navigate to http://localhost:3000 and log in (admin/admin).
2. Create a new dashboard.
3. Add panels with queries such as:
   - rate(http_requests_total[5m]) — Time series
   - rate(http_requests_total{status=~"5.."}[5m]) — Time series
   - histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) — Time series
   - active_connections — Stat
   - error_rate — Gauge

These panels visualize traffic, errors, latency, and current utilization.

### Step 6: Create Grafana Dashboard

1. **Go to**: http://localhost:3000
2. **Login**: admin/admin
3. **Click "+" → "Dashboard"**
4. **Add panels**:

**Panel 1: HTTP Request Rate**
- **Title**: "HTTP Request Rate"
- **Query**: `rate(http_requests_total[5m])`
- **Visualization**: Time series
- **Value**: Shows requests per second over time

**Panel 2: Error Rate**
- **Title**: "Error Rate"
- **Query**: `rate(http_requests_total{status=~"5.."}[5m])`
- **Visualization**: Time series
- **Value**: Shows error rate over time

**Panel 3: Response Time**
- **Title**: "Response Time (95th percentile)"
- **Query**: `histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))`
- **Visualization**: Time series
- **Value**: Shows response time over time

**Panel 4: Active Connections**
- **Title**: "Active Connections"
- **Query**: `active_connections`
- **Visualization**: Stat
- **Value**: Shows current number of active connections

**Panel 5: Error Rate Percentage**
- **Title**: "Error Rate %"
- **Query**: `error_rate`
- **Visualization**: Gauge
- **Value**: Shows error rate as a percentage

## Kibana: Work with Logs

1. **Go to**: http://localhost:5601
2. **Click "Discover"**
3. **Create an index pattern**: `workshop-logs-*`
4. **Generate some logs**:
   ```bash
   curl http://localhost:5000/generate-logs
   ```
5. **Refresh Kibana** to see the logs

Use Kibana to filter, search, and correlate logs with metrics and alerts.

## Alerts: Trigger and Inspect

1. **Generate many errors**:
   ```bash
   for i in {1..20}; do curl http://localhost:5000/may-fail; done
   ```

2. Check Alertmanager at http://localhost:9093

Expected sample alerts:
- High Error Rate (>10%)
- High Response Time (>1s)
- Service Down
- Too Many Connections (>100)

## Quick Load Test
```bash
# Install hey (load testing tool)
# On Mac: brew install hey
# On Linux: go install github.com/rakyll/hey@latest
# On Windows: Download from GitHub releases

# Run load test
hey -n 1000 -c 10 http://localhost:5000/
```

Install “hey” if needed, then run:

```bash
hey -n 1000 -c 10 http://localhost:5000/
```

Use this to observe how metrics, dashboards, and alerts behave under load.

## Repository Layout

- Core
  - `app.py` — Flask app with monitoring endpoints
  - `requirements.txt` — Python deps
  - `Dockerfile` — Flask container build
- Configuration
  - `prometheus.yml` — Prom scrape config
  - `alert-rules.yml` — Alerting rules
  - `alertmanager.yml` — Alert routing
  - `filebeat.yml` — Log shipping setup
  - `logstash.conf` — Log parsing/transform
  - `grafana-datasources.yml` — Data source wiring
- Orchestration
  - `docker-compose.yml` — Multi-service compose
- Scripts
  - `setup.sh` — Cross-OS setup checks
  - `start.sh` — Bring everything up
  - `stop.sh` — Tear down
  - `status.sh` — Health and status view
  - `logs.sh` — Aggregate logs view
- Data
  - `logs/` — App log output directory

## Stopping the Stack

Preferred:

```bash
./stop.sh
```

Manual:

```bash
# Legacy Compose
docker-compose down

# Newer Compose
docker compose down
```

## Troubleshooting

• Services won’t start
  - Use `./logs.sh` or `docker-compose logs` to identify failures.

• UIs not accessible
  - Ensure Docker is running, wait 2–3 minutes, verify ports, run `./status.sh`.

• Memory pressure
  - Close apps, restart Docker, consider `docker-compose down -v`.

• Grafana login issues
  - Credentials: admin/admin. If locked, restart the Grafana container.

• Compose not found
  - Try `docker compose` instead of `docker-compose`.

• Port conflicts
  - Check with `netstat -an | grep :<port>`, free the port or edit `docker-compose.yml`.

• Elasticsearch stuck
  - Increase Docker memory, confirm 9200 is free, restart Docker.

## Learning Roadmap

• Beginner
  - Understand the Flask app
  - Query Prometheus metrics
  - Build simple Grafana dashboards
  - Inspect logs in Kibana

• Intermediate
  - Exercise alerting and routing
  - Load and stress testing
  - Add custom app metrics
  - Tailor dashboards to your needs

• Advanced
  - Tune alert rules
  - Enhance log parsing
  - Performance tuning
  - Production deployment patterns

## What to Do Next

- Add custom metrics to `app.py`
- Create tailored Grafana dashboards
- Configure real alert channels (Slack/email/PagerDuty)
- Point the stack at a real application

Further exploration:
- Kubernetes monitoring
- Advanced Prometheus techniques
- Distributed tracing
- Service mesh monitoring
- APM and cloud-native observability

## Handy Commands

Quick:
```bash
./status.sh
./logs.sh
./start.sh
./stop.sh
./status.sh

# See logs from all services
./logs.sh

# Start the stack
./start.sh

# Stop the stack
./stop.sh
```

Manual examples:

```bash
docker-compose ps
docker-compose logs flask-app
docker-compose logs prometheus
docker-compose logs grafana

docker-compose restart prometheus
docker-compose restart flask-app

docker-compose down -v
docker-compose up -d

docker-compose logs -f

curl http://localhost:5000/health
curl http://localhost:9090/-/healthy
curl http://localhost:3000/api/health
```

## Getting Unstuck

1) Status:
```bash
./status.sh
```

2) Logs:
```bash
./logs.sh
```

3) Restart:
```bash
./stop.sh && ./start.sh
```

4) Clean restart:
```bash
docker-compose down -v && ./start.sh
```

5) Ports:
```bash
netstat -an | grep :5000
```

6) Docker health:
```bash
docker ps
docker-compose ps
```

7) Resources:
```bash
docker stats
df -h
```

This is a safe sandbox—don’t hesitate to restart and try again.

## Endpoint Reference

Flask:

- `http://localhost:5000/` — App home
- `http://localhost:5000/health` — Health probe
- `http://localhost:5000/metrics` — Prometheus scrape endpoint
- `http://localhost:5000/status` — App status snapshot
- `http://localhost:5000/may-fail` — Intermittent failure simulation
- `http://localhost:5000/slow` — Slow response simulation
- `http://localhost:5000/generate-logs` — Emit test logs

Tools:

- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000 (admin/admin)
- Kibana: http://localhost:5601
- Alertmanager: http://localhost:9093

## Scenario Playbook

- Normal traffic
  ```bash
  for i in {1..10}; do curl http://localhost:5000/; done
  ```
- Error spikes
  ```bash
  for i in {1..20}; do curl http://localhost:5000/may-fail; done
  ```
- Slow responses
  ```bash
  curl http://localhost:5000/slow
  ```
- Log generation
  ```bash
  curl http://localhost:5000/generate-logs
  ```
- High load
  ```bash
  for i in {1..100}; do curl http://localhost:5000/ & done
  ```

## Understanding Alerts

Application-focused:
- High error rate (>10%)
- Slow p95 latency (>1s)
- App down / not responding
- Too many connections (>100)

System-focused:
- High CPU (>80%)
- High memory (>85%)
- Low disk space (>90% used)

For each, investigate logs, metrics, resource usage, and consider restarts or optimizations.

## Configuration Knobs

In `docker-compose.yml`:

```yaml
environment:
  - FAILURE_RATE=0.1    # % of failures for /may-fail
  - SLOW_DELAY=2.0      # seconds for /slow latency
  - DEBUG=false         # verbose logging
```

- FAILURE_RATE=0.1
  - 0.0 = no failures, 0.5 = 50% failures
- SLOW_DELAY=2.0
  - Adjust to simulate latency
- DEBUG=false
  - Set to true for extra logging detail

## OS Notes

- Windows: Use PowerShell/CMD; ensure Docker Desktop is running; check firewall for port access.
- Mac: Use Terminal; Docker Desktop required.
- Linux: Ensure Docker service is running; adjust firewall if needed.

## Tips

- Start with the basics (Flask + metrics) before layering on logs and alerts.
- Change one thing at a time to learn impact.
- When something breaks, read the logs.
- Practice and iterate—hands-on is the fastest path.

## If Things Break

1) Don’t panic—this is expected in a learning environment.  
2) Check logs:
```bash
./logs.sh
docker-compose logs flask-app
docker-compose logs prometheus
```
3) Restart:
```bash
./stop.sh && ./start.sh
```
4) Reset:
```bash
docker-compose down -v && ./start.sh
```
5) Inspect resources:
```bash
docker stats
df -h
free -h
```
6) Revisit the troubleshooting section above.

## Advanced Use

- Extend the app with your own metrics
- Build custom dashboards
- Tailor alert rules to your SLOs
- Enhance Logstash pipelines
- Integrate notifications (Slack/email)
- Connect external systems (DBs/APIs)
- Wire up CI/CD and tests
- Move toward production practices (HA, security, cloud)

## Final Thoughts

- This stack is designed for learning; adapt before using in production.
- Always test changes safely.
- Keep experimenting—the more you observe, the faster you diagnose.
- Share what you learn.

You now know how to assemble a complete monitoring stack, visualize metrics, analyze logs, define alerts, and validate performance.

Good luck, and enjoy the journey! 🚀
