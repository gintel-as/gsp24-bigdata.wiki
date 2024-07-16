# Elastic Stack Project
The goal of this project was largely explorative. It started out with attempting to implement the elastic stack (elasticsearch, kibana, and logstash) to take in the various logs out our disposition, and to somehow draw correlations and statistics. Over the course of the project there was a shift in the focus as the data provided more insights into calls themselves as opposed to the API calls.

This lead to a increased shift towards creating a system that could parse calls and trace them to a tree which would allow for both developers, customer support and clients to further and better understand how exactly the system handles various sessions in a call.

## Table of Contents

- [Introduction](./Introduction)
- [System Components](./System-Components)
  - [Elastic Stack](./System-Components/Elastic-Stack)
  - [NodeJS Proxy Server](./System-Components/NodeJS-Proxy-Server)
  - [Angular Frontend](./System-Components/Angular-Frontend)
- [Implementation Details](./Implementation-Details)
  - [Logstash Pipelines](./Implementation-Details/Logstash-Pipelines)
  - [NodeJS Proxy Server](./Implementation-Details/NodeJS-Proxy-Server)
  - [Angular Components](./Implementation-Details/Angular-Components)
- [Screenshots and Code Snippets](./Screenshots-and-Code-Snippets)
  - [Logstash Configurations](./Screenshots-and-Code-Snippets/Logstash-Configurations)
  - [NodeJS Code](./Screenshots-and-Code-Snippets/NodeJS-Code)
  - [Angular Code](./Screenshots-and-Code-Snippets/Angular-Code)
  - [Kibana Dashboards](./Screenshots-and-Code-Snippets/Kibana-Dashboards)
- [Usage](./Usage)
  - [Kibana Guide](./Usage/Kibana-Guide)
  - [Web App Guide](./Usage/Web-App-Guide)
- [Project Recap and Future Steps](./Project-Recap-and-Future-Steps)
- [Appendices](./Appendices)
