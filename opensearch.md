---
aliases:
  - elasticsearch
---
[[_aws_service]] [[_non_aws_service]] 

> AWS hosted/managed open source search and analytics suite. great for full text search and log analytics. OpenSearch cluster.

not good for structured relational data analysis

[[opensearch_ingestion_pipelines]] can process data from [[s3]]

[[opensearch_dashboards]] are not a good fit for [[bi]], no visual pivoting, tabular reporting etc

Can do document search, rag, vector search

- core
- data prepper (server side data collector/aggregate/prep before using with opensearch core)
- vector engine
- dashboards (for visualising opensearch results)