# E-commerce Recommendation Platform

A shopper adds a laptop to their cart. Which ten products should the store recommend next, and what evidence supports each suggestion?

This project will use views, cart additions and purchases to rank products, identify items frequently purchased together and explain recommendations. It will cover the full path from raw events to a versioned model served through an API.

**Status** — Project specification. The repository does not yet contain a runnable implementation. The diagrams, endpoints and directory layout below describe the planned system.

## Roadmap

| Release | Scope | Completion criteria |
| --- | --- | --- |
| 1.0 · Batch recommendations | Ingest historical events, validate data, compute features, train models and serve ranked results. | A local run reproduces the evaluation report and serves recommendations for both known and new visitors. |
| 2.0 · Streaming and monitoring | Replay events through Kafka, process them with PySpark, cache recent features in Redis and add Prometheus and Grafana. | Replay tests verify that duplicate events do not change counts. Dashboards show feature freshness, drift and API latency. |
| 3.0 · Product knowledge graph | Add Neo4j, semantic retrieval and LLM-generated explanations grounded in catalog facts. | Each explanation traces back to a graph relationship or observed interaction. Evaluate the new ranking against the batch baseline. |

## Batch architecture

```mermaid
flowchart TD
    A[Retailrocket event files] --> B[Airflow ingestion]
    B --> C[(MinIO raw snapshots)]
    C --> D[Pandera validation]
    D -->|Invalid rows| E[(Quarantine and quality report)]
    D -->|Valid rows| F[pandas and NumPy features]
    F --> G[(PostgreSQL feature snapshots)]
    G --> H[scikit-learn training]
    H --> I[Temporal evaluation]
    I --> J[MLflow tracking and registry]
    J -->|Approved model| K[FastAPI]
    G -->|Latest eligible features| K
    K --> L[Ranked items and reasons]
```

Airflow will orchestrate ingestion, feature generation and scheduled retraining. The API will read precomputed features and load an approved model independently of the training schedule.

## Data and validation

Start with [Retailrocket](https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset) for visitor interactions. Replay historical files in event-time order to simulate daily arrivals. Keep raw files outside Git and record their checksums in a dataset manifest.

[Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and [Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) are alternatives for separate order and basket experiments. Their identifiers should not be joined to Retailrocket.

| Event field | Pandera validation rule |
| --- | --- |
| `visitorid`, `itemid` | Required non-negative integers |
| `timestamp` | Valid Unix timestamp in milliseconds, converted to UTC |
| `event` | One of `view`, `addtocart` or `transaction` |
| `transactionid` | Required for purchases and nullable for other events |

- Track the source file and row number so retries do not duplicate events. Preserve genuine repeat views.
- Quarantine invalid rows with a reason and report accepted, rejected and replayed row counts.
- Stop downstream jobs on missing required columns or a rejection rate above a configured limit. Keep the last valid snapshot available.

## Features and prediction target

For every visitor and candidate item at cutoff time **t**, predict whether the visitor will purchase that item in the next seven days. Use only events strictly before **t** for features and candidate selection. Exclude training examples without a complete label window.

| Feature | Definition at the cutoff |
| --- | --- |
| `user_views_7d` | Visitor views in the previous seven days |
| `user_purchases_30d` | Distinct visitor transactions in the previous 30 days |
| `product_popularity` | Distinct visitors who interacted with the item in the previous seven days |
| `cart_conversion_rate` | Share of prior item cart additions followed by a purchase within seven days, using only fully observed windows |
| `days_since_last_purchase` | Days since the visitor's last purchase, with a separate indicator for no history |
| `user_product_views` | Prior views of this item by the visitor |
| `category_affinity` | Share of visitor interactions in the item's category when category metadata is available |
| `product_cooccurrence` | Number of distinct past transactions containing both items |

Use pandas for joins and time-window aggregations, NumPy for numerical transformations and PostgreSQL for versioned feature snapshots. Test that adding a future event cannot change an earlier snapshot.

## Training and evaluation

1. **Popularity baseline.** Rank by recent product popularity. Use this list for visitors with no history.
2. **Candidate retrieval.** Compute cosine similarity from item interaction vectors. Add products that appeared in the same baskets as items in the visitor's history. Keep a reason for each candidate.
3. **Purchase ranking.** Compare scikit-learn logistic regression and random forest classifiers on the same candidate set. Sort by predicted purchase score and return up to ten unique items.

Split examples chronologically into training, validation and test periods. Leave enough time between periods for the previous seven-day labels to mature. Fit preprocessing on training data only.

| Question | Measures |
| --- | --- |
| Are relevant items near the top? | NDCG@10, the primary ranking metric |
| How many recommendations convert, and how many purchases are recovered in the historical data? | Precision@10 and Recall@10 against held-out purchases |
| How well does the classifier separate purchased and unpurchased candidates? | PR-AUC and ROC-AUC |
| Can the service handle concurrent requests? | Requests per second, p50/p95/p99 latency and error rate under a documented workload |

Report ranking results separately for new and returning visitors. Record the number of eligible visitors and the share of held-out purchases present in the candidate pool. Offline results do not establish an increase in live sales.

### Model lifecycle

Log dataset checksums, cutoff dates, feature definitions, Git commit, random seed, parameters, training duration, metrics and model artifacts in MLflow. Compare candidates on validation data. Promote a candidate only if it improves NDCG@10 over the current benchmark and passes data quality and serving checks. Keep the previous version available for rollback. Reserve the test period for final reporting.

## Planned API

| Method and path | Response |
| --- | --- |
| `GET /health` | Service and model readiness |
| `GET /recommendations/{user_id}` | Ranked products, scores, reasons and model version for a visitor |
| `GET /products/{item_id}/similar` | Similar products and similarity scores |
| `POST /predict` | Purchase score for a visitor and item |
| `GET /model/info` | Active version, training cutoff and feature version |
| `GET /metrics` | Request counts, errors and latency metrics |

Illustrative response for `GET /recommendations/15284` with two results shown. Scores are ranking signals.

```json
{
  "user_id": 15284,
  "model_version": "3",
  "recommendations": [
    {"product_id": 4812, "score": 0.94, "reason": "Frequently bought with an item in your cart"},
    {"product_id": 9321, "score": 0.87, "reason": "Similar to products you recently viewed"}
  ]
}
```

## Implementation plan

| Phase | Deliverable | Estimated hours |
| --- | --- | ---: |
| 1. Ingestion | Airflow DAG, MinIO snapshots, incremental PostgreSQL loads and retry tests | 10–15 |
| 2. Data quality | Pandera schemas, quarantine and quality reports | 5–8 |
| 3. Features | Reusable time-window aggregations and leakage tests | 10–15 |
| 4. Models | Baseline, candidate retrieval, ranking and chronological evaluation | 12–18 |
| 5. MLflow | Reproducible experiments, model registration and promotion checks | 5–8 |
| 6. Serving | FastAPI endpoints, fallback recommendations and API tests | 8–12 |
| 7. Reliability | Docker Compose, pytest, GitHub Actions, structured logs, load tests and documentation | 10–15 |
| **Total for version 1** | **Excludes streaming and graph extensions** | **60–91** |

### Proposed repository layout

```text
.
├── dags/
│   ├── ingestion_pipeline.py
│   ├── feature_pipeline.py
│   └── training_pipeline.py
├── src/
│   ├── ingestion/
│   ├── validation/
│   ├── preprocessing/
│   ├── features/
│   ├── training/
│   ├── evaluation/
│   ├── serving/
│   └── monitoring/
├── infrastructure/
│   ├── airflow/
│   ├── postgres/
│   ├── mlflow/
│   └── minio/
├── notebooks/exploratory_analysis.ipynb
├── tests/
│   ├── unit/
│   ├── integration/
│   └── data_quality/
├── docs/architecture.md
├── .github/workflows/
├── docker-compose.yml
├── pyproject.toml
├── Makefile
└── README.md
```

### Version 1 acceptance tests

- [ ] A clean checkout runs a small synthetic dataset through the pipeline with Docker Compose.
- [ ] Replaying the same batch produces identical row counts and features.
- [ ] Invalid rows are isolated and a broken schema blocks training.
- [ ] Future purchases affect labels but cannot leak into past features.
- [ ] MLflow records a reproducible comparison against the popularity baseline.
- [ ] API tests cover known visitors, new visitors, duplicate recommendations and model rollback.
- [ ] CI runs pytest on synthetic fixtures without requiring a dataset account. A separate report documents measured performance on the full dataset.

## Knowledge graph extension

```mermaid
flowchart LR
    A[Shopper] -->|Viewed| B[Laptop]
    A -->|Purchased| C[Mouse]
    B -->|Frequently bought with| C
    B -->|Compatible with| D[Docking station]
    B -->|Belongs to| E[Electronics]
    B -->|Used for| F[Remote work]
    F -->|May involve| G[Webcam]
```

The example illustrates the distinction between observed behavior and catalog facts. Co-purchase counts support a “frequently bought together” explanation. Compatibility requires verified product specifications. Use an enriched or synthetic catalog with explicit provenance for these relationships. Retrieve relevant graph paths and product descriptions with semantic search, then use an LLM to explain only the evidence retrieved. Fall back to a template when the evidence is insufficient.
