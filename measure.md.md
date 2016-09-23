## Interface

### Data Preparation

External System

### Feature Vectorization

- Input: 
    - (Objects) Data
    - Schema
        - Type Verification
        - Interaction Specification
    - Metadata
        - Data Period
        - Data Source / Data Version
        - Checksum / Statistics (optional)
    - Options
        - (String) Hash algorithm
        - (Integer) Seed
        - (Integer) Hash Size
        - (Boolean) Return Hash Map or not?
- Output: 
    - Hash Map(Optional)
    - Metadata
    - (Sparse Matrix) Matrices
    - (Dense Vector) Response Vectors

### Model Measurement

- Input:
    - (Sparse Matrix) Matrices
        - Dimension
        - Value
    - (Dense Vector) Response Vectors
    - (Dense Vector) Model
    - Options, an extendable dictionary
- Output:
    - Accuracy of the model

```js
function measure(
  objects, 
  schema,
  metadata,
  hashOptions,
  lastModelID,
  modelOptions)
```



## Appendix

```
%% Gmobi DataFlow
graph TD;

server1["Gmobi AD Server"]
server2["Gmobi ML Server"]
step1{Check the data and metadata. Is the data OK?}
step2(Measure)


server1 --> |Request| server2
subgraph Measure
  server2 --> step1
  step1 --> |Yes| step2
end

step1 --> |No<br>Response| server1
step2 --> |Response| server1

management[Management System]
step1-1(Feature Vectorization)
step1-2(Measuring)
step1-3(Output)

subgraph measuring
  management --> step1-1
  management --> step1-2
  step1-1 --> step1-2
  step1-2 --> step1-3
end

classDef default stroke:#000,stroke-width:4px;
classDef database fill:#f9f
classDef interface stroke-dasharray: 5, 5
classDef external fill:#f66
class step1-2 database
class server2,step1-3 interface

linkStyle default stroke-width:2px,fill:none,stroke:red;
```