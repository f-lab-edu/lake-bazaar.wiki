


```mermaid
flowchart TB

%% 상단: M1/M2, 하단: W1/W2/W3 (docs 기준)

subgraph M1
direction TB
M1_1[Zookeeper]
M1_2[JournalNode]
M1_3[NameNode]
M1_4[ResourceManager]
M1_5[ZKFC]
end

subgraph M2
direction TB
M2_1[Zookeeper]
M2_2[JournalNode]
M2_3[NameNode - Standby]
M2_4[ResourceManager - Standby]
M2_5[ZKFC]
end

subgraph W1
direction TB
W1_1[HDFS DataNode]
W1_2[YARN NodeManager]
W1_3[Spark History Server]
W1_4[Airflow Webserver/Scheduler]
W1_5[Zookeeper]
W1_6[JournalNode]
W1_7[HAProxy]
end

subgraph W2
direction TB
W2_1[HDFS DataNode]
W2_2[YARN NodeManager]
end

subgraph W3
direction TB
W3_1[HDFS DataNode]
W3_2[YARN NodeManager]
end

```


