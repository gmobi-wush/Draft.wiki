## Interface

### Data Preparation

- Input: 
    - (Objects) Data without Ad and response
    - Filtered Ad List
- Output:
    - (List of objects) Combination of Data and Ads

### Feature Vectorization

- Input: 
    - (Objects) Data
    - Schema
        - Type Verification
        - Interaction Specification
    - Metadata
        - Data Source / Data Version
    - Options
        - (String) Hash algorithm
        - (Integer) Seed
        - (Integer) Hash Size
- Output: 
    - Hash Map(Optional)
    - Metadata
    - (Sparse Matrix) Matrices

### Prediction

- Input:
    - (Sparse Matrix) Matrices
        - Each row represents the feature of a specific ad
        - Dimension
        - Value
    - Options, an extendable dictionary
         (Boolean, optional) Whether to compute standard deviation of the prediction
- (Dense Vector) Model
- Output
    - Prediction of each ads
    - (Optional) the standard deviation of the predictions

```js
function resolve(
  object,
  ads,
  metadata,
  hashOptions,
  model,
  modelOptions)
```



## Appendix

```
%% Gmobi DataFlow
graph TD;

server1["Gmobi AD Server"]
server2["Gmobi ML Library"]
step1{Check the data and metadata. Is the data OK?}
step2(Resolving)


server1 --> |Request| server2
subgraph Train
  server2 --> step1
  step1 --> |Yes| step2
end

step1 --> |No<br>Response| server1
step2 --> |Response| server1


step1-1(Feature Vectorization)
step1-2(Prediction)
step1-3(Output)

subgraph resolving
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