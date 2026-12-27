# Companies House | Incremental Lakehouse Pipeline

![Databricks](https://img.shields.io/badge/Databricks-EF3E2B?style=flat-square&logo=databricks&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD8?style=flat-square)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)

An end-to-end, configuration-driven data engineering project built on Databricks and the UK Companies House REST API. The pipeline transforms raw company information, filing histories and officer appointments into validated, analyst-ready datasets for company relationship and potential conflict-of-interest reviews.

## Project at a glance

| Metric | Verified result |
|---|---:|
| Companies onboarded | 35 |
| Company-endpoint loads validated | 105/105 |
| Filing records published | 75,582 |
| Silver records validated | 77,251 |
| Workflow tasks completed | 7/7 |
| Latest LIVE end-to-end execution | 6m 03s |
| Configuration-only expansion | 30 → 35 companies |

## Architecture and data flow

![Animated lakehouse data flow](docs/Companies_House_Data_Flow.gif)

<details>
<summary>View static architecture diagram</summary>

![Companies House architecture](docs/Companies_House_Architecture.png)

</details>

## Business objective

The objective was to turn publicly available company data into a reliable analytical solution that enables analysts to review filing activity and identify relationships between officers and multiple companies.

The engineering challenge was not simply retrieving data. It was designing a reusable pipeline that could expand to additional companies without rewriting code, recover safely from failures, maintain data quality and publish consistent reporting datasets.

> Shared-officer relationships are indicators for further investigation, not evidence of fraud or wrongdoing.

## Technical architecture

```mermaid
flowchart LR
    C[Company configuration] --> I[API ingestion]
    A[Companies House REST API] --> I
    I --> R[Raw JSON and checkpoints]
    R --> B[Bronze Delta]
    B --> V[Bronze quality gate]
    V --> S[Silver standardisation]
    S --> G[Gold business metrics]
    G --> Q[Serving quality gate]
    Q --> P[Validated publication]
    P --> D[Databricks dashboard]
    I -.-> M[Audit and monitoring]
    V -.-> M
    S -.-> M
    G -.-> M
    Q -.-> M
```

| Layer | Responsibility |
|---|---|
| Ingestion | Configuration-driven API extraction, pagination, incremental processing, raw payload persistence and checkpoints. |
| Bronze | Preserve raw endpoint data in Delta tables and validate completeness, duplicates and invalid records. |
| Silver | Standardise company profiles, filing histories and officer appointments into structured datasets. |
| Gold | Generate company-review metrics and shared-officer relationship indicators. |
| Serving | Validate business-ready datasets and publish a consistent snapshot to the analytical dashboard. |

## Engineering features

- **Metadata-driven ingestion:** Company registration numbers are managed through configuration rather than hard-coded notebook logic.
- **Incremental processing:** Existing filing histories are processed incrementally; new companies receive a full historical load. Overview and officer endpoints are refreshed in full.
- **Idempotent processing:** Delta MERGE operations and deterministic record identification help prevent duplicate insertion during reprocessing.
- **Data quality:** Completeness, duplicate and invalid-record checks are enforced through stage-specific validation gates.
- **Orchestration:** Seven dependent Databricks Jobs tasks automate the complete data flow using shared execution identifiers.
- **Observability:** Persistent audit records capture execution status, durations, processed counts and failure details.
- **Controlled publication:** Reporting is updated only after the required quality gates succeed.
- **Security:** API credentials are managed through Databricks Secrets and excluded from version control.

## Workflow orchestration

```mermaid
flowchart LR
    A[Ingest] --> B[Bronze write]
    B --> C[Bronze validate]
    C --> D[Silver profiles]
    D --> E[Silver filings and officers]
    E --> F[Gold]
    F --> G[Publish serving views]
```

The job supports two execution modes:

| Mode | Purpose |
|---|---|
| `REPLAY` | Reprocess an existing verified snapshot without a fresh API ingestion. |
| `LIVE` | Retrieve and process a new snapshot when the source configuration changes. |

A replay safeguard prevents processing an outdated snapshot if the company configuration has changed. Downstream tasks are blocked when a required upstream quality gate fails.

## Validation and testing

| Test | Verified outcome |
|---|---|
| Initial 25-company snapshot | 75 endpoint loads |
| 30-company incremental expansion | 90/90 endpoint loads |
| Automated REPLAY test | 7/7 tasks succeeded in 3m 19s |
| Configuration-only expansion | Five additional companies onboarded without notebook-code changes |
| Latest LIVE test | 35 companies, 105/105 endpoint loads, 7/7 successful tasks |
| Silver validation | 77,251 records |
| Gold validation | 39 records |
| Serving validation | 48 records |
| Dashboard verification | 35 companies and 75,582 filings |

The endpoint count represents logical company/endpoint combinations, not the total number of paginated HTTP requests. REPLAY and LIVE durations are not directly comparable performance benchmarks.

## Failure handling and recovery

The project incorporates persistent checkpoints, audit logging, dependency-based execution and quality gates to support controlled recovery.

A practical negative test demonstrated that changing the company configuration while using REPLAY mode correctly rejected the execution. Switching to LIVE mode created a fresh source snapshot and successfully processed the expanded company list through the dashboard.

This reinforces an important engineering principle: a successful workflow alone does not guarantee healthy data. Completeness, consistency and freshness must also be verified at the point of consumption.

## Technology stack

| Category | Technologies |
|---|---|
| Data platform | Databricks, Unity Catalog, Delta Lake |
| Data processing | Python, PySpark, Apache Spark, Spark SQL |
| Integration | REST APIs, JSON, metadata-driven ingestion |
| Architecture | Lakehouse, Medallion Architecture, ETL/ELT |
| Reliability | Incremental loading, MERGE, checkpoints, quality gates, audit logging |
| Orchestration | Databricks Jobs, parameterised workflows |
| Reporting | Databricks SQL dashboards |
| Version control | Git, GitHub |

## Scalability and future improvements

The configuration-driven design can accommodate additional companies without changing the core notebook logic. A workload of 3,500 companies would involve at least 10,500 logical endpoint loads, plus pagination. That scale has not yet been benchmarked.

Planned production-hardening improvements include:

- Rate-limit-aware ingestion and controlled parallel processing.
- Large-scale performance and cost benchmarks.
- Automated integration and failure-recovery tests.
- Independent dashboard freshness and SLA monitoring.
- Environment-specific CI/CD and deployment automation.

## Source and acknowledgement

Public company data is provided by [UK Companies House](https://find-and-update.company-information.service.gov.uk/).

This is an independently developed data engineering portfolio project demonstrating industry-oriented architecture, reliability and analytics engineering practices. It is not a production fraud-detection system.

---

**Govind Rajput | Data Engineer**

[LinkedIn](https://www.linkedin.com/in/govindrajput/) · [GitHub](https://github.com/Govind8950)
