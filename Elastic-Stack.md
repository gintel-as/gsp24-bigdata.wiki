# Elastic Stack

## Overview
The Elastic Stack, also known as ELK Stack, consists of Elasticsearch, Logstash, and Kibana. It is used for searching, analyzing, and visualizing log data in real time.

## Elasticsearch
Elasticsearch is a distributed, RESTful search and analytics engine.

### Key Configuration Snippets
Below is an example of the configuration for setting up an Elasticsearch node.

```yaml
# Elasticsearch configuration example
cluster.name: "my-cluster"
node.name: "node-1"
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch
network.host: 0.0.0.0
discovery.seed_hosts: ["host1", "host2"]
cluster.initial_master_nodes: ["node-1", "node-2"]
```

- `cluster.name`: The name of your cluster.
- `node.name`: The name of the node.
- `path.data`: The path where your data is stored.
- `path.logs`: The path where your logs are stored.
- `network.host`: The network address to bind to.
- `discovery.seed_hosts`: The initial list of hosts to contact for cluster formation.
- `cluster.initial_master_nodes`: The initial set of master-eligible nodes.

## Logstash
Logstash is a data processing pipeline that ingests, transforms, and sends data to Elasticsearch.

### Example Pipeline Configurations
Below is an example configuration for a Logstash pipeline that reads logs, processes them, and sends them to Elasticsearch.

```plaintext
input {
  file {
    path => "/path/to/logs/*.log"
    start_position => "beginning"
  }
}

filter {
  grok {
    match => { "message" => "%{COMMONAPACHELOG}" }
  }
  date {
    match => [ "timestamp" , "dd/MMM/yyyy:HH:mm:ss Z" ]
    remove_field => [ "timestamp" ]
  }
}

output {
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "logstash-%{+YYYY.MM.dd}"
  }
  stdout { codec => rubydebug }
}
```

- `input`: Defines the input source, in this case, log files.
- `filter`: Defines the processing stages. Here, `grok` is used to parse logs, and `date` is used to set the event timestamp.
- `output`: Defines where the processed data is sent. Here, it is sent to Elasticsearch and also printed to the stdout.

## Kibana
Kibana is a data visualization and exploration tool used for log and time-series analytics.

### Integration Description
Kibana is integrated with Elasticsearch to provide a powerful interface for visualizing data and logs. It uses Elasticsearch as the backend to fetch data for visualizations and dashboards.

### Sample Dashboard
Below is a sample dashboard from Kibana showing various visualizations based on the log data.

![Kibana Dashboard](url_to_kibana_dashboard_image)

## How to Use This Setup
1. **Start Elasticsearch**: Ensure Elasticsearch is running and properly configured.
2. **Configure Logstash**: Use the provided pipeline configuration to set up Logstash.
3. **Launch Kibana**: Start Kibana and configure it to connect to your Elasticsearch instance.
4. **Create Visualizations**: Use Kibana to create visualizations and dashboards based on your log data.

## Troubleshooting
### Common Issues
- **Elasticsearch Not Starting**: Check the logs in `/var/log/elasticsearch` for errors.
- **Logstash Not Processing Logs**: Ensure the input path is correct and the log files have the appropriate permissions.
- **Kibana Not Connecting**: Verify the Kibana configuration file (`kibana.yml`) has the correct Elasticsearch URL.

### Useful Commands
- **Check Elasticsearch Cluster Health**:
  ```sh
  curl -X GET "localhost:9200/_cluster/health?pretty"
  ```

- **View Logstash Configuration**:
  ```sh
  cat /etc/logstash/conf.d/logstash.conf
  ```

- **Restart Kibana**:
  ```sh
  sudo service kibana restart
  ```

For more detailed documentation, visit the official [Elastic Stack Documentation](https://www.elastic.co/guide/index.html).
