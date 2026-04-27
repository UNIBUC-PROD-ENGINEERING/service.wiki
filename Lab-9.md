# Lab 9 - Alerting with Prometheus and AlertManager

## Introduction

Welcome to Lab 9, the final lab in the Production Engineering series! In the previous lab, you instrumented your application with custom metrics, explored Prometheus and Grafana, and built dashboards to visualize how your system behaves over time. You can now *see* when something goes wrong — but only if someone is watching.

In production, no one watches dashboards around the clock. Monitoring without alerting is like installing smoke detectors that flash a light but never sound the alarm. The value of monitoring is fully realized only when the system can **autonomously detect anomalies and notify the right people at the right time**. This is the role of alerting.

In this lab, you will define Prometheus alert rules using PromQL, configure AlertManager to route and deliver notifications via email, test the full alert lifecycle, and explore advanced features such as silences, grouping, and inhibition. By the end, your monitoring stack will be a closed loop: metrics are collected, thresholds are evaluated, and humans are notified — automatically.

For this lab, continue working on your `monitoring` branch (or create one from `main` if you haven't already).

```bash
git checkout monitoring
# or, if starting fresh:
git checkout main && git pull origin main
git checkout -b monitoring
git push origin monitoring
```

### Objectives

- Understand why alerting is essential in production systems
- Learn the alert lifecycle: Inactive, Pending, Firing, Resolved
- Write and interpret Prometheus alert rules using PromQL
- Configure AlertManager for email-based notification delivery
- Test alerts end-to-end by simulating failure scenarios
- Explore advanced AlertManager features: silences, grouping, inhibition
- Integrate Prometheus alerts into Grafana dashboards

### Prerequisites

- Completed Labs 7-8 (monitoring stack running, custom metrics exposed)
- Docker installed and running
- The monitoring stack started via `./start_with_monitoring.sh`
- Prometheus UI accessible at `http://localhost:9090`
- Grafana UI accessible at `http://localhost:3000`
- AlertManager UI accessible at `http://localhost:9093`
- An email account for receiving alert notifications (Gmail, DebugMail, or Mailtrap)

---

## Part 1: Understanding Alerting

### Task 1.1: Why Alerting Matters

**What is alerting?** Alerting is the practice of automatically evaluating system metrics against predefined thresholds and notifying operators when those thresholds are breached. It bridges the gap between passive monitoring (dashboards) and active incident response.

**Why is monitoring without alerting incomplete?**

Consider a team with detailed Grafana dashboards showing latency, error rates, and container health. The dashboards are accurate and always up to date — but who is watching them at 3 AM on a Sunday?

```
Without alerting:              With alerting:

 ┌────────────┐                ┌────────────┐
 │  Metrics   │                │  Metrics   │
 │  Collected │                │  Collected │
 └─────┬──────┘                └─────┬──────┘
       v                             v
 ┌────────────┐                ┌────────────┐
 │  Dashboard │                │ Alert Rule │
 │  Rendered  │                │ Evaluated  │
 └─────┬──────┘                └─────┬──────┘
       v                             v
 ┌────────────┐                ┌────────────┐
 │ Human must │ <-- fragile!   │AlertManager│ <-- automatic!
 │ be watching│                │ Notifies   │
 └────────────┘                └─────┬──────┘
                                     v
                               ┌────────────┐
                               │ Engineer   │
                               │ Responds   │
                               └────────────┘
```

The key insight: **dashboards are for investigation, alerts are for notification**. You use dashboards *after* you've been alerted to understand *what* is happening. Alerts tell you *that* something is happening.

### Task 1.2: The Alert Lifecycle

Every Prometheus alert transitions through a well-defined lifecycle with four states:

```
┌──────────┐     condition      ┌──────────┐    'for' duration    ┌──────────┐
│ Inactive │ ───── true ──────> │ Pending  │ ──── elapsed ──────> │ Firing   │
│          │ <─── false ──────  │          │ <── false (reset) ── │          │
└──────────┘                    └──────────┘                      └──────┬───┘
                                                                         │
                                                                     condition
                                                                       false
                                                                         │
                                                                         v
                                                                    ┌──────────┐
                                                                    │ Resolved │
                                                                    └──────────┘
```

| State | Meaning | What happens |
| --- | --- | --- |
| **Inactive** | The condition in `expr` evaluates to `false` | Nothing. The alert is healthy. |
| **Pending** | The condition evaluates to `true` but the `for` duration has not yet elapsed | Prometheus is waiting to confirm this isn't a transient spike. No notification is sent. |
| **Firing** | The condition has been `true` continuously for at least the `for` duration | AlertManager receives the alert and routes it to the configured receiver (email, Slack, etc.). |
| **Resolved** | The condition returns to `false` after having been firing | AlertManager sends a resolution notification. The alert returns to Inactive. |

**Why does the `for` field exist?** Without it, a single momentary spike would immediately wake up an on-call engineer. The `for` duration acts as a debounce — the condition must persist for the specified time before it becomes actionable.

**Exercise:** What would be a reasonable `for` duration for a "high error rate" alert versus a "container down" alert? Why might they differ?

### Task 1.3: Alert Categories

Production alerts typically fall into three categories. A well-instrumented system has alerts in all three:

| Category | What it measures | Example metric | Example alert |
| --- | --- | --- | --- |
| **Availability** | Is the system reachable and running? | `up`, `container_last_seen` | Container has been down for > 20 seconds |
| **Performance** | Is the system responding within acceptable bounds? | `http_server_requests_seconds`, `rate()` | 95th percentile latency > 500ms for 5 minutes |
| **Quality** | Is the system producing correct results? | Error counters, success ratios | Error rate exceeds 5% of total requests |

A system can be **available** but **slow**, **fast** but returning **wrong answers**, or appear **healthy** while an internal component has **silently failed**. Each category catches a different class of failure — relying on only one leaves blind spots.

### Task 1.4: Severity Levels

Not every alert deserves the same urgency. Severity levels define how quickly a human needs to respond:

| Severity | Meaning | Expected action | Example |
| --- | --- | --- | --- |
| **Critical** | Production is impacted, users are affected | Respond immediately (minutes) | Application container down for > 60 seconds |
| **Warning** | Something is degraded but not yet critical | Investigate soon (hours) | Request throughput higher than expected |
| **Info** | Notable event, no immediate action needed | Review during business hours | Deployment completed, config changed |

**Best practices:** Critical alerts should be rare (if everything is critical, nothing is). Warning alerts should be actionable — they indicate a trend toward critical. Info alerts should not page anyone — they're for dashboards and daily review.

### Task 1.5: Alerting Best Practices and On-Call

Writing good alerts is a skill. Poor alerting leads to **alert fatigue** — engineers receive so many alerts that they start ignoring all of them, including the real ones.

**Do:** Alert on symptoms, not causes (e.g., "users see errors" not "CPU is high"). Make every alert actionable with a clear next step. Include context in annotations (service, instance, current value, dashboard link). Set appropriate `for` durations and test your alerts — an untested alert gives false confidence.

**Don't:** Alert on every metric. Duplicate alerts (if "container down" fires, you don't also need "zero requests"). Set thresholds too tight — allow for normal variance.

In production, teams establish **on-call rotations** where one engineer is the primary responder during a given time window. AlertManager supports this through multiple receivers, severity-based routing, and integration with platforms like PagerDuty and Opsgenie. In this lab, we use email, but the concepts apply to any receiver.

---

## Part 2: Prometheus Alert Rules

### Task 2.1: Alert Rule Structure

Prometheus alert rules are defined in YAML files and loaded by the Prometheus server at startup. Each rule file contains one or more groups, and each group contains one or more rules.

Here is the anatomy of a single alert rule:

```yaml
groups:
  - name: GroupName                 # Logical grouping of related rules
    rules:
      - alert: AlertName           # Unique name for this alert
        expr: <PromQL expression>  # Condition that triggers the alert
        for: <duration>            # How long the condition must be true
        labels:                    # Metadata attached to the alert
          severity: warning        # Used for routing in AlertManager
        annotations:               # Human-readable context
          summary: "Short description"
          description: "Detailed explanation with {{ $value }}"
```

**Field-by-field breakdown:**

| Field | Required | Purpose |
| --- | --- | --- |
| `alert` | Yes | The alert name. Must be unique within its group. Appears in notifications. |
| `expr` | Yes | A PromQL expression. The alert fires when this expression returns results (non-empty vector). |
| `for` | No | A duration (e.g., `10s`, `5m`). The condition must be continuously true for this long before firing. Defaults to 0 (fire immediately). |
| `labels` | No | Key-value pairs added to the alert. The `severity` label is conventionally used for routing. |
| `annotations` | No | Key-value pairs for human-readable information. Supports Go template syntax for dynamic values. |

**Template variables in annotations:**

- `{{ $value }}` — the current value of the PromQL expression
- `{{ $labels }}` — all labels of the triggering time series
- `{{ $labels.instance }}` — a specific label value

### Task 2.2: Examining Existing Alert Rules

Your project already includes alert rules in the `infrastructure/prometheus/` directory. Let's examine each one.

**File: `infrastructure/prometheus/app-alerts.yml`**

```yaml
groups:
  - name: AppAlerts
    rules:
      - alert: WARNING-HighThroughput
        expr: rate(prod_eng_info_count_total[1m]) > 10
        for: 10s
        labels:
          severity: warning
        annotations:
          summary: Increased info retrieval rate {{ $labels.value}} {{ $value }}
          description: "A container has disappeared\n  VALUE = {{ $value }}\n  LABELS = {{ $labels }}"

      - alert: CRITICAL-HighThroughput
        expr: rate(prod_eng_info_count_total[1m]) > 50
        for: 10s
        labels:
          severity: critical
        annotations:
          summary: Increased info retrieval rate {{ $labels.value}} {{ $value }}
          description: "A container has disappeared\n  VALUE = {{ $value }}\n  LABELS = {{ $labels }}"
```

**Walkthrough:**

- `name: AppAlerts` — groups all application-level throughput alerts together
- `alert: WARNING-HighThroughput` — naming convention `SEVERITY-Description` makes severity visible at a glance
- `expr: rate(prod_eng_info_count_total[1m]) > 10` — `rate()` computes per-second average increase over 1 minute; fires if sustained above 10 req/s
- `for: 10s` — the rate must exceed the threshold continuously for 10 seconds before moving from Pending to Firing
- `CRITICAL-HighThroughput` with `> 50` — same metric, much higher threshold (50 req/s) indicating a possible attack or traffic flood

**File: `infrastructure/prometheus/container-alerts.yml`**

```yaml
groups:
  - name: ContainerAlerts
    rules:
    - alert: WARNING-ApplicationContainerDown
      expr: time() - container_last_seen{name="service_prod-eng_1"} > 20
      for: 0m
      labels:
        severity: warning
      annotations:
        summary: Application container down (instance {{ $labels.instance }})
        description: "Application container has disappeared\n  VALUE = {{ $value }}\n  LABELS = {{ $labels }}"

    - alert: CRITICAL-ApplicationContainerDown
      expr: time() - container_last_seen{name="service_prod-eng_1"} > 60
      for: 0m
      labels:
        severity: critical
      annotations:
        summary: Application container down (instance {{ $labels.instance }})
        description: "Application container has disappeared\n  VALUE = {{ $value }}\n  LABELS = {{ $labels }}"
```

**Walkthrough:**

- `expr: time() - container_last_seen{...} > 20` — `time()` returns the current Unix timestamp; `container_last_seen` is the last time cAdvisor observed the container. If the gap exceeds 20 seconds, it may be down.
- `{name="service_prod-eng_1"}` — label selector filtering to your application container
- `for: 0m` — fire immediately; container downtime is urgent, no debounce needed
- WARNING at `> 20s` (may be a restart) vs CRITICAL at `> 60s` (genuinely down)

**Exercise:** Open the Prometheus UI at `http://localhost:9090`, navigate to the **Alerts** tab, and verify both `AppAlerts` and `ContainerAlerts` groups are visible with all alerts in **Inactive** state.

### Task 2.3: How Prometheus Loads Alert Rules

Prometheus knows which rule files to load through its main configuration file. Open `infrastructure/prometheus/prometheus.yml` and find the relevant sections:

```yaml
# Rules and alerts are read from the specified file(s)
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

**What each section does:**

| Section | Purpose |
| --- | --- |
| `rule_files` | Lists all YAML files containing alert rules. Prometheus loads and evaluates these at the configured `evaluation_interval`. Paths are relative to the Prometheus configuration directory. |
| `alerting.alertmanagers` | Tells Prometheus where to send alerts that reach the Firing state. Here it points to the `alertmanager` service on port `9093` using HTTP. |

The flow is: Prometheus scrapes metrics → evaluates rule files → when an alert fires → sends it to AlertManager → AlertManager routes and delivers the notification.

```
┌────────────┐  scrape   ┌────────────┐ evaluate  ┌────────────┐
│  Targets   │ ────────> │ Prometheus │ ────────> │ Alert Rules│
│ (metrics)  │           │  Server    │           │ (YAML)     │
└────────────┘           └─────┬──────┘           └────────────┘
                               │ fires alert
                               v
                        ┌──────────────┐  route   ┌────────────┐
                        │ AlertManager │ ───────> │  Receiver  │
                        │  (:9093)     │          │  (email)   │
                        └──────────────┘          └────────────┘
```

### Task 2.4: Writing Custom Alert Rules

Now it's time to write your own alerts. You need at least one alert for each of the three categories: **availability**, **performance**, and **quality**.

Create a new file `infrastructure/prometheus/custom-alerts.yml`:

```yaml
groups:
  - name: CustomAlerts
    rules:
      # --- Availability ---
      - alert: WARNING-ServiceHealthCheckFailing
        expr: up{job="spring-prod-eng-app"} == 0
        for: 30s
        labels:
          severity: warning
          category: availability
        annotations:
          summary: "Service health check failing (instance {{ $labels.instance }})"
          description: "The spring-prod-eng-app target has been unreachable for more than 30 seconds.\n  VALUE = {{ $value }}\n  LABELS = {{ $labels }}"

      # --- Performance ---
      - alert: WARNING-HighRequestLatency
        expr: rate(http_server_requests_seconds_sum{uri!~"/actuator.*"}[5m]) / rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[5m]) > 0.5
        for: 2m
        labels:
          severity: warning
          category: performance
        annotations:
          summary: "High average request latency on {{ $labels.uri }}"
          description: "Average request latency exceeds 500ms over the last 5 minutes.\n  VALUE = {{ $value }}s\n  LABELS = {{ $labels }}"

      # --- Quality ---
      - alert: WARNING-HighErrorRate
        expr: rate(http_server_requests_seconds_count{status=~"5.."}[5m]) / rate(http_server_requests_seconds_count[5m]) > 0.05
        for: 2m
        labels:
          severity: warning
          category: quality
        annotations:
          summary: "High error rate detected ({{ $value | humanizePercentage }})"
          description: "More than 5% of requests are returning 5xx errors over the last 5 minutes.\n  VALUE = {{ $value }}\n  LABELS = {{ $labels }}"
```

**Understanding each alert:**

**Availability — `WARNING-ServiceHealthCheckFailing`:** The `up` metric is built into Prometheus — it equals `1` when the target is reachable and `0` when a scrape fails. The `job="spring-prod-eng-app"` selector matches the job name defined in `prometheus.yml`.

**Performance — `WARNING-HighRequestLatency`:** Computes average request duration by dividing total time spent (`_sum`) by request count (`_count`) over 5 minutes. The `uri!~"/actuator.*"` filter excludes non-user-facing endpoints. 500ms is a common starting threshold.

**Quality — `WARNING-HighErrorRate`:** Computes the ratio of 5xx responses to total responses over 5 minutes. The regex `status=~"5.."` matches HTTP 500-599. A 5% threshold means more than 1 in 20 requests failing triggers the alert.

**Register the new rule file in `prometheus.yml`:**

```yaml
rule_files:
  - app-alerts.yml
  - canary-alerts.yml
  - container-alerts.yml
  - custom-alerts.yml
```

**Restart the monitoring stack** to load the new rules:

```bash
./stop_with_monitoring.sh
./start_with_monitoring.sh
```

**Verify in Prometheus UI:** Navigate to `http://localhost:9090/alerts`. You should see a `CustomAlerts` group alongside `AppAlerts` and `ContainerAlerts`, all in the **Inactive** state.

**Exercise:** Write critical-severity variants of each custom alert with tighter thresholds (e.g., error rate > 20%, latency > 2s). Add them to `custom-alerts.yml` and reload.

<details>
<summary><b>Troubleshooting: Alert rules not appearing</b></summary>

**Rules file not loaded:**
- Check Prometheus logs: `docker logs service-prometheus-1`
- Look for YAML syntax errors — Prometheus refuses to start if any rule file has invalid YAML
- Verify the file is in `infrastructure/prometheus/` and the filename matches exactly in `prometheus.yml`

**PromQL expression errors:**
- Test your `expr` in the Prometheus Graph tab before putting it in a rule file
- Common mistake: metric doesn't exist yet (no data scraped) or division by zero with no traffic

**YAML formatting:**
- YAML is indentation-sensitive. Use spaces, not tabs.
- Validate: `docker exec service-prometheus-1 promtool check rules /etc/prometheus/custom-alerts.yml`

</details>

---

## Part 3: Configuring AlertManager

### Task 3.1: What is AlertManager?

**AlertManager** is a component of the Prometheus ecosystem responsible for handling alerts sent by the Prometheus server. While Prometheus *evaluates* alert rules, AlertManager *delivers* notifications and provides features like grouping, deduplication, silencing, and inhibition.

**Why a separate component?** Separating alert evaluation from alert delivery means multiple Prometheus instances can share a single AlertManager, routing logic can change without restarting Prometheus, and AlertManager handles retries, deduplication, and delivery guarantees independently.

**Architecture:**

```
┌────────────────────────────────────────────────────┐
│                 Prometheus Server                  │
│  ┌──────────────┐ ┌──────────────┐ ┌─────────────┐ │
│  │app-alerts.yml│ │container-    │ │custom-      │ │
│  │              │ │ alerts.yml   │ │ alerts.yml  │ │
│  └──────┬───────┘ └──────┬───────┘ └──────┬──────┘ │
│         └────────────────┼────────────────┘        │
│          evaluates rules every eval_interval       │
└────────────────────────┬───────────────────────────┘
                         │ firing alerts
                         v
┌────────────────────────────────────────────────────┐
│                AlertManager (:9093)                │
│  ┌──────┐  ┌──────┐  ┌───────┐  ┌────────┐         │
│  │Group │─>│Route │─>│Silence│─>│Receiver│         │
│  └──────┘  └──────┘  └───────┘  └────────┘         │
│  Deduplication ─ Grouping ─ Routing ─ Delivery     │
└────────────────────────┬───────────────────────────┘
                         v
                   ┌──────────┐
                   │  Email   │
                   └──────────┘
```

### Task 3.2: AlertManager Configuration Walkthrough

Open `infrastructure/alertmanager/alertmanager.yml`:

```yaml
global:
  resolve_timeout: 1m

route:
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1m
  receiver: 'email'
  
receivers:
- name: 'email'
  email_configs:
  - to: 'EMAIL@gmail.com'
    from: 'EMAIL@gmail.com'
    smarthost: smtp.gmail.com:587
    auth_username: 'EMAIL@gmail.com'
    auth_identity: 'EMAIL@gmail.com'
    auth_password: 'GENERATE ONE FROM https://security.google.com/settings/security/apppasswords'
```

**Field-by-field explanation:**

**Global section:**

| Field | Value | Purpose |
| --- | --- | --- |
| `resolve_timeout` | `1m` | If AlertManager doesn't receive an update for a firing alert within this duration, it considers the alert resolved. Acts as a safety net. |

**Route section:**

| Field | Value | Purpose |
| --- | --- | --- |
| `group_by` | `['alertname']` | Alerts with the same `alertname` are grouped into a single notification. Without grouping, 100 instances of the same alert produce 100 emails. |
| `group_wait` | `10s` | After an alert arrives, wait 10s before sending the first notification — allows batching other alerts in the same group. |
| `group_interval` | `10s` | If new alerts join an existing group, wait 10s before sending an updated notification. |
| `repeat_interval` | `1m` | Re-send notification every 1m if an alert continues firing. In production, typically set much higher (e.g., `4h`). |
| `receiver` | `'email'` | The default receiver for all alerts. Must match a name in the `receivers` list. |

**Receivers section:**

| Field | Purpose |
| --- | --- |
| `name: 'email'` | Identifier referenced by `route.receiver` |
| `to` / `from` | Destination and sender email addresses |
| `smarthost` | SMTP server address and port (Gmail: `smtp.gmail.com:587`) |
| `auth_username` / `auth_identity` | SMTP authentication credentials |
| `auth_password` | SMTP password or app-specific password |

**Timing visualization:**

```
Alert fires ── group_wait (10s) ──> First notification
                                      ├─ group_interval (10s) ──> Updated (new alerts joined)
                                      ├─ repeat_interval (1m) ──> Reminder (still firing)
Alert resolves ─────────────────────> Resolution notification
```

### Task 3.3: Setting Up Email Notifications

You need to configure a real email account to receive alert notifications. There are three options:

**Option A: Gmail with App Password (recommended)**

1. Go to your Google Account → Security → 2-Step Verification (must be enabled)
2. Navigate to [https://myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)
3. Select "Mail" and your device, then click "Generate"
4. Copy the 16-character app password (e.g., `abcd efgh ijkl mnop`)
5. Update `alertmanager.yml` with your Gmail address and the app password

```yaml
receivers:
- name: 'email'
  email_configs:
  - to: 'your.email@gmail.com'
    from: 'your.email@gmail.com'
    smarthost: smtp.gmail.com:587
    auth_username: 'your.email@gmail.com'
    auth_identity: 'your.email@gmail.com'
    auth_password: 'abcdefghijklmnop'
```

**Option B: DebugMail (no real email needed)**

[DebugMail](https://debugmail.io) provides a free SMTP server for testing. Sign up, create a project, and use the provided SMTP credentials.

**Option C: Mailtrap (no real email needed)**

[Mailtrap](https://mailtrap.io) is another testing SMTP service. Sign up and use the sandbox SMTP credentials from your Mailtrap dashboard.

> **Important:** Never commit real passwords to Git. For this lab, using placeholder values in the committed file is acceptable.

After updating the configuration, restart the monitoring stack:

```bash
./stop_with_monitoring.sh
./start_with_monitoring.sh
```

### Task 3.4: Severity-Based Routing

The basic configuration sends all alerts to the same receiver. In production, you want critical alerts to go to a different channel than warnings:

```yaml
route:
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1m
  receiver: 'warning-email'
  routes:
    - match:
        severity: critical
      receiver: 'critical-email'
      repeat_interval: 5m
    - match:
        severity: warning
      receiver: 'warning-email'
      repeat_interval: 30m

receivers:
- name: 'critical-email'
  email_configs:
  - to: 'oncall-team@example.com'
    from: 'alerts@example.com'
    smarthost: smtp.gmail.com:587
    auth_username: 'alerts@example.com'
    auth_identity: 'alerts@example.com'
    auth_password: 'YOUR_APP_PASSWORD'
    headers:
      Subject: '[CRITICAL] {{ .GroupLabels.alertname }}'
- name: 'warning-email'
  email_configs:
  - to: 'engineering-team@example.com'
    from: 'alerts@example.com'
    smarthost: smtp.gmail.com:587
    auth_username: 'alerts@example.com'
    auth_identity: 'alerts@example.com'
    auth_password: 'YOUR_APP_PASSWORD'
    headers:
      Subject: '[WARNING] {{ .GroupLabels.alertname }}'
```

**How routing works:** An alert arrives with labels (e.g., `severity: critical`). AlertManager evaluates the `routes` list top to bottom — the first matching route determines the receiver. If no child route matches, the default `receiver` is used.

### Task 3.5: Inhibition Rules

**Inhibition** allows you to suppress certain alerts when other, more severe alerts are already firing. This prevents notification floods when a root cause triggers multiple downstream alerts.

For example, if the application container is completely down (critical), you don't also need a "high latency" warning — of course latency is high, the service isn't running.

```yaml
inhibit_rules:
  - source_match:
      severity: 'critical'
    target_match:
      severity: 'warning'
    equal: ['alertname']
```

| Field | Purpose |
| --- | --- |
| `source_match` | The alert that suppresses others (the "cause") |
| `target_match` | The alert being suppressed (the "symptom") |
| `equal` | Labels that must match between source and target for inhibition to apply |

**Exercise:** Consider a scenario where `CRITICAL-ApplicationContainerDown` fires. Which other alerts might you want to inhibit? Why?

<details>
<summary><b>Extended example: Complex inhibition rules</b></summary>

```yaml
inhibit_rules:
  - source_match:
      severity: 'critical'
      category: 'availability'
    target_match:
      severity: 'warning'
    equal: ['instance']
  - source_match:
      alertname: 'CRITICAL-ApplicationContainerDown'
    target_match_re:
      category: 'performance|quality'
```

The `target_match_re` field supports regular expressions. The `equal: ['instance']` ensures inhibition only applies when both alerts relate to the same instance.

</details>

---

## Part 4: Testing Alerts

### Task 4.1: Triggering a Container Down Alert

The simplest alert to test is the container-down alert. Stop the application container and watch the alert lifecycle.

**Step 1:** Open three browser tabs: Prometheus Alerts (`http://localhost:9090/alerts`), AlertManager (`http://localhost:9093`), and your email inbox.

**Step 2:** Stop the application container:

```bash
docker stop service_prod-eng_1
```

> **Note:** Your container name may differ. Run `docker ps` to find the exact name.

**Step 3:** Observe the alert lifecycle in the Prometheus Alerts tab (refresh every few seconds):

1. **Inactive → Pending** (within ~30 seconds): `WARNING-ApplicationContainerDown` turns yellow. The `time() - container_last_seen` expression now returns a value > 20.
2. **Pending → Firing** (immediately, since `for: 0m`): The alert turns red.
3. **Within ~60 seconds**: `CRITICAL-ApplicationContainerDown` also fires (the gap exceeds 60 seconds).

**Step 4:** Check AlertManager at `http://localhost:9093`. You should see the firing alert(s) listed with labels and annotations.

**Step 5:** Check email — if configured correctly, you should receive a notification with the alert name, severity, summary, and a link to AlertManager.

**Step 6:** Resolve the alert:

```bash
docker start service_prod-eng_1
```

Within 30 seconds, `container_last_seen` updates, the expression drops below thresholds, and alerts transition to **Resolved** then **Inactive**. Check your email for a resolution notification.

### Task 4.2: Triggering a High Throughput Alert

The `WARNING-HighThroughput` alert fires when the request rate exceeds 10 requests/second for 10 seconds. Let's generate that traffic.

**Using a simple loop:**

```bash
for i in $(seq 1 500); do
  curl -s http://localhost:8080/info > /dev/null &
done
wait
```

**Using Apache Bench (if available):**

```bash
ab -n 1000 -c 50 http://localhost:8080/info
```

**Observe in Prometheus:**

1. Go to `http://localhost:9090/graph`, enter `rate(prod_eng_info_count_total[1m])`, and observe the spike
2. Navigate to the Alerts tab — `WARNING-HighThroughput` should transition from Inactive → Pending → Firing

**Exercise:** Try to trigger the `CRITICAL-HighThroughput` alert (rate > 50 req/s). Experiment with different concurrency levels.

### Task 4.3: Walking Through the Full Lifecycle

Here is an annotated timeline using the container-down alert:

```
Time 0:00  All alerts Inactive. Run: docker stop service_prod-eng_1
Time 0:20  expr > 20 → WARNING-ApplicationContainerDown fires (for: 0m)
Time 0:30  AlertManager sends first email (after group_wait)
Time 1:00  expr > 60 → CRITICAL-ApplicationContainerDown fires; updated notification
Time 1:30  repeat_interval elapses → reminder notification sent
Time 2:00  Run: docker start service_prod-eng_1
Time 2:05  container_last_seen updates, both alerts → Resolved, email sent
Time 3:00  Both alerts → Inactive
```

### Task 4.4: Adjusting Thresholds

**Exercise:** Experiment with alert thresholds to understand the sensitivity/specificity tradeoff:

1. In `infrastructure/prometheus/app-alerts.yml`, change `WARNING-HighThroughput` threshold from `> 10` to `> 2` and `for` from `10s` to `30s`
2. Restart the monitoring stack, send moderate traffic, and observe:
   - How quickly does the alert enter Pending?
   - Does `for: 30s` give enough time to see the Pending state?
   - What happens if traffic drops below threshold during the `for` window?

<details>
<summary><b>Troubleshooting: Alerts not firing or emails not received</b></summary>

**Alert stuck in Inactive:**
- Verify the metric exists by running the `expr` in the Prometheus Graph tab
- If "no data", the metric hasn't been scraped yet — send some traffic first
- Check that the rule file is loaded: Status → Runtime & Build Information → "Rule groups" count

**Alert fires but no email:**
- Check AlertManager logs: `docker logs service-alertmanager-1`
- Look for SMTP connection errors; verify credentials (app password, not regular password)
- Check spam/junk folder; try DebugMail or Mailtrap if Gmail isn't working

**AlertManager not receiving alerts:**
- Verify Prometheus can reach AlertManager: check `http://localhost:9090/config`
- Confirm the `alertmanager` container is running: `docker ps | grep alertmanager`

</details>

---

## Part 5: AlertManager Features

### Task 5.1: Silences

**What are silences?** A silence is a time-bound mute on specific alerts. While active, matching alerts still evaluate and fire, but AlertManager will not send notifications for them.

**When to use silences:** Planned maintenance (you know a service will restart), known issues (a fix is in progress, repeated notifications are noise), or deployments (brief downtime during rolling updates).

**Creating a silence via the AlertManager UI:**

1. Navigate to `http://localhost:9093` → "Silences" → "New Silence"
2. Configure the time window, add label matchers (e.g., `alertname = WARNING-HighThroughput`), set a creator name and comment
3. Click "Create"

**Important:** Silences expire automatically. Always set the shortest duration necessary — forgetting to remove a silence can mask real problems.

**Exercise:** Create a silence for `WARNING-HighThroughput` lasting 10 minutes. Trigger the alert and verify it fires in Prometheus but is silenced in AlertManager with no email sent.

### Task 5.2: Grouping in Practice

Grouping is configured via the `group_by` field in the route configuration:

- **Without grouping** (`group_by: []`): Every individual alert results in its own notification. 10 instances reporting high latency = 10 separate emails.
- **With grouping by alertname** (`group_by: ['alertname']`): All alerts with the same name are combined into a single notification.
- **With grouping by alertname and severity** (`group_by: ['alertname', 'severity']`): Alerts are grouped only when both name and severity match.

**Exercise:** Modify `group_by` in `alertmanager.yml` to `['alertname', 'severity']`. Trigger both throughput alerts and observe whether you receive one or two notifications.

### Task 5.3: Inhibition in Practice

We discussed inhibition rules in Part 3. Now let's test them.

**Setup:** Add the following to `alertmanager.yml`:

```yaml
inhibit_rules:
  - source_match:
      severity: 'critical'
    target_match:
      severity: 'warning'
    equal: ['alertname']
```

**Test:**

1. Restart the monitoring stack
2. Stop the application container: `docker stop service_prod-eng_1`
3. Wait for both WARNING and CRITICAL container-down alerts to fire
4. The warning should appear as "Inhibited" in AlertManager — you receive only the critical notification

> **Note:** The existing project uses different alertnames for warning and critical (`WARNING-ApplicationContainerDown` vs `CRITICAL-ApplicationContainerDown`), so they won't match on `equal: ['alertname']`. To make inhibition work across severity levels, add a shared label like `alert_group: container-down` to both rules and use `equal: ['alert_group']` instead.

### Task 5.4: AlertManager API

AlertManager provides an HTTP API for automation and integration with CI/CD pipelines.

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/api/v2/alerts` | GET | List all active alerts |
| `/api/v2/alerts` | POST | Manually create/push alerts |
| `/api/v2/silences` | GET | List all silences |
| `/api/v2/silences` | POST | Create a new silence |
| `/api/v2/status` | GET | AlertManager status and configuration |

**Examples:**

```bash
# List active alerts
curl -s http://localhost:9093/api/v2/alerts | python3 -m json.tool

# Get AlertManager status
curl -s http://localhost:9093/api/v2/status | python3 -m json.tool
```

Silences can also be created programmatically via `POST /api/v2/silences` — useful in deployment pipelines to silence alerts before a deploy and let them expire after.

---

## Part 6: Grafana Alert Integration

### Task 6.1: Viewing Prometheus Alerts in Grafana

Grafana can display Prometheus alert states alongside your dashboard panels, providing a unified view of metrics and alerts.

**Steps:**

1. Open Grafana at `http://localhost:3000`
2. In the left sidebar, click the bell icon (Alerting) → "Alert rules"
3. You should see Prometheus alert rules organized by group (`AppAlerts`, `ContainerAlerts`, `CustomAlerts`)
4. Each rule shows its current state (Normal, Pending, Firing)

If Prometheus alert rules do not appear, verify the Prometheus data source is configured at Configuration → Data Sources with URL `http://prometheus:9090`.

### Task 6.2: Adding Alert Annotations to Dashboards

Alert annotations overlay markers on your dashboard graphs at the exact moment an alert fired or resolved, creating visual correlation between metric changes and alert events.

**Steps:**

1. Open or create a dashboard in Grafana
2. Go to Dashboard Settings (gear icon) → "Annotations"
3. Click "Add annotation query"
4. Configure: Name = `Alert Events`, Data source = Prometheus, Enable = Checked
5. Save the dashboard

When an alert fires or resolves, a vertical line appears on your graph panels at the corresponding timestamp.

### Task 6.3: Creating Threshold Lines on Panels

You can add visual threshold indicators directly on Grafana panels to show alert boundaries.

**Steps:**

1. Edit a panel showing a metric used in an alert (e.g., `rate(prod_eng_info_count_total[1m])`)
2. In the panel editor, find the "Thresholds" section on the right sidebar
3. Add thresholds: `10` (yellow/warning) and `50` (red/critical)
4. Set "Show thresholds" to "As lines" or "As filled regions"
5. Apply changes

**Exercise:** Create a dashboard panel for each alert category (availability, performance, quality) with appropriate thresholds. Trigger an alert and observe how the visualization contextualizes the event.

---

## Homework Assignment

### Requirements

By the submission deadline, each team must have:

- [ ] **Custom alert rules defined** — at least one alert per category:
  - [ ] Availability alert (e.g., service down, health check failing)
  - [ ] Performance alert (e.g., high latency, high throughput)
  - [ ] Quality alert (e.g., elevated error rate, data inconsistency)
- [ ] **AlertManager configured and sending emails**
  - [ ] Email notifications received for at least one fired alert
  - [ ] Resolution notification received when the alert resolves
- [ ] **Alert testing demonstrated**
  - [ ] At least one alert triggered via a reproducible scenario
  - [ ] Full lifecycle observed: Inactive → Pending → Firing → Resolved
- [ ] **Grafana dashboard**
  - [ ] Dashboard panels plotting the metrics used in your alerts
  - [ ] Threshold lines visualized on at least one panel

### Deliverables

- [ ] Custom alert rule file(s) committed to the repository in `infrastructure/prometheus/`
- [ ] Updated `prometheus.yml` referencing the new rule files
- [ ] `alertmanager.yml` configuration (with placeholder credentials, not real passwords)
- [ ] Screenshots or recordings showing:
  - [ ] Prometheus Alerts tab with alerts in Firing state
  - [ ] AlertManager UI showing the fired alert
  - [ ] Email notification received
  - [ ] Grafana dashboard with alert metrics and thresholds
- [ ] Each team member can explain the alert lifecycle, PromQL expressions, and AlertManager routing

---

## Useful Resources

### Prometheus Alerting

- [Prometheus Alerting Overview](https://prometheus.io/docs/alerting/latest/overview/)
- [Alerting Rules Configuration](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [PromQL Documentation](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Awesome Prometheus Alerts (community rules)](https://awesome-prometheus-alerts.grep.to/)

### AlertManager

- [AlertManager Documentation](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [AlertManager Configuration Reference](https://prometheus.io/docs/alerting/latest/configuration/)
- [Notification Template Reference](https://prometheus.io/docs/alerting/latest/notification_examples/)
- [AlertManager API v2](https://prometheus.io/docs/alerting/latest/clients/)

### Email Configuration

- [Gmail App Passwords](https://support.google.com/mail/answer/185833?hl=en)
- [DebugMail — Free SMTP for testing](https://debugmail.io)
- [Mailtrap — Email Sandbox](https://mailtrap.io)

### Grafana Alerting

- [Grafana Alerting Documentation](https://grafana.com/docs/grafana/latest/alerting/)
- [Dashboard Annotations](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/annotate-visualizations/)

---

<details>
<summary><b>Summary (Click to expand)</b></summary>

In this lab, you learned:

- **Why alerting matters** — monitoring without alerting requires someone to watch dashboards 24/7; alerting automates anomaly detection and notification
- **The alert lifecycle** — Inactive, Pending, Firing, and Resolved states, and how the `for` duration acts as a debounce mechanism
- **Alert categories** — Availability (is it running?), Performance (is it fast?), and Quality (is it correct?) cover different failure classes
- **Severity levels** — Critical, Warning, and Info map to different response urgencies and routing decisions
- **Prometheus alert rules** — YAML-based rules with `expr`, `for`, `labels`, and `annotations`
- **Existing project alerts** — `app-alerts.yml` monitors throughput, `container-alerts.yml` monitors container health using `container_last_seen` and `time()` arithmetic
- **Custom alert rules** — Writing rules for availability (`up == 0`), performance (average latency), and quality (error rate ratios)
- **AlertManager configuration** — `route` defines grouping and timing, `receivers` define channels, `inhibit_rules` suppress redundant alerts
- **Email setup** — Gmail App Passwords, DebugMail, and Mailtrap as notification channels
- **Testing alerts** — Triggering container-down and high-throughput alerts, observing the full lifecycle, verifying notifications
- **Silences, grouping, and inhibition** — Reducing notification noise by muting, batching, and suppressing alerts
- **AlertManager API** — Programmatic alert and silence management for automation
- **Grafana integration** — Viewing alert states, adding annotations, and creating threshold visualizations

</details>

**Congratulations on completing the Production Engineering lab series!** You have built a complete production-ready system from the ground up: a containerized application with unit, integration, and performance tests; a CI pipeline that builds, tests, and publishes automatically; a comprehensive monitoring stack with metrics, logs, and dashboards; and now a fully operational alerting system that closes the observability loop. These are the foundational skills that production engineers, SREs, and DevOps practitioners use every day to keep real-world systems running reliably.

---
