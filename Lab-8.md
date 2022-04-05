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

##### Prometheus
Is an open-source systems monitoring and alerting toolkit. In short, it provides:
- a time series data model for metrics and key/value labels
- PromQL, a specialised query language for leveraging the above model
- metrics collection rendered in the [OpenMetrics format](https://github.com/OpenObservability/OpenMetrics/blob/main/specification/OpenMetrics.md#overall-structure), metrics processing and alert definition capabilities

##### Alert Manager
Part of the Prometheus toolkit, the Alert Manager is a centralised gateway for firing alerts, providing alert triage and channel forwarding capabilities.

##### Grafana
In short/at its core, Grafana allows you to query, visualize and understand your metrics stored in a large palette of specialised stores, allowing you to create, explore and share beautiful dashboards with your team, fostering a data-driven culture.

##### Loki
Is a log aggregation system which indexes log labels, rather than the entire log content. 



### Assignment



