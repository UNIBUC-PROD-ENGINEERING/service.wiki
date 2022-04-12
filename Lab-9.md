# Prerequisites
1. The monitoring and alerting layer are defined at [https://github.com/UNIBUC-PROD-ENGINEERING/monitoring](https://github.com/UNIBUC-PROD-ENGINEERING/monitoring) 
* We need to run through the same prerequisites as for Lab 8 (Monitoring): [https://github.com/UNIBUC-PROD-ENGINEERING/service/wiki/Lab-8#prerequisites](https://github.com/UNIBUC-PROD-ENGINEERING/service/wiki/Lab-8#prerequisites)
1. You need to choose one method of exposing metrics to Prometheus, as indicated in [https://github.com/UNIBUC-PROD-ENGINEERING/service/commit/377d2435b9c7dc62125d565807449c4178da2024](https://github.com/UNIBUC-PROD-ENGINEERING/service/commit/377d2435b9c7dc62125d565807449c4178da2024)
* A MeterRegistry approach provides you with the most control, especially for custom quality metrics.


# Assignment
Pick and define one metric for each of the following categories:
* **availability** - indicating that your application (or a component) is down or not responding
* **performance** - indicating that your application (or a component) is slow
* **quality** - indicating that your application (or a component) is not providing the expected quality (e.g. elevated error rate, data corruption)

Define alerting thresholds for the metrics so alerts fire when the metrics are outside the range of the expected values.

You will:
- Create a Grafana monitoring dashboard plotting the metrics
- Define Prometheus Alerts so you get notified when the metrics go outside expected values.

## Step 1: Grafana dashboards
1. Access Grafana at [http://localhost:3000](http://localhost:3000)
2. Create a new Dashboard
 * From the + sign choose "Create -> Dashboard -> Add New Panel"
 * Select Prometheus as datasource for the panel, and paste the metric you want to plot (e.g. hello_info_count_total)
 * You can also use the Metric Browser to search for or select metrics.
 * Extra resources: [Grafana tutorial link](https://grafana.com/go/webinar/getting-started-with-grafana/?pg=docs-grafana&plcmt=footer-resources-1)

## Step 2: Prometheus Alerts
Alerts are defined in Prometheus using "yaml" files.

1. Access example Prometheus alerts: [http://localhost:9090/alerts](http://localhost:9090/alerts)
2. Correlate the example alerts with the yaml files: [https://github.com/UNIBUC-PROD-ENGINEERING/monitoring/tree/main/prometheus](https://github.com/UNIBUC-PROD-ENGINEERING/monitoring/tree/main/prometheus)
3. Add new alerts in any of the yaml files and the monitoring layer using stop.sh/start.sh scripts
4. Configure the Alert Manager yaml file so you get emails for when alerts are triggered: [monitoring/alertmanager/alertmanager.yml](https://github.com/UNIBUC-PROD-ENGINEERING/monitoring/blob/main/alertmanager/alertmanager.yml)


## Step 3: Create situations so the alerts fire
