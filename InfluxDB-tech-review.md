### 1. What is it?
> Capture, analyze, and store millions of points per second, and use our powerful language  "Flux" to see across all your data sources. Did we mention it was hella fast? - from https://www.influxdata.com/developers/

InfluxDB is an open source TSDB(Time-Series Database) based on Go language. 
 
### 2. Field
1. Operations monitoring
2. Application metrics
3. IOT sensor data
4. __Real-time analytics__

### 3. Pros
1. High availability storage and retrieval of time series.
2. It can processe data with __Graphite__.

### 4. Overview
1. No external dependencies
2. SQL-like language
3. 8086 port
4. Built-in time-centric function for retrieve series and point based data structure.

### 5. Install
#### 5.1. Mac
```zsh
brew update
brew install telegraf
```

#### 5.2. Windows(x64)
Go official doc.

#### 5.3. Docker Image
<https://hub.docker.com/_/influxdb>
```zsh
docker pull influxdb
```
<https://hub.docker.com/_/telegraf>
```zsh
docker pull telegraf
```