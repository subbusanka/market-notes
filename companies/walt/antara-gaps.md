# Antara gaps against WALT

Written 2026-12-11. WALT's side is from its public pages and is the vendor's own claims. Antara's side is the state of the repos on that date.

| Area | WALT | Antara today | Gap |
| --- | --- | --- | --- |
| Ingest | Ingestor agent connects to any source on any schedule. | Data sources page and connections service, read-only connections. | No scheduled ingestion. Antara reads sources, it does not load them. |
| Transform | Transformer agent cleans and models data, including medallion layers. | Generate tab is a placeholder. | Nothing generates pipelines or models yet. |
| Context graph | Builds ontology, entity resolution, lineage and KPIs autonomously. | Ontology store with claim states. Discovery store queues column-pair hints. | The builder that turns hints into claims is not built. No lineage and no KPI harvesting. |
| Analytics and BI | Reasoner answers business questions and builds dashboards. | Developer query agent design, with grounded and exploratory answer labels. | Not delivered as a product. |
| Operate | Operator agent monitors and fixes quality and pipeline issues. | Freshness page shows what is stale. | No agent that monitors runs or repairs failures. |
| Govern | Governor agent enforces policy and compliance. | Steward approvals and tool approvals. | No policy engine or audit-evidence reporting. Roles other than data-steward are not made yet. |
| Human approval | Humans supply intent and judgment. | Approval on every claim and tool. | None. This is Antara's difference. |
| Deployment | Not stated. | Runs in the customer's own cluster, driven from Git. | None. Worth saying on the site. |
| Security | Not stated. | Keycloak sign-in, role checks planned. | Public sign-in is not behind Cloudflare. The bootstrap job's Keycloak user is full-admin. |
| MCP | Reasoner offered over MCP. | Ontology store exposes MCP. | The Claude entry under Generate is a placeholder. |
| Public site | Full site, blog, handbook, demo, conference booth. | One page with a tagline and a portal link. | No product description, no demo, no write-up. |
| Evidence | Unnamed customer logos and self-reported numbers. | Lab, notes app, Hydration graph. | No customers and no benchmark. |
