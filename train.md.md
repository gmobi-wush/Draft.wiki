
![](http://i.imgur.com/8rrzQrn.png)

## Responsibility

(*): Should be re-used in `resolve` / `measure`

### Data Preparation*

- Data Cleaning
- Data Join
    - User Data
    - Campaign Data
- Feature Extraction*
    - Timestamp ==> Hour
    - Year of birth ==> Binning
- Response Generation, Problem Definition

### Feature Vectorization* (pure function)

- Interaction
- Hashing 
- Hashing Map (For debugging)

### Model Fitting (pure function)

- Optimization algorithm
- Optimization parameters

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

### Model Fitting

- Input:
    - (Sparse Matrix) Matrices
        - Dimension
        - Value
    - (Dense Vector) Response Vectors
    - (Object or String) Latest updated model or its identification
    - Options, an extendable dictionary
        - (String, required) Algorithm
        - (Object, optional) Algorithm Parameters
            - (Dense Vector, optional) Data Weight
            - (Dense Vector, optional) Feature Weight
            - (Dense Vector, optional) Feature Prior
- Output:
    - Model
    - Training Statistics
        - Training Time
        - Memory Usage
        - (Optional, based on algorithm) Verbose of Convergence
        - Training Measurement

```js
function train(
  objects, 
  schema,
  metadata,
  hashOptions,
  lastModel,
  modelOptions)
```

## Example Usage

### Model Update

1. Data Preparation
2. Feature Vectorization with new data / schema
    - Input: 
        - Objects
        - Schema
        - Metadata
            - time: 2016-09-08 00:00:00 ~ 2016-09-08 01:00:00 ( 1 hr )
            - Data Version: `546874fde5002b6bee2886ca25c984d2`
            - Data source: impression, click, geo location(ip --> country)
            - Checksum: `NULL`
            - Statistics:
                - Clicks: 1936
                - Distribution of top 90% req.app.id
                - Distribution of top 90% req.ext.device.os
                - Distribution of top 90% req.ext.device.osv
        - Options
            - Algorithm: `crc32`
            - Seed: 142857
            - Hash size: 2^22
            - Return Hash Map: true
    - Output: 
        - Hash Map
        - Metadata ( The same as metadata of input )
        - Sparse Matrix
        - Response Vector ( number of clicks )
3. Model Fitting
    - Input: 
        - Sparse Matrix with dimension (dimension includes hash size)
        - Response Vector
    - Updated Model: `38abeg` (The identification of the previous model which is trained with the same schema and the latest data is `2016-09-08 00:00:00`)
        - Options
            - Algorithm: `FTPRL-LogisticRegression`
            - Algorithm Parameters: 0.1, 1, 0.1, 0.0
            - Data Weight: all 1
            - Feature Weight: all 1
            - Feature Prior: Non
            - Feature filtering threshold: 10
            - Export standard deviation: `true`
    - Output:
        - Model with standard deviation
        - Training Statistics:
            - Training time: 20 secs, Memory usage: 1G, Training measurement: AUC: `0.78`, click : 1936, pclick: 1782.63
 
```js
function train(
  objectStream, 
  {required: ["bids.req", "bids.ad", "bids.req.app"], interaction: ["bids.req.app.id", "bids.ad.id"]}, // schema
  {startTime : 1473292800000, endTime : 1473296400000, dataVersion : "v0.1", dataSource : ["impression", "click", "gmobiUserDatabase"], statistics : {impression : 1024000, click : 13687, app : {"03123412" : 85634, "03124998" : 97423}}, // metadata
  {algorithm : "crc32", seed : 142857, size: 4194304}, // hash parameters
  "38abeg", // last model id
  {algorithm : "FTPRL-LogisticRegression", algorithmParameters : {
    parameter : [0.1, 1, 0.1, 0.1],
    featureThreshold : 10,
    std : true
  }} // algorithm parameters
  )
```

### Triain New Model with New Feature

If we have 7 days of old data with new feature:

1. Data Preparation
    - Prepare features for 7 days data
2. Feature Vectorization with new data / schema
    - Input: 
        - Objects
        - Schema
        - Metadata
            - time: 2016-09-01 00:00:00 ~ 2016-09-08 00:00:00
            - Data Version: `546874fde5002b6bee2886ca25c984d2`
            - Data source: impression, click, geo location(ip --> country)
            - Checksum: `NULL`
            - Statistics:
                - Clicks: 1936
                - Distribution of top 90% req.app.id
                - Distribution of top 90% req.ext.device.os
                - Distribution of top 90% req.ext.device.osv
        - Options
            - Algorithm: `crc32`
            - Seed: 142857
            - Hash size: 2^22
            - Return Hash Map: true
    - Output: 
        - Hash Map
        - Metadata ( The same as metadata of input )
        - Sparse Matrix
        - Response Vector ( number of clicks )
3. Model Fitting
    - Input: 
        - Sparse Matrix with dimension (dimension includes hash size)
        - Response Vector
    - Updated Model: `NULL` (training new model)
        - Options
            - Algorithm: `FTPRL-LogisticRegression`
            - Algorithm Parameters: 0.1, 1, 0.1, 0.0
            - Data Weight: all 1
            - Feature Weight: all 1
            - Feature Prior: Non
            - Feature filtering threshold: 10
            - Export standard deviation: `true`
    - Output:
        - Model with standard deviation
        - Training Statistics:
            - Training time: 20 secs, Memory usage: 1G, Training measurement: AUC: `0.78`, click : 1936, pclick: 1782.63

If we do not have old data for new feature:

1. Data Preparation
2. Feature Vectorization with new data / schema
    - Input: 
        - Objects
        - Schema
        - Metadata
            - time: 2016-09-08 00:00:00 ~ 2016-09-08 01:00:00 ( 1 hr )
            - Data Version: `546874fde5002b6bee2886ca25c984d2`
            - Data source: impression, click, geo location(ip --> country)
            - Checksum: `NULL`
            - Statistics:
                - Clicks: 1936
                - Distribution of top 90% req.app.id
                - Distribution of top 90% req.ext.device.os
                - Distribution of top 90% req.ext.device.osv
        - Options
            - Algorithm: `crc32`
            - Seed: 142857
            - Hash size: 2^22
            - Return Hash Map: true
    - Output: 
        - Hash Map
        - Metadata ( The same as metadata of input )
        - Sparse Matrix
        - Response Vector ( number of clicks )
3. Model Fitting
    - Input: 
        - Sparse Matrix with dimension (dimension includes hash size)
        - Response Vector
    - Updated Model: `38abeg` (The identification of the previous model which is trained with similar schema and the latest data is `2016-09-08 00:00:00`)
        - Options
            - Algorithm: `FTPRL-LogisticRegression`
            - Algorithm Parameters: 0.1, 1, 0.1, 0.0
            - Data Weight: all 1
            - Feature Weight: all 1
            - Feature Prior: Non
            - Feature filtering threshold: 10
            - Export standard deviation: `true`
    - Output:
        - Model with standard deviation
        - Training Statistics:
            - Training time: 20 secs, Memory usage: 1G, Training measurement: AUC: `0.78`, click : 1936, pclick: 1782.63
 
## Possible Problem

- CPI is not satisfactory. How do we debug / improve?
    - Data Preparation
        - Schema
        - Statistics
    - Feature Vectorization
        - Hash Map
    - Model Fitting
        - Verbose of Convergence
        - Training Measurement



# Appendix

## Train Flowchart 1 source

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

## Train Flowchart 2 Source

```
graph LR

data(("Data Preparation"))
fh(("Feature Vectorization"))
optim(("Optimization"))

clean("Data Cleaning")
join("Data Joining")
fe("Feature Extraction")
dc("Data Cache")

interaction("Interaction")
nds("Numerical Data Structure")
fmap("Feature Mapping Construction")
fc("Feature Cache")

mu("Model Updating")
mc("Model Cache")

data ==> |Objects| fh
fh ==> |Matrices| optim

subgraph Data Preparation
  data --> clean
  clean --> join
  join --> fe
  dc
end

subgraph Feature Vectorization
  fh --> interaction
  interaction --> nds
  interaction --> fmap
  fc
end

subgraph Model Fitting
  optim --> mu
  mc
end
```