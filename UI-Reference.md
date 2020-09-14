
## Table of contents
<!--ts-->
- [Structure](#Structure)
- [Navigation bar](#Navigation-bar)
- [HOME](#HOME)
- [MANAGEMENT](#MANAGEMENT)
- [SERVICE](#SERVICE)
- [KIBANA](#KIBANA)
- [Alarm](#Alarm)
<!--te-->

# Structure

All components are routed at `src/App.tsx`.   
Simple components' structure...  
![components_structure](https://user-images.githubusercontent.com/59961690/93012472-b44fe800-f5db-11ea-9392-a93690af5d62.jpg)


# Navigation bar

Navigation bar is implemented so that each page can be entered.  
Used Component : `src/Navigation.tsx`  
![navigation_bar](https://user-images.githubusercontent.com/59961690/93011982-ff1b3100-f5d6-11ea-9c9a-6d9de956e8b5.png)


# HOME

User can see Kibana Dashboard at here.  
Used Component : `src/Home.tsx`  
![home_tab](https://user-images.githubusercontent.com/59961690/93011988-0cd0b680-f5d7-11ea-88fa-9c57581835f4.png)


# MANAGEMENT

`MANAGEMENT` tab's components consist of `Sensor`, `Node`, and `Sink` tab.  
Basically, components consist of sensor, node, and sink. User can manage each sensor, node, and sink at `MANAGEMENT` tab.  
These components are placed in `src/ManagementComponents` DIR.  
![navbar_management](https://user-images.githubusercontent.com/59961690/93011997-240fa400-f5d7-11ea-8dcb-60e6dab85ef8.png)


## 1. Sensor

Major Components : `src/ManagemetComponents/SensorManagement.tsx`, `src/ManagemetComponents/Register/RegisterSensor.tsx`, `src/ManagemetComponents/Table/SensorTable`

### SensorManagement.tsx

This component manage sensor tab.

### RegisterSensor.tsx

User can register sensor by using this component.  
When user click `register sensor` button, a modal will show up.  
User enter sensor's informations( sensor name, sensor's values' name ).  
For example...  
![register_sensor_ex](https://user-images.githubusercontent.com/59961690/93012001-34278380-f5d7-11ea-92f4-a5d607656438.png)


- sensor name
- sensor's values : Sensor can have more than two values, so user can register all values' name.
- valid check
  1.  Did user enter the sensor name?
  2.  Did user enter more than a value name?

### SensorTable.tsx

User can see sensors' informations.  
User can delete sensors by click wastebasket img.  
![sensor_table](https://user-images.githubusercontent.com/59961690/93012007-43a6cc80-f5d7-11ea-88b9-de5cf1bdbffe.png)


## 2. Node

Major Components : `src/ManagemetComponents/NodeManagement.tsx`, `src/ManagemetComponents/Register/RegisterNode.tsx`, `src/ManagemetComponents/Table/NodeTable.tsx`, `src/ManagemetComponents/Table/MapNodeTable.tsx`

### NodeManagement.tsx

This component manage node tab.

### RegisterNode.tsx

User can register node by using this component.  
When user click `register node` button, a modal will show up.  
User enter node's informations( node name, group, location, sensors, sink ).  
For example...  
![register_node_ex](https://user-images.githubusercontent.com/59961690/93012099-58379480-f5d8-11ea-9743-ebe1e424bc09.png)

- node name
- group : The group of nodes is then used to group when registering logics. (e.g.location info(Seoul, Busan, ...))
- location : User should type latitude and longitude.
- sensors : User should select sensors which want to make belong to this node.
- sink : User should select sink which want to connect.
- valid check
  1.  Did user enter the node name?
  2.  Did user enter the group?
  3.  Did user select more than a sensor?
  4.  Did user select the sink?

### NodeTable.tsx 
Major Components : `src/ManagementComponents/Pagination.tsx`  

There are two options user can see the table. If user click `All` option and default, user can see the node table per sink.  
User can see nodes' informations.  
User can delete nodes by click wastebasket img.  
<img width="719" alt="node_table_all" src="https://user-images.githubusercontent.com/59961690/93080443-aa57e300-f6c8-11ea-967f-7ca9ab8b9636.PNG">

### MapNodeTable.tsx
If user click `Map` option, user can see the node table at map.  
User can see the node's informations by click the marker.  
Node table show nodes inside of map field.    
<img width="722" alt="node_table_map" src="https://user-images.githubusercontent.com/59961690/93080479-b6dc3b80-f6c8-11ea-9dbf-0ff16a8dd33a.PNG">


User can check nodes' health by color immediatly. Each color represent state of nodes.  
![health_state](https://user-images.githubusercontent.com/59961690/93011968-d135ec80-f5d6-11ea-80c3-b655117cb720.gif)

## 3. Sink

Major Components : `src/Managementcomponents/SinkManagement.tsx`, `src/Managementcomponents/Register/RegisterSink.tsx`, `src/Managementcomponents/Table/SinkTable`

### SinkManagement.tsx

This component manage sink tab.

### RegisterSink.tsx

User can register sink by using this component.  
When user click `register sink` button, a modal will show up.  
User enter sink's informations( sink name, location, ip:port ).  
For example...  
![register_sink_ex](https://user-images.githubusercontent.com/59961690/93012118-7a311700-f5d8-11ea-998c-6447dedb87cf.png)

- sink name
- location
- ip:port : User should type sink's ip:port info.
- valid check
  1.  Did user enter the sink name?
  2.  Did user enter valid ip:port?

### SinkTable.tsx 

User can see sinks' informations.  
User can delete sinks by click wastebasket img.  
![sink_table](https://user-images.githubusercontent.com/59961690/93012124-84ebac00-f5d8-11ea-9077-632b57fd317b.png)

# KAFKA

## 1. Topic

User can register topic and see topic table.  
<img width="713" alt="topic_table" src="https://user-images.githubusercontent.com/59961690/93081674-94e3b880-f6ca-11ea-992c-ff92e225f2f8.PNG">


# SERVICE

![navbar_service](https://user-images.githubusercontent.com/59961690/93012510-0db81700-f5dc-11ea-942b-d7d8a31e1a59.png)


## 1. Logic Core

`SERVICE` tab's component is only `Logic core` yet.  
Components of this are placed in `src/LogicCoreComponents` DIR.  
![navbar_management](https://user-images.githubusercontent.com/59961690/93011997-240fa400-f5d7-11ea-8dcb-60e6dab85ef8.png)

Major Components : `src/LogicCoreComponents/LogicCoreManagement.tsx`, `src/LogicCoreComponents/RegisterLogic.tsx`, `src/LogicCoreComponents/LogicTable.tsx`

#### LogicCoreManagement.tsx

This component manage Logic Core.

### RegisterLogic.tsx

User can register logic by using this component.  
When user click `register logic` button, a page will show up.  
User enter logic's element( logic name, sensor, groups, time scope, value scopes, actions ).  
Each element is considered as card at this page.  
For example...  
![register_logic_ex](https://user-images.githubusercontent.com/59961690/93012142-acdb0f80-f5d8-11ea-8cb3-e4730015df04.gif)

- logic name
- sensor : A logic should be registered with a sensor.
- group : These groups are that user enters at registering nodes.
- time scope : User sets time scope when this logic does action.
- value scope : User sets value scope when this logic does action.
- action : User sets action which user wants this logic to do.
- valid check
  1. Did user enter the logic name?
  2. Did user select sensor?
  3. Did user set more than a action.

Used Components : `InputActionCard.tsx`, `InputGroupCard.tsx`, `InputSensorCard.tsx`, `InputTimeCard.tsx`, `InputValueCard.tsx` in `/src/LogicCoreComponents/InputCards` DIR

- Value card and action card can be multiple.
- Value card and time card can have multiple scopes.

### LogicTable.tsx

User can see logic core here.  
User can delete logics by click wastebasket img.  
![logicCore_table](https://user-images.githubusercontent.com/59961690/93012149-c2e8d000-f5d8-11ea-989f-c74c22ea7613.png)


User can see logic's structure by click `show logic` button.  
![show_logic](https://user-images.githubusercontent.com/59961690/93012150-cb410b00-f5d8-11ea-9876-dbd3655c8964.png)


Used Components : `ShowActionCard.tsx`, `ShowGroupCard.tsx`, `ShowSensorCard.tsx`, `ShowTimeCard.tsx`, `ShowValueCard.tsx` in `/src/LogicComponents/ShowCards` DIR

# KIBANA

User can make and control visulization.
![navbar_kibana](https://user-images.githubusercontent.com/59961690/93012157-d5630980-f5d8-11ea-8f9e-e94d1636ac8b.png)


## 1. Visualize

User can make and control visulization.  
![visualize_tab](https://user-images.githubusercontent.com/59961690/93012162-e14ecb80-f5d8-11ea-8b0f-a66db842dfcf.png)


Used Component : `src/KibanaVisulize.tsx`

## 2. Dashboard

User can make dashboard.  
![dashboard_tab](https://user-images.githubusercontent.com/59961690/93012558-6a1b3680-f5dc-11ea-9489-6ffbc6577acf.png)


Used Component : `src/KibanaDashboard.tsx`

# Alarm

Alerting alarm should be service all time, so this function is implemented by 'web socket'.  
This service can be registered by registering logic.

Used Component : `src/components/AlertAlarm.tsx`
