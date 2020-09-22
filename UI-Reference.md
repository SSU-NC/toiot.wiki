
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

![navigation_bar](https://user-images.githubusercontent.com/59961690/93307876-7b627e00-f83c-11ea-9e66-2f4bf31c2b6b.png)  

Used Component : `src/Navigation.tsx`  

# HOME

User can see Kibana Dashboard at here.  

![home_tab](https://user-images.githubusercontent.com/59961690/93307915-887f6d00-f83c-11ea-8e79-be40aa7a4687.png)  

Used Component : `src/Home.tsx`  

# MANAGEMENT

`MANAGEMENT` tab's components consist of `Sensor`, `Node`, and `Sink` tab.  
Basically, components consist of sensor, node, and sink. User can manage each sensor, node, and sink at `MANAGEMENT` tab.  
These components are placed in `src/ManagementComponents` DIR.  

![navbar_management](https://user-images.githubusercontent.com/59961690/93307944-946b2f00-f83c-11ea-9155-c4f7cca4405e.png)

## 1. Sensor

Major Components : `src/ManagemetComponents/SensorManagement.tsx`, `src/ManagemetComponents/Register/RegisterSensor.tsx`, `src/ManagemetComponents/Table/SensorTable`

### 1.1. `SensorManagement.tsx`

This component manage sensor tab.  
Used components : `src/ManagemetComponents/Register/RegisterSensor.tsx`, `src/ManagemetComponents/Table/SensorTable`

### 1.2. `RegisterSensor.tsx`

User can register sensor by using this component.  
When user click `register sensor` button, a modal will show up.  
User enter sensor's informations( sensor name, sensor's values' name ).  

For example...  

![register_sensor_ex](https://user-images.githubusercontent.com/59961690/93308375-22471a00-f83d-11ea-9931-951adafbcb80.png)

- sensor name
- sensor's values : Sensor can have more than two values, so user can register all values' name.
- valid check
  1.  Did user enter the sensor name?
  2.  Did user enter more than a value name?

### 1.3. `SensorTable.tsx`

User can see sensors' informations.  
User can delete sensors by click wastebasket img.  

![sensor_table](https://user-images.githubusercontent.com/59961690/93308432-3ab73480-f83d-11ea-9565-0cfbc0f25d7b.png)  

Used Component : `src/ManagementComponents/Pagination.tsx`  

## 2. Node

Major Components : `src/ManagemetComponents/NodeManagement.tsx`, `src/ManagemetComponents/Register/RegisterNode.tsx`, `src/ManagemetComponents/Table/NodeTable.tsx`, `src/ManagemetComponents/NodeMap.tsx`, `src/ManagemetComponents/Table/MapNodeTable.tsx`

### 2.1. `NodeManagement.tsx`

This component manage node tab.  
Used components : `src/ManagemetComponents/Register/RegisterNode.tsx`, `src/ManagemetComponents/Table/NodeTable.tsx`, `src/ManagemetComponents/NodeMap.tsx`

### 2.2. `RegisterNode.tsx`

User can register node by using this component.  
When user click `register node` button, a modal will show up.  
User enter node's informations( node name, group, location, sensors, sink ).  

For example...  

![register_node_ex](https://user-images.githubusercontent.com/59961690/93308957-e8c2de80-f83d-11ea-8fb7-97688f9be285.png)

- node name
- location : User should type latitude and longitude.
- sensors : User should select sensors which want to make belong to this node.
- sink : User should select sink which want to connect.
- valid check
  1.  Did user enter the node name?
  2.  Did user select more than a sensor?
  3.  Did user select the sink?  

Used components : `src/ManagemetComponents/LatLngPicker.tsx`  

### 2.3. `NodeTable.tsx`

There are two options user can see the table. If user click `All` option and default, user can see the node table per sink.  
User can see nodes' informations.  
User can delete nodes by click wastebasket img.  

![node_table_all](https://user-images.githubusercontent.com/59961690/93309328-5969fb00-f83e-11ea-89eb-278031065653.png)


### 2.4. `NodeMap.tsx`, `MapNodeTable.tsx`
If user click `Map` option, user can see the node table at map.  
Node table show nodes inside of map field.  

![node_table_map](https://user-images.githubusercontent.com/59961690/93309289-4f47fc80-f83e-11ea-954f-1775390b1805.png)

User can see the node's informations by click the marker.  

![node_table_map_ex1](https://user-images.githubusercontent.com/59961690/93309463-86b6a900-f83e-11ea-8cfc-bfcca6511917.png)

If user move map to none marker place, table show anything.  
If user move map to marker place, table show marker in that map.  

![node_table_map_ex2](https://user-images.githubusercontent.com/59961690/93309730-d1d0bc00-f83e-11ea-97e1-67efb9ffad04.png)

User can check nodes' health by color immediatly. Each color represent state of nodes.  

![health_state](https://user-images.githubusercontent.com/59961690/93011968-d135ec80-f5d6-11ea-80c3-b655117cb720.gif)

## 3. Sink

Major Components : `src/Managementcomponents/SinkManagement.tsx`, `src/Managementcomponents/Register/RegisterSink.tsx`, `src/Managementcomponents/Table/SinkTable`

### 3.1. `SinkManagement.tsx`

This component manage sink tab.
Used components : `src/Managementcomponents/Register/RegisterSink.tsx`, `src/Managementcomponents/Table/SinkTable`

### 3.2. `RegisterSink.tsx`

User can register sink by using this component.  
When user click `register sink` button, a modal will show up.  
User enter sink's informations( sink name, location, ip:port ).  

For example...  

![register_sink_ex](https://user-images.githubusercontent.com/59961690/93310343-a0a4bb80-f83f-11ea-92e0-21eeb66402d1.png)

- sink name
- topic : User should select topic.
- ip:port : User should type sink's ip:port info.
- valid check
  1.  Did user enter the sink name?
  2.  Did user select the topic?
  3.  Did user enter valid ip:port?

### 3.3. `SinkTable.tsx`

User can see sinks' informations.  
User can delete sinks by click wastebasket img.  

![sink_table](https://user-images.githubusercontent.com/59961690/93310515-d8136800-f83f-11ea-9921-6961b1870c0f.png)


# KAFKA

## 1. Topic

Major Components : `src/KafkaComponents/Topic/TopicManagement.tsx`, `src/KafkaComponents/Topic/RegisterTopic.tsx`, `src/KafkaComponents/Topic/TopicTable.tsx`

### 1.1. `TopicManagement.tsx`
This component manage topic tab.  
Used components : `src/KafkaComponents/Topic/RegisterTopic.tsx`, `src/KafkaComponents/Topic/TopicTable.tsx`

### 1.2. `RegisterTopic.tsx`
User can register topic by using this component.  
When user click `register topic` button, a modal will show up.  
User enter topic's informations( topic name, partitions, replications ).  

For example...   

![register_topic_ex](https://user-images.githubusercontent.com/59961690/93311636-32f98f00-f841-11ea-938f-d5f00c9726cf.png)

### 1.3. `TopicTable.tsx`

User can see topics' informations.  

![topic_table](https://user-images.githubusercontent.com/59961690/93311759-5d4b4c80-f841-11ea-8499-0647f4d37dfc.png)

# SERVICE

![navbar_service](https://user-images.githubusercontent.com/59961690/93311865-7a801b00-f841-11ea-8b4f-406463c42bb1.png)

## 1. Logic Core

`SERVICE` tab's component is only `Logic core` yet.  
Components of this are placed in `src/LogicCoreComponents` DIR.  

Major Components : `src/LogicCoreComponents/LogicCoreManagement.tsx`, `src/LogicCoreComponents/RegisterLogic.tsx`, `src/LogicCoreComponents/LogicTable.tsx`

### 1.1. `LogicCoreManagement.tsx`

This component manage Logic Core.

### 1.2. `RegisterLogic.tsx`

User can register logic by using this component.  
When user click `register logic` button, a page will show up.  
User enter logic's element( logic name, sensor, time scope, value scopes, actions ).  
Each element is considered as card at this page.  

For example...  

![register_logic_ex](https://user-images.githubusercontent.com/59961690/93313838-f4190880-f843-11ea-89b2-102627226578.png)  

- logic name
- sensor : A logic should be registered with a sensor.
- time scope : User sets time scope when this logic does action.
- value scope : User sets value scope when this logic does action.
- action : User sets action which user wants this logic to do.
- valid check
  1. Did user enter the logic name?
  2. Did user select sensor?
  3. Did user set more than a action.

- Value card and action card can be multiple.
- Value card and time card can have multiple scopes.  

Used Components : `InputActionCard.tsx`, `InputGroupCard.tsx`, `InputSensorCard.tsx`, `InputTimeCard.tsx`, `InputValueCard.tsx` in `/src/LogicCoreComponents/InputCards` DIR  

### 1.3. `LogicTable.tsx`

User can see logic core here.  
User can delete logics by click wastebasket img.  

![logic_table](https://user-images.githubusercontent.com/59961690/93312305-08f49c80-f842-11ea-80c7-855de096225b.png)  


User can see logic's structure by click `show logic` button.  

![show_logic_ex](https://user-images.githubusercontent.com/59961690/93312342-16118b80-f842-11ea-82d6-6b0cc08e1571.png)  

Used Components : `ShowActionCard.tsx`, `ShowGroupCard.tsx`, `ShowSensorCard.tsx`, `ShowTimeCard.tsx`, `ShowValueCard.tsx` in `/src/LogicComponents/ShowCards` DIR  

# KIBANA

User can make and control visulization.  

![navbar_kibana](https://user-images.githubusercontent.com/59961690/93312460-33def080-f842-11ea-81d4-3a25a5ed73d0.png)

## 1. Visualize

User can make and control visulization.  

![visualize_tab](https://user-images.githubusercontent.com/59961690/93312505-435e3980-f842-11ea-801c-5bb5724194dd.png)  

Used Component : `src/KibanaVisulize.tsx` 

## 2. Dashboard

User can make dashboard.  

![dashboard_tab](https://user-images.githubusercontent.com/59961690/93312595-5cff8100-f842-11ea-8b4e-f85a5e0bc563.png)

Used Component : `src/KibanaDashboard.tsx`

# Alarm

Alerting alarm should be service all time, so this function is implemented by 'web socket'.  
This service can be registered by registering logic.

Used Component : `src/components/AlertAlarm.tsx`
