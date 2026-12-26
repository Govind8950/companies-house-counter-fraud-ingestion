# Companies House Counter-Fraud Ingestion | Azure Databricks

A UK public-data engineering case study: turning company profiles, filing histories and officer records into structured, validated datasets for risk review. This is a portfolio project, not a live fraud-detection service.

**Stack:** Azure Databricks · Python · PySpark · REST API · Delta Lake · Medallion architecture

## Results at a glance

| Validated API loads | Distinct companies | Silver filing records |
| ---: | ---: | ---: |
| 60 | 20 | 59,907 |

These figures describe the recorded portfolio validation run, not production throughput or fraud cases identified.

## Engineering approach

- Config-driven ingestion of Companies House profiles, filings and officer records, with API pagination and credentials retrieved through Databricks Secrets.
- Raw JSON preserved before conversion into three Bronze Delta tables; run manifests support load verification.
- Silver transformations structure the source records for analysis; Gold outputs provide curated company-review datasets.
- Validated all 60 company-endpoint loads and confirmed the same 20 distinct companies across the three Bronze tables.

## Architecture

```mermaid
flowchart LR
  A[Companies House API] --> B[Config-driven ingestion]
  B --> C[Raw JSON and run manifests]
  C --> D[Bronze Delta tables]
  D --> E[Silver transformations]
  E --> F[Gold review outputs]
  G[Databricks Secrets] -.-> B
```

## Explore the implementation

| Layer | Source code | Purpose |
| --- | --- | --- |
| Ingestion | [Notebook](src/ingestion/01_ingest_companies_house.ipynb) · [Configuration](src/ingestion/config.json) | API ingestion and configuration |
| Bronze | [Source](src/bronze) | Raw source tables and validation |
| Silver | [Source](src/Silver) | Structured records |
| Gold | [Source](src/Gold) | Curated outputs for review |

## Reproducing the workflow

1. Use the `dev` branch in a Databricks workspace with access to Delta tables.
2. Review the ingestion configuration and notebook; configure a Companies House API credential through Databricks Secrets. Do not commit credentials.
3. Run ingestion, then the Bronze, Silver and Gold notebooks in dependency order, using the configured workspace paths and table names.
4. Inspect the run manifests, distinct company counts and resulting tables. Outputs may vary as the public source changes.

The documented validation is from the recorded project run; the workflow has not been independently rerun as part of this documentation update.

## What this demonstrates

Practical REST API ingestion, metadata-driven configuration, secure credential handling, data-quality checks, Delta Lake transformations and analytical data delivery.

[Implementation and validation commit](https://github.com/Govind8950/companies-house-counter-fraud-ingestion/commit/c96b2af28ffa095fe3bc7bbb0a53a5aad391d505) · [Engineering portfolio](https://github.com/Govind8950)
