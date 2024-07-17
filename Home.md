# Elastic Stack Project
The goal of this project was largely explorative. It started out with attempting to implement the elastic stack (elasticsearch, kibana, and logstash) to take in the various logs out our disposition, and to somehow draw correlations and statistics. Over the course of the project there was a shift in the focus as the data provided more insights into calls themselves as opposed to the API calls.

This lead to a increased shift towards creating a system that could parse calls and trace them to a tree which would allow for both developers, customer support and clients to further and better understand how exactly the system handles various sessions in a call.

## Table of Contents

- [Project Structure](./Project-Structure)
- [System Components](./System-Components)
  - [Elastic Stack](./Elastic-Stack)
  - [NodeJS Proxy Server](./NodeJS-Proxy-Server)
  - [Angular Frontend](./Angular-Frontend)
- [Implementation Details](./Implementation-Details)
  - [Logstash Pipelines](./Logstash-Pipelines)
  - [NodeJS Proxy Server](./NodeJS-Proxy-Server)
  - [Angular Components](./Angular-Components)
- [Screenshots and Code Snippets](./Screenshots-and-Code-Snippets)
  - [Logstash Configurations](./Logstash-Configurations)
  - [NodeJS Code](./NodeJS-Code)
  - [Angular Code](./Angular-Code)
  - [Kibana Dashboards](./Kibana-Dashboards)
- [Usage](./Usage)
  - [Kibana Guide](./Kibana-Guide)
  - [Web App Guide](./Web-App-Guide)
- [Project Recap and Future Steps](./Project-Recap-and-Future-Steps)
- [Appendices](./Appendices)
