## Table of contents
<!--ts-->
  - [Device Schema](#Device-Schema)
  - [Restful API](#Restful-API)
    - [Topic](#Topic)
    - [Sink](#Sink)
    - [Node](#Node)
    - [Sensor](#Sensor)
    - [Logic](#Logic)
    - [Logic Service](#Logic-Service)
  - [Event](#Event)

<!--te-->

# Device Schema
![image](https://user-images.githubusercontent.com/44857109/99213926-41006780-2812-11eb-8aea-146648e8e041.png)
- topics : Specify the Kafka topic. It refers to a topic used by sinks-nodes-sensors registered in the lower part.
- sinks : It refers to the board that aggregates sensor data and transmits it to the server among the boards that make up the sensor network.
- nodes : It refers to the board that generates sensor data among the boards that make up the sensor network.
- sensors : It manages the measured values ​​for the sensors used.
- logics : It manages events for data measured by a specific sensor.
- logic-services : It manages the microservices responsible for stream processing. It is automatically registered when the service is running.

# Restful API
endpoint for user interface

## Topic
|Method|Path|
|---|------|
|GET|/regist/topic|
|POST|/regist/topic|
|DELETE|/regist/topic/:id|

#### GET JSON Result
```
{
  "id": int,
  "name": string,
  "partitions": int,
  "replications": int,
  "logic-service": {
    object(logic-service)
  }
}
```
#### POST JSON Argument
```
{
  "name": string,
  "partitions": int,
  "replications": int
}
```

## Sink
|Method|Path|
|---|------|
|GET|/regist/sink|
|POST|/regist/sink|
|DELETE|/regist/sink/:id|

#### GET JSON Result
- if Query{page(int), size(int)} is exist
  - GET /regist/sink?page=2&size=10
```
{
  "sinks": [
    {
      "id": int,
      "addr": string,
      "name": string,
      "topic_id": int,
      "topic": {
        object(topic)
      }
    }
  ],
  "pages": int
}
```
- else
```
[
  {
    "id": int,
    "addr": string,
    "name": string,
    "topic_id": int,
    "topic": {
      object(topic)
    }
  }
]
```
#### POST JSON Argument
```
{
  "name": string,
  "addr": string, // only ip
  "topic_id": int
}
```

## Node
|Method|Path|
|---|------|
|GET|/regist/node|
|POST|/regist/node|
|DELETE|/regist/node/:id|

#### GET JSON Result
- if Query{page(int), size(int)} is exist
  - GET /regist/node?page=2&size=10
```
{
  "nodes": [
    {
      "id": int,
      "lat": int,
      "lng": int,
      "name": string,
      "sensors": [
        object list([]sensor)
      ],
      "sink_id": int
    }
  ],
  "pages": int
}
```
- else if Query{left(float64), left(float64), left(float64), left(float64)} is exist
  - GET /regist/node?left=126.342&right=127.639&up=38.768&down=38.148
```
[
  {
    "id": int,
    "lat": int,
    "lng": int,
    "name": string,
    "sensors": [
      object list([]sensor)
    ],
    "sink_id": int
  }
]
```
- else

same with Query{left(float64), left(float64), left(float64), left(float64)}

#### POST JSON Argument
```
{
  "lat": int,
  "lng": int,
  "name": string,
  "sensors": [
    object list([]sensor)
  ],
  "sink_id": int
}
```


## Sensor
|Method|Path|
|---|------|
|GET|/regist/sensor|
|POST|/regist/sensor|
|DELETE|/regist/sensor/:id|


#### GET JSON Result
- if Query{page(int), size(int)} is exist
  - GET /regist/sensor?page=2&size=10
```
{
  "sensors": [
    {
      "id": int,
      "name": string,
      "sensor_values": [
        object list([]sensor-value)
      ]
    }
  ],
  "pages": int
}
```
- else
```
[
  {
    "id": int,
    "name": string,
    "sensor_values": [
      object list([]sensor-value)
    ]
  }
]
```

#### POST JSON Argument
```
{
  "name": string,
  "sensor_values": [
    object list([]sensor-value)
  ]
}
```

## Logic
|Method|Path|
|---|------|
|GET|/regist/logic|
|POST|/regist/logic|
|DELETE|/regist/logic/:id|

#### GET JSON Result
```
[
  {
    "id": int,
    "logic_name": string,
    "sensor_id": int,
    "sensor" : {
      object(sensor)
    },
    "elems": [
      {
        "elem": string,
        "Arg" : {
          object(argument) // Detail is on the logicCore wiki.
        }
      }
    ]
  }
]
```

#### POST JSON Argument
```
{
  "logic_name": string,
  "sensor_id": int,
  "elems": [
    {
      "elem": string,
      "Arg" : {
        object(argument)
      }
    }
  ]
}
```

## Logic Service
|Method|Path|
|---|------|
|GET|/regist/logic-service|
|DELETE|/regist/logic-service/:id|

#### GET JSON Result
```
[
  {
    "id": int,
    "addr": string, //ip:port
    "topic_id": int,
    "topic": {
      object(topic)
    }
  }
]
```

# Event
The running stream service should trace changes to the registration db. Therefore, when a specific registration event occurs, the application service transmits change information to LogicCore service.
- SinkDelete
- CreateNode
- DeleteNode
- DeleteSensor
- CreateLogic
- DeleteLogic

please check 'toiot/application/usecase/eventUsecase', 'toiot/application/domain/model/hook.go'.
