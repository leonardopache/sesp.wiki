## [Home](Home)
## [System Design](System-Design)

> [!NOTE] short description and summary 
> - [ ] [The path of Observability and Monitoring](#observability-and-monitoring)
> - [ ] Tools involved in Monitoring
> 	- [ ] [ELK stack](#elk-stack)
> 	- [ ] [LGTM stack](#lgtm-stack) 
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
Metrics:
- Exploring data collection and metric protocols: [DOC](https://learning.oreilly.com/library/view/observability-with-grafana/9781803248004/B18277_05.xhtml#_idParaDest-111)
	- StatsD and DogStatsD
	- OTLP

#### Reference
- Fundamentals of Data Observability: 9781098133283 
- Observability Engineering: 9781492076438

________
### <ins>Tools involved into</ins>  
________
#### ELK Stack [link](https://learning.oreilly.com/library/view/learning-elk-stack/9781785887154/ch01.html)
##### #elk-stack
##### Elasticsearch
##### Logstash
##### Kibana

---
#### LGTM Stack (Loki, Grafana, Tempo, Mimir)
##### #lgtm-stack
This is a segment from a series of posts about of observability. Where are introduced and showcase a common stack of tools for collecting and monitoring application metrics. The goal is understand, adopt, and observe the data provided by the application.
##### Loki
For the first letter of the stack LGTM we have Loki, it was heavily influenced by Prometheus and it design is to be a highly scalable multi-tenant logging solution. 
- Was build with developer and operator.
- No pre-parsing is needed because has a simple ingestion
- The metadata indexed is only about logs
- Sigle object store
###### Loki's architecture
Loki has a full microservices architecture that can be run as a single and simple scalable deployment to a full microservices deployment running all the components as distinct processes.
```mermaid
---
title: Loki architecture
---
flowchart TB
 subgraph backend
    BE(Backend Services)
 end
 subgraph ingestion
    D(Distributor) ---> I(Ingester)
 end
 subgraph query
    QF(Query Frontend) ---> Q(Querier)
 end
 subgraph storage
    OB[(Object Storage)]
 end
W(Writes) ---> D
R(Reads) ---> QF
backend ---> query
backend ---> ingestion
ingestion ---> storage
backend ---> storage
query ---> storage
```
**Writes:** responsible for the incoming log data.
**Distributor:** for data partitioning and fragmentation, validate streams, check labels, timestamps and log line size.
**Ingester:** writes to WALs (write-ahead logs) for resiliency and then write to the object storage.
**Reads:** responsible for the querying.
**Query frontend:** accelerate the query execution with distributing in multiple queriers.
**Querier:** parse the LogQL and query in the ingester for recently data and storage for older.
**Backend services:** ruler evaluates the query and perform actions like generate new metrics or alerts.
**Storage:** where the batched logs are stored.
###### Logs
Loki accepts logs from a wide possibility of agents disponible and even send the log data direct to Loki API.  This logs is stored as streams and has the format of `[Timestamp][Labels][Content]`.
- **Timestamp:** nano second precision
- **Label:**  it is the Loki index, key-value pairs used to identify and retrieve the data.
- **Content:** The log line content, it's not indexed and it's stored in compressed chunks.
The important part of the indexing data in Loki are the Labels, thru the labels the log data can be searched.
```
2024-02-13T12:09:42.278+01:00  INFO 4637 --- [fibo-server] [reactor-http-nio-2] com.sample.fiboserver.SampleController   : Calculate for FiboRequest[numbers=[0, 1, 8]]
```
###### LogQL
It's inspired in Prometheus Query Language (PromQL) developed by Grafana developer and provide an simple and effective language to filter the logs. The LogQL query is a type of distributing filtering against the logs events grouped in streams and are indexed with labels.
```
{filename="/var/log/client-app.log"} |= ``

# WIP not working with fibo-app
{filename="/var/log/client-app.log"} | json http_method="method" | http_method = `POST`
{filename="/var/log/client-app.log"} | regexp `"method": "(?P<http_method>.*)", "request"` | http_method = `POST`
```
###### Best practices
- Filter first, for speed in the processing complex parsing.
- Cardinality, it's important to design the labels very well.
Good labels example: *namespace, cluster, job, app, instance, filename*
Poor labels example: *userid, traceid, path, status code, date*
###### Docker setup Loki
For this demo I'm also using the Grafana Promtail that, by configuration, is scraping a folder with logs and push this data to Loki. From the Grafana page [documentation](https://grafana.com/docs/loki/latest/setup/install/docker/) create a yaml config file for Loki and Promtail
- loki.yml file used to mount with the docker service.
```yml
auth_enabled: false

server:
  http_listen_port: 3100

common:
  instance_addr: 127.0.0.1
  path_prefix: /tmp/loki
  storage:
    filesystem:
      chunks_directory: /tmp/loki/chunks
      rules_directory: /tmp/loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory

query_range:
  results_cache:
    cache:
      embedded_cache:
        enabled: true
        max_size_mb: 100

schema_config:
  configs:
    - from: 2020-10-24
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 24h

ruler:
  alertmanager_url: http://localhost:9093
analytics:
  reporting_enabled: false
```
- promtail.yml file used to mount with the docker service.
```yml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push #PUSH logs to here

scrape_configs:
- job_name: system
  static_configs:
  - targets:
      - localhost
    labels:
      job: varlogs
      __path__: /var/log/*log # GET logs from here
```

Docker compose to start Loki + Promtail and to see the logs also start Grafana
- Docker-compose.yml
```yaml
version: '3.7'
networks:
  grafana:

services:  
  promtail:
    image: grafana/promtail:latest
    container_name: promtail
    volumes:
	  - /tmp/spring-boot/logs:/var/log/     # Mount the local folder with logs file
      - ./promtail/promtail.yml:/etc/promtail/promtail.yml   # Add the configuration to the container
    networks:
      - grafana

  loki:
    image: grafana/loki:latest
    container_name: loki
    ports:
      - "3100:3100"
    volumes:
      - ./loki:/etc/loki/
    command: -config.file=/etc/loki/loki.yml   # Add the configuration to the container
    networks:
      - grafana

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    restart: unless-stopped
    networks:
      - grafana
```
With these three files we are ready to run `docker-compose up` and open Grafana in the browser:
- Open the address `http://localhost:3000/` authentication default is `admin/admin`
- Add a new data source at `Home -> Connections -> Data sources -> Loki`
	- url to connect is `http://[host]:3100` In the case of this example, I'm using docker the host is the service name, `http://loki:3100`
- In the explorer the query for the logs should be something like `{filename="/var/log/file-log.log"} |=`` ` in this example the label is the log file name.
###### WIP Improvements in Labels:
- ADD more label into the log.
###### WIP Promtail in detail:
- 
 
___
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
___
##### Tempo [doc](https://learning.oreilly.com/library/view/observability-with-grafana/9781803248004/B18277_05.xhtml)
##### Mimir
Mimir is an "extension" to Prometheus and has as strong point the possibility to scale because the architecture that is similar to Loki. It uses the same fundamental TSDB storage structures, but, unlike Prometheus, Mimir natively supports object stores for block files.
###### Mimir architecture
```mermaid
---
title: Read and Write pathways for Mimir.
---
flowchart TB
 subgraph backend
    BE(Backend Services)
 end
 subgraph ingestion
    D(Distributor) ---> I(Ingester)
 end
 subgraph query
    QF(Query Frontend) ---> Q(Querier)
 end
 subgraph storage
    OB[(Object Storage)]
 end
W(Writes) ---> D
R(Reads) ---> QF
backend ---> query
backend ---> ingestion
ingestion ---> storage
backend ---> storage
query ---> storage
```
This benefits of scalable can only be achieved because the object storage, what is scalable by adding new instances of the data-ingesting service. Mimir separates the incoming streams of data to a specific per-tenant TSDB, what allow in multiple team environment each team have saved only his important data, and each of these is assigned to an instance of the ingesting service. 
Like Prometheus, data is written to memory and the WAL (write-ahead logs) by the ingester, and when the block is complete, it is written to object storage. A compactor service will handle the process of merging the redundant blocks in object storage and removing duplicate samples.
Mimir also scales the read side by splitting the incoming query into shorter time ranges and then, query the multiple querier instances.

###### How Mimir fits in the Stack?
Use Prometheus to scrape metrics from your applications or use the Grafana Agent or other Prometheus remote write compatible software to send data directly and remote write these metrics to Mimir.
```mermaid
---
title: Mirmir workflow
---
flowchart LR
    A([Metrics from:\n Prometheus\n Grafana Agent\n etc..]) -->|Writes| B((Grafana\nMimir))
    B -->|Reads| C((Grafana View))
    B -->|Reads| D((Alerting))
```
###### Docker setup Prometheus + Mimir + Grafana
- Create a similar structure of: 
```sh
├── docker-compose.yml
├── grafana
│   └── provisioning
│       └── datasources
│           └── datasources.yml
├── mimir
│   └── demo.yml
└── prometheus
    └── prometheus.yml
```
- Docker-compose for Grafana, Mimir and Prometheus
```yml
version: '3.7'
networks:
  grafananet:

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
    networks:
      - grafananet

  mimir:
    image: grafana/mimir:latest
    container_name: mimir
    ports:
      - "9009:9009"
    volumes:
      - ./mimir:/etc/mimir/
    command: -config.file=/etc/mimir/demo.yml
    networks:
      - grafananet

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    restart: unless-stopped
    volumes:
      - ./grafana/provisioning/datasources:/etc/grafana/provisioning/datasources
    networks:
      - grafananet
```
- Mimir demo (only for testing) configuration
```yml
# Do not use this configuration in production.
# It is for demonstration purposes only.
multitenancy_enabled: false

blocks_storage:
  backend: filesystem
  bucket_store:
    sync_dir: /tmp/mimir/tsdb-sync
  filesystem:
    dir: /tmp/mimir/data/tsdb
  tsdb:
    dir: /tmp/mimir/tsdb

compactor:
  data_dir: /tmp/mimir/compactor
  sharding_ring:
    kvstore:
      store: memberlist

distributor:
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: memberlist

ingester:
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: memberlist
    replication_factor: 1

ruler_storage:
  backend: filesystem
  filesystem:
    dir: /tmp/mimir/rules

server:
  http_listen_port: 9009
  log_level: error

store_gateway:
  sharding_ring:
    replication_factor: 1
```
- Prometheus configuration
```yml
remote_write:
  - url: http://mimir:9009/api/v1/push
scrape_configs:
  - job_name: 'App Metrics'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['HOST-OF-APPLICATION:PORT']
        labels:
          application: 'My Spring Boot Application'
```
- Grafana default data source configuration
```yml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://mimir:9009/prometheus
    isDefault: true
```
With this configuration is possible to execute the query in the explorer *Metric browser* view
```sh
sum(up{instance="your-instance-label"})
# or 
rate(disk_free_bytes{instance="your-instance-label"}[$__rate_interval])
```


____
#### Not part of LGTM neither ELK but very important and suitable in both stack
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
- WIP - Storage Architecture: 
- 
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
