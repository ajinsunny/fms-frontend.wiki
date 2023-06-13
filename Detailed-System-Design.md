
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
