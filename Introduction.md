# Project Structure

<!-- Link to the custom CSS file -->
<link rel="stylesheet" type="text/css" href="https://github.com/gintel-as/gsp24-bigdata/blob/darkmode/styles.css">

# Project Structure
System Architecture Diagram:

<img id="light-mode-image" src="https://github.com/user-attachments/assets/e9824b33-149b-4dd1-89d6-ca7dbf5114ab" alt="Light Mode Image" class="light-mode-image" style="display: none;">
<img id="dark-mode-image" src="https://github.com/user-attachments/assets/a3ad8557-7292-48b8-98e1-c082cb6cefd5" alt="Dark Mode Image" class="dark-mode-image" style="display: none;">


The project is divided into 2 parts, the ELK stack and the Web App.

### ELK

The ELK stack consists of Logstash, Elasticsearch, and Kibana.

- **Logstash**: Processes and transforms log data from various sources before sending it to Elasticsearch.
- **Elasticsearch**: Stores and indexes log data for fast search and retrieval.
- **Kibana**: A UI to visualize and analyze log data stored in Elasticsearch through dashboards and graphs.


 ### Web App
 The web app is an Angular web application that is connected to the Elasticsearch engine through a NodeJS server.
 It has 3 pages:
 - **Kibana**: A page to demonstrate a way of accessing Kibana via a the web app. Not really in use. Would recommend just visiting Kibana directly.
 - **Logs**: This page allows users to search for a session ID and view, as well as filter, all log entries across different log types that include the specified session ID.
 - **Call List**: This page generates a list of calls and their corresponding session tree.