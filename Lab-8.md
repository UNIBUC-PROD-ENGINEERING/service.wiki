## Monitoring

One of the most important aspects in the software lifecycle is instrumenting systems with accurate telemetry (metrics, logs and traces). This provides the ability to monitor various layers, observe trends and make informed decisions which lead to a faster mitigation when system faults occur.

Telemetry is instrumental not only for live systems, as it improves the overall visibility and understanding of the operator. It should be a core part of your initial system design and should be used during end-to-end functional and non-functional testing as well.

### Scope

The purpose of this lab is to:
- become familiar with several popular monitoring systems
- instrument your applications with metrics that will be later on collected by a monitoring system.

### Prerequisites

- Install the Loki logging driver docker plugin
  ```
  docker plugin install grafana/loki-docker-driver:2.4.1 --alias loki --grant-all-permissions
  ```
- Clone the monitoring repo next to your service, by running in your workspace folder:
  ```
  git clone https://github.com/UNIBUC-PROD-ENGINEERING/monitoring.git
  # or if you use SSH keys
  # git clone git@github.com:UNIBUC-PROD-ENGINEERING/monitoring.git
  ```

### Monitoring stack

#### Overview

![high-level-monitoring-diagram](https://user-images.githubusercontent.com/4939140/161748536-aed7ec67-e8dc-4644-bd21-cb9d8a7373b6.png)

- start monitoring stack
  ```
  ./start.sh
  ```

- stop monitoring stack
  ```
  ./stop.sh
  ```

#### Breakdown

- Prometheus - Is an open-source systems monitoring and alerting toolkit. In short, it provides:
  - a time series data model for metrics and key/value labels
  - PromQL, a specialised query language for leveraging the above model
  - metrics collection rendered in the [OpenMetrics format](https://github.com/OpenObservability/OpenMetrics/blob/main/specification/OpenMetrics.md#overall-structure), metrics processing and alert definition capabilities

- Alert Manager - part of the Prometheus toolkit, the Alert Manager is a centralised gateway for firing alerts, providing alert triage and channel forwarding capabilities.

- Grafana - in short/at its core, Grafana allows you to query, visualize and understand your metrics stored in a large palette of specialised stores, allowing you to create, explore and share beautiful dashboards with your team, fostering a data-driven culture.

- Loki - is a log aggregation system which indexes log labels, rather than the entire log content. 

- Loki docker driver - reads logs from Docker containers and ship them to Loki in a push fashion.
- cAdvisor (Container Advisor) - provides container users an understanding of the resource usage and performance characteristics of their running containers.

- Mongo Prometheus Exporter - exposes MongoDB related metrics

Note: the monitoring system can be further extended with a large variety of [other exporters](https://prometheus.io/docs/instrumenting/exporters/), depending on need.

### Assignment

#### A. Become familiar with the monitoring stack

Explore:

1. Prometheus UI available at [http://localhost:9090](http://localhost:9090)
- a Alerts (alerts definition)
- b Graph (PromQL)
- c Status -> TSDB Status (stats about underlying time series database)
- d Status -> Configuration (configuration info for prometheus server)
- e Status -> Targets (target OpenMetrics exporters to scrape in a pull fashion)

2. Grafana UI available at [http://localhost:3000](http://localhost:3000)

- a Dashboards -> containers / Cadvisor exporter
- b Dashboards -> app / SpringBoot APM Dashboard
- c Dashboards -> app / Hello App Monitoring
- d Configuaration -> Datasources
 
3. cAdvisor UI available at [http://localhost:8081/containers](http://localhost:8081/containers)
- also check [http://localhost:8081/metrics](http://localhost:8081/metrics)

4. Mongo Prometheus Exporter available at [http://localhost:9001](http://localhost:9001)
- also check [http://localhost:9001/metrics](http://localhost:9001/metrics)

5. Alert Manager UI available at [http://localhost:9093](http://localhost:9093)
- a Alerts
- b Silences
- c Status -> Config

#### B. Instrument your application with custom metrics

#### C. [Bonus] Instrument your application with custom logs  

