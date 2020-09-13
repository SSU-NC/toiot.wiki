# Introduction to Platform Server

## Table of contents
<!--ts-->
  - [Registration](#Registration)
  - [Logic](#Logic)
  - [Health Check](#Health-Check)
<!--te-->

# Registration
Manage sensor registration and deletion

## Structure
The sensors are divided into three concepts and managed

### Sensor
A sensor used for measurement
```go
type Sensor struct {
    Name string
    ValueList []struct {
        Name string
    }
}
```

### Node
A board installed in a specific place to form a sensor network
```go
type Node struct {
    Name, Group string
    Location struct {
        Lat float64
        Lon float64
    }
    SinkID uint
    Sensors []Sensor
}
```

### Sink
A board that router, sink of sensor network
```go
type Sink struct {
    Name, Location, IP string
    Nodes []Node
}
```

## UUID
Unique number assigned to each sensor and node. uuid is used for sensor data collection, data enrichment.
- [https://github.com/rs/xid]

## Restful API
|Method|Path|Return/Request|
|---|------|------|
|GET|/sink|list sinks|
|GET|/sink/:id|sink that id is :id|
|POST|/sink|regist sink|
|DELETE|/sink/:id|delete sink|
|GET|/node|list nodes|
|GET|/node/select|list nodes that uuid is in query|
|POST|/node|regist node|
|DELETE|/node|delete node|
|GET|/sensor|list sensors|
|POST|/sensor|regist sensor|
|DELETE|/sensor|delete sensor|
|GET|/registerInfo|list node, sensor's metadata for logic-core|

# Logic
Manage sensor data pipeline, event processing for sensor data

## Structure
```go
type Ring struct {
	SensorUUID string
	LogicName string
	Logic []struct {
		Element string
		Argument map[string]interface{} 
	}
}
```

## Restful API
|Method|Path|Explain|
|---|------|------|
|GET|/logiccore|list logics|
|POST|/logiccore|regist logic|
|DELETE|/logiccore|delete logic|
|GET|/websocket|websocket connect for alert|

# Health Check
Manage sensor status

## Structure
```go
type States struct {
    Timestamp string
    State []struct{
        NodeUUID string
        State bool
    }
}
```

## Status
1. Red
- When not running for "count * tick-interval" time
2. Yellow
- State changes intermittently
3. Green
- When it works well for "count * tick-interval" time

## Restful API
|Method|Path|Explain|
|---|------|------|
|GET|/health-check|websocket connect for state data|