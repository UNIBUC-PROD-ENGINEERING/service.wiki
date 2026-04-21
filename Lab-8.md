# Lab 8 - Monitoring with Prometheus and Grafana

## Introduction

Welcome to Lab 8! In the previous labs, you built your application, wrote tests, set up a CI pipeline with Jenkins, and deployed your service with Docker Compose. Your application is now running in production — but how do you know it is *healthy*? How do you know if response times are degrading, if the database is running out of connections, or if a container is silently consuming all available memory?

Without monitoring, you are flying blind. This lab introduces you to the monitoring stack that surrounds your application: **Prometheus** for metrics collection and alerting, **Grafana** for visualization, **Loki** for log aggregation, and several exporters that expose infrastructure-level telemetry. By the end, you will have instrumented your Spring Boot application with custom metrics, explored PromQL queries, built Grafana dashboards, and gained visibility into every layer of your running system.

For this lab, create a new branch named `monitoring` and push it to remote. All changes should be done on this branch.

```bash
git checkout main && git pull origin main
git checkout -b monitoring
git push origin monitoring
```

### Objectives

- Understand the difference between monitoring and observability
- Learn the three pillars of observability: Metrics, Logs, and Traces
- Deploy and explore a complete monitoring stack (Prometheus, Grafana, Loki, cAdvisor, MongoDB Exporter, AlertManager)
- Write PromQL queries to analyze application and infrastructure metrics
- Instrument a Spring Boot application with custom Micrometer metrics
- Build Grafana dashboards with multiple panel types
- Monitor containers and MongoDB using dedicated exporters
- Aggregate and query logs with Loki (bonus)

### Prerequisites

- Completed Labs 1-7 (working application with CI/CD pipeline)
- Docker installed and running
- All running containers stopped: `./stop.sh` (additionally `docker stop $(docker ps -a -q)` if needed)
- Checked out to `main` branch, new branch `monitoring` created from it
- Application built with `./build.sh`
- Basic familiarity with HTTP endpoints and YAML configuration

---

## Part 1: Understanding Monitoring and Observability

### Task 1.1: Monitoring, Observability, and the Three Pillars

**Monitoring** is the practice of collecting and displaying real-time data about a system's health. It answers: *"Is my system working right now?"* Think of it like a car's dashboard — speedometer (throughput), fuel gauge (utilization), warning lights (alerts).

**Observability** goes further — it tells you *why* something is wrong. A system is observable when you can ask *arbitrary* questions about it without deploying new code. Monitoring handles *known unknowns* (things you expect might fail); observability also covers *unknown unknowns* (things you never anticipated).


| Aspect          | Monitoring                          | Observability                              |
| --------------- | ----------------------------------- | ------------------------------------------ |
| **Question**    | "Is the system healthy?"            | "Why is the system unhealthy?"             |
| **Approach**    | Predefined dashboards and alerts    | Ad-hoc exploration and correlation         |
| **Scope**       | Known failure modes                 | Known and unknown failure modes            |
| **Data**        | Metrics, health checks              | Metrics, logs, traces, events              |


Observability rests on three complementary data types, often called the "three pillars":

**1. Metrics** — Numeric measurements over time. Cheap to store, fast to query, ideal for dashboards and alerting.

**2. Logs** — Timestamped text records of discrete events. Rich context about specific moments (stack traces, audit trails).

**3. Traces** — End-to-end records of a request as it flows through multiple services.


| Pillar      | Format            | Best For                        | Tool in This Lab |
| ----------- | ----------------- | ------------------------------- | ---------------- |
| **Metrics** | Numeric time series | Dashboards, alerting, trending | Prometheus       |
| **Logs**    | Timestamped text  | Debugging, auditing             | Loki             |
| **Traces**  | Span trees        | Distributed request flow        | (not covered)    |


In this lab, we focus on **Metrics** (Parts 2-6) and touch on **Logs** (Part 7, bonus).

### Task 1.2: What to Monitor — USE and RED Methods

Two frameworks help you decide what matters when instrumenting a system:

**The USE Method** (for infrastructure/resources): **U**tilization — how busy is the resource? **S**aturation — how much queued work is waiting? **E**rrors — how many error events occurred?

**The RED Method** (for services/request-driven systems): **R**ate — requests per second? **E**rrors — how many failed? **D**uration — how long did requests take?


| Method  | Applies To       | Key Metrics                                           |
| ------- | ---------------- | ----------------------------------------------------- |
| **USE** | CPU, Memory, Disk, Network | Utilization %, saturation queue depth, error count |
| **RED** | APIs, Services   | Requests/sec, error rate %, p50/p95/p99 latency      |


**Exercise:**

Think about your Spring Boot application. List three metrics you would monitor using the RED method and three using the USE method.

---

## Part 2: Monitoring Stack Overview

### Task 2.1: Architecture Overview

Your project includes a complete monitoring stack defined in the `docker-compose.yml` under the `monitoring` profile. Here is how all the components connect:

```
┌─────────────────────────────────────────────────────────────────────┐
│                        MONITORING STACK                             │
│                                                                     │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────────┐     │
│  │  Spring Boot │     │   MongoDB    │     │   Docker Engine  │     │
│  │  Application │     │              │     │                  │     │
│  │  :8080       │     │  :27017      │     │                  │     │
│  └──────┬───────┘     └──────┬───────┘     └─────────┬────────┘     │
│         │                    │                       │              │
│         │ /actuator/         │                       │              │
│         │ prometheus         │                       │              │
│         ▼                    ▼                       ▼              │
│  ┌───────────────┐   ┌───────────────┐     ┌──────────────────┐     │
│  │  Prometheus   │◄──│   MongoDB     │     │    cAdvisor      │     │
│  │  (pull)       │   │   Exporter    │     │    :8081         │     │
│  │  :9090        │◄──│   :9001       │     │                  │     │
│  │               │   └───────────────┘     └────────┬─────────┘     │
│  │               │◄─────────────────────────────────┘               │
│  │               │                                                  │
│  │               │──────────────────────┐                           │
│  └──────┬────────┘                      ▼                           │
│         │                    ┌──────────────────┐                   │
│         │                    │  AlertManager    │                   │
│         │                    │  :9093           │                   │
│         │                    │  (email, Slack)  │                   │
│         │                    └──────────────────┘                   │
│         │                                                           │
│         ▼                                                           │
│  ┌───────────────┐     ┌───────────────┐                            │
│  │   Grafana     │────>│    Loki       │◄─── Docker log driver      │
│  │   :3000       │     │    :3100      │     (push from containers) │
│  │  (dashboards) │     │  (log store)  │                            │
│  └───────────────┘     └───────────────┘                            │
└─────────────────────────────────────────────────────────────────────┘

Data flow:
  ──► = Pull (Prometheus scrapes targets)
  ───> = Query (Grafana queries data sources)
  ◄── = Push (containers push logs to Loki)
```

**How data flows:**

1. **Prometheus** periodically *pulls* (scrapes) metrics from all configured targets every 30 seconds
2. **Exporters** (cAdvisor, MongoDB Exporter) translate system-specific data into the Prometheus exposition format
3. **Spring Boot** exposes application metrics via the `/actuator/prometheus` endpoint
4. **AlertManager** receives alerts from Prometheus when defined thresholds are breached
5. **Grafana** queries Prometheus (for metrics) and Loki (for logs) to render dashboards
6. **Loki** receives logs pushed from containers via the Docker Loki log driver

### Task 2.2: Stack Components

Each component in the monitoring stack serves a specific purpose:


| Service             | Image                            | Port  | Purpose                                      |
| ------------------- | -------------------------------- | ----- | --------------------------------------------- |
| **Prometheus**      | `prom/prometheus:v3.1.0`         | 9090  | Metrics collection, storage, alerting rules   |
| **Grafana**         | `grafana/grafana:11.4.0`         | 3000  | Dashboard visualization for metrics and logs  |
| **Loki**            | `grafana/loki:3.3.2`             | 3100  | Log aggregation and indexing                  |
| **AlertManager**    | `prom/alertmanager:v0.28.0`      | 9093  | Alert routing, grouping, and notification     |
| **cAdvisor**        | `gcr.io/cadvisor/cadvisor:v0.51.0` | 8081 | Container resource usage and performance      |
| **MongoDB Exporter**| Custom build                     | 9001  | MongoDB database metrics in Prometheus format |


<details>
<summary><b>Component deep-dive (Click to expand)</b></summary>

**Prometheus** operates on a *pull* model: it scrapes each target's `/metrics` endpoint on a schedule. Data is stored in a local time-series database (TSDB).

**Grafana** is a visualization layer that queries backends like Prometheus and Loki.

**Loki** is "Prometheus, but for logs." It only indexes *labels* (not full text), making it cheaper than ELK.

**AlertManager** groups, deduplicates, and routes alerts to channels (email, Slack, PagerDuty).

**cAdvisor** monitors all containers on the Docker host, exposing CPU, memory, network, and filesystem metrics.

**MongoDB Exporter** translates database statistics into Prometheus-compatible metrics.

</details>

### Task 2.3: Docker Compose Configuration

All monitoring services are defined in your project's `docker-compose.yml` under the `monitoring` profile. Here is the Prometheus configuration:

```yaml
prometheus:
  image: prom/prometheus:v3.1.0
  volumes:
    - ./infrastructure/prometheus/:/etc/prometheus/
  command:
    - "--config.file=/etc/prometheus/prometheus.yml"
    - "--storage.tsdb.path=/etc/prometheus/durable"
  ports:
    - 9090:9090
  logging:
    driver: loki
    options:
      loki-url: "http://loki:3100/loki/api/v1/push"
  profiles:
    - "monitoring"
```

| Line | Purpose |
| ---- | ------- |
| `image: prom/prometheus:v3.1.0` | Uses a specific version for reproducibility |
| `volumes` mount | Maps your local config directory into the container |
| `--config.file` / `--storage.tsdb.path` | Points to scrape config and durable metric storage |
| `logging: driver: loki` | Sends Prometheus's own container logs to Loki |
| `profiles: ["monitoring"]` | Only starts when the `monitoring` profile is activated |

Grafana is configured similarly, with anonymous admin access enabled (`GF_AUTH_ANONYMOUS_ENABLED=true`, `GF_AUTH_ANONYMOUS_ORG_ROLE=Admin`) — **no login is required** at `Ports` select `3000` port and open in browser or at `http://localhost:3000` (if you run locally). Volume mounts auto-provision data sources and dashboards from `infrastructure/grafana/provisioning/`.

### Task 2.4: Starting the Monitoring Stack

First, ensure your application and MongoDB are running, then start the monitoring stack:

```bash
./build.sh
./start.sh
docker compose --profile monitoring up -d
```

Verify all containers are running:

```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

You should see containers for: `prod-eng`, `mongo`, `prometheus`, `grafana`, `loki`, `alertmanager`, `cadvisor`, and `mongodb-exporter`.

> **Loki Docker log driver:** If you see errors about the Loki log driver, install it:
> ```bash
> docker plugin install grafana/loki-docker-driver:latest --alias loki --grant-all-permissions
> ```

**Exercise:**

Run `docker compose --profile monitoring ps` and verify all monitoring services are running. Open each UI: Prometheus (`:9090`), Grafana (`:3000`), cAdvisor (`:8081`), AlertManager (`:9093`).

---

## Part 3: Exploring Prometheus

### Task 3.1: What is Prometheus?

**Prometheus** is an open-source monitoring and alerting toolkit, the de facto standard for metrics in cloud-native environments (CNCF project since 2016, after Kubernetes).

**Key characteristics:**

- **Pull-based model** — scrapes targets over HTTP at regular intervals; easy to detect when a target is down
- **Multi-dimensional data model** — every metric has a name and key-value labels (e.g., `http_requests_total{method="GET", status="200"}`)
- **PromQL** — a powerful query language purpose-built for time-series data
- **Built-in alerting** — alert rules defined alongside scrape configuration
- **Local storage** — efficient on-disk time-series database, no external dependencies

```
PULL (Prometheus):  Server ── GET /metrics ──► Target     + Easy to detect down targets
PUSH (e.g. StatsD): Target ── POST /metrics ──► Collector  + Works behind firewalls
```

### Task 3.2: Prometheus Configuration

The Prometheus server is configured by `infrastructure/prometheus/prometheus.yml`:

```yaml
global:
  scrape_interval: 30s
  scrape_timeout: 30s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
  - job_name: 'loki'
    metrics_path: '/metrics'
    static_configs:
      - targets: ['loki:3100']
  - job_name: 'cadvisor'
    metrics_path: '/metrics'
    static_configs:
      - targets: ['cadvisor:8080']
  - job_name: 'mongodb'
    metrics_path: '/metrics'
    static_configs:
      - targets: ['mongodb-exporter:9001']
  - job_name: 'spring-prod-eng-app'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['prod-eng:8080']

rule_files:
  - app-alerts.yml
  - canary-alerts.yml
  - container-alerts.yml

alerting:
  alertmanagers:
    - scheme: http
      static_configs:
        - targets: [ 'alertmanager:9093' ]
```

Key sections: `scrape_interval` sets polling frequency, `scrape_configs` lists all targets and their metrics paths, `rule_files` point to alert rule definitions, and `alerting` configures where to send fired alerts. Note the Spring Boot app uses `/actuator/prometheus`.

### Task 3.3: Exploring the Prometheus UI

Open Prometheus using `Ports` -> search for port `9090`  and open in browser or at `http://localhost:9090` (if you run locally) and explore:

- **Targets** (`Status → Target health`) — every scrape target and its status (`UP`/`DOWN`)
- **Configuration** (`Status → Configuration`) — active rendered configuration
- **Alerts** — alert rules and their state: `inactive`, `pending`, or `firing`

**Exercise:**

Navigate to `Status → Target health`. Verify all five jobs (`prometheus`, `loki`, `cadvisor`, `mongodb`, `spring-prod-eng-app`) show status `UP`. If `spring-prod-eng-app` shows `DOWN`, ensure your application is running.

### Task 3.4: PromQL Query Language

**PromQL** (Prometheus Query Language) is a functional query language for time-series data. Under `Query` select the `Graph` view (by default you will see `Table`) to try these queries:

```promql
up                                                              -- target status (1=up, 0=down)
up{job="spring-prod-eng-app"}                                   -- filter by label
rate(http_server_requests_seconds_count[5m])                    -- per-second request rate
sum(rate(http_server_requests_seconds_count[5m])) by (method)   -- aggregate by HTTP method
```

**Error rate percentage:**

```promql
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
/
sum(rate(http_server_requests_seconds_count[5m]))
* 100
```

<details>
<summary><b>More PromQL examples (Click to expand)</b></summary>

```promql
-- P95 latency
histogram_quantile(0.95, sum(rate(http_server_requests_seconds_bucket[5m])) by (le))

-- Top 5 busiest endpoints
topk(5, sum(rate(http_server_requests_seconds_count[5m])) by (uri))

-- Compare to 1 hour ago
rate(http_server_requests_seconds_count[5m])
- rate(http_server_requests_seconds_count[5m] offset 1h)
```

</details>

### Task 3.5: Metric Types

Prometheus defines four core metric types:

**1. Counter** — Only goes up (resets on restart). Use for totals (requests, errors). Always apply `rate()` or `increase()` before graphing.

**2. Gauge** — Goes up or down. Use for current state (memory, queue size, active connections). Can be graphed directly.

**3. Histogram** — Counts observations in configurable buckets. Creates `_bucket{le="..."}`, `_sum`, `_count` series. Use `histogram_quantile()` for percentiles.

**4. Summary** — Similar to Histogram but calculates quantiles client-side. Cannot be aggregated across instances — prefer Histogram in most cases.


| Type          | Direction  | Use `rate()`? | Aggregatable? | Best For                    |
| ------------- | ---------- | ------------- | ------------- | --------------------------- |
| **Counter**   | Only up    | Yes (always)  | Yes           | Totals (requests, errors)   |
| **Gauge**     | Up or down | No            | Yes           | Current state (memory, CPU) |
| **Histogram** | N/A        | Yes (buckets) | Yes           | Latency distributions       |
| **Summary**   | N/A        | No            | No            | Pre-calculated percentiles  |


**Exercise:**

In Prometheus, run these queries and identify each metric type:
1. `up` — What type? Why can you graph it directly?
2. `rate(process_cpu_seconds_total[5m])` — What type is the underlying metric?
3. `jvm_memory_used_bytes` — What type is this?

---

## Part 4: Instrumenting Your Application

### Task 4.1: Spring Boot Actuator and Micrometer

**Spring Boot Actuator** provides production-ready endpoints (health, info, metrics) over HTTP. **Micrometer** is the metrics facade — think of it as "SLF4J, but for metrics." Just as SLF4J provides a common API for different logging backends, Micrometer provides a common API for different monitoring systems (Prometheus, Datadog, CloudWatch, etc.).

The dependency `micrometer-registry-prometheus` bridges Micrometer to the Prometheus exposition format. When added, Spring Boot automatically creates a `/actuator/prometheus` endpoint that exposes all registered metrics.

### Task 4.2: Enabling the Prometheus Endpoint

Add the following to your `application.properties`:

```properties
management.endpoint.prometheus.enabled=true
management.endpoints.web.exposure.include=info,health,prometheus
```

After applying these changes, rebuild and restart:

```bash
./build.sh
./stop.sh && ./start.sh
docker compose --profile monitoring up -d
curl http://localhost:8080/actuator/prometheus
```

If you get a 404 try the following commands(image might be cached)
```bash
./stop.sh
docker compose build --no-cache prod-eng
./start.sh
docker compose --profile monitoring up -d
curl http://localhost:8080/actuator/prometheus
```

You should see output in the OpenMetrics exposition format — each metric block contains `# HELP` (description), `# TYPE` (metric type), and lines of `metric_name{labels} value`.

### Task 4.3: Adding Custom Metrics

Spring Boot auto-configures a `MeterRegistry` bean that you can inject into any component. Here is a complete example showing how to define custom metrics in a service and use them from a controller:

```java
import io.micrometer.core.instrument.*;
import org.springframework.stereotype.Service;
import java.util.concurrent.atomic.AtomicInteger;

@Service
public class MetricsService {
    private final Counter userCreatedCounter;
    private final Counter userCreationFailedCounter;
    private final Timer userLookupTimer;

    public MetricsService(MeterRegistry registry) {
        this.userCreatedCounter = Counter.builder("app_users_created_total")
            .description("Total number of users created")
            .tag("type", "business").register(registry);
        this.userCreationFailedCounter = Counter.builder("app_users_creation_failed_total")
            .description("Total number of failed user creation attempts")
            .tag("type", "error").register(registry);
        this.userLookupTimer = Timer.builder("app_user_lookup_duration_seconds")
            .description("Time taken to look up a user").register(registry);

        AtomicInteger activeUsers = new AtomicInteger(0);
        Gauge.builder("app_active_users", activeUsers, AtomicInteger::get)
            .description("Number of currently active users").register(registry);
    }

    public void recordUserCreated() { userCreatedCounter.increment(); }
    public void recordUserCreationFailed() { userCreationFailedCounter.increment(); }
    public Timer getUserLookupTimer() { return userLookupTimer; }
}
```

Then use it in your controller:

```java
@PostMapping
public ResponseEntity<User> createUser(@RequestBody User user) {
    try {
        User created = userService.createUser(user);
        metricsService.recordUserCreated();
        return ResponseEntity.ok(created);
    } catch (Exception e) {
        metricsService.recordUserCreationFailed();
        return ResponseEntity.badRequest().build();
    }
}
```

### Task 4.4: Required Custom Metrics

You must implement **at least 5 custom metrics** covering the following categories:


| Category             | Example Metric Name                  | Type      | What It Measures                          |
| -------------------- | ------------------------------------ | --------- | ----------------------------------------- |
| **Business**         | `app_users_created_total`            | Counter   | Total user registrations                  |
| **Performance**      | `app_request_duration_seconds`       | Timer     | API endpoint response time                |
| **Error**            | `app_errors_total`                   | Counter   | Total application errors by type          |
| **Resource**         | `app_db_connections_active`          | Gauge     | Currently active database connections     |
| **Domain-specific**  | `app_items_in_cart`                  | Gauge     | Current number of items across all carts  |


<details>
<summary><b>More metric ideas (Click to expand)</b></summary>

- `app_orders_placed_total` — Total orders placed (Counter)
- `app_active_sessions` — Current active user sessions (Gauge)
- `app_cache_hits_total` / `app_cache_misses_total` — Cache hit rate (Counter)
- `app_db_query_duration_seconds` — Database query latency (Timer)
- `app_validation_errors_total` — Input validation failures (Counter)

</details>

### Task 4.5: Testing Your Metrics

After adding custom metrics, rebuild and restart your application:

```bash
./build.sh
./stop.sh && ./start.sh
docker compose --profile monitoring up -d
```

Generate some traffic to populate metrics:

```bash
curl http://localhost:8080/api/users
curl -X POST http://localhost:8080/api/users -H "Content-Type: application/json" -d '{"name":"test","email":"test@test.com"}'
curl -s http://localhost:8080/actuator/prometheus | grep "app_"
```

**Exercise:**

1. Verify that all five custom metrics appear in the `/actuator/prometheus` output
2. Open Prometheus and query each metric by name, generate traffic, wait 30 seconds, and query again
3. Try `rate(app_users_created_total[5m])` on your counter metric

---

## Part 5: Grafana Dashboards

### Task 5.1: What is Grafana?

**Grafana** is an open-source analytics and visualization platform. It does not store data — it queries external data sources and renders interactive dashboards.


| Concept         | Description |
| --------------- | ----------- |
| **Data Source**  | A backend that Grafana queries (Prometheus, Loki, etc.) |
| **Dashboard**   | A collection of panels arranged on a grid |
| **Panel**       | A single visualization (graph, gauge, table, etc.) |
| **Query**       | A PromQL/LogQL expression that retrieves data for a panel |
| **Variable**    | A dropdown filter that dynamically changes dashboard queries |


### Task 5.2: Accessing Grafana and Pre-configured Dashboards

Open Grafana using `Prots`, look for 3000 port and open in browser or at `http://localhost:3000` (if you use locally) — **no login is required** (anonymous admin access is configured in the `docker-compose.yml`).

Verify data sources under `Connections → Data sources`: **Prometheus** (`http://prometheus:9090`) and **Loki** (`http://loki:3100`), auto-provisioned from `infrastructure/grafana/provisioning/datasources/automatic.yml`.

Navigate to `Dashboards` in the sidebar to see the pre-built dashboards:

| Dashboard Folder | Dashboard Name          | Purpose |
| ---------------- | ----------------------- | ------- |
| **app**          | Spring Boot APM         | Application performance monitoring (HTTP, JVM) |
| **app**          | Prod Eng App Monitoring | Custom application metrics dashboard |
| **containers**   | cAdvisor                | Container CPU, memory, network metrics |
| **prometheus**   | Prometheus Stats        | Prometheus server self-monitoring |
| **loki**         | Loki Stats              | Loki log ingestion and query metrics |

**Exercise:**

Open the **cAdvisor** dashboard — identify which container uses the most memory. Open the **Spring Boot APM** dashboard — generate traffic if it shows "No data".

### Task 5.3: Creating a Custom Dashboard

Build a dashboard for your application metrics(select the `Code`, by default is it used `Builder`:

1. Click `Dashboards → New → New Dashboard → Add visualization`, select `Prometheus` as the data source.

2. **"Request Rate" time series** — Query: `sum(rate(http_server_requests_seconds_count[5m])) by (uri)`. Title: "Request Rate by Endpoint". Unit: "reqps".

3. **"P95 Response Time" time series** — Add visualization. Query: `histogram_quantile(0.95, sum(rate(http_server_requests_seconds_bucket[5m])) by (le, uri))`. Title: "P95 Response Time". Unit: "seconds".

4. **"Heap Memory" gauge** — Query: `jvm_memory_used_bytes{area="heap"} / jvm_memory_max_bytes{area="heap"} * 100`. Type: Gauge. Thresholds: Green 0-70, Yellow 70-90, Red 90-100.

5. **"Error Rate" stat** — Query: `sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) / sum(rate(http_server_requests_seconds_count[5m])) * 100`. Type: Stat. Thresholds: Green 0-1, Yellow 1-5, Red 5-100.

6. Save the dashboard as "My Application Dashboard".

### Task 5.4: Panel Types

| Panel Type       | Best For                                  | Example Use                        |
| ---------------- | ----------------------------------------- | ---------------------------------- |
| **Time series**  | Values changing over time                 | Request rate, latency trends       |
| **Stat**         | Single current value with color coding    | Error rate %, uptime               |
| **Gauge**        | Current value within a known range        | CPU usage, memory usage            |
| **Table**        | Multiple columns of data                  | Top endpoints, slow queries        |
| **Bar gauge**    | Comparing values across categories        | Requests per endpoint              |
| **Heatmap**      | Distribution of values over time          | Latency distribution               |
| **Logs**         | Log lines from Loki                       | Application log viewer             |


### Task 5.5: Dashboard Variables

Variables make dashboards dynamic. Instead of hardcoding filter values, create dropdowns:

1. Go to Dashboard Settings → `Variables` → `New variable`
2. Configure: Name `instance`, Type Query, Data source Prometheus, Query `label_values(up, instance)`, Refresh on dashboard load
3. Use `$instance` in panel queries: `rate(http_server_requests_seconds_count{instance="$instance"}[5m])`

<details>
<summary><b>Useful PromQL queries for dashboard panels (Click to expand)</b></summary>

```promql
# Request rate
sum(rate(http_server_requests_seconds_count[5m])) by (uri)

# P95 latency
histogram_quantile(0.95, sum(rate(http_server_requests_seconds_bucket[5m])) by (le))

# Error rate
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
/ sum(rate(http_server_requests_seconds_count[5m])) * 100

# Heap memory and CPU
jvm_memory_used_bytes{area="heap"}
process_cpu_usage
```

</details>

---

## Part 6: Container and MongoDB Monitoring

### Task 6.1: Monitoring Containers with cAdvisor

**cAdvisor (Container Advisor)** runs as a container and auto-discovers all other containers on the same Docker host. Access it at `http://localhost:8081`.


| Metric | Type | Description |
| ------ | ---- | ----------- |
| `container_cpu_usage_seconds_total` | Counter | Total CPU time consumed |
| `container_memory_working_set_bytes` | Gauge | Memory in active use (excludes cache) |
| `container_network_receive_bytes_total` | Counter | Total network bytes received |
| `container_fs_usage_bytes` | Gauge | Filesystem space consumed |


Container alerts are defined in `infrastructure/prometheus/container-alerts.yml` — if the application container is not seen for more than 20 seconds, a warning fires; after 60 seconds, it escalates to critical.

**Exercise:**

In Prometheus, query `container_memory_working_set_bytes{name!=""} / 1024 / 1024` to find which container uses the most memory. Stop your application container, wait 30 seconds, and check the Alerts page for `WARNING-ApplicationContainerDown`.

### Task 6.2: Monitoring MongoDB

The **MongoDB Exporter** translates database statistics into Prometheus metrics. Access raw metrics at `http://localhost:9001/metrics`.


| Metric | Type | Description |
| ------ | ---- | ----------- |
| `mongodb_connections{state="current"}` | Gauge | Currently open connections |
| `mongodb_op_counters_total{type="..."}` | Counter | Operations by type (query, insert, update, delete) |


**Exercise:**

Query `rate(mongodb_op_counters_total[5m])` to see the operation rate. Make several API calls, wait 30 seconds, and query again to see the rate increase.

---

## Part 7: Log Aggregation with Loki (Bonus)

> This section is a **bonus** for extra points. It is not required to achieve a maximum score for this lab.

### Task 7.1: What is Loki?

**Loki** is a log aggregation system by Grafana Labs — "Prometheus, but for logs." Unlike ELK, Loki **only indexes metadata labels** (not full text), making it cheaper and simpler to operate. Containers send logs to Loki via the Docker Loki log driver configured in `docker-compose.yml`.

### Task 7.2: LogQL Query Language

**LogQL** is Loki's query language, inspired by PromQL. Open Grafana → `Explore` → select `Loki` as the data source.

```logql
{container_name="service-prod-eng-1"}                                      -- all app logs
{container_name="service-prod-eng-1"} |= "ERROR"                          -- lines containing "ERROR"
count_over_time({container_name="service-prod-eng-1"} |= "ERROR" [5m])    -- error count over time
```

### Task 7.3: Adding Structured Logging

Spring Boot uses **SLF4J** with **Logback**. Add structured log statements to your controllers:

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

private static final Logger logger = LoggerFactory.getLogger(UserController.class);

@PostMapping
public ResponseEntity<User> createUser(@RequestBody User user) {
    logger.info("Creating user: {}", user.getName());
    try {
        User created = userService.createUser(user);
        logger.info("User created with id: {}", created.getId());
        return ResponseEntity.ok(created);
    } catch (Exception e) {
        logger.error("Failed to create user: {}", e.getMessage(), e);
        return ResponseEntity.badRequest().build();
    }
}
```

**Exercise:**

Add `logger.info()` to at least three controller methods and `logger.error()` to an error path. Rebuild, generate traffic, and query in Grafana: `{container_name="service-prod-eng-1"} |= "Creating user"`.

---

## Homework Assignment

### Requirements

- [ ] **Monitoring stack running** — All monitoring services start successfully with `docker compose --profile monitoring up -d`
- [ ] **Prometheus scraping targets** — All five targets show status `UP` in Prometheus (`Status → Targets`)
- [ ] **At least 5 custom metrics** — Implemented with Micrometer in your Spring Boot application, covering business, performance, error, resource, and domain-specific categories
- [ ] **Custom Grafana dashboard** — At least 4 panels visualizing your custom metrics and application health (use at least 2 different panel types)
- [ ] **Metrics verified** — Custom metrics visible at `http://localhost:8080/actuator/prometheus` and queryable in Prometheus
- [ ] **Application instrumented** — Metrics usage integrated into controllers/services, not just registered

### Deliverables

- [ ] Branch `monitoring` pushed to remote with all changes
- [ ] Custom metrics code committed (MeterRegistry usage in application code)
- [ ] `application.properties` updated with Prometheus endpoint configuration
- [ ] Screenshot or export of custom Grafana dashboard
- [ ] Each team member can explain the monitoring architecture and the purpose of each component

---

## Useful Resources

### Prometheus

- [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)
- [PromQL Basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Metric Types](https://prometheus.io/docs/concepts/metric_types/)
- [Alerting Rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)

### Grafana

- [Grafana Getting Started](https://grafana.com/docs/grafana/latest/getting-started/)
- [Dashboard Best Practices](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/best-practices/)
- [Panel Types](https://grafana.com/docs/grafana/latest/panels-visualizations/)

### Spring Boot Metrics

- [Spring Boot Actuator](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html)
- [Micrometer Documentation](https://micrometer.io/docs)
- [Micrometer Prometheus Registry](https://micrometer.io/docs/registry/prometheus)

### Loki

- [Loki Documentation](https://grafana.com/docs/loki/latest/)
- [LogQL Reference](https://grafana.com/docs/loki/latest/logql/)

### Monitoring Best Practices

- [Google SRE Book — Monitoring](https://sre.google/sre-book/monitoring-distributed-systems/)
- [USE Method (Brendan Gregg)](https://www.brendangregg.com/usemethod.html)
- [RED Method (Tom Wilkie)](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/)

---

<details>
<summary><b>Summary (Click to expand)</b></summary>

In this lab, you learned:

- The difference between **monitoring** (is it working?) and **observability** (why is it broken?) and the three pillars: Metrics, Logs, and Traces
- The **USE** and **RED** methods for deciding what to monitor in infrastructure and services
- How the monitoring stack fits together: **Prometheus** scrapes metrics, **Grafana** visualizes them, **Loki** aggregates logs, **AlertManager** handles notifications, and **exporters** bridge system-specific data into Prometheus format
- **Prometheus** fundamentals: pull model, configuration via `prometheus.yml`, PromQL, and the four metric types (Counter, Gauge, Histogram, Summary)
- How to **instrument a Spring Boot application** with Micrometer: enabling `/actuator/prometheus`, creating custom metrics with `MeterRegistry`
- How to build **Grafana dashboards** with multiple panel types, configure data sources, and use dashboard variables
- How to monitor **containers** with cAdvisor and **MongoDB** with the MongoDB Exporter
- (Bonus) How to aggregate and query **logs** with Loki and LogQL

</details>

**Next lab:** Alerting and SLOs — defining Service Level Objectives, creating meaningful alerts, and setting up notification channels.

---
