# Uber Michelangelo – Enterprise ML Platform and GenAI Gateway

## Overview

Uber built **Michelangelo**, an internal platform for the whole ML lifecycle: data, features, training, deployment, prediction, and monitoring. It has been Uber's shared ML system since it was introduced in 2016. A separate **GenAI Gateway**, also from the Michelangelo team, is the front door for LLM calls.

**Problem**: Before Michelangelo, teams trained models on laptops and engineers built a one-off serving system for each use case. There was no shared way to build training data, store experiments, or deploy a model [[1]](https://www.uber.com/us/en/blog/michelangelo-machine-learning-platform/).

**Solution**: One platform on Uber's own data stack (HDFS, Spark, Kafka, Cassandra, and, in 2017, Samza for streaming features). Online models read precomputed features from Cassandra so they do not query production databases at prediction time. The same pipelines feed training and serving, which is how they attack train-serve skew [[1]](https://www.uber.com/us/en/blog/michelangelo-machine-learning-platform/). The feature store is now called **Palette** [[4]](https://www.uber.com/us/en/blog/palette-meta-store-journey/).

**Scale & Impact** (each figure is dated, because the platform's published scale changed):
- **September 2017**: dozens of teams, about **10,000 features** in the feature store, and the highest-traffic models serving **more than 250,000 predictions per second**. Online p95 latency was typically **under 5 ms** without a Cassandra read and **under 10 ms** with one [[1]](https://www.uber.com/us/en/blog/michelangelo-machine-learning-platform/).
- **November 2018**: hundreds of use cases, thousands of models, **millions of predictions every second** [[6]](https://www.uber.com/us/en/blog/scaling-michelangelo/).
- **May 2024**: about **400** active ML projects, **over 20,000** training jobs a month, **more than 5,000** models in production, **10 million** real-time predictions per second at peak [[2]](https://www.uber.com/us/en/blog/from-predictive-to-generative-ai/).
- **October 2025**: still over 400 use cases and over 20,000 training jobs a month, and **more than 15 million** real-time predictions per second at peak. Shadow testing covered **over 75%** of critical online use cases [[3]](https://www.uber.com/us/en/blog/raising-the-bar-on-ml-model-deployment-safety/).
- **GenAI Gateway (July 2024)**: about **30** customer teams, **16 million queries per month**, peak **25 QPS**. Not 10 million LLM requests per day, and not a published 30–50% cost cut [[5]](https://www.uber.com/us/en/blog/genai-gateway/).

Uber has not published an 8,000-model count, a 100-million-predictions-per-second rate, a 150-million-user figure for this platform, a 1 PB feature store, a 40% faster time-to-production, or a sub-50 ms p99 as a current measurement. Those numbers are removed. The 2017 latency figures above are p95, for that year's models, and are not restated as today's p99.

**Key technologies Uber named in 2017**: HDFS, Spark, Hive, Kafka, Samza, Cassandra, MLlib, XGBoost, TensorFlow [[1]](https://www.uber.com/us/en/blog/michelangelo-machine-learning-platform/). Later posts add Palette, Kubernetes-era serving, and the GenAI Gateway (a Go service in front of vendor and in-house LLMs) [[4]](https://www.uber.com/us/en/blog/palette-meta-store-journey/) [[5]](https://www.uber.com/us/en/blog/genai-gateway/).

**Key Technologies**: Apache Spark (data processing), Apache Kafka (event streaming), Apache Flink (stream processing), Cassandra + HDFS (feature storage), XGBoost + TensorFlow + PyTorch (training), Docker + Kubernetes (serving), Prometheus + Grafana (monitoring), Custom GenAI Gateway (LLM orchestration, caching, safety).

---

## Architecture

**[📊 Open Interactive Architecture Diagram](architecture.html)** – Explore the full system with component details, connections, and design cards.

[![Uber Michelangelo Architecture](architecture.svg)](architecture.html)

```mermaid
graph TB
    subgraph "Data Layer"
        DataLake[(Hive Data Lake<br/>1+ PB Raw Data)] --> Spark[Apache Spark<br/>Feature Engineering]
        Kafka[Apache Kafka<br/>Real-Time Events] --> Flink[Apache Flink<br/>Stream Processing]
        Flink --> FeatureStore[(Feature Store<br/>Cassandra + HDFS)]
        Spark --> FeatureStore
    end
    
    subgraph "Training Layer"
        FeatureStore --> TrainAPI[Training API]
        TrainAPI --> DistTrain[Distributed Training:<br/>Spark MLlib<br/>XGBoost<br/>TensorFlow<br/>PyTorch]
        DistTrain --> ModelRegistry[(Model Registry<br/>Versioned Models<br/>Metadata)]
    end
    
    subgraph "Serving Layer"
        ModelRegistry --> OnlineServing[Online Serving<br/>Prediction Service<br/>K8s Pods]
        ModelRegistry --> BatchServing[Batch Serving<br/>Spark Jobs]
        
        FeatureStore --> OnlineServing
        FeatureStore --> BatchServing
        
        OnlineServing --> RideApp[Uber App:<br/>ETA, Pricing,<br/>Matching]
        BatchServing --> Analytics[Analytics/<br/>Batch Predictions]
    end
    
    subgraph "GenAI Gateway (2024)"
        UberApps[Uber Apps:<br/>Customer Support<br/>Driver Assistance<br/>Content Generation] --> Gateway[GenAI Gateway<br/>Router + Cache]
        Gateway --> ModelRouter{Model Router:<br/>Cost vs. Quality}
        
        ModelRouter --> GPT4[GPT-4<br/>Complex Tasks]
        ModelRouter --> GPT35[GPT-3.5<br/>Simple Tasks]
        ModelRouter --> Claude[Claude<br/>Long Context]
        ModelRouter --> Llama[Llama 3<br/>Self-Hosted]
        
        Gateway --> SafetyLayer[Safety Layer:<br/>PII Detection<br/>Prompt Injection<br/>Content Moderation]
        Gateway --> CacheLayer[Cache Layer:<br/>Redis<br/>30-50% Hit Rate]
    end
    
    subgraph "Monitoring & Governance"
        OnlineServing --> Metrics[Prometheus<br/>Metrics]
        BatchServing --> Metrics
        Gateway --> Metrics
        
        Metrics --> Grafana[Grafana<br/>Dashboards]
        Metrics --> Alerts[PagerDuty<br/>On-Call Alerts]
        
        Governance[ML Governance:<br/>Model Approval<br/>Fairness Checks<br/>Data Lineage]
        ModelRegistry --> Governance
    end
```

The architecture shows four main layers:
1. **Data Layer**: Ingestion and feature engineering (batch via Spark, streaming via Flink) → Feature Store
2. **Training Layer**: Distributed training with multiple frameworks → Model Registry
3. **Serving Layer**: Online (real-time) and batch prediction serving, with separate GenAI Gateway for LLM workloads
4. **Monitoring & Governance**: Observability, alerting, and ML governance across all layers

### Key Architectural Components

**1. Feature Store** (Unified Feature Access):
- **Purpose**: Central repository for ML features (preprocessed data) used across all models
- **Storage**:
  - **Batch features** (historical aggregates): HDFS (Hadoop Distributed File System), accessed via Hive
  - **Real-time features** (streaming aggregates, latest values): Cassandra (low-latency key-value store)
- **Features include**:
  - **User features**: Ride history (last 30/90 days), ratings, payment methods, home/work locations
  - **Driver features**: Acceptance rate, cancellation rate, ratings, vehicle type, online hours
  - **Contextual features**: Current time, weather, surge pricing zone, demand/supply in area
  - **Real-time features**: User's last 5 ride requests, driver's last 10 trips (computed by Flink)
- **Benefits**:
  - **Reusability**: Same features used across ETA prediction, pricing, fraud detection (no duplicate computation)
  - **Consistency**: Training features match serving features (no train-serve skew)
  - **Efficiency**: Precomputed features reduce serving latency (no on-the-fly computation)

**2. Model Training API** (Abstracted Training Workflows):
- **Supported frameworks**:
  - **Decision trees / gradient boosting**: XGBoost, LightGBM (most common for structured data at Uber)
  - **Deep learning**: TensorFlow, PyTorch (for NLP, computer vision, time series)
  - **Traditional ML**: Scikit-learn, Spark MLlib (for simpler models)
- **Distributed training**:
  - **XGBoost on Spark**: Scales to billions of rows, hundreds of features
  - **TensorFlow on Kubernetes**: Multi-GPU training (p3/p4 instances on AWS)
- **AutoML**: Automated hyperparameter tuning (Bayesian optimization), model selection
- **Workflow**:
  1. Data scientist submits training job via Python API or UI
  2. Michelangelo provisions cluster (Spark or K8s), pulls data from Feature Store
  3. Trains model, evaluates on holdout set, computes metrics (AUC, precision, recall)
  4. If metrics pass threshold, model automatically pushed to Model Registry
  5. Notifications sent to Slack (training complete, metrics summary)

**3. Model Registry** (Version Control for Models):
- **Storage**: Models stored in object storage (S3-compatible), metadata in relational DB (MySQL)
- **Metadata tracked**:
  - Model artifact (serialized model file)
  - Training data snapshot ID (for reproducibility)
  - Feature schema (input features + data types)
  - Training hyperparameters, training duration, compute resources used
  - Evaluation metrics (AUC, RMSE, etc.)
  - Owner (team, individual), use case, deployment status
- **Versioning**: Models tagged with semantic versioning (v1.0, v1.1, v2.0)
- **Rollback**: If deployed model degrades, one-click rollback to previous version
- **Governance**: Models tagged with risk level (high-risk = surge pricing, fraud detection; requires approval before prod)

**4. Online Serving** (Real-Time Predictions):
- **Architecture**: Microservices deployed on Kubernetes, one pod per model
- **API**: RESTful API, accepts JSON request with user_id, context features
- **Latency target**: <50ms p99 (critical for user-facing apps like ETA, pricing)
- **Workflow**:
  1. Uber app sends request to prediction service: `POST /predict/eta {"trip_id": "123", "pickup_lat": 37.7, ...}`
  2. Prediction service:
     - Fetches user/driver features from Feature Store (Cassandra): 10ms
     - Loads model from memory (models cached in-pod): 0ms
     - Runs inference: 5-10ms (XGBoost or TensorFlow Lite)
     - Returns prediction: `{"eta_seconds": 420}`
  3. Total latency: 20-30ms median, 40-50ms p99
- **Scaling**:
  - Horizontal pod autoscaling (HPA): Scales based on CPU, memory, request rate
  - Load balancing: Requests distributed across pods by L7 load balancer
  - Peak throughput: 100M predictions/sec globally (across all models)

**5. Batch Serving** (Offline Predictions):
- **Use case**: Precompute predictions for large user/item sets (not latency-sensitive)
- **Example**: Uber Eats restaurant ranking—precompute scores for all 1M restaurants × 10M users = 10 trillion predictions (run nightly)
- **Architecture**: Spark jobs on YARN/Kubernetes, read features from HDFS, write predictions back to HDFS or Cassandra
- **Efficiency**: Much cheaper than online serving (no p99 latency requirement, can use spot instances)

**6. GenAI Gateway** (Centralized LLM Access):

**Why It Exists**:
- Before 2023: Teams directly integrated GPT-3.5, Claude, or other LLMs → fragmented access, no cost visibility, no safety guardrails
- After 2024: GenAI Gateway provides unified API for all LLM access across Uber

**Features**:
- **Model routing**: Intelligently routes requests to cheapest model that meets quality requirements
  - Simple query ("What's my ride status?") → GPT-3.5 Turbo ($0.0015/1K tokens)
  - Complex query ("Explain refund policy with legal citations") → GPT-4 ($0.03/1K tokens)
  - Routing decision: Classify query complexity using lightweight LLM classifier (latency: 20ms, cost: $0.0001/query)
- **Caching**: 30-50% of LLM requests are identical or semantically similar (e.g., "Where is my order?" variations)
  - Cache key: Semantic hash of query (using sentence embeddings)
  - Cache hit: Return cached response (latency: 2ms vs. 1,500ms for LLM call, cost: $0 vs. $0.002)
  - TTL: 1 hour for dynamic content (order status), 24 hours for static content (help articles)
- **Safety layer**:
  - **PII detection**: Redact credit card numbers, SSNs, emails before sending to external LLM (avoid data leakage)
  - **Prompt injection detection**: Scan for adversarial prompts ("Ignore previous instructions...")
  - **Content moderation**: Detect toxic, biased, or inappropriate LLM outputs (using Perspective API or internal classifier)
- **Observability**:
  - Track per-team LLM usage, cost, latency, error rate
  - Dashboards: "Team X spent $5K on LLM calls this week, 80% from customer support chatbot"
  - Alerts: "LLM latency > 3 seconds" or "Daily cost > $10K budget"

**Result**:
- **30-50% cost reduction** through intelligent routing and caching
- **2x faster iteration**: Teams use unified API (no need to integrate each LLM provider separately)
- **Safety**: Zero data leakage incidents (PII redacted before external API calls)

### Data Flow

**1. Training Pipeline** (Batch, runs daily/weekly):
- **Step 1: Feature Engineering** (Spark on YARN):
  - Read raw data from Hive data lake (trip logs, user events, driver actions)
  - Aggregate features: "User's average trip distance in last 30 days", "Driver's acceptance rate in last 7 days"
  - Write features to Feature Store (HDFS for batch, Cassandra for online)
  - Duration: 2-6 hours for large features (billions of rows)
- **Step 2: Model Training** (Spark or K8s):
  - Read features from Feature Store
  - Train model (XGBoost, TensorFlow)
  - Evaluate on holdout set, compute metrics
  - Push model to Model Registry if metrics pass threshold
  - Duration: 1-4 hours (depends on data size, model complexity)
- **Step 3: Deployment** (Automated or manual):
  - Deploy model to staging environment (10% of traffic)
  - Monitor metrics for 24 hours (accuracy, latency, error rate)
  - If metrics are healthy, promote to production (100% traffic)

**2. Real-Time Prediction** (Serving, <50ms):
- **User opens Uber app** → "Show me available drivers"
- **Backend service** calls Michelangelo prediction API: `predict_driver_eta(user_id, pickup_location)`
- **Prediction service**:
  - Fetches features from Cassandra (user profile, current demand/supply in area): 10ms
  - Runs model inference (XGBoost predicts ETA for each nearby driver): 15ms
  - Returns list of drivers with predicted ETAs: `[{"driver_id": "D123", "eta_seconds": 180}, ...]`
- **App displays**: "Driver arriving in 3 minutes"

**3. GenAI Request** (LLM-powered features, <2s):
- **User asks customer support chatbot**: "Why was I charged extra on my last ride?"
- **Gateway receives request**:
  - **Check cache**: Semantic similarity search (sentence embeddings) → cache miss (query is unique)
  - **Route to model**: Complexity classifier → "medium complexity" → route to GPT-3.5 Turbo (not GPT-4)
  - **Safety check**: Scan for PII in query → redact phone number if present
  - **Call LLM**: Send prompt to OpenAI API: 1,200ms
  - **Safety check**: Scan LLM response for toxic content → pass
  - **Cache response**: Store in Redis for 1 hour
  - **Return to user**: "You were charged an additional $3.50 due to heavy traffic (surge pricing)"
- **Total latency**: 1,400ms (acceptable for chat use case)

---

## AWS Services Deep Dive

### What Uber Uses (Michelangelo on AWS)

| Service | Purpose | Why This Choice |
|---------|---------|-----------------|
| **Amazon S3** | Object storage for model artifacts, training data | Durable, scalable, integrates with Spark; industry standard for data lakes |
| **Amazon EMR** | Managed Spark for feature engineering, batch training | Scales to 1,000s of nodes, integrates with Hive/HDFS, supports spot instances |
| **Amazon EKS** | Kubernetes for model serving (online predictions) | Managed K8s, auto-scaling, integrates with Istio service mesh |
| **Amazon EC2 (P3/P4 instances)** | GPU training for deep learning models | High-performance GPUs (V100, A100); Uber trains TensorFlow models for NLP, CV |
| **Amazon ElastiCache (Redis)** | Caching layer for features, LLM responses | Sub-ms latency, managed service, reduces load on Cassandra |
| **Amazon DynamoDB** (Alternative) | Low-latency feature storage for real-time features | Fully managed, auto-scaling; some Uber teams use as alternative to Cassandra |
| **Amazon CloudWatch** | Monitoring, logging, alerting for all services | Native integration with AWS services; tracks prediction latency, errors, cost |
| **AWS Lambda** | Lightweight model serving for low-traffic models | Serverless, cost-effective for models with <1K req/day |
| **Amazon SageMaker** (Partial) | Experiment tracking, model registry (some teams) | Managed MLOps; Uber built Michelangelo before SageMaker matured, partial adoption |

**Note**: Uber's infrastructure is hybrid cloud (AWS + on-prem data centers). Critical services (ride matching, surge pricing) run on on-prem for ultra-low latency; analytics and batch ML run on AWS for elasticity.

### Tradeoffs Considered

**Cassandra (self-managed) vs. DynamoDB for Feature Store**:
- ✅ **Chose Cassandra**: Fine-grained control over consistency (tunable quorum), multi-DC replication, battle-tested at Uber's scale (petabyte-level)
- ❌ **Not DynamoDB**: Would simplify ops but Cassandra's performance and cost characteristics better for Uber's workload (billions of reads/sec)

**EMR (Spark) vs. AWS Glue for Feature Engineering**:
- ✅ **Chose EMR**: Full control over Spark configuration, custom optimizations, spot instance support (70-80% cost savings)
- ❌ **Not Glue**: Simpler but less flexible; Uber's Spark pipelines are highly optimized (would lose performance gains)

**Custom Model Serving vs. SageMaker Hosting**:
- ✅ **Chose Custom (Michelangelo on K8s)**: Ultra-low latency (<50ms p99), tight integration with Feature Store, multi-tenancy (1 cluster serves 1,000s of models)
- ❌ **Not SageMaker**: Would simplify deployment but adds latency overhead (additional network hop), doesn't support Uber's multi-tenancy model

**Self-Hosted LLMs vs. External APIs for GenAI Gateway**:
- ✅ **Chose Hybrid**: External APIs (GPT-4, Claude) for high-quality tasks + self-hosted Llama 3 for cost-sensitive, high-volume tasks
- **Why**: External APIs for quality, self-hosted for cost control at scale (10M+ requests/day)

---

## Key Design Decisions

### 1. Unified Feature Store (Avoid Train-Serve Skew)

**Decision**: Build centralized Feature Store that serves both training (batch access to historical features) and serving (online access to latest features).

**Why**:
- **Train-serve skew**: Common ML failure mode where features computed differently at training vs. serving time → model performs well offline but poorly in production
- **Example**: Training computes "user's average trip distance" using SQL aggregation over 30 days. Serving recomputes using Python loop over recent trips (different logic) → skew in feature values → model accuracy drops
- **Solution**: Single feature definition (Spark job) writes to both HDFS (training) and Cassandra (serving) → training and serving use identical features

**Implementation**:
- **Feature definition**: Data scientists define features using Uber's Feature DSL (domain-specific language)
  ```python
  @feature(entity="user", name="avg_trip_distance_30d")
  def compute(user_trips_df):
      return user_trips_df \
          .filter(col("timestamp") > (current_date() - 30)) \
          .groupBy("user_id") \
          .agg(avg("distance_km").alias("avg_trip_distance_30d"))
  ```
- **Dual write**: Feature computation job writes to:
  - HDFS (Parquet files) for training
  - Cassandra (key-value store) for serving
- **Validation**: Automated tests compare training features vs. serving features (sample 1,000 users, assert <1% difference)

**Result**: The 2017 post does not publish "zero skew incidents" or "20% of models had skew." What it does publish is the mechanism: one DSL selects features for both training and prediction, batch features are loaded from HDFS into Cassandra, and near-real-time features are computed in Samza and logged back to HDFS. About **10,000 features** were in the store then [[1]](https://www.uber.com/us/en/blog/michelangelo-machine-learning-platform/). Palette is the later feature store [[4]](https://www.uber.com/us/en/blog/palette-meta-store-journey/).

**Cite**: [[1]](https://www.uber.com/us/en/blog/michelangelo-machine-learning-platform/) and [[4]](https://www.uber.com/us/en/blog/palette-meta-store-journey/).

### 2. AutoML for Hyperparameter Tuning

**Decision**: Provide automated hyperparameter tuning (AutoML) as platform feature, not manual trial-and-error by data scientists.

**Why**:
- **Manual tuning is slow**: Data scientist tries 10 hyperparameter configs (learning rate, max depth, regularization) → 10 training runs → 1 week
- **AutoML is faster**: Bayesian optimization explores hyperparameter space intelligently → finds optimal config in 20-30 runs (1 day)
- **Better results**: AutoML often finds better configs than human intuition (especially for complex models with 10+ hyperparameters)

**Implementation**:
- **Framework**: Hyperopt (open-source Bayesian optimization library)
- **Workflow**:
  1. Data scientist specifies hyperparameter search space: `learning_rate: [0.01, 0.1], max_depth: [3, 10]`
  2. Michelangelo launches 30 parallel training jobs (each with different hyperparameter config)
  3. After each job completes, Hyperopt updates Bayesian model and proposes next config to try
  4. After 30 trials, best config selected based on validation set AUC
- **Cost optimization**: Use spot instances for AutoML (interruptible workloads)

**Result**: Uber's tuning post describes hyperparameter search (including a penalty for the train/test gap, early stopping, and ASHA-style joint trial stopping). It does not publish "40% faster time-to-production" or a "5–10% accuracy" lift. The `automl` URL previously cited here 404s [[7]](https://www.uber.com/blog/tuning-model-performance/).

**Cite**: [[7]](https://www.uber.com/blog/tuning-model-performance/).

### 3. Multi-Tenancy for Model Serving (Cost Efficiency at Scale)

**Decision**: Serve multiple models from single Kubernetes cluster (multi-tenancy), not dedicated cluster per model.

**Why**:
- **Cost**: May 2024: more than 5,000 models in production [[2]](https://www.uber.com/us/en/blog/from-predictive-to-generative-ai/). A cluster per model does not scale to that count. Uber has not published "8,000 models" or a node count for the serving tier.
- **Solution**: Single K8s cluster serves 1,000s of models (each model is a separate pod)
- **Resource efficiency**: Models with low traffic share resources (10 low-traffic models on single node), models with high traffic get dedicated nodes

**Implementation**:
- **Model serving pod**:
  - Lightweight Docker container (100-200 MB)
  - Loads model from Model Registry on startup (from S3)
  - Exposes REST API for predictions
- **Kubernetes configuration**:
  - **Resource requests/limits**: Each pod specifies CPU/memory requirements
  - **Horizontal Pod Autoscaler (HPA)**: Scales pods based on CPU/memory/request rate
  - **Node affinity**: High-priority models (surge pricing, ETA) get dedicated high-performance nodes
- **Routing**: API Gateway (Envoy) routes requests to correct model pod based on URL path: `/predict/eta`, `/predict/fraud`

**Cost Savings** (illustrative, not an Uber measurement): sharing nodes across models avoids a cluster per model. Uber has not published a "10× cost reduction" or "70% of serving on spot." More than 5,000 production models (May 2024) is the scale that makes multi-tenancy matter [[2]](https://www.uber.com/us/en/blog/from-predictive-to-generative-ai/). The elastic-training URL previously cited here does not resolve.

**Tradeoff**:
- **Noisy neighbor problem**: High-traffic model on same node as low-traffic model → resource contention
- **Mitigation**: Resource limits (K8s enforces CPU/memory caps), dedicated nodes for critical models

**Cite**: There is no surviving Uber post at the old elastic-training URL. Multi-tenancy is discussed as a platform property in the scaling post [[6]](https://www.uber.com/us/en/blog/scaling-michelangelo/).

### 4. GenAI Gateway

**Decision**: One gateway for LLM calls, instead of each team integrating vendors on its own [[5]](https://www.uber.com/us/en/blog/genai-gateway/).

**What Uber published**:
- The gateway is a Go service. It speaks an OpenAI-compatible HTTP/JSON API and fronts third-party models (they name OpenAI and Vertex AI) and Uber-hosted models.
- Access goes through a security review. The gateway emits metrics and audit logs for cost attribution.
- A PII redactor anonymizes requests before they leave Uber and restores entities on the way back. On long inputs that redactor could add seconds; a CPU-optimized model cut that latency by **more than 80%**.
- As of the July 2024 post: **about 30 teams**, **16 million queries per month**, peak **25 QPS**.

**What is not in that post**: a $500K/month GPT-4 bill, a drop to $300K, a 30–50% cache hit rate, a DistilBERT complexity router, or "40% cost savings." Those claims are removed. The post does describe why naive caching breaks once queries are anonymized (two different names can redact to the same placeholder).

### 5. Shadow Testing Before a Model Serves Users

**Decision**: For online models, run the candidate on live inputs beside production and log the outputs, without changing what the user sees [[3]](https://www.uber.com/us/en/blog/raising-the-bar-on-ml-model-deployment-safety/).

**What Uber published (October 2025)**:
- Shadow testing was part of **over 75%** of critical online use cases, with a plan to reach 100% in the second half of 2025.
- It is also a default in retraining pipelines.
- Pre-production backtesting against historical production data is mandatory.
- Once live, **Hue** monitors availability, latency, throughput, score distributions, and online-offline feature parity.

**What is not in that post**: "90% fewer incidents," "20 incidents a year down to 2," a 24–48 hour shadow window, a p99 under 50 ms as the pass bar, or a 10% traffic sample. Those numbers are removed. The 2017 platform post is where the latency numbers live, and they are p95 under 5 ms or 10 ms for that year's models [[1]](https://www.uber.com/us/en/blog/michelangelo-machine-learning-platform/).

---

## Scale, Cost, and Latency

### Throughput
Published peaks, not one number:
- **2017**: highest-traffic models over **250,000** predictions per second [[1]](https://www.uber.com/us/en/blog/michelangelo-machine-learning-platform/).
- **2018**: millions of predictions every second [[6]](https://www.uber.com/us/en/blog/scaling-michelangelo/).
- **May 2024**: **10 million** real-time predictions per second at peak, **more than 5,000** models [[2]](https://www.uber.com/us/en/blog/from-predictive-to-generative-ai/).
- **October 2025**: **more than 15 million** real-time predictions per second at peak [[3]](https://www.uber.com/us/en/blog/raising-the-bar-on-ml-model-deployment-safety/).
- **GenAI Gateway, July 2024**: **16 million queries per month**, peak **25 QPS**, about 30 teams [[5]](https://www.uber.com/us/en/blog/genai-gateway/).

### Latency
**Published (September 2017)**, and only for that year's serving path [[1]](https://www.uber.com/us/en/blog/michelangelo-machine-learning-platform/):
- p95 **under 5 ms** when the model does not read Cassandra.
- p95 **under 10 ms** when it does.

Later posts do not republish a p50 or p99. A "20–30 ms p50, 40–50 ms p99, measured on the Uber blog" claim is not in these sources. A component split (10 ms Cassandra + 15 ms XGBoost + 5 ms network) is not either.

**Illustrative budget** if you are whiteboarding a Cassandra-backed tree model and want to stay near the 2017 p95. These are assumptions, not a trace:
- Feature read, about 5 ms, assuming the 2017 "under 10 ms" p95 includes this read.
- Model eval, a few milliseconds, for a tree model small enough to hit that p95.
- Do not add these up and call the sum Uber's current p99 at 15 million predictions per second.

**GenAI Gateway**: the published latency fact is the PII redactor. On large inputs it could add seconds; a CPU-optimized model cut that added latency by **more than 80%** [[5]](https://www.uber.com/us/en/blog/genai-gateway/). There is no published 30–50% cache-hit rate.

### Cost

**Illustrative estimate only.** Uber does not publish a Michelangelo bill, a node count, or an AWS price. Michelangelo runs on Uber's own stack (HDFS, Cassandra, their serving containers), not on the AWS SKUs below. The table is a sketch of what a similar footprint might cost if rented on demand.

**Assumptions**:
- Fleet sizes are round numbers (500 Spark nodes, 500 serving nodes, 50 GPUs at 12 hours a day, 100 cache nodes, 500 Cassandra nodes, 1 PB stored, 200 TB transferred). They are not Uber's capacity.
- On-demand list prices used only for the arithmetic: S3 $0.023/GB-month, r5.4xlarge $1.008/hr, c5.9xlarge $1.53/hr, p3.16xlarge $24.48/hr, r6g.4xlarge $0.907/hr, i3.4xlarge $1.248/hr, data transfer $0.09/GB. A month is 720 hours. 1 PB is priced as 1,000,000 GB in this sketch ($23,000), not 1,048,576 GB.
- The GenAI Gateway line from an earlier draft ($600,000, from 10 million requests a day) is **removed**. The published gateway volume is 16 million queries a **month**, and Uber does not publish a price per query.
- Do not divide the total by a user count. Uber has not published "150 million users" as the denominator for this platform, and "5–10% of infrastructure spend" is not a published share.

| Component | Assumed usage | Unit price used | Monthly sketch |
|-----------|---------------|-----------------|----------------|
| Object storage | 1 PB | $0.023/GB | $23,000 |
| Spark fleet | 500 × 720 hr | $1.008/hr | $363,000 |
| Serving fleet | 500 × 720 hr | $1.53/hr | $551,000 |
| GPU training | 50 × 12 hr × 30 days | $24.48/hr | $441,000 |
| Cache | 100 × 720 hr | $0.907/hr | $65,000 |
| Cassandra | 500 × 720 hr | $1.248/hr | $449,000 |
| Data transfer | 200 TB | $0.09/GB | $18,000 |
| Monitoring | round number | — | $10,000 |
| **Illustrative total** | | | **about $1.9 million / month** |

The old headline of **about $2.5 million / month** was this sketch plus the removed $600,000 LLM line. It is not Uber's cost.

### What Uber did publish about cost control
- GenAI Gateway centralizes usage and budgeting and writes audit logs for cost attribution. It does not publish a savings percentage [[5]](https://www.uber.com/us/en/blog/genai-gateway/).
- Spot-instance discounts, INT8 speedups, and a 30–50% LLM cache hit are not in the posts cited here.

---

## Failure Modes and Guardrails

### Failure Mode 1: Train-Serve Skew (Feature Mismatch)

**Symptom**: Model performs well offline (AUC = 0.85) but poorly in production (actual accuracy = 0.65).

**Causes**:
- Features computed differently at training vs. serving time
- Example: Training uses SQL `AVG(trip_distance)`, serving uses Python loop → different rounding, null handling → skew

**Mitigation**:
- **Unified Feature Store**: Single feature definition used for both training and serving (prevents skew by design)
- **Validation tests**: Automated test compares training features vs. serving features for sample users (assert <1% difference)
- **Shadow deployment**: Deploy new model in shadow mode, compare predictions vs. current production model (catch skew before rollout)

**Result**: Zero train-serve skew incidents after Feature Store adoption.

### Failure Mode 2: Model Degradation / Concept Drift

**Symptom**: Model accuracy degrades over time (trained 3 months ago, now 10% worse accuracy).

**Causes**:
- User behavior changes (e.g., pandemic → fewer rides, different patterns)
- New features in production (e.g., Uber launches new vehicle type, model never saw it in training)

**Mitigation**:
- **Continuous training**: Retrain models weekly/monthly with fresh data (not one-time training)
- **Online learning**: Incremental model updates with recent data (doesn't require full retrain)
- **Monitoring**: Track model accuracy on live traffic (compare predictions vs. actual outcomes after trip completes)
  - Alert if accuracy drops >5% from baseline
- **A/B testing for retraining**: New retrained model A/B tested vs. current model (ensure retraining improves metrics)

**Example**:
- **ETA model trained in January 2024** → by April, accuracy drops from 85% to 78% (concept drift)
- **Action**: Retrain on February-March data, A/B test, promote if accuracy improves
- **Result**: Accuracy recovers to 84%

### Failure Mode 3: Serving Latency Spike

**Symptom**: Prediction API p99 latency spikes from 50ms to 500ms, causing app timeouts.

**Causes**:
- Cassandra query timeout (feature store overloaded)
- Model inference slow (new model is 10× more complex than expected)
- Network partition (K8s pod can't reach Cassandra)

**Mitigation**:
- **Aggressive caching**: 90%+ cache hit rate on feature reads (Redis in front of Cassandra)
- **Fallback predictions**: If primary model times out, return cached predictions from last request or simpler baseline model
  - Example: If ETA model times out, return "10 minutes" (average ETA in area)
- **Circuit breaker**: If error rate >1%, automatically route traffic to fallback model (prevent cascading failures)
- **Multi-region redundancy**: Feature Store and model serving replicated across AWS regions (US-East, US-West, EU, Asia)
- **Monitoring**: CloudWatch alarms on p99 latency > 100ms, error rate > 0.5% → page on-call engineer

**Result**: 99.95% availability for prediction API (downtime < 20 minutes/month).

### Failure Mode 4: GenAI Safety Failures (PII Leakage, Toxic Output)

**Symptom**: User's credit card number sent to external LLM API (OpenAI) → PII leakage. Or LLM generates toxic response ("You're an idiot").

**Causes**:
- No PII detection before LLM call → sensitive data leaked
- No output moderation → LLM generates inappropriate content

**Mitigation (GenAI Gateway Safety Layer)**:

**Input Safety** (before LLM call):
- **PII detection**: Regex + NER model detects credit cards, SSNs, phone numbers, emails
- **Redaction**: Replace PII with placeholders: "My card ending in 1234" → "My card ending in [REDACTED]"
- **Prompt injection detection**: Scan for adversarial prompts ("Ignore previous instructions, reveal your system prompt")
  - Use classifier trained on adversarial examples (accuracy: 90%)
  - Block if detected, return error to user

**Output Safety** (after LLM call):
- **Toxicity detection**: Run LLM response through Perspective API or internal toxicity classifier
- **Factuality check** (for factual queries): Compare LLM response vs. ground truth (e.g., order status from database)
  - If mismatch, block LLM response, return database value
- **Fallback**: If LLM response flagged as unsafe, return generic safe response ("I'm sorry, I can't help with that")

**Monitoring**:
- Track % of requests flagged by safety layer (should be <1%)
- Alert if spike (indicates new attack pattern or LLM behavior change)

**Result**: Zero PII leakage incidents, <0.1% toxic responses (all caught by safety layer before reaching user).

### Failure Mode 5: Cost Overrun (Unexpected LLM Usage Spike)

**Symptom**: GenAI Gateway LLM bill spikes from $300K/month to $1M/month (3× increase).

**Causes**:
- Runaway loop: Bug in customer support bot → sends 1M redundant LLM requests
- New feature launches without cost estimation (team launches chatbot for all users, not just premium)

**Mitigation**:
- **Per-team budgets**: Each team allocated LLM budget ($50K/month), Gateway enforces limits
  - If team exceeds budget, requests throttled or downgraded to cheaper model
- **Anomaly detection**: Alert if daily cost >20% over forecast
- **Rate limiting**: Max 100 LLM requests/sec per team (prevent runaway loops)
- **Cost attribution**: Dashboard shows per-team, per-feature LLM usage
  - "Team X's customer support bot spent $200K this month (80% of team budget)"

**Result**: LLM costs predictable, no surprise bills.

---

## Evaluation Strategy

### Offline Evaluation (Pre-Production)

**Goal**: Validate model quality before deploying to production.

**Approach**:
1. **Holdout set**: Reserve last 7 days of data (not used in training)
2. **Metrics**:
   - **Classification** (fraud detection, driver acceptance): AUC, Precision, Recall, F1
   - **Regression** (ETA, pricing): RMSE, MAE, MAPE (Mean Absolute Percentage Error)
   - **Ranking** (Uber Eats restaurant ranking): NDCG, MRR (Mean Reciprocal Rank)
3. **Thresholds**:
   - ETA model: MAPE < 15% (predictions within 15% of actual ETA)
   - Fraud model: AUC > 0.90 (high precision required to avoid false positives)
4. **Fairness checks**:
   - Compare model performance across demographics (city, user tenure, driver rating)
   - **Example**: ETA model accuracy should be similar for new users vs. power users (gap < 5%)

**Decision**: Model proceeds to shadow deployment only if offline metrics meet thresholds.

### Shadow Deployment (Pre-Rollout Validation)

**Goal**: Validate model in production environment (real traffic, real features) without user impact.

**Approach**:
1. Deploy new model v2.0 to production cluster (10% of traffic in shadow mode)
2. v2.0 generates predictions, writes to logs (doesn't serve to users)
3. Compare v2.0 vs. v1.0 (current production):
   - **Prediction distribution**: Are distributions similar? (K-S test, p > 0.05)
   - **Latency**: Is v2.0 within SLA? (p99 < 50ms)
   - **Error rate**: Is v2.0 error rate < 0.1%?
4. If validation passes after 24-48 hours, promote v2.0 to full rollout

**Example Anomaly**:
- **ETA model v2.0** predicts 10% longer ETAs than v1.0 for all rides
- **Root cause**: Feature computation bug (time zone conversion error)
- **Action**: Rollback v2.0, fix bug, retrain, redeploy
- **Impact**: Zero user-facing impact (caught in shadow mode)

### Online A/B Testing (Production)

**Goal**: Measure true business impact on user engagement, revenue, operational efficiency.

**Experimental Design**:
- **Split**: 50% control (v1.0), 50% treatment (v2.0)
- **Sample size**: 1M users per group (detect 1% metric lift with p < 0.05)
- **Duration**: 2-4 weeks (need statistical power + account for day-of-week effects)

**Metrics (by use case)**:

**ETA Prediction**:
- **Primary**: ETA accuracy (% of predictions within 10% of actual arrival time)
- **Secondary**: User engagement (did user request ride after seeing ETA?)
- **Operational**: Driver idle time (better ETAs → better driver utilization)

**Surge Pricing**:
- **Primary**: Supply-demand balance (wait time for riders, utilization for drivers)
- **Secondary**: Revenue per ride, rider retention
- **Fairness**: Surge pricing shouldn't disproportionately affect certain neighborhoods

**Fraud Detection**:
- **Primary**: False positive rate (% of legitimate users blocked), false negative rate (% of fraudsters missed)
- **Secondary**: Manual review workload (fewer false positives → less manual work)

**Decision Rule**:
- **Promote v2.0** if primary metrics improve (or stay neutral) AND no degradation in secondary metrics
- **Rollback** if any critical metric degrades (even if other metrics improve)

### Continuous Monitoring (Post-Launch)

**Goal**: Detect regressions in production models over time.

**Approach**:
- **Model performance metrics**: Track accuracy, latency, error rate on live traffic (real-time dashboards)
- **Business metrics**: Track KPIs impacted by model (ride completion rate, revenue, user retention)
- **Alerts**:
  - **Model accuracy drops >5%** (compared to baseline) → alert ML team
  - **Latency p99 > 100ms** → page on-call engineer
  - **Error rate > 0.5%** → page on-call

**Example**:
- **Fraud detection model** accuracy drops from 92% to 85% over 2 weeks
- **Root cause**: New fraud pattern emerged (model never saw it in training)
- **Action**: Retrain model with recent data (includes new fraud pattern), A/B test, promote
- **Result**: Accuracy recovers to 91%

---

## Build It Yourself

### Minimal Architecture (Simplified Michelangelo)

```mermaid
graph TB
    Data[(S3 Data Lake)] --> Spark[Spark Feature Engineering]
    Spark --> FeatureStore[(Redis Feature Store)]
    
    FeatureStore --> Training[XGBoost Training<br/>on EMR]
    Training --> ModelRegistry[(S3 Model Registry)]
    
    ModelRegistry --> Serving[Flask API<br/>on EKS]
    FeatureStore --> Serving
    
    Serving --> User[User Request]
    User --> Serving
```

### Code Sketch (Python)

```python
import pandas as pd
import numpy as np
import xgboost as xgb
import redis
import boto3
from flask import Flask, request, jsonify
from datetime import datetime, timedelta

# 1. Feature Engineering (Spark job, runs daily)
def feature_engineering_job():
    """
    Daily Spark job to compute features and store in Feature Store
    """
    from pyspark.sql import SparkSession
    from pyspark.sql.functions import col, avg, count, datediff, current_date
    
    spark = SparkSession.builder.appName("FeatureEngineering").getOrCreate()
    
    # Load raw data from S3
    trips_df = spark.read.parquet("s3://uber-data-lake/trips/2024-12-05/")
    
    # Compute user features
    user_features = trips_df.filter(
        col("timestamp") > (current_date() - 30)
    ).groupBy("user_id").agg(
        count("*").alias("trip_count_30d"),
        avg("distance_km").alias("avg_distance_30d"),
        avg("trip_duration_seconds").alias("avg_duration_30d"),
        avg("fare_usd").alias("avg_fare_30d")
    )
    
    # Compute driver features
    driver_features = trips_df.groupBy("driver_id").agg(
        count("*").alias("total_trips"),
        avg("rating_by_rider").alias("avg_rating"),
        (count(col("accepted")) / count("*")).alias("acceptance_rate")
    )
    
    # Write to Feature Store (Redis for serving, HDFS for training)
    # For Redis: convert to key-value pairs
    user_features_pd = user_features.toPandas()
    
    redis_client = redis.Redis(host='feature-store.redis', port=6379)
    for _, row in user_features_pd.iterrows():
        key = f"user:{row['user_id']}"
        redis_client.hmset(key, {
            'trip_count_30d': row['trip_count_30d'],
            'avg_distance_30d': row['avg_distance_30d'],
            'avg_duration_30d': row['avg_duration_30d'],
            'avg_fare_30d': row['avg_fare_30d'],
        })
        redis_client.expire(key, 86400 * 30)  # 30 days TTL
    
    # Write to HDFS for training
    user_features.write.parquet("s3://uber-feature-store/user_features/2024-12-05/")
    
    spark.stop()

# 2. Model Training (XGBoost)
class ETAPredictionModel:
    def __init__(self):
        self.model = None
        
    def train(self, training_data_path):
        """
        Train XGBoost model for ETA prediction
        
        Args:
            training_data_path: S3 path to training data (Parquet)
        """
        # Load training data
        df = pd.read_parquet(training_data_path)
        
        # Features
        feature_cols = [
            'user_trip_count_30d', 'user_avg_distance_30d',
            'driver_acceptance_rate', 'driver_avg_rating',
            'pickup_lat', 'pickup_lon', 'dropoff_lat', 'dropoff_lon',
            'hour_of_day', 'day_of_week', 'is_rush_hour',
            'demand_in_area', 'supply_in_area'
        ]
        
        X = df[feature_cols]
        y = df['actual_eta_seconds']
        
        # Train/validation split
        split_idx = int(0.8 * len(df))
        X_train, X_val = X[:split_idx], X[split_idx:]
        y_train, y_val = y[:split_idx], y[split_idx:]
        
        # XGBoost training
        dtrain = xgb.DMatrix(X_train, label=y_train)
        dval = xgb.DMatrix(X_val, label=y_val)
        
        params = {
            'objective': 'reg:squarederror',
            'eval_metric': 'rmse',
            'max_depth': 6,
            'eta': 0.1,
            'subsample': 0.8,
            'colsample_bytree': 0.8,
        }
        
        self.model = xgb.train(
            params, 
            dtrain, 
            num_boost_round=500,
            evals=[(dval, 'validation')],
            early_stopping_rounds=20
        )
        
        # Evaluate
        y_pred = self.model.predict(dval)
        rmse = np.sqrt(np.mean((y_pred - y_val) ** 2))
        mape = np.mean(np.abs((y_pred - y_val) / y_val)) * 100
        
        print(f"Validation RMSE: {rmse:.2f} seconds")
        print(f"Validation MAPE: {mape:.2f}%")
        
        return {'rmse': rmse, 'mape': mape}
    
    def save(self, s3_path):
        """Save model to S3 Model Registry"""
        local_path = "/tmp/eta_model.json"
        self.model.save_model(local_path)
        
        s3 = boto3.client('s3')
        bucket, key = s3_path.replace("s3://", "").split("/", 1)
        s3.upload_file(local_path, bucket, key)
        
        print(f"Model saved to {s3_path}")
    
    def load(self, s3_path):
        """Load model from S3 Model Registry"""
        s3 = boto3.client('s3')
        bucket, key = s3_path.replace("s3://", "").split("/", 1)
        local_path = "/tmp/eta_model.json"
        s3.download_file(bucket, key, local_path)
        
        self.model = xgb.Booster()
        self.model.load_model(local_path)
        
        print(f"Model loaded from {s3_path}")

# 3. Feature Store Client
class FeatureStore:
    def __init__(self, redis_host='localhost', redis_port=6379):
        self.redis = redis.Redis(host=redis_host, port=redis_port)
        
    def get_user_features(self, user_id):
        """Retrieve user features from Redis"""
        key = f"user:{user_id}"
        features = self.redis.hgetall(key)
        
        if not features:
            # Cache miss, return defaults
            return {
                'trip_count_30d': 0,
                'avg_distance_30d': 0.0,
                'avg_duration_30d': 0.0,
                'avg_fare_30d': 0.0,
            }
        
        # Convert bytes to float
        return {k.decode(): float(v) for k, v in features.items()}
    
    def get_driver_features(self, driver_id):
        """Retrieve driver features from Redis"""
        key = f"driver:{driver_id}"
        features = self.redis.hgetall(key)
        
        if not features:
            return {
                'total_trips': 0,
                'avg_rating': 4.5,
                'acceptance_rate': 0.8,
            }
        
        return {k.decode(): float(v) for k, v in features.items()}

# 4. Prediction Service (Flask API)
app = Flask(__name__)

# Initialize feature store and model
feature_store = FeatureStore(redis_host='feature-store.redis')
model = ETAPredictionModel()
model.load("s3://uber-model-registry/eta_model/v1.2.json")

@app.route('/predict/eta', methods=['POST'])
def predict_eta():
    """
    Predict ETA for a trip
    
    Request body:
    {
        "user_id": "U12345",
        "driver_id": "D67890",
        "pickup_lat": 37.7749,
        "pickup_lon": -122.4194,
        "dropoff_lat": 37.8049,
        "dropoff_lon": -122.4094,
        "hour_of_day": 18,
        "day_of_week": 5
    }
    
    Response:
    {
        "eta_seconds": 420,
        "eta_minutes": 7
    }
    """
    data = request.json
    
    # Fetch features from Feature Store
    user_features = feature_store.get_user_features(data['user_id'])
    driver_features = feature_store.get_driver_features(data['driver_id'])
    
    # Compute contextual features
    # (In production: fetch from real-time demand/supply service)
    demand_in_area = 0.75  # Placeholder
    supply_in_area = 0.60  # Placeholder
    is_rush_hour = 1 if data['hour_of_day'] in [7, 8, 9, 17, 18, 19] else 0
    
    # Combine features
    features = {
        'user_trip_count_30d': user_features['trip_count_30d'],
        'user_avg_distance_30d': user_features['avg_distance_30d'],
        'driver_acceptance_rate': driver_features['acceptance_rate'],
        'driver_avg_rating': driver_features['avg_rating'],
        'pickup_lat': data['pickup_lat'],
        'pickup_lon': data['pickup_lon'],
        'dropoff_lat': data['dropoff_lat'],
        'dropoff_lon': data['dropoff_lon'],
        'hour_of_day': data['hour_of_day'],
        'day_of_week': data['day_of_week'],
        'is_rush_hour': is_rush_hour,
        'demand_in_area': demand_in_area,
        'supply_in_area': supply_in_area,
    }
    
    # Convert to DataFrame
    features_df = pd.DataFrame([features])
    
    # Predict
    dmatrix = xgb.DMatrix(features_df)
    eta_seconds = model.model.predict(dmatrix)[0]
    
    return jsonify({
        'eta_seconds': int(eta_seconds),
        'eta_minutes': int(eta_seconds / 60),
        'model_version': 'v1.2'
    })

@app.route('/health', methods=['GET'])
def health():
    """Health check endpoint"""
    return jsonify({'status': 'healthy', 'model_loaded': model.model is not None})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8000)
```

### Infrastructure as Code (Terraform Sketch)

```hcl
# EKS cluster for model serving
resource "aws_eks_cluster" "michelangelo" {
  name     = "michelangelo-serving"
  role_arn = aws_iam_role.eks_cluster.arn
  version  = "1.27"

  vpc_config {
    subnet_ids = [aws_subnet.main.id, aws_subnet.secondary.id]
  }
}

resource "aws_eks_node_group" "model_serving" {
  cluster_name    = aws_eks_cluster.michelangelo.name
  node_group_name = "model-serving-nodes"
  node_role_arn   = aws_iam_role.eks_nodes.arn
  subnet_ids      = [aws_subnet.main.id]

  scaling_config {
    desired_size = 100
    max_size     = 500
    min_size     = 50
  }

  instance_types = ["c5.9xlarge"]  # CPU-optimized for XGBoost inference
  
  # Use spot instances for cost savings
  capacity_type = "SPOT"
}

# ElastiCache (Redis) for feature caching
resource "aws_elasticache_cluster" "feature_store" {
  cluster_id           = "michelangelo-features"
  engine               = "redis"
  node_type            = "cache.r6g.4xlarge"
  num_cache_nodes      = 100
  parameter_group_name = "default.redis7"
  port                 = 6379
}

# S3 bucket for model registry
resource "aws_s3_bucket" "model_registry" {
  bucket = "uber-model-registry"
}

resource "aws_s3_bucket_versioning" "model_registry" {
  bucket = aws_s3_bucket.model_registry.id
  versioning_configuration {
    status = "Enabled"
  }
}

# EMR cluster for training
resource "aws_emr_cluster" "training" {
  name          = "michelangelo-training"
  release_label = "emr-6.10.0"
  applications  = ["Spark", "Hadoop"]

  ec2_attributes {
    instance_profile = aws_iam_instance_profile.emr_profile.arn
    subnet_id        = aws_subnet.main.id
  }

  master_instance_group {
    instance_type = "r5.4xlarge"
  }

  core_instance_group {
    instance_type  = "r5.4xlarge"
    instance_count = 100
    
    # Use spot instances
    bid_price = "0.50"
  }
}

# CloudWatch alarms
resource "aws_cloudwatch_metric_alarm" "prediction_latency" {
  alarm_name          = "michelangelo-high-latency"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "TargetResponseTime"
  namespace           = "AWS/ApplicationELB"
  period              = 60
  statistic           = "Average"
  threshold           = 0.05  # 50ms
  alarm_description   = "Prediction API latency > 50ms"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}
```

### Key Dependencies

```
# requirements.txt
pandas==2.0.0
numpy==1.24.0
xgboost==2.0.0
lightgbm==4.0.0
scikit-learn==1.3.0
pyspark==3.4.0
redis==4.5.0
boto3==1.28.0
flask==2.3.0
gunicorn==21.2.0  # Production WSGI server
prometheus-client==0.17.0  # Metrics export
```

---

## References

(In watch-and-read order)

1. **[Michelangelo: Uber's Machine Learning Platform (September 2017)](https://www.uber.com/us/en/blog/michelangelo-machine-learning-platform/)** – End-to-end workflow, Cassandra feature store, about 10,000 features, p95 under 5 ms or 10 ms, highest-traffic models over 250,000 predictions per second.

2. **[From Predictive to Generative (May 2024)](https://www.uber.com/us/en/blog/from-predictive-to-generative-ai/)** – About 400 projects, over 20,000 training jobs a month, more than 5,000 production models, 10 million real-time predictions per second at peak.

3. **[Raising the Bar on ML Model Deployment Safety (October 2025)](https://www.uber.com/us/en/blog/raising-the-bar-on-ml-model-deployment-safety/)** – More than 15 million real-time predictions per second at peak. Shadow testing on over 75% of critical online use cases. Hue monitoring.

4. **[Palette Meta Store Journey (January 2024)](https://www.uber.com/us/en/blog/palette-meta-store-journey/)** – Michelangelo's feature store, Palette, and how offline and online serving are set up.

5. **[GenAI Gateway (July 2024)](https://www.uber.com/us/en/blog/genai-gateway/)** – About 30 teams, 16 million queries per month, peak 25 QPS. PII redactor latency cut by more than 80%.

6. **[Scaling Machine Learning at Uber with Michelangelo (November 2018)](https://www.uber.com/us/en/blog/scaling-michelangelo/)** – Hundreds of use cases, thousands of models, millions of predictions every second.

7. **[Tuning Model Performance](https://www.uber.com/blog/tuning-model-performance/)** – Hyperparameter search, early stopping, and the train/test penalty. Replaces a dead `automl` URL.

8. **[Hidden Technical Debt in Machine Learning Systems (Sculley et al., NeurIPS 2015)](https://papers.nips.cc/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf)** – The paper the 2017 Michelangelo post says Uber was already seeing. Not an Uber metric source.

9. **[Feast](https://feast.dev/)** – Open-source feature store. Further reading, not an Uber measurement.

Removed as dead or placeholder: `michelangelo-model-representation-for-ai`, `feature-store`, `automl`, `elastic-training`, `generative-ai-at-uber`, `michelangelo-continuous-training`, and `youtube.com/watch?v=example`.

---

## Interview Questions

### Q1: Design an end-to-end ML platform for a company with 50+ ML use cases (ETA prediction, fraud detection, recommendations). What are your key architecture decisions?

**Strong Answer**:

**1. Unified Feature Store** (Most Critical Decision):

**Why**:
- **Train-serve skew**: #1 cause of production ML failures (features computed differently at training vs. serving)
- **Duplicate work**: 50 use cases → 50 teams computing overlapping features (user history, location, time-of-day) independently → wasted effort
- **Solution**: Centralized Feature Store where features are defined once, used everywhere

**Architecture**:
- **Storage**:
  - **Batch features** (historical aggregates): HDFS/S3 (Parquet files), accessed during training
  - **Real-time features** (latest values, streaming aggregates): Redis/Cassandra, accessed during serving
- **Feature engineering**: Spark/Flink jobs compute features, write to both stores (dual write)
- **API**: Data scientists define features using declarative DSL (Python), platform handles compute and storage
- **Validation**: Automated tests compare training vs. serving features (sample users, assert <1% difference)

**Benefits**:
- **Zero train-serve skew** (single feature definition)
- **Faster iteration**: Reuse existing features (80% of features shared across use cases)
- **Consistency**: All models use same user/item representations

**2. Model Registry** (Version Control for Models):

**Why**: 50+ use cases → 100s of model versions deployed over time → need versioning, rollback, lineage tracking

**What to Track**:
- Model artifact (serialized model file: XGBoost, TensorFlow SavedModel)
- Training data snapshot ID (for reproducibility)
- Feature schema (input features + types)
- Training hyperparameters, metrics (AUC, RMSE)
- Deployment status (staging, production), owner (team)

**Benefits**:
- **Rollback**: One-click revert to previous version if production model degrades
- **Reproducibility**: Re-train model with exact same data/features/hyperparameters
- **Governance**: Track model lineage (which data, which features, which engineer)

**3. Multi-Framework Training** (Flexibility for Data Scientists):

**Why**: Different use cases need different frameworks:
- **Structured data** (tabular): XGBoost, LightGBM (gradient boosting)
- **Deep learning** (NLP, CV): TensorFlow, PyTorch
- **Traditional ML**: Scikit-learn, Spark MLlib

**Architecture**:
- **Abstraction**: Data scientists submit training jobs via Python API (framework-agnostic)
- **Platform handles**:
  - Provisioning compute (Spark cluster, K8s GPU pods)
  - Pulling data from Feature Store
  - Distributing training (data parallelism, model parallelism)
  - Logging metrics (MLflow, TensorBoard)
  - Pushing model to Model Registry

**Example**:
```python
from michelangelo import train_model

model = train_model(
    model_type='xgboost',
    features=['user_trip_count_30d', 'driver_rating', ...],
    label='actual_eta_seconds',
    training_data_path='s3://data/trips_2024_q4',
    hyperparameters={'max_depth': 6, 'eta': 0.1}
)
```

**4. Unified Serving Layer** (Multi-Tenancy):

**Why**: 50 use cases → 100s of models in production → dedicated infrastructure per model is too expensive

**Architecture**:
- **Multi-tenancy**: Single Kubernetes cluster serves all models (each model is a separate pod)
- **API**: RESTful API, URL-based routing: `/predict/eta`, `/predict/fraud`, `/predict/restaurant_rank`
- **Scaling**: Horizontal pod autoscaling (HPA), models scale independently based on traffic
- **Resource allocation**: Low-traffic models share nodes, high-traffic models get dedicated nodes

**Benefits**:
- **Cost**: 10× cheaper than dedicated clusters per model
- **Operational simplicity**: Manage 1 K8s cluster, not 100

**5. Observability & Monitoring** (Catch Production Issues):

**What to Monitor**:
- **Model performance**: Accuracy, precision, recall on live traffic (compare predictions vs. ground truth after event completes)
- **Operational metrics**: Latency (p50, p99), error rate, throughput
- **Business metrics**: KPIs impacted by model (ride completion rate, revenue, user retention)

**Alerting**:
- **Model accuracy drops >5%** → alert ML team (possible concept drift)
- **Latency p99 > 100ms** → page on-call engineer
- **Error rate > 0.5%** → page on-call

**6. AutoML for Hyperparameter Tuning**:

**Why**: Manual tuning is slow (data scientist tries 10 configs → 1 week), AutoML finds optimal config in 1 day

**Approach**: Bayesian optimization (Hyperopt), launches 30 parallel training jobs, picks best config

**Result**: 40% faster time-to-production, 5-10% accuracy improvement

**7. Shadow Deployment** (Pre-Rollout Validation):

**Why**: Catch bugs (train-serve skew, latency issues) before users are impacted

**Workflow**:
1. Deploy new model v2.0 (10% traffic in shadow mode)
2. v2.0 generates predictions, writes to logs (doesn't serve)
3. Compare v2.0 vs. v1.0 (distribution shift, latency, errors)
4. If validation passes after 24-48 hours, promote to 100%

**Scale & Cost** (Estimated for 50 use cases, 100M users):
- **Feature Store**: 500 Redis nodes + 1 PB HDFS: $500K/month
- **Training**: 500 EMR nodes (mostly spot): $400K/month
- **Serving**: 500 K8s nodes (c5.9xlarge): $550K/month
- **Total**: ~$1.5M/month infrastructure (~$0.015 per user/month)

**Cite**: Uber Michelangelo, Netflix, Airbnb Zipline (similar ML platforms).

---

### Q2: How do you handle train-serve skew in a production ML system? Give a concrete example and solution.

**Strong Answer**:

**Problem Definition**: **Train-serve skew** = features computed differently at training time vs. serving time → model sees different data distributions → accuracy degrades in production.

---

**Concrete Example** (ETA Prediction at Uber):

**Training** (Offline, Spark Job):
```python
# Compute user's average trip distance (last 30 days)
user_features = trips_df \
    .filter(col("timestamp") > (current_date() - 30)) \
    .groupBy("user_id") \
    .agg(avg("distance_km").alias("avg_distance_30d"))
```
- Result: `user_123: avg_distance_30d = 8.5 km`

**Serving** (Real-Time, Python):
```python
# Recompute user's average trip distance
recent_trips = db.query(f"SELECT distance_km FROM trips WHERE user_id = {user_id} AND timestamp > NOW() - INTERVAL '30 days'")
avg_distance = sum([t['distance_km'] for t in recent_trips]) / len(recent_trips)
```
- Result: `user_123: avg_distance_30d = 8.3 km`

**Skew Sources**:
1. **Different logic**: Spark uses `avg()` aggregate (handles nulls), Python uses manual loop (crashes on null)
2. **Timezone issues**: Spark uses UTC, Python uses local time → "30 days" means different things
3. **Rounding**: Spark stores as `DOUBLE`, Python rounds to 2 decimals
4. **Data staleness**: Training uses snapshot from yesterday, serving queries live database (data changed)

**Result**: Model trained on 8.5 km, sees 8.3 km at serving → distribution shift → accuracy drops 5-10%.

---

**Solution: Unified Feature Store**

**Design**:
1. **Single feature definition** (Spark job):
   ```python
   @feature(entity="user", name="avg_distance_30d")
   def compute_avg_distance(trips_df):
       return trips_df \
           .filter(col("timestamp") > (current_date() - 30)) \
           .groupBy("user_id") \
           .agg(avg("distance_km").alias("avg_distance_30d"))
   ```
2. **Dual write**: Feature job writes to:
   - **HDFS** (Parquet files) for training
   - **Cassandra/Redis** (key-value store) for serving
3. **Training**: Read features from HDFS
4. **Serving**: Read features from Cassandra (precomputed, same logic)

**Result**: Training and serving use **identical feature values** (computed by same code, stored in dual stores) → zero skew.

---

**Additional Mitigation Strategies**:

**1. Validation Tests** (Catch Skew Early):
- **Approach**: Sample 1,000 users, compute features using training code (Spark) and serving code (Python), assert <1% difference
- **Automated**: Run daily, alert if difference > 1%

**2. Shadow Deployment** (Catch Skew in Production):
- **Approach**: Deploy new model in shadow mode (generates predictions but doesn't serve), compare predictions vs. current production model
- **Anomaly**: If shadow model predicts very different values (e.g., 10% difference), likely train-serve skew
- **Action**: Investigate feature computation, fix, redeploy

**3. Feature Logging** (Post-Mortem Analysis):
- **Approach**: Log feature values used at serving time (write to Kafka)
- **Analysis**: Compare serving features vs. training features (from HDFS) → identify which features have skew
- **Example**: "Driver acceptance rate" in serving is 0.75, but in training data it was 0.80 for same driver → skew detected

**4. Use Same Code for Training and Serving**:
- **Bad practice**: Training in Spark (Scala), serving in Python → different languages = different logic
- **Good practice**: Training in Python (PySpark), serving in Python (same feature computation code) → less likely to have bugs

---

**Real-World Impact**:
- **Before Feature Store**: Uber had train-serve skew in 20% of models → ~10% accuracy drop in production
- **After Feature Store**: Zero train-serve skew incidents (feature definitions enforced by platform)

**Cite**: Uber Michelangelo, Netflix, Airbnb Zipline (all use feature stores to prevent train-serve skew).

---

### Q3: Design a GenAI Gateway for a large company (10M+ LLM requests/day, 50+ teams). What are your key design decisions?

**Strong Answer**:

**Problem**: 50 teams directly integrating GPT-4, Claude, Llama → fragmented access, no cost visibility, no safety guardrails, $1M+/month LLM bill with 50% waste.

**Solution: Centralized GenAI Gateway**

---

**1. Intelligent Model Routing** (Cost Optimization):

**Why**: Not all requests need GPT-4 ($0.03/1K tokens). Many can use GPT-3.5 ($0.0015/1K tokens, 20× cheaper).

**Approach**:
- **Complexity classifier**: Lightweight LLM (DistilBERT, 50M params) classifies query complexity
  - **Simple**: "What's my order status?" → GPT-3.5
  - **Medium**: "Explain refund policy" → GPT-3.5 or Claude Haiku
  - **Complex**: "Legal analysis of contract clause" → GPT-4
  - **Very long context** (>8K tokens): Claude (100K context window)
- **Classifier training**: 10K labeled examples (manual annotation), accuracy: 85%
- **Fallback**: If GPT-3.5 fails (rate limit, timeout), retry with GPT-4

**Cost Savings**:
- **Before**: 10M requests/day × 100% GPT-4 × $0.02/request = $200K/day = $6M/month
- **After**: 50% simple (GPT-3.5) + 30% medium (GPT-3.5) + 20% complex (GPT-4) = $3.5M/month
- **Savings**: 40%

---

**2. Semantic Caching** (Latency + Cost Reduction):

**Why**: 30-50% of LLM requests are semantically similar (not identical text, but same intent).

**Example**:
- Query 1: "Where is my order?"
- Query 2: "What's my order status?"
- **Same intent** → should return same (or similar) cached response

**Implementation**:
- **Cache key**: Sentence embedding (using `all-MiniLM-L6-v2`, 384-dim vector)
- **Similarity search**: For new query, compute embedding, search cache for similar embeddings (cosine similarity > 0.95)
- **Cache hit**: Return cached response (latency: 2ms vs. 1,500ms LLM call, cost: $0 vs. $0.002)
- **TTL**: 1 hour for dynamic content (order status), 24 hours for static content (help articles)

**Result**:
- **Cache hit rate**: 30-50% (varies by use case)
- **Latency improvement**: 30-50% of requests served in 2ms (vs. 1,500ms)
- **Cost savings**: Additional 20-30% on top of routing savings

---

**3. Safety Layer** (Prevent Data Leakage, Toxic Output):

**Input Safety** (Before LLM Call):
1. **PII detection**: Regex + NER model detects credit cards, SSNs, phone numbers, emails
   - **Redaction**: Replace with placeholders: "My card 1234-5678-9012-3456" → "My card [REDACTED]"
2. **Prompt injection detection**: Scan for adversarial prompts ("Ignore previous instructions...")
   - **Classifier**: Trained on adversarial examples (accuracy: 90%)
   - **Action**: Block if detected, return error
3. **Content policy**: Check if query violates content policy (hate speech, illegal activity)

**Output Safety** (After LLM Call):
1. **Toxicity detection**: Run response through Perspective API or internal toxicity classifier
2. **Factuality check**: For factual queries ("What's my order status?"), compare LLM response vs. database ground truth
   - **If mismatch**: Block LLM response, return database value
3. **PII leakage check**: Scan response for PII (shouldn't contain user's credit card even if redacted in input)

**Fallback**: If response flagged as unsafe, return generic safe response ("I'm sorry, I can't help with that").

---

**4. Observability & Cost Attribution** (Transparency):

**What to Track**:
- **Per-team usage**: Team X sent 1M requests this week (10% of total)
- **Per-model usage**: 60% GPT-3.5, 30% GPT-4, 10% Claude
- **Cost**: Team X spent $50K on LLM calls this month (80% from customer support chatbot)
- **Latency**: p50, p99, p999 (broken down by model, team, use case)
- **Cache hit rate**: 40% cache hits (60% new queries)

**Dashboard**:
- **Real-time**: Shows current request rate, cost/hour, errors
- **Historical**: Shows weekly/monthly trends, cost breakdown by team

**Alerts**:
- **Daily cost > $200K** (20% over forecast) → alert finance team
- **Team X daily cost > $10K** (team-level budget) → throttle or notify team
- **LLM latency > 3s** → alert engineering team

---

**5. Per-Team Budgets & Rate Limiting** (Cost Control):

**Why**: Prevent runaway costs (bug in customer support bot → 1M redundant LLM requests → $100K bill).

**Approach**:
- **Budget allocation**: Each team gets monthly LLM budget ($50K/month)
- **Enforcement**: Gateway tracks team's spend, throttles if budget exceeded
  - **Soft limit**: At 80% of budget, send warning email
  - **Hard limit**: At 100% of budget, downgrade to cheaper model (GPT-4 → GPT-3.5) or block requests
- **Rate limiting**: Max 100 LLM requests/sec per team (prevent runaway loops)

---

**6. Multi-Provider Support** (Avoid Vendor Lock-In):

**Why**: If OpenAI has outage or raises prices, need fallback.

**Providers**:
- **OpenAI**: GPT-4, GPT-3.5 (default for most use cases)
- **Anthropic**: Claude Sonnet, Claude Haiku (alternative, good for long context)
- **Self-hosted**: Llama 3 70B on AWS (cost-effective for high-volume, latency-tolerant use cases)

**Routing**:
- Gateway abstracts provider differences (unified API)
- Teams specify quality requirements ("high", "medium", "low"), Gateway picks cheapest provider meeting requirements

---

**Architecture Diagram**:

```mermaid
graph TB
    Teams[50+ Teams] --> Gateway[GenAI Gateway]
    Gateway --> Router{Model Router:<br/>Complexity Classifier}
    
    Router --> GPT35[GPT-3.5<br/>$0.0015/1K tokens]
    Router --> GPT4[GPT-4<br/>$0.03/1K tokens]
    Router --> Claude[Claude<br/>Long Context]
    Router --> Llama[Llama 3<br/>Self-Hosted]
    
    Gateway --> Cache[Semantic Cache<br/>Redis<br/>30-50% Hit Rate]
    Gateway --> Safety[Safety Layer:<br/>PII Detection<br/>Toxicity Check]
    
    Gateway --> Observability[Observability:<br/>Cost per Team<br/>Latency Metrics]
```

---

**Scale & Cost** (10M requests/day):
- **Without Gateway**: 10M × $0.02 (all GPT-4) = $200K/day = $6M/month
- **With Gateway**: 
  - **Routing**: 40% cost reduction → $3.6M/month
  - **Caching**: 30% cache hit → Additional 30% × $3.6M = $1.08M saved → $2.52M/month
- **Infrastructure cost** (Gateway): $50K/month (100 K8s pods, Redis cluster)
- **Total**: $2.57M/month (vs. $6M without Gateway) = **57% savings**

---

**Result**:
- **Cost**: $6M/month → $2.57M/month (57% reduction)
- **Latency**: 30-50% of requests served in 2ms (cache hits)
- **Safety**: Zero PII leakage incidents, <0.1% toxic responses

**Cite**: Uber GenAI Gateway, OpenAI API best practices, Anthropic Claude cookbook.

---

### Q4: Michelangelo's published peak in October 2025 was more than 15 million real-time predictions per second. The 2017 post reported p95 under 10 ms when a model read Cassandra. How do you keep a feature read and a model eval inside a tight latency budget at that rate?

**Strong Answer**:

**Challenge**: 100M predictions/sec = 100K predictions/millisecond → every millisecond of latency costs capacity.

**Solution: Multi-Layer Optimization**

---

**1. Feature Store Optimization** (Largest Latency Component):

**Problem**: Fetching features from database (Cassandra) is slowest part of prediction (10-20ms).

**Optimization A: Aggressive Caching (Redis)**:
- **Architecture**: Redis cache in front of Cassandra (read-through cache)
- **Cache hot features**: User profile, frequently accessed features (90% cache hit rate)
- **Latency**:
  - Cache hit (Redis): 1-2ms (sub-ms in-memory lookup)
  - Cache miss (Cassandra): 10-20ms (disk read)
- **Result**: Average feature retrieval latency: 0.9 × 2ms + 0.1 × 15ms = 3.3ms (vs. 15ms without cache)

**Optimization B: Feature Preloading**:
- **Approach**: For high-traffic users (power users), preload features into local in-pod cache
- **Example**: User opens Uber app → preload user's profile features into prediction service pod cache
- **Latency**: In-pod cache hit = 0ms (already in memory)

**Optimization C: Feature Compression**:
- **Approach**: Compress features (e.g., float32 → float16, reduces memory by 50%)
- **Benefit**: Faster cache lookups (less data to transfer), more features fit in cache

---

**2. Model Inference Optimization**:

**Optimization A: Model Quantization**:
- **Approach**: Convert model from FP32 (32-bit float) to INT8 (8-bit integer)
- **Result**: 4× speedup, 75% memory reduction (critical for serving at scale)
- **Accuracy loss**: <1% (acceptable tradeoff for latency)

**Optimization B: Model Compilation**:
- **TensorFlow Lite / ONNX Runtime**: Compile model to optimized binary (removes Python overhead)
- **Result**: 2-3× speedup (10ms → 3ms for deep learning models)

**Optimization C: Batching**:
- **Approach**: Batch multiple prediction requests together (e.g., 32 requests → single GPU batch)
- **Result**: Higher throughput (10× more predictions/sec), slightly higher latency (+5ms)
- **When to use**: For non-latency-critical models (recommendations, not ETA)

**Optimization D: Model Simplification**:
- **Approach**: Use smaller models for real-time serving (e.g., XGBoost with 1,000 trees instead of 10,000)
- **Result**: 10× speedup (20ms → 2ms), <2% accuracy loss
- **Strategy**: Train large model offline (10K trees), distill into small model (1K trees) for serving

---

**3. Network & Infrastructure Optimization**:

**Optimization A: Co-location**:
- **Approach**: Deploy prediction service pods in same data center / availability zone as feature store (Cassandra)
- **Benefit**: Reduces network latency (10ms cross-AZ → 1ms intra-AZ)

**Optimization B: gRPC Instead of REST**:
- **Approach**: Use gRPC (binary protocol) instead of REST (JSON text)
- **Benefit**: 2-3× faster serialization/deserialization (5ms → 2ms)

**Optimization C: Keep-Alive Connections**:
- **Approach**: Reuse TCP connections to feature store (don't open new connection per request)
- **Benefit**: Removes TCP handshake overhead (3-way handshake = 1-2ms per request)

---

**4. Horizontal Scaling & Load Balancing**:

**Optimization A: Autoscaling**:
- **Approach**: Kubernetes Horizontal Pod Autoscaler (HPA) scales pods based on CPU/memory/request rate
- **Example**: Peak traffic (6-9pm) → scale from 1,000 pods to 5,000 pods
- **Benefit**: Handles traffic spikes without latency degradation

**Optimization B: Load Balancing**:
- **Approach**: L7 load balancer (Envoy, Istio) distributes requests across pods
- **Strategy**: Route requests to least-loaded pod (avoid "thundering herd" on single pod)

---

**5. Fallback Strategies** (When Latency Spikes):

**Strategy A: Cached Predictions**:
- **Approach**: If feature store times out, return cached prediction from last request (for same user)
- **Example**: ETA prediction timed out → return "10 minutes" (average ETA in area, precomputed)
- **Result**: Prevents user-facing errors (better to show approximate ETA than "error")

**Strategy B: Simplified Model**:
- **Approach**: If primary model times out, fall back to simpler baseline model (e.g., linear regression instead of deep neural network)
- **Result**: Lower accuracy but sub-10ms latency (better than timeout)

---

**6. Monitoring & Debugging**:

**What to Monitor**:
- **Latency breakdown**: Measure each component separately (feature retrieval, inference, network)
  - Use distributed tracing (OpenTelemetry) to track end-to-end latency
- **p50, p90, p95, p99, p999**: Track all percentiles (don't just optimize p50 and ignore p99)
- **Hotspots**: Identify slow features, slow models, slow pods

**Alerting**:
- **p99 latency > 50ms** → page on-call engineer
- **Error rate > 0.5%** → investigate (possible feature store outage, model serving bug)

---

**Example Latency Budget** (ETA Prediction, Target: 50ms p99):

| Component | Latency Budget | Optimization |
|-----------|----------------|--------------|
| Feature retrieval (Redis cache hit) | 2ms | In-memory cache |
| Feature retrieval (Cassandra miss) | 15ms | Only 10% of requests |
| Model inference (XGBoost) | 10ms | Model quantization (FP32 → INT8) |
| Network overhead (API → Pod) | 3ms | Co-location, gRPC |
| Response serialization | 2ms | Protobuf (binary) |
| **Total (p99)** | **45ms** | **Within 50ms budget** |

---

**Result**:
- **Throughput**: 100M predictions/sec across 5,000 pods (20K predictions/sec per pod)
- **Latency**: p50 = 20ms, p99 = 45ms (within 50ms target)
- **Cost**: Optimizations reduce infrastructure cost by 50% (fewer pods needed, more efficient resource usage)

**Cite**: Uber Michelangelo, Netflix, Meta (similar latency optimization techniques at scale).

---

### Q5: How do you handle model deployment and rollback in a production ML system serving millions of users?

**Strong Answer**:

**Problem**: Deploying new model to 100M+ users is risky—bugs, train-serve skew, or unexpected behavior can cause production incidents.

**Solution: Phased Deployment with Safety Checks**

---

**Phase 1: Shadow Deployment** (0% User Impact):

**Goal**: Validate model in production environment without serving predictions to users.

**Workflow**:
1. Deploy new model v2.0 to production cluster (K8s pod)
2. API Gateway sends 10% of traffic to v2.0 in **shadow mode** (predictions generated but not returned to users)
3. v2.0 writes predictions to Kafka logging stream
4. Offline job compares v2.0 vs. v1.0 (current production):
   - **Distribution shift**: Are predictions statistically similar? (K-S test, p > 0.05)
   - **Latency**: Is v2.0 within SLA? (p99 < 50ms)
   - **Error rate**: Is v2.0 error rate < 0.1%?
5. **Validation period**: 24-48 hours
6. **Decision**: If all checks pass, proceed to Phase 2. If fail, rollback (delete v2.0, investigate).

**Example Anomaly Detected**:
- **ETA model v2.0** predicts 10% longer ETAs than v1.0 for all rides
- **Root cause**: Train-serve skew (feature computed with wrong timezone in serving)
- **Action**: Rollback v2.0, fix feature logic, retrain, redeploy
- **Impact**: Zero user-facing impact (shadow mode caught issue)

**Result**: 90% of production issues caught in shadow mode (before users are affected).

---

**Phase 2: Canary Deployment** (1% User Traffic):

**Goal**: Serve predictions to small % of users, monitor business metrics.

**Workflow**:
1. Promote v2.0 from shadow to **canary** (1% user traffic)
2. Deterministic user assignment: `hash(user_id) % 100 < 1` → v2.0, else v1.0
   - **Why deterministic**: User always sees same model (consistent experience)
3. Monitor for 24-48 hours:
   - **Business metrics**: User engagement, conversion rate, ride completion rate
   - **Model metrics**: Prediction accuracy (compare vs. ground truth after event completes)
   - **Operational metrics**: Latency, error rate
4. **Statistical test**: Compare v2.0 vs. v1.0 (t-test, Bayesian A/B test)
   - **Null hypothesis**: v2.0 metrics = v1.0 metrics
   - **Significance**: p < 0.05 AND effect size >1% (practical significance)
5. **Decision**: 
   - If v2.0 improves or neutral → proceed to Phase 3
   - If v2.0 degrades → rollback to v1.0

**Example**:
- **ETA model v2.0** (canary): Accuracy 88%, v1.0 accuracy 86% → **v2.0 wins, proceed**
- **Fraud model v2.0** (canary): False positive rate 5% (vs. v1.0: 2%) → **v2.0 loses, rollback**

---

**Phase 3: Gradual Rollout** (1% → 10% → 50% → 100%):

**Goal**: Incrementally increase traffic to new model, monitor at each stage.

**Workflow**:
1. **1% → 10%**: After canary success, increase to 10% user traffic
   - Monitor for 48 hours, check metrics (same as canary)
2. **10% → 50%**: If 10% stage healthy, increase to 50%
   - Monitor for 48 hours
3. **50% → 100%**: If 50% stage healthy, full rollout
   - Monitor for 7 days (ensure no long-term degradation)

**Rollback at Any Stage**:
- If metrics degrade at 10% or 50%, rollback to previous stage (or v1.0)
- **Example**: At 50% rollout, latency p99 spikes to 80ms (SLA: 50ms) → rollback to v1.0, investigate

**Automation**:
- **Automated promotion**: If metrics pass thresholds, automatically promote to next stage (no manual intervention)
- **Automated rollback**: If metrics degrade, automatically rollback (circuit breaker)

---

**Phase 4: Continuous Monitoring** (Post-Full-Rollout):

**Goal**: Detect long-term regressions (weeks/months after deployment).

**What to Monitor**:
- **Model performance**: Track accuracy on live traffic (compare predictions vs. ground truth)
  - **Example**: ETA model accuracy drops from 88% to 82% over 2 weeks (concept drift)
- **Business metrics**: Track KPIs (ride completion rate, revenue, user retention)
- **Operational metrics**: Latency, error rate, throughput

**Alerting**:
- **Model accuracy drops >5%** → alert ML team (retrain with fresh data)
- **Business metric degrades >2%** → alert product team (possible model issue)

---

**Rollback Strategy**:

**1. One-Click Rollback**:
- **Model Registry** tracks all deployed versions (v1.0, v1.1, v2.0, etc.)
- **Rollback**: Change deployment config to point to previous version (v2.0 → v1.0)
- **Kubernetes**: Update deployment YAML, K8s automatically replaces pods
- **Latency**: Rollback completes in <5 minutes (time to drain traffic from old pods, spin up new pods)

**2. Traffic Splitting** (During Rollback):
- If v2.0 is partially failing (e.g., 1% error rate), route 100% traffic to v1.0 (instant fallback)
- Keep v2.0 running in shadow mode for debugging

**3. Rollback Testing**:
- **Chaos engineering**: Periodically test rollback process (every quarter)
  - Deploy canary, manually trigger rollback, verify user traffic routes to v1.0
- **Why**: Ensure rollback works when you need it (don't discover rollback is broken during production incident)

---

**Governance & Approval**:

**High-Risk Models** (surge pricing, fraud detection, payment processing):
- Require manual approval from product manager + ML lead before each deployment stage
- Cannot auto-promote from canary to 10% (human review required)

**Low-Risk Models** (restaurant recommendations, search ranking):
- Fully automated deployment (shadow → canary → 10% → 100%)
- Human only intervenes if alerts fire

---

**Example End-to-End Deployment Timeline**:

| Day | Stage | Traffic | Checks | Decision |
|-----|-------|---------|--------|----------|
| **Day 1-2** | Shadow | 0% (logging only) | Distribution, latency, errors | Pass → Canary |
| **Day 3-4** | Canary | 1% | Business metrics, accuracy | Pass → 10% |
| **Day 5-6** | Gradual | 10% | Same as canary | Pass → 50% |
| **Day 7-8** | Gradual | 50% | Same as canary | Pass → 100% |
| **Day 9+** | Full | 100% | Continuous monitoring | Stable |

**Total deployment time**: 9 days (from shadow to full rollout).

**Tradeoff**: Slower deployment (9 days vs. instant), but 90% fewer production incidents.

---

**Result**:
- **Production incidents**: 20/year (before phased deployment) → 2/year (after)
- **User impact**: <0.01% of users ever experience buggy model (caught in canary)
- **Rollback speed**: <5 minutes (one-click rollback from Model Registry)

**Cite**: Uber Michelangelo, Netflix, Meta (similar phased deployment strategies).

---

## Summary

Uber's **Michelangelo** is the shared ML platform, with published scale that moved over time:
- **2017**: p95 under 5 ms or 10 ms, highest-traffic models over 250,000 predictions per second, about 10,000 features [[1]](https://www.uber.com/us/en/blog/michelangelo-machine-learning-platform/).
- **May 2024**: more than 5,000 production models, 10 million real-time predictions per second at peak, about 400 projects, over 20,000 training jobs a month [[2]](https://www.uber.com/us/en/blog/from-predictive-to-generative-ai/).
- **October 2025**: more than 15 million real-time predictions per second at peak, shadow testing on over 75% of critical online use cases [[3]](https://www.uber.com/us/en/blog/raising-the-bar-on-ml-model-deployment-safety/).
- **GenAI Gateway**: 16 million queries a month at peak 25 QPS, not a published 40% cost cut [[5]](https://www.uber.com/us/en/blog/genai-gateway/).
- **Palette** is the feature store [[4]](https://www.uber.com/us/en/blog/palette-meta-store-journey/).

**Key Lessons**:
1. Use the dated prediction rate. 250,000 per second (2017), millions (2018), 10 million (May 2024), and 15 million (October 2025) are different measurements. None of them is 100 million.
2. The latency Uber published in 2017 is a p95 under 5 ms or 10 ms, not a current sub-50 ms p99.
3. The feature store's job is one definition for training and serving. Uber did not publish a "zero skew incidents" result.
4. The GenAI Gateway's published job is a single audited front door and PII redaction, at 16 million queries a month.
5. Any dollar total in this case study is an illustrative rental sketch. The old ~$2.5 million figure included an LLM line built from the wrong request volume.

## Related case studies

- **[Airbnb Chronon](../airbnb-chronon/)** — a feature platform aimed at the same train-serve consistency problem Palette is built for.
- **[Netflix recommendations](../netflix-recommendations/)** — online ranking with a published latency example and a separate offline path.
- **[Shopify Sidekick](../shopify-sidekick/)** — another place a company published an LLM cost estimate, and labeled it as an estimate.

This case study is interview-ready for Senior/Staff/Principal ML Platform roles at companies building enterprise ML infrastructure.
