# Landscape: agentic data engineering

Read on 2026-12-11 from search results and snippets, not full site reads. Claims are the companies' own. Check a company's own pages before relying on a row.

## Closest to Antara

| Company | What it says it does | Human control | Deployment | Notes |
| --- | --- | --- | --- | --- |
| WALT AI | Five agents that build and run a data platform. Context graph, deterministic SQL. | Humans supply intent and judgment. | Not stated. | Full notes in companies/walt/. |
| Data Workers | Specialised data agents plus a context graph that detect, diagnose, fix, review and verify data work on Snowflake, Databricks and BigQuery. Works inside Claude Code, Cursor and Codex. | "A named human in control". | Not seen. | Open-core: the commercial platform adds the governed write path, a hosted context graph and a catalog control plane. |
| NVIDIA Auto Ontology | Open-source Python framework that builds an ontology and semantic catalog from enterprise metadata. | Not seen. | Self-run, docker compose. | Supports Databricks, Postgres, Snowflake, DuckDB. Exposes an MCP server. Closest to the Antara ontology store. |
| Valved | Open-source control plane over dlt and dbt, from natural language to production pipelines. | Not seen. | Self-hosted, Apache 2.0, v0.1. | Early. Self-hosted and open like Antara. |
| Upriver | AI-native data engineering platform. Context engine plus coordinated agents that maintain pipelines. Works inside Claude and Cursor. | Not seen. | Not seen. | $14M seed, June 2026. |
| Maia (Matillion) | Autonomously creates, manages and evolves data products. | Not seen. | Not seen. | Established vendor with an agent product. |
| TensorStax, Ardent AI | AI data engineer startups. | Not seen. | Not seen. | Seed-stage. Pre-seed for Ardent. |
| Cube | AI agents that build a semantic layer, on an open-source semantic layer. | Not seen. | Not seen. | Claims 200+ companies running it. |

## Operations and observability side

| Company | What it says it does |
| --- | --- |
| Acceldata | Autonomous Data and AI Platform. Data quality, governance and observability, across cloud, on-premises, hybrid and sovereign environments. |
| definity | Agentic data engineering for lakehouse and Spark pipelines: cost, job failures, runtime intelligence. $12M Series A, April 2026. |
| Zipher | Agents decide how data workloads run to cut cloud cost. $53M across seed and Series A. |
| Estuary | Agents build pipelines from a prompt and repair connector failures. The repair goes through a sandbox test and a pull request for human approval. |

## Big vendors moving in

- Qlik: Agentic Data Engineering is generally available in Qlik Talend Cloud. Agents propose changes for an engineer to approve.
- Snowflake: describes five maturity stages. Stage 3 has agents propose changes and nothing runs without explicit human approval.
- dlt: publishes its own agentic data engineering approach, with agents writing reviewable code and human approval.
- Databricks: Genie ontology and metric views build learned context from dashboards and query history.
- Gartner is quoted by Qlik as predicting that by 2029, agentic data management will automate 75% of data engineering workflows.

## What this means for Antara

- Human approval is not unique. WALT frames humans as supplying judgment, Data Workers names a human in control, Estuary uses pull-request approval, and Snowflake and Qlik both describe approval before changes run. It is the expected pattern. Antara's version is a steward approving each ontology claim, which is more specific than most.
- Running in the customer's own cluster, driven from Git, with read-only source connections, is less common among funded vendors. Acceldata says hybrid and sovereign. Valved and NVIDIA Auto Ontology are open and self-run. Treat this as the stronger difference and confirm it against each company's deployment pages.
- The ontology builder is the contested ground: WALT, NVIDIA Auto Ontology, Databricks and Cube all build context automatically. Antara's builder is not built.
- Operate and govern are where funded companies are spending: definity, Zipher, Acceldata.
