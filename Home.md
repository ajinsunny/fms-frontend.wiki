**Software Design Documentation**
=================================

### **Fleet Management System**

**Date Added: 04-18-2023**
**Date Modified: 06-07-2023**

**Written By: Ajin Sunny**

**Introduction**
----------------

This design documentation provides an overview of the user interface, user experience, and visual design of the Fleet Management System (FMS) application. It serves as a reference for developers and designers working on the project.

**System Overview**
-------------------

The Fleet Management System (FMS) is an advanced web-based solution designed to help businesses effectively manage, monitor, and maintain their electric vehicle (EV) fleets. The FMS aims to optimize fleet operations, reduce costs, and improve overall efficiency. Key features of the system include:

### EV Usage

The EV Usage and Status module offers users comprehensive historical data on battery usage for each electric vehicle in the fleet, covering the last 5 hours, daily, weekly, and monthly timeframes. This module also provides valuable insights into charging errors, estimated range, and time until the vehicle runs out of charge. By focusing on the essential aspects of battery management and performance, the module enables users to monitor and manage their electric vehicles effectively, helping to optimize fleet usage and maintain high operational efficiency.

### EV System Health

The EV System Health module provides users with real-time information on the health and performance of all critical vehicle components, including the engine, transmission, brakes, and suspension. Users can receive automatic alerts for malfunctioning parts and access historical data to identify trends in component usage and performance. Customizable alerts and adjustments for specific vehicles enable close monitoring of at-risk vehicles. To support informed decision-making, users can access technical documentation that helps them understand the data presented in the module and make appropriate choices for vehicle maintenance and repair.

### Maintenance Behavior

The Maintenance and Behavior module allows users to view data on driving behavior, including average speed, acceleration and braking patterns, and total distance driven. A driving score, generated using industry-standard systems, is provided for each robotaxi. The module offers alerts for required maintenance based on vehicle usage and mileage, along with notifications for scheduled tasks like battery pack changes and tire rotations. Users can access diagnostic information, including error codes or alerts from the vehicle's onboard diagnostic system (OBD-II), and view multiple data points to identify trends and make data-driven decisions. Additionally, the module provides recommendations for addressing specific vehicle issues or required fixes.

### Route Optimization

The Route Optimization module streamlines fleet management by offering dynamic route calculations, real-time updates, and fleet-based API calls. This module allows users to visualize fleet locations and routes, fetch taxis and fleets based on specific criteria, and send optimized route commands to vehicles. Additional features, such as route history, performance analytics, and integration with other modules, provide a comprehensive solution for effective fleet management, reduced travel time, and improved energy efficiency.

### Fleet Feed

The Fleet Feed module enables users to access both recorded and live footage from vehicles within the fleet. Users can retrieve footage based on criteria such as time, date, vehicle ID, and location. The module allows users to download footage for future analysis and offers different resolution options to accommodate varying internet speeds. It supports various video formats and codecs, ensuring compatibility with different systems. Additionally, the module features a notification system that alerts users about any issues when retrieving or downloading a feed from a remote vehicle, providing helpful information for decision-making.

### Operations Comms

The Operations Comms module is a specialized chat application designed for operations personnel to facilitate seamless communication and collaboration. This module enables users to share vital fleet information, including documents and images, and allows them to flag specific items for action. By providing a dedicated platform for discussions and task management, the Operations Comms module enhances overall fleet management efficiency and promotes effective teamwork among operations personnel.

**Design Considerations**
-------------------------

The Fleet Management System Dashboard has been meticulously crafted, taking into account the unique needs and preferences of operations personnel. With a focus on simplicity, the Dashboard's user interface is clean and intuitive, allowing users to access and understand essential information about their online fleets quickly. Access control is another key design consideration, ensuring that different levels of user permissions are implemented to protect sensitive data and maintain privacy. The Dashboard provides in-depth analysis and reporting features that enable operations personnel to make informed decisions based on real-time data and historical trends. By prioritizing user-centric design, the Fleet Management System Dashboard caters specifically to the requirements of its target audience, streamlining fleet management processes and promoting overall efficiency.

The Dashboard was carefully designed to consider users' perspectives on essential and vital information to learn about online fleets.

![](https://github.com/ajinsunny/fms-frontend/blob/component/ev-usage/docimages/dashboarddocpic.png)

After conducting a thorough survey among software professionals, six key areas of interest were identified to be integrated into the Fleet Management System Dashboard. These areas were carefully selected based on their relevance, importance, and the value they bring to the users in managing and monitoring their fleets. The chosen areas encompass a comprehensive range of functionalities that cater to various aspects of fleet management, from vehicle health monitoring to route optimization and communication.

-   EV Usage
-   EV System Health
-   Maintenance Behavior
-   Route Optimization
-   Fleet Feed
-   Operations Comms

Each of these areas serves essential information for a vehicle or a fleet of vehicles that are selected by the user.

One of the key features included in the Dashboard is to adjust the type of information available to the user based on the type of user logged into the Dashboard.

An authenticated operations personnel would have a custom Dashboard catering only to information they must access. However, an admin of the Fleet Management System could have higher access to the information available.

**Detailed System Design**
--------------------------

The Detailed System Design for the Fleet Management System (FMS) serves as a comprehensive blueprint for developers, designers, and stakeholders, outlining the application's architecture, components, and interactions. This document aims to provide a clear understanding of the technical specifications, data structures, algorithms, and interfaces required for the successful implementation and maintenance of the FMS application, ensuring a seamless and efficient development process.

### **EV Usage**

![](https://github.com/ajinsunny/fms-frontend/blob/component/ev-usage/docimages/evusagedoc.png)

The EV Usage component is a visualization component for displaying electric vehicle (EV) usage statistics. It presents information such as the estimated range, time until recharge, ping time, and charge error messages for a selected vehicle. The component renders two charts using the D3.js library, one showing usage data from the past 5 hours and another displaying daily, weekly, or monthly usage data based on user selection. Users can select a specific vehicle from a dropdown menu, and the component also features vehicle and network status indicators.

The EV Usage component can be broken down into several key sections that contribute to its functionality and display of electric vehicle (EV) usage statistics:

**Vehicle Selection Dropdown:**

![](https://github.com/ajinsunny/fms-frontend/blob/component/ev-usage/docimages/vehicledropdown.png)

This is a user interface element that allows users to choose a specific vehicle from a list of available vehicles. When a vehicle is selected, the data displayed in the charts and other visualizations will update accordingly to reflect the selected vehicle's usage statistics.

**Vehicle Status Indicator:**

![](https://github.com/ajinsunny/fms-frontend/blob/component/ev-usage/docimages/statusindicator.png)

This is a visual element that shows the current status of the selected vehicle. It may use icons, colors, or text to indicate whether the vehicle is online, offline, charging, or in use. This helps users quickly assess the vehicle's condition at a glance.

**Estimated Range, Time Until Recharge and Network Status:**

![](https://github.com/ajinsunny/fms-frontend/blob/component/ev-usage/docimages/eta.png)

These are numerical values displayed to inform users about the selected vehicle's current estimated range (how far it can travel on its current charge) and the time remaining until the vehicle needs to be recharged. This information helps users plan for charging and efficiently manage the vehicle's usage.

This visual element also shows the status of the communication network for the selected vehicle. It can indicate if the vehicle is connected to the network, experiencing a weak connection, or if there is a connection error. This helps users understand the reliability of the data they are viewing and if there may be issues with the vehicle's connectivity.

Ping time is a measure of the time it takes for a signal to be sent from the user's device to the vehicle and back. A lower ping time indicates a faster and more reliable connection, while a higher ping time could suggest network issues or other delays in communication.

If any issues or errors are related to charging the selected vehicle, this section will display relevant error messages. This helps users diagnose and resolve problems related to the vehicle's charging system.

**Usage Charts (Past 5 Hours and Daily/Weekly/Monthly):**

The component includes two charts created using the D3.js library. The first chart shows usage data for the past 5 hours, providing a detailed view of the vehicle's recent activity.

![](https://github.com/ajinsunny/fms-frontend/blob/component/ev-usage/docimages/usage.png)

The first chart in the EV Usage component, which displays usage data for the past 5 hours, can be enhanced with visual cues to better represent the charging and discharging states of the vehicle. Here's a description of the modified chart:

1.  Charging State (Green Color): When the chart detects two consecutive data points with a positive slope (i.e., the battery charge increases), it can indicate the charging state by connecting them with a green-colored line. This visual cue helps users easily identify periods when the vehicle was charging and observe the rate at which the battery charge increased during those periods.
2.  Discharging State (Blue Color): Similarly, when the chart detects two consecutive data points with a negative slope (i.e., the battery charge is decreasing), it can represent the discharging state by connecting these points with a blue-colored line. This visual cue allows users to quickly identify periods when the vehicle was in use or losing charge for any other reason and observe the rate of battery depletion during those times.

![](https://github.com/ajinsunny/fms-frontend/blob/component/ev-usage/docimages/usagetrend.png)

The second chart displays daily, weekly, or monthly usage data based on the user's selection. These charts help users visualize and analyze the vehicle's usage patterns, identify trends, and make informed decisions about vehicle management.

### **EV System Health**

![](https://github.com/ajinsunny/fms-frontend/blob/component/ev-usage/docimages/evsystemhealth.png)

### **Maintenance Behavior**

![](https://github.com/ajinsunny/fms-frontend/blob/component/ev-usage/docimages/maintainencebehavior.png)

### **Route Optimization**

https://github.com/ajinsunny/fms-frontend/blob/component/ev-usage/docimages/routeoptimization.png

### **Fleet Feed**

![](https://github.com/ajinsunny/fms-frontend/blob/component/ev-usage/docimages/fleetfeed.png)

### **Operations Comms**

![](https://github.com/ajinsunny/fms-frontend/blob/component/ev-usage/docimages/opcomms.png)
