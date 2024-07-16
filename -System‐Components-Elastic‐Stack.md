# Elastic Stack

## Overview
The Elastic Stack, also known as ELK Stack, consists of Elasticsearch, Logstash, and Kibana. It is used for searching, analyzing, and visualizing log data in real time.

## Elasticsearch
Elasticsearch is a distributed, RESTful search and analytics engine.

### Key Configuration Snippets
```yaml
# Elasticsearch configuration example
cluster.name: "my-cluster"
node.name: "node-1"
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch
network.host: 0.0.0.0
