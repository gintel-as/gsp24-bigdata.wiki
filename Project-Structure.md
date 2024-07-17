
System Architecture Diagram:

<img src="https://github.com/user-attachments/assets/e9824b33-149b-4dd1-89d6-ca7dbf5114ab" alt="Light Mode Image">



The project is divided into 3 parts, the ELK stack, the Web App and a Proxy Server.

### ELK

The [ELK Stack](./Elastic-Stack) consists of Logstash, Elasticsearch, and Kibana.

- **Logstash**: Processes and transforms log data from various sources before sending it to Elasticsearch.
- **Elasticsearch**: Stores and indexes log data for fast search and retrieval.
- **Kibana**: A UI to visualize and analyze log data stored in Elasticsearch through dashboards and graphs.


 ### Web App
 The [Web App](./angular-frontend) is an Angular web application that is connected to the Elasticsearch engine through a NodeJS server.
 It has 3 pages:
- **Kibana**: A page showcasing how to embed Kibana within a web application.
 - **Logs**: This page allows users to search for a session ID and view, as well as filter, all log entries across different log types that include the specified session ID.
 - **Call List**: This page generates a list of calls and their corresponding session tree.

### Proxy Server

A [NodeJS Proxy Server](./NodeJS-Proxy-Server) that acts as an intermediary to facilitate communication between the web application and the ELK Stack. This server handles API requests from the Angular web app, processes these requests, and queries Elasticsearch for the necessary log data. By using a proxy server, we can manage and secure interactions with the ELK Stack more effectively, ensuring that data retrieval is efficient and that the system remains scalable and maintainable.