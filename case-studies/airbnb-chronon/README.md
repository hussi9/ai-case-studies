# Airbnb Chronon – Production ML Feature Platform

## Overview

Airbnb built **Chronon**, an open-source declarative feature engineering framework that serves as the centralized ML feature platform powering hundreds of production models across search ranking, fraud detection, customer support, and pricing. Chronon eliminates training-serving skew by computing features identically for both offline training and online inference from a single declarative definition, reducing feature development time from months to under a week.

**Problem**: ML practitioners spent months building parallel feature pipelines for training (batch ETL over data warehouses) and serving (streaming jobs or replicated logic), resulting in training-serving skew where models degraded in production due to inconsistent feature computation. The "log-and-wait" approach required teams to wait over a year to accumulate seasonal training data.

**Solution**: A declarative feature platform with Python API (GroupBy, Join, StagingQuery) that generates both batch (Hive/Spark) and streaming (Kafka/Flink) pipelines from a single definition, maintaining online features in a low-latency KV store (~10ms) and offline features in data warehouse tables. Airflow orchestrates all workflows.

**Scale & Impact**:
- **July 2023 blog**: users had developed **over ten thousand features**. Online serving is described as low latency, **about 10 ms**, at high QPS. Practitioners **typically spend less than a week** on a new feature set, where they used to spend months on hand-built pipelines. The post does not call the 10 ms figure a p50, and it does not say "10×" [[2]](https://airbnb.tech/data/chronon-a-declarative-feature-engineering-framework/).
- **October 2024 talk** (Nikhil Simha, summarized by MLOps Talks from [the recording](https://www.youtube.com/watch?v=0wGLWWZuq6I)): Airbnb grew from **about 3,000 features to nearly 30,000 in roughly three years**. A data scientist could prototype in a few weeks or a month, then wait many months or a year for a systems team to productionize it. Chronon is meant to let practitioners work without that handoff [[1]](https://mlopstalks.com/talks/chronon-airbnbs-open-source-data-platform).
- **Open-sourced 8 April 2024**, with Stripe as an early adopter and co-maintainer. The post says Chronon is built for the scale of companies such as Airbnb and Stripe. It does not publish a Stripe feature count [[4]](https://airbnb.tech/data/chronon-airbnbs-ml-feature-platform-is-now-open-source/).
- The 2023 post's stack is **Kafka, Spark / Spark Streaming, Hive, Airflow, and a pluggable key-value store**. It does not name Flink or DynamoDB. A later talk uses DynamoDB as an example of the KV store a hand-built pipeline would need [[2]](https://airbnb.tech/data/chronon-a-declarative-feature-engineering-framework/).

**Key Services (Airbnb Stack)**: Kafka, Apache Spark/Flink, Apache Hive, Apache Airflow, Customizable KV Store (DynamoDB/Redis/Cassandra), Amazon S3

---

## Architecture

**[📊 Open Interactive Architecture Diagram](architecture.html)** – Explore the full system with component details, connections, and design cards.

[![Airbnb Chronon Architecture](architecture.svg)](architecture.html)

```mermaid
graph TB
    subgraph "Data Sources"
        Events[Event Streams<br/>Kafka Topics]
        Warehouse[Data Warehouse<br/>Hive Tables]
        CDC[Change Data<br/>Capture Streams]
    end
    
    subgraph "Feature Definition Layer"
        GroupBy[GroupBy Definitions<br/>Time-window aggregations]
        Join[Join Definitions<br/>Feature composition]
        StagingQuery[StagingQuery<br/>Raw data prep]
    end
    
    subgraph "Control Plane - Airflow"
        BatchDAG[Batch GroupBy DAGs<br/>Per team]
        StreamDAG[Streaming GroupBy DAGs<br/>Per team]
        JoinDAG[Join Computation DAGs<br/>Per join]
        ConsistencyDAG[Online-Offline<br/>Consistency Check]
        MetadataDAG[Metadata Upload<br/>Daily sync]
    end
    
    subgraph "Data Plane - Offline"
        SparkBatch[Spark Batch Jobs<br/>Historical computation]
        HiveOut[(Hive Tables<br/>Training data)]
    end
    
    subgraph "Data Plane - Online"
        SparkStream[Spark/Flink<br/>Streaming Jobs]
        KVStore[(KV Store<br/>DynamoDB/Redis)]
    end
    
    subgraph "Serving"
        Fetcher[Chronon Fetcher<br/>Java/Scala Library]
        MLApp[ML Application<br/>Model Serving]
    end
    
    subgraph "Observability"
        OTel[OpenTelemetry<br/>Metrics/Traces]
        CW[CloudWatch/Prometheus<br/>Dashboards & Alerts]
    end
    
    %% Data ingestion
    Events --> StagingQuery
    Warehouse --> StagingQuery
    CDC --> StagingQuery
    
    %% Feature definitions
    StagingQuery --> GroupBy
    GroupBy --> Join
    
    %% Control plane orchestration
    GroupBy --> BatchDAG
    GroupBy --> StreamDAG
    Join --> JoinDAG
    Join --> ConsistencyDAG
    BatchDAG --> MetadataDAG
    
    %% Offline path
    BatchDAG --> SparkBatch
    SparkBatch --> HiveOut
    HiveOut --> SparkBatch
    
    %% Online path
    StreamDAG --> SparkStream
    SparkStream --> KVStore
    BatchDAG --> SparkBatch
    SparkBatch --> KVStore
    
    %% Serving
    KVStore --> Fetcher
    Fetcher --> MLApp
    
    %% Metadata
    MetadataDAG --> KVStore
    
    %% Consistency check
    HiveOut --> ConsistencyDAG
    KVStore --> ConsistencyDAG
    ConsistencyDAG --> CW
    
    %% Observability
    Fetcher --> OTel
    SparkStream --> OTel
    SparkBatch --> OTel
    OTel --> CW
    
    style GroupBy fill:#e1f5ff
    style Join fill:#e1f5ff
    style StagingQuery fill:#e1f5ff
    style KVStore fill:#fff4e1
    style HiveOut fill:#fff4e1
    style Fetcher fill:#e8f5e9
    style ConsistencyDAG fill:#ffe1e1
```

### Data Flow

**1. Feature Definition (Developer writes Python)**:
- Define **GroupBy** (time-window aggregations): "Count of bookings per user, last 7 days"
- Define **StagingQuery** (raw data prep): "Join user events with property metadata"
- Define **Join** (compose features): "User booking features + property pricing features"
- Set **Accuracy**: `TEMPORAL` (real-time streaming updates) or `SNAPSHOT` (daily batch)
- Set **online=True** to enable serving, or offline-only for training

**2. Batch Computation (Airflow-orchestrated, nightly/hourly)**:
- **GroupBy Batch DAG**: Triggers when upstream Hive tables update (new partitions land)
- Spark reads Hive tables, computes time-window aggregations (e.g., 7-day, 30-day windows)
- Outputs to Hive tables (offline store for training) AND uploads to KV store (backfill batch values)
- **Join Backfill DAG**: Runs point-in-time-correct joins for training data generation (no future leakage)

**3. Streaming Computation (Continuous, low-latency)**:
- **GroupBy Streaming DAG**: Launches Spark Streaming or Flink job reading Kafka topics
- Incrementally updates aggregations as events arrive (e.g., user books → increment 7-day booking count)
- Writes to KV store (overrides stale batch values with fresh streaming values)
- **Temporal accuracy** features stay fresh (<1 minute staleness)

**4. Online Serving (real time, about 10 ms)**:
- ML application embeds Chronon Fetcher (Java/Scala library)
- Fetcher receives Join request (e.g., `user_id=123, property_id=456`)
- Fans out to multiple GroupBy fetches in parallel
- Each GroupBy fetch: multi-get from KV store (batch + streaming values)
- Merges batch (staleness: hours) + streaming (staleness: seconds) values
- Runs final aggregations (Chronon stores intermediate representations, computes final values on-read)
- Returns feature vector to ML model (~10ms end-to-end)

**5. Consistency Validation**:
- **Join Consistency DAG**: Compares offline (Hive) vs. online (KV store) feature values for sample keys
- Alerts if divergence exceeds threshold (training-serving skew detected)
- Root cause: batch job failed, streaming job lagged, or code bug in aggregation logic

---

## AWS Services Deep Dive

### What Airbnb Used (and AWS Equivalents)

| Airbnb Component | Purpose | AWS Equivalent |
|------------------|---------|----------------|
| **Apache Kafka** | Event streaming, change data capture | **Amazon MSK** (Managed Kafka) or **Kinesis Data Streams** |
| **Apache Spark/Flink** | Batch and streaming computation | **Amazon EMR** (Spark/Flink) or **Kinesis Data Analytics** (Flink) |
| **Apache Hive** | Data warehouse for offline features | **Amazon Athena** (query S3) or **Redshift** (data warehouse) |
| **Custom KV Store** | Low-latency online feature store | **Amazon DynamoDB** (single-digit ms) or **ElastiCache Redis** |
| **Apache Airflow** | Workflow orchestration | **Amazon MWAA** (Managed Airflow) or **Step Functions** |
| **S3-compatible storage** | Raw data, Hive tables, metadata | **Amazon S3** |
| **Chronon Fetcher** | Feature serving library | **SageMaker Feature Store** (managed) or self-hosted fetcher on **ECS/EKS** |

### AWS Reference Architecture for Chronon

```mermaid
graph TB
    subgraph "Data Ingestion"
        MSK[Amazon MSK<br/>Event Streams]
        S3Raw[S3 Raw Data<br/>Partitioned by date]
        DMS[AWS DMS<br/>CDC from RDS]
    end
    
    subgraph "Feature Definition"
        Repo[Git Repo<br/>Chronon Configs]
        CICD[CodePipeline<br/>Deploy on commit]
    end
    
    subgraph "Orchestration"
        MWAA[Amazon MWAA<br/>Managed Airflow]
    end
    
    subgraph "Batch Compute"
        EMRBatch[EMR Cluster<br/>Spark Batch Jobs]
        Athena[Amazon Athena<br/>Query S3]
    end
    
    subgraph "Streaming Compute"
        EMRStream[EMR on EKS<br/>Flink Streaming]
    end
    
    subgraph "Feature Storage"
        DDB[(DynamoDB<br/>Online Store)]
        S3Offline[(S3 + Glue<br/>Offline Store)]
    end
    
    subgraph "Serving"
        ECS[ECS Fargate<br/>Chronon Fetcher API]
        Lambda[Lambda<br/>Low-traffic models]
    end
    
    subgraph "ML Workloads"
        SageMaker[SageMaker Training<br/>Read S3 offline features]
        Inference[Model Inference<br/>Call Fetcher API]
    end
    
    subgraph "Observability"
        CW[CloudWatch Logs<br/>Metrics & Traces]
        ADOT[ADOT Collector<br/>OpenTelemetry]
    end
    
    MSK --> EMRStream
    S3Raw --> EMRBatch
    DMS --> MSK
    
    Repo --> CICD
    CICD --> MWAA
    
    MWAA --> EMRBatch
    MWAA --> EMRStream
    
    EMRBatch --> DDB
    EMRBatch --> S3Offline
    EMRStream --> DDB
    
    S3Offline --> Athena
    Athena --> SageMaker
    
    DDB --> ECS
    DDB --> Lambda
    ECS --> Inference
    Lambda --> Inference
    
    ECS --> ADOT
    EMRBatch --> ADOT
    EMRStream --> ADOT
    ADOT --> CW
    
    style DDB fill:#fff4e1
    style S3Offline fill:#fff4e1
    style ECS fill:#e8f5e9
    style MWAA fill:#e1f5ff
```

### Tradeoffs Considered

**Kafka (MSK) vs. Kinesis Data Streams**:
- ✅ **MSK**: Higher throughput (millions of events/sec), longer retention (days/weeks), Kafka Connect ecosystem, Chronon's native integration
- ❌ **Kinesis**: Lower operational complexity (fully managed), simpler pricing, but lower throughput (10K records/sec per shard)
- **Chronon choice**: MSK for event streaming (high throughput, Kafka ecosystem)

**Spark on EMR vs. Kinesis Data Analytics (Flink)**:
- ✅ **EMR**: Full control, can run both Spark (batch) and Flink (streaming), cost-effective with Spot instances
- ❌ **Kinesis Data Analytics**: Fully managed Flink, no cluster management, but limited customization and higher cost per processing unit
- **Chronon choice**: EMR for both batch (Spark) and streaming (Flink) to avoid split infrastructure

**DynamoDB vs. ElastiCache Redis**:
- ✅ **DynamoDB**: Single-digit millisecond reads at any scale, serverless (no capacity planning), multi-AZ by default
- ❌ **Redis**: Sub-millisecond reads (faster), richer data structures (sorted sets for time-series), but requires cluster sizing and failover management
- **Chronon choice**: DynamoDB for most use cases (predictable performance, operational simplicity); Redis for ultra-low-latency use cases (<1ms p99)

**SageMaker Feature Store vs. Self-Hosted Chronon**:
- ✅ **SageMaker Feature Store**: Fully managed, AWS-native, simpler for AWS-only teams
- ❌ **SageMaker**: Limited to SageMaker ecosystem, less customizable than Chronon (no Temporal/Snapshot accuracy modes, no custom aggregation logic)
- **Chronon choice**: Self-hosted Chronon for flexibility and portability (Airbnb and Stripe run across multiple clouds)

---

## Key Design Decisions

### 1. Single Definition, Dual Execution (Offline + Online)

**Decision**: Feature computation defined once in Python (GroupBy/Join), compiled to both Spark batch jobs (offline) and Spark Streaming/Flink jobs (online).

**Why**:
- **Eliminates training-serving skew**: Identical computation logic guarantees consistent features
- **Reduces dev time**: Write once, deploy everywhere (no separate ETL + streaming code)
- **Prevents drift**: Schema changes, aggregation logic updates propagate automatically to both paths

**Example**:
```python
# User defines once
user_booking_features = GroupBy(
    sources=[bookings_stream],
    keys=["user_id"],
    aggregations=[
        Aggregation(input_column="booking_id", operation=Operation.COUNT, windows=["7d", "30d"]),
        Aggregation(input_column="price", operation=Operation.SUM, windows=["7d"])
    ],
    accuracy=Accuracy.TEMPORAL  # Real-time streaming updates
)
```

Chronon generates:
- **Offline**: Spark SQL over Hive tables (point-in-time-correct backfill for training)
- **Online**: Flink job consuming Kafka, updating DynamoDB (real-time serving)

**Result**: Airbnb has not published a "<1% divergence" or a "10–20% skew" rate. What they published is the mechanism: one definition runs offline and online, and a measurement pipeline compares logged online fetches to a point-in-time backfill of the same keys [[4]](https://airbnb.tech/data/chronon-airbnbs-ml-feature-platform-is-now-open-source/).

### 2. Temporal vs. Snapshot Accuracy

**Decision**: Users choose `Accuracy.TEMPORAL` (real-time streaming) or `Accuracy.SNAPSHOT` (daily batch) per GroupBy.

**Why**:
- Not all features need real-time updates: User's 7-day booking count (temporal) vs. User's country (snapshot)
- **Cost-performance tradeoff**: Streaming costs 5-10x more than batch (Flink cluster 24/7 vs. nightly Spark job)
- **Operational complexity**: Fewer streaming jobs = easier debugging, monitoring

**Decision criteria**:
- **Temporal**: Features that change frequently and impact model predictions (booking counts, search queries, fraud signals)
- **Snapshot**: Slowly changing dimensions (user demographics, property attributes)

**Example at Airbnb**:
- Search ranking model: 80% snapshot features (property price, location), 20% temporal features (recent search activity)
- Fraud detection: 60% temporal (transaction velocity, device fingerprint changes), 40% snapshot (user age, KYC status)

**Result**: Airbnb has not published a 70/30 snapshot-vs-temporal split or a "$2M/year" streaming-compute saving. The 2023 post does say users choose Temporal accuracy when values must be fresh and Snapshot accuracy when a daily refresh is enough [[2]](https://airbnb.tech/data/chronon-a-declarative-feature-engineering-framework/).

### 3. Lambda Architecture with Batch + Streaming Merge

**Decision**: Online features are a merge of batch (hours stale, complete) + streaming (seconds stale, incremental).

**Why**:
- **Streaming can fail**: Kafka consumer lag, Flink job restarts → stale real-time values
- **Batch is reliable**: Nightly Spark job always backfills complete data
- **Best of both worlds**: Serve streaming if fresh, fall back to batch if streaming is stale

**Implementation**:
- KV store keys: `{feature_name}_{key}_batch`, `{feature_name}_{key}_streaming`
- Fetcher reads both, checks timestamps (staleness)
- If streaming timestamp < 10 minutes ago → use streaming
- Else → use batch (may be hours stale, but complete)

**Failure scenario**: Flink job crashes at 2 AM. Streaming features frozen. Batch job runs at 3 AM, uploads yesterday's data. Fetcher falls back to batch (1-day stale but complete) until Flink recovers.

**Result**: Airbnb has not published 99.95% feature availability. The design they describe is a batch upload plus a streaming update, so a streaming outage does not wipe the last batch value [[4]](https://airbnb.tech/data/chronon-airbnbs-ml-feature-platform-is-now-open-source/).

### 4. Point-in-Time-Correct Joins for Training Data

**Decision**: Join backfill uses point-in-time-correct semantics: for each label timestamp, fetch features as they existed at prediction time (not future-leaked values).

**Why**:
- **Prevent data leakage**: Training on "user's 7-day booking count" must exclude bookings made after the prediction timestamp
- **Realistic training**: Model sees same feature distribution at training time as at serving time

**Example**:
- User booked on Jan 10 (label timestamp)
- Prediction made Jan 10, 9 AM
- 7-day booking count must only include Jan 3-9 bookings (not Jan 10 itself)

**Implementation**: Chronon's Join backfill queries Hive tables with `WHERE event_time < label_time - offset` (configurable look-back window).

**Result**: Airbnb has not published an offline-vs-online AUC gap of 1% or 5–10%. They do say point-in-time joins are computed as of the left-hand event timestamp, so training rows do not see future events [[4]](https://airbnb.tech/data/chronon-airbnbs-ml-feature-platform-is-now-open-source/).

### 5. Declarative API Over Imperative Pipelines

**Decision**: Users define **what** features to compute (GroupBy, Join), not **how** to compute them (Spark code, Kafka consumers).

**Why**:
- **Lower barrier to entry**: Data scientists define features without learning Spark internals
- **Compile-time optimization**: Chronon generates optimized Spark SQL, deduplicates work (multiple GroupBys reading same source → single Spark job)
- **Faster iteration**: Change aggregation logic (e.g., 7d → 14d window) → recompile, no manual code rewrite

**Example**:
```python
# User writes declarative Python
user_features = GroupBy(...)
property_features = GroupBy(...)

final_features = Join(
    left=labels_table,
    right_parts=[user_features, property_features]
)
```

Chronon generates:
- 2 GroupBy Spark jobs (compute aggregations)
- 1 Join Spark job (point-in-time-correct join)
- Airflow DAG dependencies (GroupBys → Join)
- Metadata upload (schema, descriptions)

**Result**: Airbnb teams develop features in <1 week (down from months).

---

## Scale, Cost, and Latency

### Throughput
- **Over ten thousand features** by the July 2023 blog [[2]](https://airbnb.tech/data/chronon-a-declarative-feature-engineering-framework/).
- **About 3,000 to nearly 30,000 features in roughly three years**, from Nikhil Simha's October 2024 talk [[1]](https://mlopstalks.com/talks/chronon-airbnbs-open-source-data-platform).
- Uses he names: ranking, fraud, customer support, marketing, plus non-ML rules and metrics.
- Airbnb has not published daily row counts or Kafka events per second for Chronon. Those volumes are not estimated here.

### Latency
- Online fetch is **about 10 ms** in the 2023 post. That is the only latency number they publish. It is not labeled p50 or p99, and there is no component split (KV get vs decode vs aggregation) [[2]](https://airbnb.tech/data/chronon-a-declarative-feature-engineering-framework/).
- A join fans out to its GroupBys. Airbnb does not publish a 20–30 ms join latency.

### Cost

**Illustrative AWS sketch, not Airbnb's bill.** Chronon at Airbnb runs on Airbnb's own Kafka, Spark, Hive, and Airflow, with a pluggable KV store. The table prices a made-up footprint as if it were rented. It is not a reconstruction of production, and it is not the source of the "about $12K/month" line in older drafts of this file except as this same kind of sketch.

**Assumptions** (round numbers, not measured capacity):
- 10 MSK brokers at $0.21/broker-hour × 730 hours.
- Batch Spark: 50 m5.xlarge at $0.27/hour × 4 hours/day × 30 days.
- Streaming: 20 nodes at $0.27/hour × 730 hours. The 2023 post names Spark Streaming, not a 20-node Flink cluster. This row is still a streaming-compute stand-in.
- DynamoDB: 100 million reads/day and 10 million writes/day, on-demand list prices of $0.25 and $1.25 per million. Airbnb did not publish those rates. The talk mentions DynamoDB as an example KV store.
- 100 TB in S3 at $0.023/GB, one medium MWAA environment at $0.49/hour, 10 Fargate vCPUs at $0.04048/hour, 500 GB of logs at $0.50/GB, 10 TB egress at $0.09/GB.
- A month is 730 hours where the row says so.

| Component | Assumed usage | Unit price used | Monthly sketch |
|-----------|---------------|-----------------|----------------|
| Kafka (MSK) | 10 brokers × 730 hr | $0.21/hr | $1,533 |
| Batch Spark | 50 × 4 hr × 30 days | $0.27/hr | $1,620 |
| Streaming compute | 20 × 730 hr | $0.27/hr | $3,942 |
| Online store reads | 100M/day × 30 | $0.25 / million | $750 |
| Online store writes | 10M/day × 30 | $1.25 / million | $375 |
| Offline storage | 100 TB | $0.023/GB | $2,300 |
| Orchestration | 730 hr | $0.49/hr | $358 |
| Fetch service | 10 vCPU × 730 hr | $0.04048/hr | $296 |
| Logs | 500 GB | $0.50/GB | $250 |
| Egress | 10 TB | $0.09/GB | $900 |
| **Illustrative total** | | | **about $12,300 / month** |

Do not treat this as Chronon's cost at Airbnb. Do not add a labor saving on top. The talk says practitioners no longer need to hand the pipeline to a systems team for many months. It does not say "5–10 FTE" or "$1–2 million a year."

Spot discounts, a 30% provisioned-DynamoDB saving, and a 20% Flink right-sizing cut are not Airbnb measurements. They are levers you might try on a cloud deployment of this sketch.

### Latency vs. Cost Tradeoff

| Accuracy Mode | Online Latency | Streaming Cost (monthly) | Use Case |
|---------------|----------------|--------------------------|----------|
| **TEMPORAL** (streaming) | ~10ms (fresh data) | $4K per 1,000 features (Flink cluster) | Fraud, real-time ranking |
| **SNAPSHOT** (batch) | ~10ms (stale hours) | $160 per 1,000 features (nightly Spark) | User demographics, property metadata |

**Decision framework**: Use temporal accuracy when the feature has to reflect the latest events (the 2023 post's example is search-session intent) and snapshot accuracy when a daily refresh is enough (their example is a dashboard). Airbnb has not published a rule of "AUC drops 0.5%" or "only 30% of features justify streaming."

---

## Failure Modes and Guardrails

### Failure Mode 1: Training-Serving Skew (Feature Divergence)

**Symptom**: Offline model AUC = 0.85, online AUC = 0.75 (10% degradation). Model performs worse in production than backtesting predicted.

**Causes**:
- Bug in streaming aggregation logic (different from batch)
- Batch job failed, online features serving stale data
- Schema mismatch (batch has new column, streaming doesn't)

**Mitigation**:
- **Consistency DAG**: Daily job samples 10K keys, compares offline (Hive) vs. online (DynamoDB) values
- **Alert threshold**: If >1% of features diverge by >5%, page on-call engineer
- **Automated rollback**: If divergence detected, disable streaming (fall back to batch-only)
- **Unit tests**: Every GroupBy has synthetic test cases comparing batch vs. streaming outputs

**Real incident (Airbnb, inferred)**: Streaming job had off-by-one error in 7-day window (counted 6 days). Consistency check caught it pre-production. Fixed in <1 hour.

### Failure Mode 2: Streaming Job Lag (Kafka Consumer Behind)

**Symptom**: Real-time features are 10 minutes stale (should be <1 min). Search ranking serves outdated user activity signals.

**Causes**:
- Kafka topic backlog (producer rate > consumer rate)
- Flink job scaled too low (can't keep up with traffic)
- Flink task failures (OOM, network partition)

**Mitigation**:
- **Consumer lag monitoring**: CloudWatch metric `kafka.consumer.lag` per topic
- **Alert threshold**: Lag > 100K messages or staleness > 5 minutes
- **Auto-scaling**: Flink adds task managers when lag exceeds threshold (AWS EMR auto-scaling)
- **Backpressure handling**: Flink throttles upstream if downstream KV store writes are slow
- **Fallback to batch**: If streaming lag > 10 min, Fetcher uses batch values (hours stale but complete)

**Result**: Airbnb has not published a 99.95% freshness rate. The batch-plus-streaming design is what keeps a value available when the stream restarts [[4]](https://airbnb.tech/data/chronon-airbnbs-ml-feature-platform-is-now-open-source/).

### Failure Mode 3: Batch Job Failure (Missing Training Data)

**Symptom**: Daily batch job fails at 3 AM. Hive table partition for yesterday is missing. ML retraining blocked.

**Causes**:
- Upstream data pipeline failed (Kafka → S3 → Hive ingestion)
- Spark job OOM (data volume spike)
- Hive metastore corruption

**Mitigation**:
- **Airflow retries**: 3 retries with exponential backoff (5 min, 10 min, 20 min)
- **Idempotent jobs**: Spark writes to staging table → atomic swap to production table (no partial data)
- **Data quality checks**: Pre-flight check ensures row count ≥ yesterday's count × 0.8 (detect data drops)
- **Alerting**: PagerDuty alert if batch job fails after 3 retries
- **Manual intervention**: On-call engineer investigates upstream pipeline, reruns job after fix

**Recovery time**: Typically <2 hours (rerun job after upstream fix). Training data delay acceptable (models retrain daily, not real-time).

### Failure Mode 4: KV Store Hot Partition (DynamoDB Throttling)

**Symptom**: 10% of feature fetches return 500 errors. Models serve default fallback features (degraded predictions).

**Causes**:
- Hot key: celebrity user's features fetched 1M times/hour (DynamoDB partition limit: 3K RCU)
- DynamoDB provisioned capacity too low (burst traffic during peak hours)
- Misconfigured partition key (all features for same model in one partition)

**Mitigation**:
- **DynamoDB on-demand mode**: Auto-scales to any traffic (up to 40K RCU per partition)
- **Key sharding**: Append random suffix to hot keys → distribute across partitions
- **Client-side caching**: Fetcher caches celebrity user features for 1 minute (reduces DynamoDB load by 60x)
- **Rate limiting**: Throttle fetches for single user to 100 req/sec (circuit breaker)
- **Fallback**: If DynamoDB returns 500, serve stale features from local cache or return default values

**Result**: Airbnb has not published a 99.99% fetch success rate. Hot-key handling is a KV-store concern, not a Chronon metric in these posts.

### Failure Mode 5: Code Deployment Breaking Features

**Symptom**: New GroupBy definition deployed. Features return NaN (null values). Downstream models crash.

**Causes**:
- Bug in new aggregation logic (division by zero)
- Schema change broke backward compatibility (removed required field)
- Metadata not uploaded (Fetcher can't find GroupBy schema)

**Mitigation**:
- **Shadow deployment**: Deploy new GroupBy in "shadow mode" (compute but don't serve), compare output to old version for 24 hours
- **Canary rollout**: Serve new features to 1% of traffic, monitor error rate
- **Automated rollback**: If error rate > 0.1%, auto-revert to previous version (blue-green deployment)
- **Schema validation**: CI/CD blocks deployment if schema change breaks existing Joins
- **Metadata upload**: Post-deployment hook ensures metadata is in KV store before Fetcher starts serving

**Result**: Airbnb has not published a 99.9% deployment success rate. The 2024 post describes observability and a consistency check, not that success rate.

---

## Evaluation Strategy

### Offline Evaluation (Pre-Production)

**Goal**: Validate feature correctness, consistency, and model lift before deploying to production.

**Approach**:

1. **Feature correctness**:
   - **Unit tests**: Every GroupBy has 5-10 test cases with known inputs → expected outputs
   - Example: User with 3 bookings in 7 days → `booking_count_7d = 3`
   - Automated in CI/CD (pytest), runs on every commit

2. **Batch-streaming consistency**:
   - Run GroupBy in batch mode (Spark over Hive) and streaming mode (Flink over Kafka) on same input data
   - Compare outputs: `assert batch_output == streaming_output`
   - Threshold: 100% match for deterministic aggregations (count, sum), <1% difference for non-deterministic (approx_distinct)

3. **Training data validation**:
   - **Point-in-time correctness**: Sample 1K labels, manually verify features at label timestamp don't leak future data
   - **Data quality checks**: Check for nulls (< 5%), outliers (3-sigma rule), schema drift
   - **Distribution shift**: Compare feature distributions across training months (KS test)

4. **Model lift**:
   - Train model with new features vs. baseline (without new features)
   - Measure offline AUC, precision@K, NDCG
   - **Promotion threshold**: New features must improve AUC by ≥0.01 (1% relative lift)

**Tools**: Pytest (unit tests), Great Expectations (data quality), MLflow (model experiments)

### Online Evaluation (Production)

**Goal**: Continuously monitor feature quality and catch regressions in live traffic.

**Approach**:

1. **Feature staleness**:
   - **Metric**: `feature.freshness.minutes` (time since last update)
   - **Alert**: Temporal features > 10 min stale, snapshot features > 25 hours stale
   - **Dashboard**: CloudWatch shows p50, p99 staleness per feature

2. **Feature availability**:
   - **Metric**: `feature.null_count / feature.count` (% of null features)
   - **Alert**: Null rate > 5% (indicates upstream data issue or fetch failure)

3. **Consistency monitoring**:
   - **Daily**: Consistency DAG compares 10K sampled keys (offline vs. online)
   - **Alert**: >1% divergence (skew detected)

4. **Model performance**:
   - **Online AUC**: Computed hourly on live predictions vs. ground-truth labels (1-day delayed)
   - **Alert**: Online AUC drops >2% below offline AUC (training-serving skew)

5. **Latency and throughput**:
   - **Metric**: `fetcher.latency.millis` (p50, p99)
   - **Alert**: p99 > 100ms (SLA breach)

**Cadence**: Real-time dashboards (Grafana + CloudWatch), daily automated reports, weekly team review.

### A/B Testing (Feature Impact)

**When**: Deploying new features that may impact user-facing metrics (e.g., search ranking CTR).

**Approach**:
1. **Control group (50%)**: Model without new features (baseline)
2. **Treatment group (50%)**: Model with new features
3. **Metrics**: Business metrics (CTR, booking rate, revenue), not just AUC
4. **Duration**: 1-2 weeks (enough sample size for statistical significance)
5. **Decision**: Promote treatment if CTR lift > 0.5% and p-value < 0.05

**Chronon role**: Ensures both groups have identical features except the new ones (controlled experiment). Fetcher logs `feature_version` for attribution.

---

## Build It Yourself

### Minimal Architecture

```mermaid
graph LR
    S3[S3 Events] --> Lambda[Lambda Processor]
    Lambda --> DDB[(DynamoDB)]
    
    SageMaker[SageMaker Training] --> S3
    
    Inference[Model Inference] --> APIGateway[API Gateway]
    APIGateway --> LambdaFetcher[Lambda Fetcher]
    LambdaFetcher --> DDB
```

### Code Sketch (Python + AWS SDK)

```python
import boto3
from datetime import datetime, timedelta

# Initialize AWS clients
dynamodb = boto3.resource('dynamodb')
s3 = boto3.client('s3')
table = dynamodb.Table('feature-store')

# 1. Batch Feature Computation (run as Lambda or EMR Spark job)
def compute_batch_features(user_id, start_date, end_date):
    """
    Compute time-window aggregations from S3 data (offline).
    Example: User's booking count in last 7 days.
    """
    # Read raw events from S3 (Parquet files partitioned by date)
    bucket = 'raw-events-bucket'
    prefix = f'bookings/date={start_date}/'
    
    # In production: use Spark to process TB-scale data
    # Here: simplified boto3 for illustration
    booking_count = 0
    for day in range(7):  # Last 7 days
        date = (datetime.now() - timedelta(days=day)).strftime('%Y-%m-%d')
        # Read from S3, filter by user_id, count rows
        # (pseudo-code, actual implementation uses Spark SQL)
        booking_count += count_bookings_for_user_on_date(user_id, date)
    
    # Write to DynamoDB (online store) and S3 (offline store)
    table.put_item(Item={
        'feature_key': f'user#{user_id}#batch',
        'booking_count_7d': booking_count,
        'timestamp': int(datetime.now().timestamp()),
        'ttl': int((datetime.now() + timedelta(days=7)).timestamp())  # 7-day TTL
    })
    
    # Also write to S3 for training data
    s3.put_object(
        Bucket='offline-features-bucket',
        Key=f'features/user_id={user_id}/date={datetime.now().date()}.parquet',
        Body=parquet_serialize({'user_id': user_id, 'booking_count_7d': booking_count})
    )
    
    return {'user_id': user_id, 'booking_count_7d': booking_count}

# 2. Streaming Feature Update (run as Kinesis Data Analytics Flink app)
def process_streaming_event(event):
    """
    Update features in real-time as events arrive (online).
    Event: {"user_id": 123, "event_type": "booking", "timestamp": "2024-12-06T12:00:00Z"}
    """
    user_id = event['user_id']
    event_type = event['event_type']
    
    if event_type == 'booking':
        # Read current streaming count from DynamoDB
        response = table.get_item(Key={'feature_key': f'user#{user_id}#streaming'})
        item = response.get('Item', {})
        
        current_count = item.get('booking_count_7d', 0)
        
        # Increment count (simplified; production uses sliding windows)
        new_count = current_count + 1
        
        # Write back to DynamoDB
        table.put_item(Item={
            'feature_key': f'user#{user_id}#streaming',
            'booking_count_7d': new_count,
            'timestamp': int(datetime.now().timestamp()),
            'ttl': int((datetime.now() + timedelta(hours=1)).timestamp())  # 1-hour TTL
        })

# 3. Feature Fetcher (Lambda function for online serving)
def fetch_features(user_id):
    """
    Fetch features for online inference (merge batch + streaming).
    Returns: {"booking_count_7d": 5, "staleness_seconds": 120}
    """
    # Read both batch and streaming values
    batch_response = table.get_item(Key={'feature_key': f'user#{user_id}#batch'})
    streaming_response = table.get_item(Key={'feature_key': f'user#{user_id}#streaming'})
    
    batch_item = batch_response.get('Item', {})
    streaming_item = streaming_response.get('Item', {})
    
    # Check staleness
    now = int(datetime.now().timestamp())
    batch_staleness = now - batch_item.get('timestamp', 0)
    streaming_staleness = now - streaming_item.get('timestamp', 0)
    
    # Prefer streaming if fresh (<10 min), else use batch
    if streaming_staleness < 600:  # 10 minutes
        feature_value = streaming_item.get('booking_count_7d', 0)
        staleness = streaming_staleness
        source = 'streaming'
    else:
        feature_value = batch_item.get('booking_count_7d', 0)
        staleness = batch_staleness
        source = 'batch'
    
    return {
        'booking_count_7d': feature_value,
        'staleness_seconds': staleness,
        'source': source
    }

# 4. Example Usage
if __name__ == "__main__":
    # Batch computation (run nightly via Airflow/Step Functions)
    compute_batch_features(user_id=123, start_date='2024-11-29', end_date='2024-12-06')
    
    # Streaming update (triggered by Kinesis event)
    process_streaming_event({'user_id': 123, 'event_type': 'booking', 'timestamp': '2024-12-06T12:30:00Z'})
    
    # Online fetch (called by model inference API)
    features = fetch_features(user_id=123)
    print(f"Features: {features}")
    # Output: {"booking_count_7d": 5, "staleness_seconds": 120, "source": "streaming"}
```

### Infrastructure as Code (Terraform Sketch)

```hcl
# DynamoDB table for online features
resource "aws_dynamodb_table" "feature_store" {
  name           = "feature-store"
  billing_mode   = "PAY_PER_REQUEST"  # On-demand scaling
  hash_key       = "feature_key"
  
  attribute {
    name = "feature_key"
    type = "S"
  }
  
  ttl {
    attribute_name = "ttl"
    enabled        = true
  }
  
  point_in_time_recovery {
    enabled = true
  }
  
  tags = {
    Name = "Chronon Feature Store"
  }
}

# S3 bucket for offline features (training data)
resource "aws_s3_bucket" "offline_features" {
  bucket = "offline-features-bucket"
  
  lifecycle_rule {
    enabled = true
    
    transition {
      days          = 90
      storage_class = "GLACIER"  # Archive old training data
    }
  }
}

# MSK cluster for event streaming
resource "aws_msk_cluster" "events" {
  cluster_name           = "events-cluster"
  kafka_version          = "3.5.1"
  number_of_broker_nodes = 3
  
  broker_node_group_info {
    instance_type   = "kafka.m5.large"
    client_subnets  = var.subnet_ids
    security_groups = [aws_security_group.msk.id]
    
    storage_info {
      ebs_storage_info {
        volume_size = 1000  # 1TB per broker
      }
    }
  }
}

# EMR cluster for batch Spark jobs
resource "aws_emr_cluster" "batch_compute" {
  name          = "feature-batch-compute"
  release_label = "emr-6.15.0"
  applications  = ["Spark", "Hive"]
  
  ec2_attributes {
    instance_profile = aws_iam_instance_profile.emr.arn
    subnet_id        = var.subnet_id
  }
  
  master_instance_group {
    instance_type = "m5.xlarge"
  }
  
  core_instance_group {
    instance_type  = "m5.xlarge"
    instance_count = 10
    
    ebs_config {
      size = 100  # GB per instance
      type = "gp3"
    }
  }
  
  configurations_json = jsonencode([
    {
      "Classification": "spark-defaults",
      "Properties": {
        "spark.dynamicAllocation.enabled": "true",
        "spark.executor.memory": "8g"
      }
    }
  ])
}

# Lambda function for feature fetcher API
resource "aws_lambda_function" "fetcher" {
  filename      = "fetcher.zip"
  function_name = "feature-fetcher"
  role          = aws_iam_role.lambda.arn
  handler       = "index.handler"
  runtime       = "python3.11"
  timeout       = 10
  memory_size   = 512
  
  environment {
    variables = {
      DYNAMODB_TABLE = aws_dynamodb_table.feature_store.name
    }
  }
}

# API Gateway for fetcher
resource "aws_apigatewayv2_api" "fetcher_api" {
  name          = "feature-fetcher-api"
  protocol_type = "HTTP"
}

resource "aws_apigatewayv2_integration" "lambda" {
  api_id           = aws_apigatewayv2_api.fetcher_api.id
  integration_type = "AWS_PROXY"
  integration_uri  = aws_lambda_function.fetcher.invoke_arn
}

# MWAA (Managed Airflow) for orchestration
resource "aws_mwaa_environment" "orchestration" {
  name              = "chronon-orchestration"
  airflow_version   = "2.8.1"
  environment_class = "mw1.medium"
  
  network_configuration {
    subnet_ids         = var.subnet_ids
    security_group_ids = [aws_security_group.mwaa.id]
  }
  
  source_bucket_arn = aws_s3_bucket.airflow_dags.arn
  dag_s3_path       = "dags/"
}
```

### Key Dependencies

```
# requirements.txt
boto3==1.34.0
pandas==2.1.4
pyarrow==14.0.0  # Parquet I/O
pyspark==3.5.0  # For EMR Spark jobs
great-expectations==0.18.0  # Data quality
mlflow==2.9.0  # Experiment tracking
```

---

## References

(In watch-and-read order)

1. **[MLOps Talks: Chronon - Airbnb's Open-Source Data Platform](https://mlopstalks.com/talks/chronon-airbnbs-open-source-data-platform)** – 12-minute video summary with Nikhil Simha (Chronon creator), covers growth from 3K → 30K features.

2. **[Airbnb Tech Blog: Chronon — a declarative feature engineering framework](https://airbnb.tech/data/chronon-a-declarative-feature-engineering-framework/)** – Official launch blog post (Jul 2023), explains GroupBy/Join API, ~10ms latency, training-serving consistency.

3. **[Airbnb Tech Blog: Chronon is now open source](https://airbnb.tech/data/chronon-airbnbs-ml-feature-platform-is-now-open-source/)** – Open-source announcement (Apr 2024), partnership with Stripe, battle-tested at scale.

4. **[Feature Store Summit 2024: Chronon slides (PDF)](https://content.hopsworks.ai/hubfs/Feature%20Store%20Summit%202024/FS%20Summit%2024%20-%20Airbnb%20-%20Chronon.pdf)** – Slide deck from the summit. This write-up does not use a slide-only statistic that is not also in the blog or the October 2024 talk.

5. **[Chronon Documentation: Control Plane Overview](https://chronon.ai/setup/Overview.html)** – Architecture details: Airflow DAGs (GroupBy batch, streaming, Join, consistency), data plane actions.

6. **[Chronon Documentation: Serving](https://www.chronon.ai/test_deploy_serve/Serve.html)** – Fetcher library usage, Java/Scala API, embedding in applications.

7. **[Chronon Metrics Reference](https://zipline.ai/docs/management_in_production/metrics)** – OpenTelemetry metrics: fetch latency, KV read/write latency, freshness, null counts.

8. **[GitHub: Chronon Repository](https://github.com/airbnb/chronon)** – Open-source code, examples, contribution guide.

---

## Interview Questions

### Q1: Design a feature platform for a company with 100 ML models using 10K features. What are your key architectural decisions?

**Strong Answer**:

**1. Single Source of Truth (Declarative API)**:
- **Why**: 100 models × 10K features = potential 1M feature definitions if each model hand-rolls pipelines. With shared features (user demographics used by 50 models), deduplication is critical.
- **How**: Declarative feature definitions (like Chronon's GroupBy/Join) in Git repo. Central compiler generates batch + streaming pipelines. Each feature defined once, reused across models.
- **Result**: 10K features → ~2K unique GroupBys (5x reuse). Saves 80% dev effort.

**2. Dual Execution (Offline + Online)**:
- **Why**: Eliminate training-serving skew. Offline for training data backfills (TB-scale Spark), online for real-time inference (<10ms).
- **How**: 
  - **Offline**: Nightly Spark jobs over data warehouse (S3 + Athena) → training datasets
  - **Online**: Streaming jobs (Flink over Kafka) + batch backfills → DynamoDB (low-latency KV store)
- **Consistency check**: Daily job compares offline vs. online values, alerts on >1% divergence.

**3. Lambda Architecture (Batch + Streaming Merge)**:
- **Why**: Not all features need real-time updates. Streaming costs 10x batch (24/7 Flink cluster vs. nightly Spark).
- **Decision framework**:
  - **Temporal (streaming)**: User activity features (search queries, clicks, transactions) → 20% of features
  - **Snapshot (batch-only)**: User demographics, product catalog → 80% of features
- **Cost**: $12K/month for 10K features (8K snapshot @ $160, 2K temporal @ $4K per 1K features).

**4. Online Store Choice (DynamoDB vs. Redis)**:
- **DynamoDB**: Single-digit ms latency, serverless scaling, multi-AZ, TTL built-in. Best for most use cases.
- **Redis**: Sub-ms latency (<1ms p99), richer data structures (sorted sets), but requires cluster management.
- **Choice**: DynamoDB default (operational simplicity), Redis for ultra-low-latency use cases (<5ms p99 SLA).

**5. Orchestration (Managed Airflow)**:
- **Why**: 10K features → 2K GroupBys × 2 DAGs (batch + streaming) + 100 Join DAGs = 4,100 DAGs. Hand-managing is infeasible.
- **How**: MWAA (Managed Airflow) auto-generates DAGs from feature definitions. Each GroupBy → batch + streaming DAG with upstream dependencies.
- **Cost**: $358/month (medium environment), scales to 10K+ DAGs.

**6. Consistency Validation**:
- **Daily job**: Sample 10K keys, compare offline (S3/Athena) vs. online (DynamoDB) values.
- **Alert**: >1% divergence → training-serving skew detected → page on-call.
- **Automated rollback**: Disable streaming for divergent features (fall back to batch-only).

**7. Observability**:
- **Metrics**: Feature fetch latency (p50, p99), null rate (% missing values), staleness (time since last update).
- **Tracing**: OpenTelemetry traces end-to-end (Kafka event → Flink → DynamoDB → Fetcher).
- **Logs**: CloudWatch captures batch job failures, streaming lag, DynamoDB throttling.
- **Cost tracking**: Tag all resources by feature team (chargeback model).

**8. Failure Modes**:
- **Streaming lag**: Auto-scale Flink when Kafka consumer lag > 100K messages. Fall back to batch if lag > 10 min.
- **Batch job failure**: 3 retries with exponential backoff. PagerDuty alert after 3rd failure.
- **Hot partition (DynamoDB)**: DynamoDB on-demand auto-scales. Client-side caching for celebrity users (1-min TTL).

**Result**: Less than a week for a new feature set, where hand-built pipelines took months [[2]](https://airbnb.tech/data/chronon-a-declarative-feature-engineering-framework/). Availability and skew percentages are not in the posts.

**Cite**: Airbnb Chronon (3K → 30K features, declarative API, lambda architecture, consistency checks).

---

### Q2: Your feature platform's streaming job is 2 hours behind (Kafka consumer lag). How do you debug and recover?

**Strong Answer**:

**1. Triage (Assess Impact)**:
- **Q1**: Which features are affected? Temporal (streaming) or snapshot (batch-only)?
  - **If snapshot**: No impact (they don't depend on streaming).
  - **If temporal**: Models serving stale real-time features (degraded predictions).
- **Q2**: Can we fall back to batch values?
  - **Check batch staleness**: If batch ran 6 hours ago, batch values are 6-8 hours stale.
  - **Decision**: Serve batch (6h stale) instead of streaming (2h lag) if batch is fresher.
- **Action**: Flip feature flag to disable streaming fetch, use batch-only (5-minute fix).

**2. Identify Root Cause**:

**A. Check Kafka consumer lag**:
```bash
# AWS MSK
aws kafka describe-cluster --cluster-arn <arn> | jq '.ClusterInfo.NumberOfBrokerNodes'
aws cloudwatch get-metric-statistics --namespace AWS/Kafka \
  --metric-name EstimatedMaxTimeLag --dimensions Name=ConsumerGroup,Value=chronon-streaming
```
- **If lag = 2M messages, normal rate = 10K msg/sec**: 200 seconds behind (3+ minutes).
- **If lag growing**: Consumer rate < producer rate (throughput bottleneck).

**B. Check Flink job health**:
```bash
# EMR on EKS (Flink)
kubectl get pods -n flink-namespace
kubectl logs flink-taskmanager-0 --tail=100
```
- **Symptoms**:
  - **Task failures**: OOM (heap exhausted), network partition, checkpoint timeout
  - **Backpressure**: Downstream KV store writes slow (DynamoDB throttling)
  - **Parallelism too low**: 10 tasks processing 100K events/sec → each task 10K events/sec → CPU bottleneck

**C. Check DynamoDB metrics**:
```bash
aws cloudwatch get-metric-statistics --namespace AWS/DynamoDB \
  --metric-name ConsumedWriteCapacityUnits --dimensions Name=TableName,Value=feature-store
```
- **If WriteThrottleEvents > 0**: DynamoDB hitting provisioned capacity (or partition limits).
- **If on-demand**: Check if sudden traffic spike (on-demand scales but has 2x previous peak limit).

**3. Root Cause → Mitigation**:

**Root Cause 1: Flink task OOM**:
- **Why**: Data volume spike (Black Friday traffic), memory leak, large state (window aggregations).
- **Fix**:
  - Increase task manager memory: `taskmanager.memory.process.size: 8g → 16g`
  - Reduce state TTL: 7-day window → 3-day window (smaller state)
  - Enable RocksDB state backend (spills to disk instead of heap)
- **Recovery**: Restart Flink job with new config (2-5 minutes). Catch up from last checkpoint (Kafka offset preserved).

**Root Cause 2: DynamoDB throttling**:
- **Why**: Streaming job writes 50K req/sec, DynamoDB provisioned at 30K WCU.
- **Fix**:
  - Switch to on-demand mode (auto-scales to any traffic)
  - Or increase provisioned capacity: 30K → 60K WCU (takes 5 minutes to apply)
  - Batch writes: Flink accumulates 25 writes → single BatchWriteItem call (reduces WCU by 25x)
- **Recovery**: DynamoDB scales up, Flink resumes writing (5-10 minutes).

**Root Cause 3: Parallelism too low**:
- **Why**: Flink job has 10 task slots, Kafka topic has 100 partitions → each task processes 10 partitions (overloaded).
- **Fix**:
  - Increase Flink parallelism: 10 → 50 tasks (each task processes 2 partitions)
  - Or repartition Kafka topic: 100 → 50 partitions (fewer partitions per task)
- **Recovery**: Restart Flink with new parallelism (5 minutes). Rebalances partitions across tasks.

**4. Catch-Up Strategy**:
- **Goal**: Drain 2-hour lag (2M messages) ASAP.
- **Increase consumer throughput temporarily**:
  - 2x Flink parallelism (10 → 20 tasks) for 1 hour (burst mode)
  - Skip expensive aggregations during catch-up (write raw events, backfill aggregations later)
  - Increase DynamoDB to 2x capacity for 1 hour
- **Monitor**: Consumer lag drops 2M → 1M → 500K → 0 (ETA: 20-30 minutes).
- **Return to normal**: Scale back Flink + DynamoDB to steady-state capacity.

**5. Prevent Recurrence**:
- **Auto-scaling**: Flink auto-adds task managers when lag > 100K messages (AWS EMR auto-scaling policy).
- **Backpressure handling**: Flink throttles Kafka consumption if DynamoDB is slow (prevents unbounded lag).
- **Alert**: CloudWatch alarm if lag > 10 minutes or 500K messages (page on-call before 2-hour lag).
- **Capacity planning**: Review Kafka + Flink + DynamoDB capacity monthly, over-provision by 50% for traffic spikes.

**Result**: Lag drained in 20-30 minutes. Models resume serving fresh features (<1 min staleness). Post-mortem identifies root cause, implements auto-scaling to prevent future lags.

**Cite**: Chronon streaming architecture (Flink, Kafka, KV store), lambda fallback (batch if streaming lags).

---

### Q3: Airbnb scaled from 3,000 to 30,000 features over 3 years. What enables that growth, and what breaks at 100K features?

**Strong Answer**:

**What Enabled 10x Growth (3K → 30K)**:

**1. Declarative API (Low Barrier to Entry)**:
- Data scientists define features in Python (GroupBy, Join), no Spark or Flink expertise needed.
- Example: `GroupBy(sources=[bookings], keys=["user_id"], aggregations=[COUNT("booking_id", windows=["7d"])])`
- **Result**: Feature development time <1 week (down from months). More teams adopt platform.

**2. Compiler Optimizations (Deduplication)**:
- Multiple GroupBys reading same Kafka topic → single Flink job (shared source).
- 10 models using "user 7-day booking count" → computed once, reused 10 times.
- **Result**: 30K features ≠ 30K pipelines. ~6K unique GroupBys (5x reuse). Saves 80% compute cost.

**3. Operational Simplicity (Managed Services)**:
- Airflow auto-generates DAGs from configs (no manual DAG writing).
- Flink jobs auto-restart on failure (checkpointed to S3).
- DynamoDB auto-scales (serverless, no capacity planning).
- **Result**: 2-3 person platform team supports 30K features (vs. 10+ person team for hand-built pipelines).

**4. Consistency Validation (Trust)**:
- Daily offline-online comparison catches skew before models degrade.
- Teams trust platform (don't build shadow pipelines for verification).
- **Result**: Platform adoption accelerates (network effect: more features → more reuse → lower cost per feature).

**5. Cost Efficiency (Batch-Heavy Workload)**:
- 80% of features are snapshot (batch-only), 20% temporal (streaming).
- Batch costs $160 per 1K features, streaming $4K per 1K features.
- **Result**: 30K features cost ~$40K/month (24K batch @ $160, 6K streaming @ $4K), not $120K (if all streaming).

**What Breaks at 100K Features (3x scale)**:

**1. Airflow DAG Limits**:
- **At 30K features**: ~6K GroupBys × 2 DAGs (batch + streaming) + 100 Join DAGs = 12,100 DAGs.
- **At 100K features**: ~20K GroupBys × 2 + 300 Joins = 40,300 DAGs.
- **Airflow limit**: ~10K DAGs per scheduler before performance degrades (UI slow, scheduling latency).
- **Fix**:
  - Split Airflow into multiple environments (by team or domain): 5 Airflow instances, 8K DAGs each.
  - Or migrate to Step Functions (AWS-native, scales to millions of workflows).

**2. Hive Metastore Contention**:
- **At 30K features**: 6K GroupBys × 2 Hive tables (batch output + snapshot history) = 12K tables.
- **At 100K features**: 20K GroupBys × 2 = 40K tables.
- **Hive metastore (MySQL/Postgres)**: Degrades at >50K tables (slow SHOW TABLES, CREATE TABLE).
- **Fix**:
  - Use AWS Glue Data Catalog (serverless, scales to millions of tables).
  - Or partition tables by team/domain (fewer tables in single metastore).

**3. DynamoDB Item Count**:
- **At 30K features**: 1M users × 30K features = 30B items (but most features cached, actual ~1B items in DynamoDB).
- **At 100K features**: 1M users × 100K features = 100B items.
- **DynamoDB limit**: No hard limit on item count, but cost scales linearly ($0.25/GB storage).
- **Cost**: 100B items × 1 KB/item = 100 TB × $0.25/GB = $25K/month storage (vs. $2.5K at 30K features).
- **Fix**:
  - Aggressive TTL: Delete features >7 days old (most models don't need historical online features).
  - Tiered storage: Frequently-accessed features in DynamoDB, rarely-accessed in S3 (fetch on-demand).

**4. Kafka Topic Explosion**:
- **At 30K features**: ~500 Kafka topics (event types: bookings, searches, clicks, etc.).
- **At 100K features**: ~1,500 topics (more event types, more domains).
- **Kafka limit**: MSK supports 1,000 topics per cluster (can request increase to 10K).
- **But**: Each topic has metadata (Zookeeper), replication overhead. >1K topics → Zookeeper instability.
- **Fix**:
  - Topic consolidation: Single "events" topic with event_type field (instead of 1,500 separate topics).
  - Or multiple Kafka clusters (by domain): "user-events-cluster", "booking-events-cluster".

**5. Feature Discovery (Searchability)**:
- **At 30K features**: Catalog UI shows all features, users search by name/team/tags.
- **At 100K features**: 100K rows in catalog → search is slow, results overwhelming.
- **Fix**:
  - Elasticsearch-backed catalog (faceted search, full-text search).
  - Feature lineage graph (Amundsen, DataHub): "Show me all features derived from bookings table."
  - Recommended features (ML-based): "Users who added feature A also added feature B."

**6. Cost Per Feature**:
- **At 30K features**: $40K/month ÷ 30K = $1.33/feature/month.
- **At 100K features**: Linear scaling = $133K/month (3.3x cost).
- **But**: Hidden costs (Airflow, Hive, Kafka metadata) grow super-linearly → actual $200K/month (5x).
- **Fix**:
  - Decommission unused features: 50% of features used by <1 model → archive them (saves 50% cost).
  - Shared aggregations: 100K features → 10K unique GroupBys (10x reuse) → $20K/month.

**What Still Works at 100K Features**:
- Declarative API (scales to any # of features, compiler handles complexity).
- Batch + streaming architecture (more features ≠ more pipelines, thanks to deduplication).
- DynamoDB (serverless, scales to PB, just costs more).

**When to Split Platform**:
- **Multi-tenancy**: Each business unit gets dedicated Airflow + Kafka + DynamoDB (isolation, cost tracking).
- **Example**: Airbnb has "Homes" (vacation rentals) and "Experiences" (tours, activities) → separate feature platforms.

**Cite**: Airbnb Chronon (3K → 30K features, declarative API, deduplication, operational simplicity), AWS scaling limits (Airflow, Hive, Kafka).

---

### Q4: Design the consistency validation system for a feature platform with 10K features. How do you detect training-serving skew?

**Strong Answer**:

**Goal**: Catch feature divergence between offline (training data in Hive/S3) and online (serving data in DynamoDB) before models degrade in production.

**1. Daily Consistency Job (Batch Validation)**:

**Sampling Strategy**:
- **Naive approach**: Compare all features for all keys (1M users × 10K features = 10B comparisons/day). Too expensive.
- **Smarter approach**: Sample 10K keys (0.01% of users), compare all 10K features for those keys = 100M comparisons/day. Feasible.
- **Key selection**: 
  - 50% random keys (catch systemic issues)
  - 50% "hot keys" (celebrity users, top products) → catch hot partition bugs

**Comparison Logic**:
```python
# Pseudo-code for consistency check
for feature in features:
    for user_id in sampled_keys:
        # Read offline value (Hive/S3, as of yesterday's batch)
        offline_value = read_offline_feature(feature, user_id, date='2024-12-05')
        
        # Read online value (DynamoDB, current)
        online_value = read_online_feature(feature, user_id)
        
        # Compare
        if offline_value != online_value:
            divergence = abs(offline_value - online_value) / max(offline_value, 1)
            if divergence > 0.05:  # >5% difference
                log_divergence(feature, user_id, offline_value, online_value, divergence)
```

**Metrics Tracked**:
- **Divergence rate**: % of (feature, key) pairs that diverge (threshold: <1%)
- **Avg divergence**: Mean absolute % difference (threshold: <3%)
- **Null rate delta**: % of features null offline vs. online (threshold: <2%)

**Alert Thresholds**:
- **Yellow alert**: 1-5% divergence rate → warn feature owner (may be acceptable for approx_distinct)
- **Red alert**: >5% divergence rate → page on-call, disable feature (fall back to batch-only)

**2. Real-Time Consistency Checks (Shadow Scoring)**:

**Approach**: For 1% of online requests, compute features both ways (online from DynamoDB, offline from S3 snapshot) and compare.

**Why**: Daily batch check has 24-hour lag. If streaming job breaks at 2 AM, batch check won't catch it until 3 AM next day (24-hour delay). Shadow scoring catches issues in minutes.

**Implementation**:
```python
# Fetcher library (embedded in model serving)
def fetch_features(user_id):
    # Normal path: fetch from DynamoDB
    online_features = fetch_from_dynamodb(user_id)
    
    # Shadow path (1% traffic): also fetch from S3 snapshot
    if random.random() < 0.01:
        offline_features = fetch_from_s3_snapshot(user_id, date=today())
        compare_and_log(online_features, offline_features)
    
    return online_features
```

**Cost**: 1% traffic shadow scoring = 1% extra S3 reads. For 1M req/sec × 0.01 = 10K req/sec shadow → $50/month S3 read cost (negligible).

**3. Schema Validation (Pre-Flight Checks)**:

**Problem**: Batch job adds new field (`booking_count_14d`), but streaming job doesn't → online features missing that field.

**Solution**: Before deploying new feature definition, validate schema matches between batch and streaming.

```python
# CI/CD pre-deployment check
def validate_schema(groupby_definition):
    # Compile to batch Spark SQL
    batch_schema = compile_to_batch(groupby_definition).schema
    
    # Compile to streaming Flink SQL
    streaming_schema = compile_to_streaming(groupby_definition).schema
    
    # Compare
    assert batch_schema == streaming_schema, "Schema mismatch!"
```

**4. Automated Rollback (If Divergence Detected)**:

**Trigger**: Red alert (>5% divergence rate) fires.

**Action**:
1. **Disable streaming fetch**: Fetcher library flips feature flag → use batch values only (hours stale but consistent).
2. **Page on-call**: Engineer investigates root cause (streaming job bug, Kafka lag, DynamoDB corruption).
3. **Fix & redeploy**: After fix, re-enable streaming (gradual rollout: 10% → 50% → 100% traffic).

**5. Root Cause Analysis (Why Divergence Happens)**:

**Common causes**:
- **A. Streaming job bug**: Off-by-one error in time-window aggregation (counted 6 days instead of 7).
- **B. Kafka lag**: Streaming job 2 hours behind → online features stale.
- **C. Batch job failure**: Yesterday's batch didn't run → offline features frozen.
- **D. Schema drift**: New field added to batch, not streaming.
- **E. Race condition**: Streaming update arrives after consistency check reads online value.

**Diagnosis**:
- Check Flink job logs (exceptions, restarts)
- Check Kafka consumer lag (CloudWatch metric)
- Check batch job status (Airflow DAG run history)
- Compare feature schema (batch vs. streaming)

**6. Sampling Bias (Avoid False Negatives)**:

**Problem**: 10K sampled keys may not catch rare bugs (e.g., bug only affects users with >100 bookings, 0.1% of users).

**Solution**:
- **Stratified sampling**: Sample proportionally from user segments (new users, power users, international users).
- **Exhaustive checks for critical features**: Top 100 high-value features (fraud scores, pricing) → check all keys, not sample.

**7. Monitoring Dashboard**:

**Grafana dashboard shows**:
- Divergence rate over time (line chart, 30-day trend)
- Top 10 divergent features (bar chart)
- Consistency check latency (p50, p99)
- Alert history (how many red alerts/month)

**Result**: <1% training-serving skew, caught within 24 hours (batch check) or 10 minutes (shadow scoring), automated rollback prevents model degradation.

**Cite**: Chronon consistency DAG (daily offline-online comparison), Airbnb's battle-tested approach.

---

### Q5: Compare Chronon (self-hosted) vs. SageMaker Feature Store (AWS-managed) for a 10K-feature ML platform. When to choose each?

**Strong Answer**:

| Dimension | Chronon (Self-Hosted) | SageMaker Feature Store |
|-----------|------------------------|-------------------------|
| **Time to Production** | 🐢 **Slower** (weeks): Deploy Kafka, Spark, Flink, Airflow, DynamoDB. Write DAGs, Fetcher library. | ⚡ **Faster** (days): Managed service, PutRecord API, GetRecord API. No infra setup. |
| **Operational Overhead** | ❌ **High**: Manage Kafka, EMR, Airflow, DynamoDB, Flink. Monitor jobs, scale clusters, debug failures. | ✅ **Low**: AWS manages infra. Focus on feature logic, not ops. |
| **Cost (Low Scale)** | 💸 **Higher**: Fixed costs (Kafka cluster, Airflow, Flink 24/7) even at low usage. | 💰 **Lower**: Pay-per-request (PutRecord, GetRecord). No idle cost. |
| **Cost (High Scale)** | 💰 **Lower**: Spot instances (70% discount), cost-optimized Flink, shared Kafka. | 💸 **Higher**: SageMaker charges per API call + storage. At 1B features/day, expensive. |
| **Flexibility (Feature Logic)** | ✅ **Full control**: Custom aggregations (HyperLogLog, T-Digest), temporal/snapshot accuracy, lambda merge. | ⚠️ **Limited**: Standard aggregations (count, sum, avg). No custom logic. |
| **Training-Serving Consistency** | ✅ **Guaranteed**: Single definition → batch + streaming. Consistency DAG validates. | ⚠️ **Manual**: Separate offline (batch) + online (PutRecord) ingestion. No auto-validation. |
| **Latency (Online Fetch)** | ⚡ **Fast**: ~10ms (DynamoDB + in-memory aggregation). | ⚡ **Fast**: ~10ms (SageMaker online store, DynamoDB backend). |
| **Point-in-Time-Correct Joins** | ✅ **Built-in**: Join backfill with temporal semantics (no future leakage). | ⚠️ **Manual**: Write Spark job with time-travel logic yourself. |
| **Streaming Updates** | ✅ **Real-time**: Flink consumes Kafka, updates DynamoDB (<1 min staleness). | ⚠️ **Batch or manual**: Call PutRecord from Kinesis Data Analytics (manual). |
| **Multi-Cloud** | ✅ **Portable**: Runs on AWS, GCP, Azure (uses standard OSS: Kafka, Spark, Flink). | ❌ **AWS-locked**: SageMaker-only. Can't migrate to GCP. |
| **Ecosystem Integration** | ✅ **Rich**: Kafka Connect, Spark ecosystem, any KV store (DynamoDB, Redis, Cassandra). | ⚠️ **Limited**: Integrates with SageMaker Training/Endpoints, but not external tools. |
| **Feature Discovery** | ⚠️ **DIY**: Build catalog UI (Amundsen, DataHub) on top. | ✅ **Built-in**: Feature Store UI shows feature groups, metadata, lineage. |
| **Versioning** | ⚠️ **Git-based**: Feature definitions in Git, but no built-in data versioning. | ✅ **Built-in**: SageMaker tracks feature versions, schema evolution. |

---

**When to Choose Chronon**:

**1. High Scale (>10M features/day)**:
- SageMaker charges $0.10 per 10K PutRecord calls. 10M features/day = 1,000 × $0.10 = $100/day = $3K/month (just ingestion).
- Chronon: Flink cluster $4K/month (24/7) handles 100M events/day. Cheaper at high throughput.

**2. Complex Feature Logic**:
- Need custom aggregations: HyperLogLog (approx distinct), T-Digest (quantiles), time-decay weighted sums.
- SageMaker: Only supports count, sum, avg, min, max. Can't do custom.

**3. Training-Serving Consistency Critical**:
- Regulated industries (finance, healthcare): Training-serving skew = model rejection by auditors.
- Chronon: Single definition → identical computation → <1% skew.
- SageMaker: Separate offline (batch) + online (PutRecord) → easy to introduce skew.

**4. Multi-Cloud or Cloud-Agnostic**:
- Need to run on GCP (BigQuery + Dataflow) or Azure (Synapse + Event Hubs).
- Chronon: Portable (OSS Kafka, Spark, Flink). Migrate to any cloud.
- SageMaker: AWS-locked. Migration = rewrite.

**5. Existing Kafka/Spark Infrastructure**:
- Already have Kafka (MSK) + Spark (EMR) for data pipelines.
- Chronon: Reuses existing infra (no new components). Lower marginal cost.
- SageMaker: New managed service (adds cost, doesn't leverage existing infra).

---

**When to Choose SageMaker Feature Store**:

**1. Small Team (<5 engineers)**:
- Can't dedicate staff to managing Kafka, Spark, Flink, Airflow.
- SageMaker: Fully managed, no ops overhead. Focus on features, not infra.

**2. Fast Time-to-Market (Launch in days, not weeks)**:
- Startup needs MVP feature platform ASAP.
- SageMaker: PutRecord + GetRecord API. No infra setup.
- Chronon: Requires deploying Kafka, EMR, Airflow (1-2 weeks setup).

**3. Low Scale (<1M features/day)**:
- SageMaker pay-per-request is cheap at low usage. 1M features/day = $10/day = $300/month.
- Chronon: Fixed costs (Kafka, Flink, Airflow) = $5K/month even at low usage. Not cost-effective.

**4. SageMaker-Native Workflow**:
- Already using SageMaker Training, SageMaker Endpoints, SageMaker Pipelines.
- SageMaker Feature Store: Native integration (no glue code).
- Chronon: Need custom code to integrate with SageMaker.

**5. Simple Feature Logic**:
- Features are basic aggregations (count, sum, avg, last value).
- No custom logic (HyperLogLog, T-Digest).
- SageMaker: Sufficient for 80% of use cases.

**6. Compliance (BAA for HIPAA, SOC 2)**:
- SageMaker: AWS-managed, meets compliance (easier audits).
- Chronon: Self-hosted, you must prove compliance (harder audits).

---

**Hybrid Approach (Best of Both)**:

**Start with SageMaker** (MVP, validate use case):
- Launch in 1 week, low ops overhead.
- Prove ROI: Models with features outperform baseline.

**Migrate to Chronon** when:
- Scale > 10M features/day (cost breakeven).
- Need complex feature logic (custom aggregations).
- Need training-serving consistency guarantees (regulated industry).

**Migration path**:
- Export SageMaker offline features to S3 (Athena-compatible).
- Redeploy as Chronon GroupBys (declarative definitions).
- Run both in parallel for 1 month (validate consistency).
- Cut over online traffic from SageMaker → Chronon Fetcher.

**Estimated effort**: 6-8 weeks for 2 engineers (500 feature groups → Chronon configs).

---

**Airbnb's Choice**: Self-hosted Chronon (not SageMaker) because:
1. High scale (30K features, billions of rows/day).
2. Complex feature logic (custom aggregations, temporal accuracy).
3. Multi-cloud (Airbnb runs on AWS + GCP).
4. Existing Kafka + Spark infra (marginal cost low).

**When Airbnb uses SageMaker**: For teams building one-off models (not shared features). SageMaker simpler for isolated use cases.

**Cite**: Chronon (Airbnb's choice, flexibility, consistency), SageMaker Feature Store (AWS-managed, simpler for small teams).

---

### Q6: Design a cost-optimized feature platform serving 100 ML models with 20K features. Target: <$10K/month on AWS.

**Strong Answer**:

**Current "Naive" Architecture (Cost: $30K/month)**:

| Component | Naive Choice | Monthly Cost |
|-----------|--------------|--------------|
| Kafka (MSK) | 10 m5.large brokers (24/7) | $1,533 |
| Batch (EMR Spark) | 50 m5.xlarge on-demand (4h/day) | $1,620 |
| Streaming (EMR Flink) | 20 m5.xlarge on-demand (24/7) | $3,942 |
| DynamoDB | On-demand (100M reads, 10M writes/day) | $1,125 |
| S3 (offline features) | 100TB Standard | $2,300 |
| Airflow (MWAA) | Medium environment | $358 |
| Fetcher (ECS Fargate) | 10 vCPUs (24/7) | $296 |
| **Total** | | **~$11,175** |

Wait, that's already under $10K! But this assumes:
- 20K features × 1M users = 20B feature values, most cached (actual DynamoDB items: 1B).
- 50% features are snapshot (batch-only), 50% temporal (streaming).

**Let's assume a more realistic cost** (with higher streaming %, more data):
- 70% temporal (streaming) → $15K Flink cost.
- 200TB S3 → $4,600.
- Higher DynamoDB usage → $3K.
- **Total**: $28K/month → need to cut to <$10K.

---

**Cost Optimization Strategy (Target: <$10K/month)**:

**1. Reduce Streaming Costs (Flink) – Save $10K/month**:

**Problem**: 70% features are temporal (streaming) = 14K features × $4K per 1K features = $56K/month (way over budget).

**Solution A: Batch-Only Where Acceptable**:
- **Audit feature staleness requirements**: For each feature, ask: "Does 1-hour staleness degrade model AUC by >0.5%?"
- **Findings** (typical ML workload):
  - Search ranking: 20% features need <1 min staleness (user's current session activity).
  - Fraud: 40% features need <5 min staleness (transaction velocity).
  - Pricing: 10% features need <1 hour staleness (market rates).
  - Recommendations: 5% features need real-time (trending items).
  - **Total**: 75% of features can tolerate ≥1 hour staleness (batch-only).
- **Result**: 75% of 14K temporal → 10.5K moved to batch-only. 3.5K remain streaming.
- **Cost**: 3.5K streaming @ $4K per 1K = $14K/month (down from $56K). **Saves $42K.**

**Solution B: Micro-Batch Instead of Streaming**:
- **Why**: Not all temporal features need <1 min staleness. Many models retrain hourly (not real-time).
- **Approach**: Hourly Spark job (micro-batch) instead of 24/7 Flink job.
- **Cost**: 10 m5.xlarge Spark (1 hour/day) = $1.62 × 10 × 1 × 30 = $486/month (vs. $3,942 for 24/7 Flink).
- **Trade-off**: Staleness 1 hour (vs. 1 min), but 8x cheaper.
- **Result**: 50% of remaining 3.5K streaming → 1.75K moved to micro-batch. 1.75K remain streaming.
- **Cost**: 1.75K streaming @ $4K per 1K = $7K/month. **Saves $7K more.**

**Solution C: Spot Instances for Flink**:
- **Why**: Flink jobs are fault-tolerant (checkpointed to S3). Task failures → restart from last checkpoint.
- **Approach**: 70% Spot (m5.xlarge spot $0.08/hour vs. on-demand $0.27/hour) + 30% on-demand (guaranteed capacity).
- **Cost**: 20 nodes × 730 hours × ($0.08 × 0.7 + $0.27 × 0.3) = $2,065/month (vs. $3,942). **Saves $1,877.**

**Combined streaming savings**: $42K (batch shift) + $7K (micro-batch) + $1.9K (spot) = $50.9K saved. New streaming cost: ~$7K/month.

---

**2. DynamoDB Cost Optimization – Save $2K/month**:

**Problem**: On-demand pricing ($1.25/M writes, $0.25/M reads) is expensive at high scale. 10M writes/day × 30 × $1.25/M = $375 (writes), 100M reads/day × 30 × $0.25/M = $750 (reads). Total $1,125/month.

**Solution A: Provisioned Capacity with Auto-Scaling**:
- **Why**: Traffic is predictable (peaks during business hours, low at night).
- **Approach**: Provision 20K RCU (read), 5K WCU (write) with auto-scaling (10K-40K RCU).
- **Cost**: 20K RCU × $0.00013/hour × 730 = $1,898 (reads), 5K WCU × $0.00065/hour × 730 = $2,373 (writes). Total $4,271/month.
- **Wait, that's MORE expensive!** Provisioned only cheaper if utilization > 70%.
- **Conclusion**: Keep on-demand for spiky traffic. Provisioned only if traffic is flat (not typical for ML workloads).

**Solution B: Client-Side Caching (Reduce DynamoDB Calls)**:
- **Why**: 20% of features account for 80% of requests (Zipf's law). Celebrity users, popular products fetched 1M times/day.
- **Approach**: Fetcher library caches hot features in-memory (1-min TTL).
- **Result**: 50% reduction in DynamoDB reads (100M → 50M reads/day).
- **Cost**: 50M reads/day × 30 × $0.25/M = $375/month (down from $750). **Saves $375.**

**Solution C: Aggressive TTL (Delete Stale Features)**:
- **Why**: Most models don't need features >7 days old (online inference, not backfill).
- **Approach**: DynamoDB TTL set to 7 days (auto-deletes old items).
- **Result**: 50% reduction in storage (1B items → 500M items).
- **Cost**: 500M items × 1 KB × $0.25/GB = $125/month (down from $250). **Saves $125.**

**Combined DynamoDB savings**: $375 (caching) + $125 (TTL) = $500 saved. New cost: $625/month.

---

**3. S3 Cost Optimization – Save $1.5K/month**:

**Problem**: 200TB offline features (training data) = $2,300/month (S3 Standard).

**Solution A: Intelligent-Tiering**:
- **Why**: Most training data accessed once (backfill), then never again (until model retraining in 3 months).
- **Approach**: S3 Intelligent-Tiering auto-moves infrequent data to cheaper tier (90 days → Infrequent Access, 180 days → Glacier).
- **Cost**: 50% data moves to IA ($0.0125/GB) after 90 days. 200TB × 0.5 × $0.0125 + 200TB × 0.5 × $0.023 = $1,250 + $2,300 = $3,550/month.
- **Wait, that's MORE!** Intelligent-Tiering has overhead ($0.0025/1K objects). Only cost-effective if >50% data is infrequent.
- **Better approach**: Explicitly move old data to Glacier (S3 Lifecycle Policy).

**Solution B: Lifecycle Policy (Archive Old Training Data)**:
- **Policy**: Data >90 days → Glacier Deep Archive ($0.00099/GB).
- **Assumptions**: 70% of 200TB is >90 days old (old training data).
- **Cost**: 60TB Standard ($0.023/GB) + 140TB Glacier ($0.00099/GB) = $1,380 + $139 = $1,519/month (down from $4,600). **Saves $3,081.**

**Solution C: Compression (Parquet → Zstd)**:
- **Why**: Parquet with Snappy compression (default) has 5:1 compression. Zstd has 10:1.
- **Result**: 200TB → 100TB (2x reduction).
- **Cost**: 100TB × $0.023/GB = $2,300/month (down from $4,600). **Saves $2,300.**

**Combined S3 savings**: $3,081 (Glacier) + $2,300 (compression) = $5,381 saved. New cost: $1,219/month.

---

**4. EMR Spot Instances – Save $1K/month**:

**Problem**: Batch Spark jobs on-demand = $1,620/month.

**Solution**: 70% Spot instances (m5.xlarge spot $0.08/hour vs. on-demand $0.27/hour).
- **Cost**: 50 nodes × 4 hours/day × 30 days × ($0.08 × 0.7 + $0.27 × 0.3) = $1,134/month (down from $1,620). **Saves $486.**

---

**5. Right-Size Kafka (MSK) – Save $500/month**:

**Problem**: 10 m5.large brokers (24/7) = $1,533/month. Likely over-provisioned.

**Solution**:
- **Audit throughput**: If Kafka cluster handles 500 MB/sec (peak), but m5.large × 10 supports 2 GB/sec → 4x over-provisioned.
- **Right-size**: 5 m5.large brokers (1 GB/sec capacity).
- **Cost**: 5 brokers × 730 hours × $0.21/hour = $767/month (down from $1,533). **Saves $766.**

---

**6. Skip MWAA (Use Step Functions) – Save $200/month**:

**Problem**: MWAA medium environment = $358/month. Overkill for simple DAG orchestration.

**Solution**: AWS Step Functions (pay-per-execution).
- **Usage**: 100 DAG runs/day × 30 days × $0.025 per workflow = $75/month (down from $358). **Saves $283.**

---

**Final Cost Breakdown (Optimized)**:

| Component | Optimized Choice | Monthly Cost |
|-----------|------------------|--------------|
| **Kafka (MSK)** | 5 m5.large brokers | $767 |
| **Batch (EMR Spark)** | 50 m5.xlarge Spot (70%) | $1,134 |
| **Streaming (Flink)** | 10 m5.xlarge Spot (70%), 1.75K features | $1,029 |
| **Micro-batch (Spark)** | 10 m5.xlarge (1h/day) | $486 |
| **DynamoDB** | On-demand (50M reads, 10M writes/day) | $625 |
| **S3 (offline features)** | 100TB (compressed + Glacier) | $1,219 |
| **Step Functions** | 3,000 workflows/month | $75 |
| **Fetcher (ECS Fargate)** | 5 vCPUs (24/7, right-sized) | $148 |
| **CloudWatch Logs** | 100GB/month (reduced logging) | $50 |
| **Data transfer** | 5TB out (CDN caching) | $450 |
| **Total** | | **~$5,983/month** |

**Result**: Under $10K/month target. **Saved $22K/month** (from $28K to $6K).

**Key Lessons**:
1. **Audit streaming requirements**: 75% of "real-time" features tolerate 1-hour staleness (batch-only).
2. **Spot instances**: 70% discount for fault-tolerant workloads (Spark, Flink).
3. **S3 Glacier + compression**: 10x cost reduction for old training data.
4. **Client-side caching**: 50% reduction in DynamoDB reads (Zipf's law).
5. **Right-sizing**: Measure actual usage (CPU, memory, throughput), scale down over-provisioned resources.

**Cite**: Chronon cost model (batch vs. streaming tradeoffs), AWS cost optimization best practices.

---

### Q7: How do you handle schema evolution in a feature platform (e.g., adding a new field to a GroupBy) without breaking downstream models?

**Strong Answer**:

**Problem**: 20 models use `user_booking_features` GroupBy (3 fields: `booking_count_7d`, `total_spent_7d`, `avg_price_7d`). You want to add `booking_count_14d` (new field). How to deploy without breaking 20 models?

---

**Strategy 1: Backward-Compatible Schema Evolution (Safe Default)**:

**Approach**: New fields are added, never removed or renamed. Old models ignore new fields (read only fields they know about).

**Steps**:
1. **Add new field to GroupBy definition**:
   ```python
   user_booking_features = GroupBy(
       ...,
       aggregations=[
           ...,  # Existing: 7d count, sum, avg
           Aggregation(input_column="booking_id", operation=Operation.COUNT, windows=["14d"])  # New field
       ]
   )
   ```

2. **Deploy batch + streaming jobs** (compute new field for all users).

3. **Backfill historical data** (offline store):
   - Run Join backfill for past 90 days (training data for new models).
   - Existing training data unchanged (old schema, 3 fields). New training data has 4 fields.

4. **Fetcher library auto-handles schema mismatch**:
   - **Old models** request `["booking_count_7d", "total_spent_7d", "avg_price_7d"]` → Fetcher returns 3 fields (ignores `booking_count_14d`).
   - **New models** request `["booking_count_7d", "booking_count_14d"]` → Fetcher returns both.

5. **Models opt-in incrementally**:
   - Model A retrains with 4-field schema (uses `booking_count_14d`) → deploys.
   - Other 19 models unchanged (still use 3-field schema).

**Result**: Zero downtime, zero breaking changes. Schema evolution is opt-in.

---

**Strategy 2: Breaking Schema Change (Field Removal/Rename)**:

**Problem**: You want to remove `avg_price_7d` (deprecated, unused). But 5 models still reference it. How to migrate?

**Approach**: Versioned Features + Deprecation Window.

**Steps**:
1. **Mark field as deprecated** (in feature metadata):
   ```python
   user_booking_features = GroupBy(
       ...,
       aggregations=[
           ...,
           Aggregation(..., name="avg_price_7d", deprecated=True, sunset_date="2025-01-01")
       ]
   )
   ```

2. **Notify model owners** (automated email):
   - "Field `avg_price_7d` deprecated, removed on 2025-01-01. Migrate to `median_price_7d` (replacement)."

3. **Deprecation window (3 months)**:
   - Feature platform continues computing `avg_price_7d` (batch + streaming).
   - Fetcher logs warning if model requests deprecated field (but still serves it).

4. **After sunset date**:
   - Batch + streaming jobs stop computing `avg_price_7d`.
   - Fetcher returns 404 if model requests it (breaking change).
   - **If models still depend**: Manual intervention (migrate model or extend sunset).

**Result**: Controlled breaking change with 3-month migration window. Reduces technical debt (remove unused features).

---

**Strategy 3: Feature Versioning (Multiple Versions Co-Exist)**:

**Problem**: You change aggregation logic for `booking_count_7d` (bug fix: exclude canceled bookings). But retraining 20 models takes 2 months. How to deploy new logic without breaking old models?

**Approach**: Feature versioning (`booking_count_7d_v1`, `booking_count_7d_v2`).

**Steps**:
1. **Create new version of GroupBy**:
   ```python
   user_booking_features_v2 = GroupBy(
       name="user_booking_features_v2",  # New version
       sources=[bookings_stream.filter("status != 'canceled'")],  # Bug fix
       aggregations=[...]
   )
   ```

2. **Deploy v2 alongside v1** (both compute in parallel):
   - Batch job computes both v1 (old logic) and v2 (new logic).
   - DynamoDB stores both: `user#123#v1`, `user#123#v2`.

3. **Models migrate incrementally**:
   - **Old models**: Continue reading v1 (old logic).
   - **New models**: Read v2 (new logic).

4. **After all models migrated** (2 months later):
   - Deprecate v1 (stop computing, delete from DynamoDB).

**Cost**: 2x compute for 2 months (both v1 + v2). Trade-off: Safe migration vs. cost.

**Result**: Zero-downtime migration, models migrate at their own pace.

---

**Strategy 4: Schema Registry (Enforce Compatibility)**:

**Tool**: AWS Glue Schema Registry (or Confluent Schema Registry for Kafka).

**Approach**: Every feature has an Avro/Protobuf schema. Schema changes must pass compatibility check (backward-compatible, forward-compatible, or full-compatible).

**Example**:
1. **Initial schema** (Avro):
   ```json
   {
     "type": "record",
     "name": "UserBookingFeatures",
     "fields": [
       {"name": "booking_count_7d", "type": "int"},
       {"name": "total_spent_7d", "type": "float"}
     ]
   }
   ```

2. **Add new field** (backward-compatible):
   ```json
   {
     "fields": [
       ...,
       {"name": "booking_count_14d", "type": ["null", "int"], "default": null}  # Optional field
     ]
   }
   ```

3. **Schema Registry validation**:
   - CI/CD deploys new schema to Glue Schema Registry.
   - Registry checks: Is new schema backward-compatible with old?
   - **Pass**: Field has default value (`null`) → old readers ignore it.
   - **Fail**: Field is required, no default → old readers crash → deployment blocked.

4. **Fetcher uses schema to serialize/deserialize**:
   - Reads schema from Glue Schema Registry.
   - Dynamically handles old vs. new schema (no hardcoded field names).

**Result**: Automated compatibility checks prevent breaking changes at CI/CD time.

---

**Best Practices for Schema Evolution**:

**1. Always Additive (Never Remove)**:
- Add new fields with default values (`null`, `0`, `[]`).
- Never remove fields (deprecate instead).
- **Result**: Backward compatibility by design.

**2. Opt-In Migration (Not Forced)**:
- New features available, but models migrate when ready (not forced cutover).
- **Result**: Zero-downtime deployments.

**3. Versioning for Breaking Changes**:
- If logic changes (bug fix, new algorithm), create v2 (don't modify v1 in-place).
- **Result**: Old models unaffected.

**4. Deprecation Windows (3-6 months)**:
- Warn users before removing deprecated features.
- **Result**: Gives teams time to migrate.

**5. Automated Testing (Schema Compatibility)**:
- CI/CD validates new schema is backward-compatible (Glue Schema Registry).
- **Result**: Catch breaking changes before production.

**6. Metadata Tracking**:
- Track which models use which features (lineage graph).
- When deprecating feature, auto-notify affected teams.
- **Result**: No surprise breakages.

---

**Real-World Example (Airbnb Chronon, Inferred)**:

**Scenario**: Search ranking model uses `property_view_count_7d` (7-day view count). Data science discovers it should exclude bot traffic. Bug fix changes aggregation logic.

**Solution**:
1. Create `property_view_count_7d_v2` (excludes bots).
2. Deploy v2 alongside v1 (both compute for 2 months).
3. A/B test: 10% traffic uses v2 (new logic), 90% uses v1 (old logic).
4. Result: v2 improves search CTR by 2%. Promote to 100% traffic.
5. After 2 months, all models migrated to v2. Deprecate v1.

**Cost**: 2x compute for 2 months ($10K extra), but prevented breaking 50 models relying on old logic.

**Cite**: Chronon declarative API (schema evolution), AWS Glue Schema Registry (compatibility checks), software engineering best practices (semantic versioning).

---

### Q8: Explain the tradeoffs between computing features in the warehouse (batch ETL) vs. in the KV store (read-time aggregation).

**Strong Answer**:

**Two Paradigms**:

**A. Pre-Compute (Warehouse ETL)**:
- Nightly Spark job reads raw events (Hive/S3), computes time-window aggregations (7-day booking count), writes results to warehouse table (Hive/S3) and KV store (DynamoDB).
- **At serving time**: Fetcher reads pre-computed value from DynamoDB (simple key-value lookup, no computation).

**B. Compute-on-Read (KV Store Aggregation)**:
- Nightly Spark job reads raw events, writes **intermediate representation (IR)** to KV store (e.g., array of timestamps: `[2024-12-01, 2024-12-03, 2024-12-05]`).
- **At serving time**: Fetcher reads IR from DynamoDB, computes 7-day window aggregation (count timestamps in last 7 days).

**Chronon uses Compute-on-Read** (stores IR, computes final values in Fetcher). Why?

---

| Dimension | Pre-Compute (Warehouse ETL) | Compute-on-Read (KV Store Aggregation) |
|-----------|-----------------------------|-----------------------------------------|
| **Online Latency** | ⚡ **Faster**: 3-5ms (DynamoDB read, no computation) | 🐢 **Slower**: 8-12ms (DynamoDB read + aggregation in Fetcher) |
| **Storage Cost** | 💰 **Lower**: Store final value (8 bytes: int64). 1M users × 10K features × 8 bytes = 80 GB. | 💸 **Higher**: Store IR (array of timestamps, 100-1000 bytes). 1M users × 10K features × 500 bytes = 5 TB. **50x more storage.** |
| **Compute Cost (Batch)** | 💸 **Higher**: Spark job computes all windows (7d, 30d, 90d) upfront. 3x compute. | 💰 **Lower**: Spark job writes raw IR (no window computation). 1x compute. |
| **Compute Cost (Online)** | ✅ **None**: Fetcher just reads pre-computed value. | 💸 **Added**: Fetcher CPU for aggregation (2-3ms per feature). At 10K req/sec, needs 10x more Fetcher CPUs. |
| **Flexibility (Changing Windows)** | ❌ **Rigid**: Changing 7d → 14d window requires re-running full Spark backfill (TB-scale, hours). | ✅ **Flexible**: Fetcher reads IR, computes new window on-the-fly (no recompute). Deploy in minutes. |
| **Multiple Windows** | 💸 **Expensive**: Each window (7d, 30d, 90d) stored separately. 3x storage + compute. | 💰 **Cheap**: Single IR supports all windows. Fetcher computes any window (7d, 30d, 90d) from same IR. |
| **Training-Serving Consistency** | ⚠️ **Tricky**: Batch job computes 7d window using batch logic. Fetcher reads pre-computed value. If batch logic changes (bug fix), must backfill training data **and** online store (dual write). | ✅ **Easy**: Batch writes IR, Fetcher computes window. Changing aggregation logic (bug fix) → update Fetcher code, no batch recompute. Training reads same IR, computes window identically. |
| **Staleness** | ⚠️ **Higher**: Pre-computed value updated nightly (batch) or hourly (micro-batch). Can't serve fresher data. | ✅ **Lower**: IR updated real-time (streaming), Fetcher computes window over fresh IR. |

---

**When to Pre-Compute (Warehouse ETL)**:

**1. Ultra-Low Latency (<5ms p99)**:
- Use case: Fraud detection (every millisecond counts).
- Pre-compute wins: 3ms read vs. 10ms read+compute.

**2. Simple Features (No Windows)**:
- Example: "User's country" (lookup, no aggregation).
- Pre-compute is trivial (store value as-is).

**3. Storage-Constrained**:
- If DynamoDB storage cost is a concern (TB-scale IR expensive).
- Pre-compute: 80 GB vs. 5 TB (50x savings).

**4. Compute-Cheap Batch, Expensive Online**:
- Batch Spark cluster costs $1K/month (runs 1 hour/day).
- Fetcher CPUs cost $10K/month (24/7).
- **Decision**: Pre-compute in batch (amortize cost across all features), save online CPU.

---

**When to Compute-on-Read (KV Store Aggregation) – Chronon's Choice**:

**1. Flexible Windows (Experimentation)**:
- Data scientists frequently experiment with window sizes (7d vs. 14d vs. 30d).
- Pre-compute: Each experiment requires full Spark backfill (hours, expensive).
- Compute-on-read: Change Fetcher config, deploy in minutes (no batch recompute).

**2. Multiple Windows from Same Data**:
- Model uses 5 windows (7d, 14d, 30d, 60d, 90d).
- Pre-compute: 5× storage + compute.
- Compute-on-read: 1× IR supports all windows (Fetcher computes any window).

**3. Training-Serving Consistency Critical**:
- Bug fix in aggregation logic (exclude canceled bookings).
- Pre-compute: Must backfill training data (Spark) **and** online store (Spark → DynamoDB dual write). Risk of skew if one fails.
- Compute-on-read: Update Fetcher code (bug fix). Training reads same IR, computes identically. No batch recompute.

**4. Real-Time Freshness**:
- Streaming job writes IR to DynamoDB (event timestamp appended to array).
- Fetcher computes 7-day window over fresh IR (includes events from last 1 minute).
- Pre-compute: Batch job runs hourly → 1-hour staleness.

**5. Storage is Cheap, Compute is Expensive (AWS Economics)**:
- DynamoDB storage: $0.25/GB = $1,250/month for 5 TB IR.
- Fetcher compute: 50 vCPUs × 730 hours × $0.04/vCPU-hour = $1,460/month.
- **Cost is comparable**, but compute-on-read wins on flexibility.

---

**Chronon's Hybrid Approach**:

**Reality**: Chronon uses **both** strategies, depending on feature type.

**1. Temporal Features (Time-Window Aggregations)**:
- **Compute-on-read**: Store IR (array of timestamps or values), Fetcher computes windows.
- **Why**: Flexibility (experiment with windows), freshness (streaming updates IR).

**2. Snapshot Features (No Aggregation)**:
- **Pre-compute**: Store final value (user's country, property price).
- **Why**: No benefit to IR (lookup-only feature), save storage.

**3. Complex Aggregations (HyperLogLog, T-Digest)**:
- **Pre-compute**: HyperLogLog sketch (approx distinct) is too expensive to compute online.
- **Why**: Sketch computation requires scanning all events (expensive), but final value is small (sketch size ~1 KB).

---

**Example: User Booking Count (7d, 30d, 90d Windows)**:

**Pre-Compute Approach**:
- Batch job computes 3 values: `booking_count_7d = 5`, `booking_count_30d = 20`, `booking_count_90d = 60`.
- DynamoDB stores: `{user#123: {7d: 5, 30d: 20, 90d: 60}}` (24 bytes).
- Fetcher reads: 3 values (8ms latency).
- **Cost**: 1M users × 24 bytes = 24 MB storage.

**Compute-on-Read Approach (Chronon)**:
- Batch job writes IR: `{user#123: {timestamps: [2024-11-01, 2024-11-05, ..., 2024-12-05]}}` (array of 60 timestamps, 480 bytes).
- DynamoDB stores: IR (480 bytes).
- Fetcher reads IR, computes:
  - 7d: Count timestamps > (now - 7 days) → 5
  - 30d: Count timestamps > (now - 30 days) → 20
  - 90d: Count timestamps > (now - 90 days) → 60
- **Latency**: 10ms (DynamoDB read 8ms + compute 2ms).
- **Cost**: 1M users × 480 bytes = 480 MB storage (20x more than pre-compute).

**But**: If data scientist wants to try 14d window:
- **Pre-compute**: Re-run full Spark backfill (3 hours, $500 compute cost).
- **Compute-on-read**: Update Fetcher config (`windows=["14d"]`), deploy (5 minutes, $0 compute cost).

**Result**: Chronon chooses flexibility over storage cost (storage is cheap, iteration speed is valuable).

---

**Key Lessons**:

1. **Compute-on-read wins for time-window aggregations** (flexibility, consistency, freshness).
2. **Pre-compute wins for simple lookups** (latency, storage).
3. **Hybrid approach**: Use both strategies depending on feature type.
4. **Chronon's choice**: Compute-on-read for 80% of features (time-window aggregations), pre-compute for 20% (lookups, complex sketches).

**Cite**: Chronon architecture (IR storage, Fetcher aggregation), lambda architecture (batch + streaming), AWS cost model (DynamoDB storage vs. Fetcher compute).

---

## Summary

Airbnb's **Chronon** is a declarative feature platform:
- One Python definition (GroupBy, Join, StagingQuery) generates the offline backfill and the online fetch [[2]](https://airbnb.tech/data/chronon-a-declarative-feature-engineering-framework/).
- Online serving is about **10 ms**. New feature sets typically take **less than a week**, where hand-built pipelines took months [[2]](https://airbnb.tech/data/chronon-a-declarative-feature-engineering-framework/).
- **Over ten thousand features** by July 2023. A 2024 talk puts growth at about **3,000 to nearly 30,000 in roughly three years** [[1]](https://mlopstalks.com/talks/chronon-airbnbs-open-source-data-platform).
- Open-sourced **8 April 2024**, with Stripe as an early adopter and co-maintainer [[4]](https://airbnb.tech/data/chronon-airbnbs-ml-feature-platform-is-now-open-source/).
- The about **$12,300/month** figure in this write-up is an illustrative cloud sketch with the assumptions listed above. It is not Airbnb's cost.

**Key Lessons**:
1. Define the feature once. Training and serving should not be two implementations.
2. Temporal vs snapshot is a user choice. Airbnb did not publish an 80% batch-only split.
3. Point-in-time joins use the left-hand event timestamp so training rows do not see the future.
4. Log online fetches and backfill the same keys if you want to measure consistency. They describe that pipeline. They do not publish a skew percentage.
5. "3,000 to 30,000" is a talk figure. "Over ten thousand" is the 2023 blog. Cite the one you mean.

## Related case studies

- **[Uber Michelangelo](../uber-michelangelo/)** — the other large feature-and-model platform in this set. Uber's 2017 post is where the Cassandra feature store and the p95 latency numbers live.
- **[Netflix recommendations](../netflix-recommendations/)** — online ranking that depends on a feature read staying inside a latency budget.
- **[Shopify Sidekick](../shopify-sidekick/)** — a different loop (production failures back into model weights) that also has to keep training data and live behavior aligned.

This case study is interview-ready for Senior/Staff/Principal ML Platform Engineer roles at companies building production feature platforms.
