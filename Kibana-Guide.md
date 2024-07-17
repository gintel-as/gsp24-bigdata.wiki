
# Introduction
This guide provides a quick start to Kibana, a robust visualization and exploration tool designed for analyzing log data stored in Elasticsearch. This guide does **not** cover how to ingest data into Elasticseach.

## Accessing Kibana
1. **Open Kibana**: Visit your Kibana instance (default: [http://localhost:5601](http://localhost:5601])).
2. **Login**: Enter your credentials to log in to Kibana (default: `elastic/changeme`).

## Indexes
Indexes in Elasticsearch and Kibana are similar to tables in a relational database. They store and organize your data, allowing you to perform searches, aggregations, and visualizations efficiently. Each index is identified by a unique name and can contain multiple documents (similar to rows in a table), with each document being a JSON object. Each Logstash pipeline creates its own index when ingesting data.

You can view your indexes in the `Management/Data/Index-Management` tab:

![Index Created](https://github.com/user-attachments/assets/8caecc7e-e1f1-49fe-b653-70169d8e35b2)

## Data Views
Data Views allows Kibana to understand how to interpret your data, particularly in relation to time-based indexing and querying. Follow these steps to create and configure a data view:

1. **Navigate to Data Views** in the `Management/Kibana` tab.
2. **Create a New Data View**.
3. **Select a parsed timestamp as the Timestamp field**.
4. **Save the Data View to Kibana**.

## Analytics

Analytics in Kibana allows you to explore, search, and analyze your data in an interactive and intuitive way. Use the Discover feature to delve into your logs, applying various filters and queries to uncover insights.

1. **Navigate to Discover** under the `Analytics` tab.
2. **Search, filter, and analyze your logs** using the available tools and options.

## Dashboards

Dashboards in Kibana provide a powerful way to visualize and monitor your data in a single, consolidated view. You can create various visualizations and arrange them on a dashboard to gain comprehensive insights at a glance.

1. **Navigate to Dashboards** under the `Analytics` tab.
2. **Create a new dashboard** and start adding visualizations to it.

## Machine Learning

Kibana's machine learning capabilities provide advanced analytical tools for your data, including outlier detection, regression, and classification. Kibana also support integration with large language models (LLMs), enhancing your data analysis potential. Machine learning tools are part of the paid version of Kibana, but you can explore them with a 30-day free trial.