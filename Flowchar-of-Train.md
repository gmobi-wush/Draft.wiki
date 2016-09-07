```
%% Gmobi DataFlow
graph TD;

server1["Gmobi AD Server"]
server2["Gmobi ML Recommender"]
step1{Check the data and metadata. Is the data OK?}
step2(Feature vectorization)
step3(Updating Model)
step4(Model Serialization)

classDef default stroke:#000,stroke-width:4px;
classDef database fill:#f9f
classDef future stroke-dasharray: 5, 5
classDef external fill:#f66
class db1,db2,db3,db4 database
class db1,join1,dmp future
class ssp1,ssp2,viewer external

server1 --> |Request| server2
subgraph Train
  server2 --> step1
  step1 --> |Yes| step2
  step2 --> step3
  step3 --> step4
end

step1 --> |No<br>Response| server1
step4 --> |Response| server1

linkStyle default stroke-width:2px,fill:none,stroke:red;

```