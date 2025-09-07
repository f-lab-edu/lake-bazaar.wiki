


```mermaid
flowchart LR

%% 각 호스트를 왼→오 순서로, 내부는 위→아래로 쌓기


subgraph D1
direction TB
D1_1[HiveServer2]
D1_2[Spark Worker]
D1_3[DataNode]
D1_4[NodeManager]
end

subgraph D2
direction TB
D2_1[Hive Metastore]
D2_2[Spark Worker]
D2_3[DataNode]
D2_4[NodeManager]
end


subgraph C1
direction TB
C1_1[Zookeeper]
C1_2[JournalNode]
C1_3[MR HistoryServer]
C1_4[Airflow]
C1_5[Spark HistoryServer]
C1_6[HAProxy]
C1_7[DataNode]
C1_8[NodeManager]
end

subgraph M2
direction TB
M2_1[Zookeeper]
M2_2[JournalNode]
M2_3[NameNode]
M2_4[ResourceManager]
M2_5[ZKFC]
end

subgraph M1
direction TB
M1_1[Zookeeper]
M1_2[JournalNode]
M1_3[NameNode]
M1_4[ResourceManager]
M1_5[ZKFC]
end

```


