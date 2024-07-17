Our web application integrates several powerful tools for data visualization and management, featuring three main components:

![image](https://github.com/user-attachments/assets/64c29ade-9bde-4bab-aa51-b3cfbed3854d)


1. **Kibana Dashboard Integration**: Use Kibana's visualization capabilities to analyze your data with interactive charts and graphs.

2. **Log Viewer**: View logs from different sources all in one place, making it easy to monitor and troubleshoot.

3. **Calls List**: Each session is isolated into its own call, with a detailed session tree to help you track and diagnose issues.

All components are connected to the ELK stack through a JavaScript server, ensuring efficient data collection, processing, and display. 

## Kibana Dashboard

The Kibana Dashboard page provides a convenient way to view and interact with predefined Kibana dashboards. This feature enables you to leverage Kibana's data visualization tools to gain insights from your data without interacting with Kibana yourself.

- **Predefined Dashboards**: The page includes a dropdown menu that lists all available Kibana dashboards. You can select from these predefined dashboards to quickly access the visualizations you need.

- **Configurable Dropdown Menu**: The dropdown menu is highly configurable, allowing for easy customization. To modify the list of available dashboards, you can edit the `dropdownItems` array in the `dropdown.component.ts` file with a name and an URL.


![image](https://github.com/user-attachments/assets/60dd9a32-6bcf-4230-affb-c528c479a5bc)

By integrating Kibana dashboards into your application, you can seamlessly visualize and analyze your data without needing to leave the app. 

## Logs

The Log Viewer is a tool that enables you to look at logs from different sources simultaneously, sorted by timestamps. This view makes it easier to monitor, troubleshoot, and analyze your system's performance.

![image](https://github.com/user-attachments/assets/094f5f4d-53a3-4153-a4a8-b748dd8b7062)

- **Accessing the Log Viewer**: To use the Log Viewer, navigate to the logs page in the application. This dedicated page provides all the tools you need to work with your logs efficiently.
- **Query and Filter**: You can query a session ID and filter the results by log level and source. This allows you to narrow down the logs to those that are most relevant to your current investigation or monitoring needs.
- **Remove Fluff**: The Log Viewer includes a "Remove Fluff" feature, which eliminates predefined lines that are considered unnecessary. 
- **Include Correlation Logs**: By checking the "Include Correlation Logs" option, the system will search through the data and include all session IDs that correlate with the queried session ID. This provides a more comprehensive view of related logs, giving you better insights into the sequence and interrelation of events.
- ** Select CDR/EDR Fields**: "Allows you to configure what parts of the CDR/EDR log message that will be shown.
- **Add Search Term**: The "Add Search Term" feature allows you to search for specific keywords or phrases within the log messages. This makes it easier to find particular entries and understand the context of the logs.
- **Intuitive Display**: The Log Viewer showcases the data in an intuitive format, displaying the timestamp, log type, log level, session ID, and the log message.
- **Chronological Order**: All logs are sorted by timestamp, ensuring that you can follow the chronological sequence of events and understand the progression of activities within your system.

![image](https://github.com/user-attachments/assets/af2e5585-9bb0-4687-8467-4258795ce42e)


## Call List

The Call List page helps you manage and analyze communication sessions by organizing messages into individual calls and providing a clear visualization of each call's flow.

- **Session Separation**: The Call List automatically searches through the session IDs and separates all messages into individual calls. This ensures that each session is isolated for easier examination.

- **Using the Session Tree**: For each call, a session tree is generated to visualize the flow of the call. The session tree provides a clear and organized view of the sequence of events within the call. This makes it easy to track interactions and understand the call's progression.

The Call List page is designed to help you effectively monitor and analyze communication sessions, making it easier to diagnose issues and understand the context of each call.

