## Table of contents
<!--ts-->
  - [Registration](#Registration)
  - [Logic](#Logic)
<!--te-->

# Registration
Manage sensor registration and deletion

### Structure TODO
The sensors are divided into three concepts and managed

#### Sensor
A sensor used for measurement

#### Node
A board installed in a specific place to form a sensor network

#### Sink
A board that router, sink of sensor network

### Restful API
|Method|Path|Return/Request|
|---|------|------|
|GET|/regist/sink|list sinks|
|POST|/regist/sink|regist new sink|
|DELETE|/sink/:id|delete sink|
|GET|/regist/node|list nodes|
|POST|/regist/node|regist new node|
|DELETE|/regist/node/:id|delete node|
|GET|/regist/sensor|list sensors|
|POST|/regist/sensor|regist new sensor|
|DELETE|/regist/sensor/:id|delete sensor|
|GET|/regist/logic|list logic|
|POST|/regist/logic|regist new logic|
|DELETE|/regist/logic/:id|delete logic|
|GET|/regist/logic-service|list logic-service|
|DELETE|/regist/logic-service/:id|delete logic-service|
|GET|/regist/topic|list topic|
|POST|/regist/topic|regist new topic|
|DELETE|/regist/topic/:id|delete topic|

# Logic
Manage sensor data pipeline, event processing for sensor data

### Structure

