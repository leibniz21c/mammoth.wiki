## 1. What is it?
Hadoop is a Java-based open source framework that can distribute large amounts of data.

## 2. Why Hadoop?
Since Hadoop is an open source project, there is no burden on software licensing costs. In addition, there is no need to use expensive Unix equipments and enough to Linux server on x86 CPU. And compared to traditional RDBMS methods, Hadoop uses parallel processing, so it is extremely fast to process data.

## 3. Hadoop2
Hadoop2 was released in 2013, complementing the resource management and reliability issues that had been raised as a problem in traditional Hadoop. Hadoop2 offers new features such as HDFS Federation, YARN, and HA configuration in NameNodes, and improved overall performance.

## 4. YARN
YARN(Yet Another Resource Negotiator) is the core system of Hadoop2. YARN was developed based on two objectives: 'the abstractions of the main functions of the job tracker' and 'the acceptance of various data processing applications'.
YARN has the following characteristics:
* Scalability
* Improve cluster utilization
* Workload expansion
* MapReduce Compatibility

![yarn architecture]( https://s3-ap-northeast-2.amazonaws.com/opentutorials-user-file/module/2926/6738.png)
>Yarn - https://opentutorials.org/module/2926/17248

## 5.Required API
### Cluster Metrics API
The cluster metrics resource provides some overall metrics about the cluster.

* **URI**
```
http://<rm http address:port>/ws/v1/cluster/metrics
```

* **Some Elements:**


|Item|Data Type|Description|
|-----|---|---|
|reservedMB|long|The amount of memory reserved in MB|
|availableMB|long|The amount of memory available in MB|
|allocatedMB|long|The amount of memory allocated in MB|
|totalMB|long|The amount of total memory in MB|
|reservedVirtualCores|long|The number of reserved virtual cores|
|availableVirtualCores|long|The number of available virtual cores|
|allocatedVirtualCores	|long	|The number of allocated virtual cores|
|totalVirtualCores	|long	|The total number of virtual cores|
|totalNodes	|int	|The total number of nodes|
|activeNodes	|int	|The number of active nodes|
|lostNodes	|int	|The number of lost nodes|
|unhealthyNodes	|int	|The number of unhealthy nodes|

<br>
<br>

### Cluster Nodes API
With the Nodes API, you can obtain a collection of resources, each of which represents a node. When you run a GET operation on this resource, you obtain a collection of Node Objects.

* **URI**
```
http://<rm http address:port>/ws/v1/cluster/nodes
```

* **Some Elements**
```
{
  "nodes":
  {
    "node":
    [
      {
        "rack":"\/default-rack",
        "state":"NEW",
        "id":"h2:1235",
        "nodeHostName":"h2",
        "nodeHTTPAddress":"h2:2",
        "healthStatus":"Healthy",
        "lastHealthUpdate":1324056895432,
        "healthReport":"Healthy",
        "numContainers":0,
        "usedMemoryMB":0,
        "availMemoryMB":8192,
        "usedVirtualCores":0,
        "availableVirtualCores":8
      },
    ]
  }
}
```

<br>
<br>

### Cluster Node API
Use the following URI to obtain a Node Object, from a node identified by the nodeid value.

* **URI**
```
http://<rm http address:port>/ws/v1/cluster/nodes/{nodeid}
```

* **Some elements**

|Item|Data Type|Description|
|-----|---|---|
|rack	|string	|The rack location of this node|
|state	|string	|State of the node - valid values are: NEW, RUNNING, UNHEALTHY, DECOMMISSIONED, LOST, REBOOTED|
|usedMemoryMB	|long	|The total amount of memory currently used on the node (in MB)|
|availMemoryMB	|long	|The total amount of memory currently available on the node (in MB)|
|usedVirtualCores	|long	|The total number of vCores currently used on the node|
|availableVirtualCores	|long	|The total number of vCores available on the node|

<br>
<br>


### node object   

HTTP Request   
```
  GET http://<rm http address:port>/ws/v1/cluster/nodes
```

Response Header
```
  HTTP/1.1 200 OK
  Content-Type: application/json
  Transfer-Encoding: chunked
  Server: Jetty(6.1.26)
```
Response Body
```json
{
  "nodes":
  {
    "node":
    [
      {
        "rack":"\/default-rack",
        "state":"NEW",
        "id":"h2:1235",
        "nodeHostName":"h2",
        "nodeHTTPAddress":"h2:2",
        "healthStatus":"Healthy",
        "lastHealthUpdate":1324056895432,
        "healthReport":"Healthy",
        "numContainers":0,
        "usedMemoryMB":0,
        "availMemoryMB":8192,
        "usedVirtualCores":0,
        "availableVirtualCores":8
      },
      {
        "rack":"\/default-rack",
        "state":"NEW",
        "id":"h1:1234",
        "nodeHostName":"h1",
        "nodeHTTPAddress":"h1:2",
        "healthStatus":"Healthy",
        "lastHealthUpdate":1324056895092,
        "healthReport":"Healthy",
        "numContainers":0,
        "usedMemoryMB":0,
        "availMemoryMB":8192,
        "usedVirtualCores":0,
        "availableVirtualCores":8
      }
    ]
  }
}
```

### container object   

HTTP Request
```
  GET http://<nm http address:port>/ws/v1/node/containers
```

Response Body
```json
{
   "containers" : {
      "container" : [
         {
            "nodeId" : "host.domain.com:8041",
            "totalMemoryNeededMB" : 2048,
            "totalVCoresNeeded" : 1,
            "state" : "RUNNING",
            "diagnostics" : "",
            "containerLogsLink" : "http://host.domain.com:8042/node/containerlogs/container_1326121700862_0006_01_000001/user1",
            "user" : "user1",
            "id" : "container_1326121700862_0006_01_000001",
            "exitCode" : -1000
         },
         {
            "nodeId" : "host.domain.com:8041",
            "totalMemoryNeededMB" : 2048,
            "totalVCoresNeeded" : 2,
            "state" : "RUNNING",
            "diagnostics" : "",
            "containerLogsLink" : "http://host.domain.com:8042/node/containerlogs/container_1326121700862_0006_01_000003/user1",
            "user" : "user1",
            "id" : "container_1326121700862_0006_01_000003",
            "exitCode" : -1000
         }
      ]
   }
}
```

### app object

HTTP Request
```
GET http://<nm http address:port>/ws/v1/node/apps
```

Response Body
```json
{
   "apps" : {
      "app" : [
         {
            "containerids" : [
               "container_1326121700862_0003_01_000001",
               "container_1326121700862_0003_01_000002"
            ],
            "user" : "user1",
            "id" : "application_1326121700862_0003",
            "state" : "RUNNING"
         },
         {
            "user" : "user1",
            "id" : "application_1326121700862_0002",
            "state" : "FINISHED"
         }
      ]
   }
}
```

### What we taking
----yarn----
```
1. active node 수 => cluster_runnging_nodes = yarn.cluster_nodes({"states":"RUNNING"})의 리스트 개수 뽑으면 됨.
2. Decomimised node수 => 위의 state:DECOMMISSIONED로 수정후 개수.
3. Lost node 수 =>  state:LOST

=====> 기타 5가지 옵션이 더 있음, NEW/UNHEALTHY,LOST,REBOOTED,SHUTDOWN
===== >

4. Apps Pending | Running 그래프 => cluster_appstatistics_specific = yarn.cluster_appstatistics({"states":"accepted,running,finished","applicationTypes":""})에서 각 상태에 대한 앱 개수가 나옴.
5. App Failed | Killed 그래프 => 위의 state: faild, killed 로 수정.
6. Allocated CPUs 그래프 => cluster_metrics의  "availableVirtualCores", "allocatedVirtualCores" 활용.
7. Cluster memory 그래프 => cluster_metrics의 "availableMB" "allocatedMB" 활용.
```
## 6. Error log
### hadoop standard error log file

```
%HADOOP_LOG_DIR%/userlogs/<job-id>/attempt_<job-id>_<map-or-reduce>_<attempt-id>/stderr
```
``` bash
$ cat stderr
some useful information
```
### standard error log
```
%HADOOP_LOG_DIR%/userlogs/**/stderr
```
https://beyondj2ee.wordpress.com/2013/05/08/hadoop%EC%9D%98-%EB%A1%9C%EA%B7%B8%ED%8C%8C%EC%9D%BC%EC%9D%80-%EC%96%B4%EB%94%94%EC%97%90-%EC%9E%88%EB%8A%94%EA%B0%80/ <-- hadoop log file
### change log directory
$HADOOP_HOME/etc/hadoop/hadoop-env.sh
```
# export HADOOP_LOG_DIR=${HADOOP_HOME}/logs
```
## 7. Install
(Additional scheduled)
Ref.: https://excelsior-cjh.tistory.com/73

