# Prerequisites
1. The monitoring and alerting layer are defined in the [infrastructure folder](https://github.com/UNIBUC-PROD-ENGINEERING/service/tree/main/infrastructure) 
    * We need to run through the same prerequisites as for Lab 8 (Monitoring): [https://github.com/UNIBUC-PROD-ENGINEERING/service/wiki/Lab-8#prerequisites](https://github.com/UNIBUC-PROD-ENGINEERING/service/wiki/Lab-8#prerequisites)
2. You need to choose one method of exposing metrics to Prometheus, as indicated in [this example](https://github.com/UNIBUC-PROD-ENGINEERING/service/pull/151/files) or [this example](https://github.com/UNIBUC-PROD-ENGINEERING/service/commit/377d2435b9c7dc62125d565807449c4178da2024)
    * A MeterRegistry approach provides you with the most control, especially for custom quality metrics
    * The approach used in previous lab can be used in this lab as well, as long as the exposed metrics fit the assignment criteria.


# Assignment
Pick and define one metric for each of the following categories:
* **availability** - indicating that your application (or a component) is down or not responding
* **performance** - indicating that your application (or a component) is slow
* **quality** - indicating that your application (or a component) is not providing the expected quality (e.g. elevated error rate, data corruption, slow response time, etc.)

Define alerting thresholds for the metrics so alerts fire when the metrics are outside the expected values range.

You will:
- Create a Grafana monitoring dashboard plotting the metrics selected in the section above
- Define Prometheus Alerts so you get notified when the metrics go outside expected values range
- Configure Alertmanager such that the Prometheus Alerts materialize into an actual email alert

## Step 1: Grafana dashboards
1. Access Grafana (hint: the Grafana service runs on port 3000)
2. Create a new Dashboard
    * `Dashboards` -> `New` -> `New dashboard` -> `Add visualization` 
4. Select Prometheus as datasource for the panel, and select the metric you want to plot (e.g. `hello_greeting_count_total`). Save the dashboard.
    * You can also use the Metric Browser to search or select metrics.


* Extra resources: [Grafana tutorial link](https://grafana.com/tutorials/grafana-fundamentals/?pg=tutorials&plcmt=results#build-a-dashboard)

## Step 2: Prometheus Alerts
Alerts are defined in Prometheus using "yaml" files.

1. Access the Prometheus alerts (hint: the Prometheus service runs on port 9090, go to `Alerts` tab)
2. Correlate the example alerts with [the Prometheus yaml files](https://github.com/UNIBUC-PROD-ENGINEERING/service/tree/lab8-monitoring-example/infrastructure/prometheus)
3. Add new alerts in any of the yaml files and restart the monitoring layer using `stop_with_monitoring.sh`/`start_with_monitoring.sh` scripts
4. Configure the AlertManager yaml file so you get emails for when alerts are triggered, using [infrastructure/alertmanager/alertmanager.yml](https://github.com/UNIBUC-PROD-ENGINEERING/service/blob/lab8-monitoring-example/infrastructure/alertmanager/alertmanager.yml)
    * Hint: for configuring a GMail App Password, see this: https://support.google.com/mail/answer/185833?hl=en
    * Hint: the email can be tested using non-Gmail account, like [DebugMail](https://debugmail.io) or [Mailtrap (free account)](https://mailtrap.io/) or any other testing SMTP provider you like 
    * Hint: you can also add your own SMTP server to the `docker-compose.yml` file and use that server for sending emails

## Step 3: Create scenarios where the alerts fire
The objective of this task is to have at least one Prometheus Alert fire, which will trigger the AlertManager instance and which in turn will send an email.

There are multiple ways to trigger a Prometheus Alert, here are some suggestions:
- Artificially increase load (by using load testing tools such as JMeter)
- Artificially generate errors (by creating an endpoint that fails, by triggering a bug in the code)
- Change the Alert Rules such that there are more sensitive and easier to trigger (e.g. instead of CPU Usage exceeds 80%, change it to 10%).

Any method that triggers a Prometheus Alert and results in a sent email will be accepted for this task.
