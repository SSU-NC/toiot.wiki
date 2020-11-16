## Table of contents
<!--ts-->
  - [Stream Processing](#Stream-Processing)
  - [Logic](#Logic)
  - [Microservice](#Microservice)
<!--te-->

# Stream Processing
![image](https://user-images.githubusercontent.com/44857109/99221679-5ed6c800-2824-11eb-89c5-1f0a68d92f61.png)
## Data Enrichment
#### Consumed from Kafka Schema
```
{
  "sensor_id": int,
  "node_id": int,
  "values": [
    value1,
    value2,
    ...
  ],
  "timestamp": string // format: YYYY-MM-DD HH-MM-SS
}
```
#### After Enrichment Schema
```
{
  "sensor_id": int,
  "sensor_name": string,
  "values": {
    "key1": value1,
    "key2": value2,
    ...
  },
  "node": {
    "name": string,
    "location": {
      "lat": float64,
      "lon": float64
    },
    "sink_name": stirng
  },
  "timestamp": date
}
```

# Logic
## Filter
#### Value
```
{
  "value": string,
  "range": [
    {"min": float64, "max": float64},
    ...
  ]
}
```
#### Time
```
{
  "range": [
    {"start": string, "end": string}, // format: HH:MM:SS
    ...
  ]
}
```

## Action
#### Email
```
{
  "text": string // email address
}
```


# Microservice
## Maintain Registration Information from Application
#### Start to trace Application service
