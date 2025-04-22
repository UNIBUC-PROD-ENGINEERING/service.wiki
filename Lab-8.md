## Monitoring

One of the most important aspects in the software lifecycle is instrumenting systems with accurate telemetry (metrics, logs and traces). This provides the ability to monitor various layers, observe trends and make informed decisions which lead to a faster mitigation when system faults occur.

Telemetry is instrumental not only for live systems, as it improves the overall visibility and understanding of the operator. It should also be a core part of your initial system design, and used during end-to-end functional and non-functional testing as well.

### Scope

The purpose of this lab is to:
- become familiar with several popular monitoring systems
- instrument your applications with metrics that will be later on collected by a monitoring system.

### Prerequisites

- Stop any working containers `./stop.sh`. Additionally you can run `docker stop $(docker ps -a -q)` if you still have running containers. If needed, you may even want to recreate your Codespaces environment.
- Checkout to `main` branch. Start a new branch called `monitoring` from it. 
- Run `make build`.
- Start the application by running `./start.sh` command.


### Monitoring stack

#### Overview

![high-level-monitoring-diagram](https://user-images.githubusercontent.com/4939140/161748536-aed7ec67-e8dc-4644-bd21-cb9d8a7373b6.png)

- start monitoring stack
  ```bash
  ./start_with_monitoring.sh
  ```

- stop monitoring stack
  ```bash
  ./stop_with_monitoring.sh
  ```

#### FAQ

The monitoring stack is a distributed system which requires several containers to spin up.
If you encounter general slowness in your work environment, make sure you're not using the standard environment with 2 CPUs - select a higher amount such as 4 CPUs.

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

> [!IMPORTANT] 
> If you don't find any of the mentioned ports under `Ports` section in Codespaces, you need to add them.
> `Add port` and write the port number, then open in Browser.

Explore:

1. Prometheus UI available at port 9090 
- a. Alerts (alerts definition)
- b. Graph (PromQL)
- c. Status -> TSDB Status (stats about underlying time series database)
- d. Status -> Configuration (configuration info for prometheus server)
- e. Status -> Targets (target OpenMetrics exporters to scrape in a pull fashion)

2. Grafana UI available at port 3000 

- a. Dashboards -> containers / Cadvisor exporter
- b. Dashboards -> app / SpringBoot APM Dashboard -> currently has no data
- c. Dashboards -> app / Hello App Monitoring -> currently has no data
- d. Configuaration -> Datasources
 
3. cAdvisor UI available at port 8081 /containers
- also check port 8081/metrics

4. Mongo Prometheus Exporter available at port 9001
- also check port 9001 /metrics

5. Alert Manager UI available at port 9093
- a. Alerts
- b. Silences
- c. Status -> Config

#### B. Instrument your application with custom metrics

> [!IMPORTANT] 
> Inspect the following [changes](https://github.com/UNIBUC-PROD-ENGINEERING/service/pull/151/files) applied to the original hello world. Those will be needed for starting the application and exposing the metrics.

1. Spring boot app:
- Expose metrics in the OpenMetrics format from within the application by setting in `application.properties`
  ```properties
  management.endpoint.prometheus.enabled=true
  management.endpoints.web.exposure.include=info,health,prometheus
  ```

- Option A
  - define the @EnableAspectJAutoProxy MetricsAOP.java class
  - add annotations around controllers @Timed/@Counted

- Option B (preferred)  
  - define a metrics registry
  - instrument your code with metrics: defining and invoking these in your codebase where you see fit **(at least 5)**.

2. Apply the above changes to your project

3. Rebuild using `make build` and re-run your application with the above changes using `./stop.sh` then `./start.sh`

4. Inspect the following application endpoint [http://localhost:8080/actuator/prometheus](http://localhost:8080/actuator/prometheus). It should display metrics in the OpenMetrics exposition format, resembling
   ```properties
   tomcat_sessions_active_max_sessions 0.0
   # HELP tomcat_sessions_expired_sessions_total  
   # TYPE tomcat_sessions_expired_sessions_total counter
   tomcat_sessions_expired_sessions_total 0.0
   # HELP http_server_requests_seconds  
   # TYPE http_server_requests_seconds summary
   ```

5. Open the Prometheus Server (port 9090 and `/graph`) and write down a `metric/your_custom_metric_name` and search for it by pressing `Execute`. It should be plotted and viewable in a time series fashion by default in a `Table` format, but you can also view them as a `Graph`.

6. Open Grafana (port 3000) and follow [this tutorial](https://grafana.com/docs/grafana/v8.4/getting-started/getting-started/#step-3-create-a-dashboard) for setting up your first dashboard. You can also see some already defined dashboards which can be found under `Dashboards` section.

#### C. Instrument your application with custom logs [Bonus]

This is a bonus section for gathering extra points and it is not required to obtain a maximum score for this lab.

Follow [this tutorial](https://www.baeldung.com/spring-boot-logging) for setting up custom logging in Spring Boot. Instrument your code with various custom logs and make use of logging levels.
