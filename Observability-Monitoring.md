> [!NOTE] short description and summary 
> - [ ] [The path of Observability and Monitoring](#observability-and-monitoring)
> - [ ] [Tools involved in Monitoring](#tools-involved)
> - [ ] [Sample app monitoring Spring boot + Grafana](#sample-monitoring-01)

### <ins>The path of Observability and Monitoring</ins>  
________
##### #observability-and-monitoring

#### _Knowledge sharing_  
[Definition] 

#### Data Observability
- https://learning.oreilly.com/library/view/observability-engineering/9781492076438/ch01.html#debugging_with_metrics_versus_observabi

##### Components of Observability
##### Roles and responsibilities

#### Monitoring
- Alerting: *Inform a human or a secondary system that something is going not well to take an action.*
- Debugging: *Going deeper into the problem investigating the root cause, side effects and how to solve it.*
- Trending: *Helps to see the behaviour of the application over the time, with these metrics better design decisions can be done.*
- Plumbing: [not good]When all you have is a hammer, everything starts to look like a nail. At the end of the day, all monitoring systems are data processing pipelines. Sometimes it is more convenient to appropriate part of your monitoring system for another purpose, rather than building a bespoke solution. This is not strictly monitoring, but it is common in practice so we like to include it.

Categories of Monitoring:
Profiling
Tracing
Logging
Metrics

#### Reference
- Fundamentals of Data Observability: 9781098133283 
- Observability Engineering: 9781492076438

________
### <ins>Tools involved into</ins>  
________
##### #tools-involved

#### _Knowledge sharing_  
[Definition] 

#### ELK Stack [link](https://learning.oreilly.com/library/view/learning-elk-stack/9781785887154/ch01.html)
##### Elasticsearch
##### Logstash
##### Kibana

---
#### LGTM Stack (Loki, Grafana, Tempo, Mimir)
This is a segment from a series of posts about of observability. Where are introduced and showcase a common stack of tools for collecting and monitoring application metrics. The goal is understand, adopt, and observe the data provided by the application.
##### Loki [doc](https://learning.oreilly.com/library/view/observability-with-grafana/9781803248004/B18277_04.xhtml)

##### Grafana
There are many possibilities of applications to data visualization and Grafana has exhibiting rapid growth in scope and features also has an enthusiastic community contributing to its growth. The key points of Grafana are:
- A fast backend written in Go.
- Open Grafana community with the improvement of the project.
- Provide a fine-grained control over graph elements no present in many of the dashboard tools.
- Not tied with a particular database technology to visualise data sources.
- Free 
###### Other solutions of data visualization:
- Kibana ([https://www.elastic.co/](https://www.elastic.co/))
- Splunk ([www.splunk.com](http://www.splunk.com/))
- Datadog ([https://www.datadoghq.com/](https://www.datadoghq.com/))
###### Run locally Grafana:
The easy way is run into a docker container:
```bash
docker run -d --name=grafana -p 3000:3000 grafana/grafana
```
- Browser [http://localhost or host.docker.internal]:3000 with default user credential admin/admin

##### Tempo [doc](https://learning.oreilly.com/library/view/observability-with-grafana/9781803248004/B18277_05.xhtml)
##### Mimir [doc](https://learning.oreilly.com/library/view/observability-with-grafana/9781803248004/B18277_06.xhtml)

#### Not part of LGTM nether ELK but very important and suitable in both stack
##### Prometheus
Prometheus is an open-source, metrics-based monitoring system that focuses on addressing issues within the metrics space only. It is primarily written in Go, this data model is identified by time series and unordered set of key-value pairs called labels. 
The PromQL query language facilitates aggregation across these labels, allowing the definition of alerts and it's also the language used for graphing the data.
###### Prometheus Architecture
```mermaid
---
title: Prometheus architecture
---
flowchart LR
 subgraph Application
    Cl(Client library)
 end
 subgraph Prometheus
    SD(Service discovery) ---> Sc(Scraping)
    Sc ---> St(Storage)
    Ra(Rules and Alerts) ---> St
    St ---> Ra
    Sc(Scraping)---> Cl
 end
Ds(Dashboards) --->St
Exp(Exporter) ---> Tpa(Third-party Application)
Ra ---> Al(Alertmanager)
Sc(Scraping) --> Exp
```

Prometheus discovers targets for scraping through service discovery. The scraped data is stored, and it can be utilized in dashboards using PromQL, or alerts can be configured using the same PromQL query language. Alerts can be defined by both metric definition and desired instrumentation within the code under your control. 
The Prometheus project offers official client libraries in Go, Python, Java/JVM, Ruby, and Rust.
###### Client Libraries
Instrumentation that produces metrics must be added int the application to be monitored, and this is where client libraries play a crucial role. These libraries take care of the expertise to create and maintain internal details such as thread safety, bookkeeping, and producing responses in the expected format of HTTP requests. 
There are a variety of third-party client libraries for languages such as Go, Java or Scala, Python, Ruby and Rust.
###### Exporters
When the Client library isn't an option an Exporter is needed. Exporter is a software that need to be deployed besides the application of interest to get the metrics. The exporter transforms requested data from the application in a acceptable response to Prometheus.
###### Service Discovery
Prometheus has integrations with some service discovery mechanisms, like K8s and EC2. The service discovery is to know where they are and  allows you to configure how metadata from the service discovery is mapped to the monitored targets and their labels using relabeling. *(Relabeling is a tool to classify and filter Prometheus targets and metrics by rewriting their label set.)*
###### Scraping
Prometheus grabs those metrics by throwing out a HTTP request called a _scrape_. It checks out the response, parse it up, and stores it locally to be query later.
###### PULL vs PUSH
Prometheus is a pull-based system. It decides when and what to scrape, based on its configuration. 
Push-based systems, where the target decides if it is going to be monitored and how often. 
Pull is in its DNA, and trying to make it acting as push could be not the best idea.
###### Storage
Prometheus stores data locally in a custom database. This storage system can handle millions of monitoring data per second, making it reliable to monitor thousands of machines with a single Prometheus server.
###### Run locally Prometheus:
The easy way is run into a docker container:
```bash
 docker run \
    -p 9090:9090 \
    -v ./[path-of-config]/prometheus.yml:/etc/prometheus/prometheus.yml \
    prom/prometheus
```
- Check it out in your browser at [http://localhost or host.docker.internal]:9090
A basic config for `prometheus.yml` might look something like:
```yaml
scrape_configs:  
  - job_name: 'App Metrics'
    metrics_path: '/actuator/prometheus'  # Path where the scraper can find the metrics 
    scrape_interval: 3s  
    static_configs:  
      - targets: ['app-hostname:port']    # Server to be scraped
        labels:  
          application: 'My Spring Boot Application'
```

##### Promtail
##### Thanos
##### Splunk
##### Telegraph



#### Reference

- Observability with Grafana: 9781803248004
- Getting Started with Grafana: Real-Time Dashboards for IT and Business Operations: 9781484283097
- Learning ELK Stack: 9781785887154
- Prometheus: Up & Running, 2nd Edition: 9781098131135


________
### <ins>Sample app monitoring Spring boot + Grafana</ins>  
________
##### #sample-monitoring-01

#### _Knowledge sharing_  
[Definition] 

#### App implementation
#### Grafana setup

*[Code-repo](https://github.com/leonardopache/)*

Examples to install / run / call:
- Install 
	`npm install`

_____
