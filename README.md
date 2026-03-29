# FoundryDB Grafana Dashboards

Pre-built Grafana dashboards for monitoring [FoundryDB](https://foundrydb.com) managed database services.

## Dashboards

| File | Description |
|------|-------------|
| `dashboards/overview.json` | Fleet overview - all services at a glance |
| `dashboards/postgresql.json` | PostgreSQL - connections, replication lag, deadlocks, query rate |
| `dashboards/mysql.json` | MySQL - connections, replication lag, slow queries, throughput |
| `dashboards/mongodb.json` | MongoDB - replica set lag, connections, storage |
| `dashboards/valkey.json` | Valkey - cache hit ratio, evictions, memory, clients |
| `dashboards/kafka.json` | Kafka - consumer lag, message throughput, storage |

Each dashboard includes:
- Service status indicator (green = UP, red = DOWN)
- CPU and memory usage time series
- Storage utilization (gauge and trend)
- Engine-specific panels (replication lag, cache hit ratio, consumer lag, etc.)
- Template variables to filter by service ID and service name

---

## Prerequisites

- Grafana 10.0 or later
- A running Prometheus instance
- At least one active FoundryDB service at [foundrydb.com](https://foundrydb.com)

---

## Step 1 - Configure Prometheus

Prometheus scrapes metrics from the FoundryDB API per service. Each service has its own endpoint:

```
https://api.foundrydb.com/managed-services/{SERVICE_UUID}/metrics/prometheus
```

### Find your service UUID

1. Log in to the [FoundryDB dashboard](https://foundrydb.com)
2. Click on your service
3. The UUID appears in the URL: `https://foundrydb.com/services/YOUR-UUID-HERE`

### Add scrape config to Prometheus

Copy `prometheus-scrape-config.yaml` from this repo and add entries for each service you want to monitor. Replace `SERVICE_UUID`, `POSTGRES_SERVICE_UUID`, etc. with your actual service IDs.

```yaml
scrape_configs:
  - job_name: 'foundrydb-my-postgres'
    scheme: https
    basic_auth:
      username: admin
      password: admin
    metrics_path: '/managed-services/YOUR-UUID-HERE/metrics/prometheus'
    static_configs:
      - targets: ['api.foundrydb.com']
```

Reload Prometheus after editing the config:

```bash
curl -X POST http://localhost:9090/-/reload
```

Verify metrics are being scraped by visiting:
`http://localhost:9090/api/v1/query?query=foundrydb_service_up`

---

## Step 2 - Configure Grafana Datasource

### Option A - Provisioning file (recommended)

Copy `grafana-datasource.yaml` to your Grafana provisioning directory:

```bash
cp grafana-datasource.yaml /etc/grafana/provisioning/datasources/foundrydb.yaml
```

Update the `url` field to point to your Prometheus instance, then restart Grafana.

### Option B - Grafana UI

1. Open Grafana and go to **Connections** > **Data sources**
2. Click **Add data source** and select **Prometheus**
3. Set the URL to your Prometheus instance (for example, `http://localhost:9090`)
4. Click **Save and test**

---

## Step 3 - Import Dashboards

### Option A - Grafana UI (one at a time)

1. Open Grafana and go to **Dashboards** > **Import**
2. Click **Upload dashboard JSON file**
3. Select any `.json` file from the `dashboards/` folder
4. Select your Prometheus datasource when prompted
5. Click **Import**

Repeat for each dashboard you want to import.

### Option B - Grafana provisioning (all at once)

Copy the entire `dashboards/` folder to your Grafana provisioning path:

```bash
cp -r dashboards/ /etc/grafana/provisioning/dashboards/foundrydb/
```

Add a provisioning config at `/etc/grafana/provisioning/dashboards/foundrydb.yaml`:

```yaml
apiVersion: 1
providers:
  - name: FoundryDB
    folder: FoundryDB
    type: file
    options:
      path: /etc/grafana/provisioning/dashboards/foundrydb
```

Restart Grafana, and all dashboards appear automatically in a **FoundryDB** folder.

---

## Filtering by Service

All per-engine dashboards include template variables at the top:

- **Service ID**: filters panels to specific service UUIDs
- **Service Name**: filters by human-readable name
- **Topic / Consumer Group** (Kafka only): further filter consumer lag panels

Select "All" to see all services of that type in one view.

---

## Self-Hosted FoundryDB

If you run your own FoundryDB controller, use HTTP and point to your controller's address:

```yaml
- job_name: 'foundrydb-local'
  scheme: http
  basic_auth:
    username: admin
    password: admin
  metrics_path: '/managed-services/SERVICE_UUID/metrics/prometheus'
  static_configs:
    - targets: ['localhost:10090']
```

---

## Metric Reference

All metrics are prefixed with `foundrydb_` and include these labels on every series:
`service_id`, `service_name`, `database_type`, `zone`

| Metric | Engines | Description |
|--------|---------|-------------|
| `foundrydb_service_up` | all | 1 = UP, 0 = DOWN |
| `foundrydb_cpu_usage_percent` | all | CPU utilization (0-100) |
| `foundrydb_memory_usage_percent` | all | Memory utilization (0-100) |
| `foundrydb_storage_used_bytes` | all | Bytes used on data disk |
| `foundrydb_storage_available_bytes` | all | Bytes available on data disk |
| `foundrydb_connections_active` | all | Current active connections |
| `foundrydb_connections_max` | all | Configured max connections |
| `foundrydb_queries_per_second` | postgresql, mysql | Query throughput |
| `foundrydb_replication_lag_seconds` | postgresql, mysql, mongodb | Replica lag in seconds |
| `foundrydb_slow_queries_total` | postgresql, mysql | Cumulative slow query count |
| `foundrydb_deadlocks_total` | postgresql, mysql | Cumulative deadlock count |
| `foundrydb_cache_hit_ratio` | valkey | Hit ratio (0.0 - 1.0) |
| `foundrydb_evictions_per_second` | valkey | Key eviction rate |
| `foundrydb_consumer_lag` | kafka | Consumer group lag (labels: topic, consumer_group) |
| `foundrydb_messages_per_second` | kafka | Message ingestion rate (label: topic) |

---

## License

MIT License. See [LICENSE](LICENSE).
