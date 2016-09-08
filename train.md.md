```
%% Train Flowchart 
graph TD;

server1["Gmobi AD Server"]
server2["Gmobi ML Recommender"]
step1{Check the data and metadata. Is the data OK?}
step2(Training)


server1 --> |Request| server2
subgraph Train
  server2 --> step1
  step1 --> |Yes| step2
end

step1 --> |No<br>Response| server1
step2 --> |Response| server1


management[Management System]
step1-1(Check Data Integrity)
step1-2(Feature Vectorization)
step1-3(Model Updating)
step1-4(Model Serialization)

subgraph training
  management --> step1-2
  management --> step1-3
  step1-1 --> step1-2
  step1-2 --> step1-3
  step1-3 --> step1-4
end

classDef default stroke:#000,stroke-width:4px;
classDef database fill:#f9f
classDef interface stroke-dasharray: 5, 5
classDef external fill:#f66
class step1-2 database
class server2,step1-4 interface

linkStyle default stroke-width:2px,fill:none,stroke:red;
```