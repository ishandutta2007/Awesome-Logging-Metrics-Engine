# Awesome-Logging-Metrics-Engine

## Top Logging & Metrics Engine Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Unified Telemetry Storage, Columnar Metrics Engines & Self-Hosted Observability Backends*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Logging & Metrics Engines**. These tools ingest, store, and query the two highest-volume telemetry signals—logs and metrics—often in a unified backend so engineers can correlate a metric spike with the log lines that explain it, without switching tools or query languages.

**Examples** include Elastic Observability, Datadog, Grafana Cloud, New Relic, Splunk Cloud, Sumo Logic, Coralogix, VictoriaMetrics Cloud, Chronosphere (Cortex XCOR), LogicMonitor, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the storage and query-engine layers**. **VictoriaMetrics** is the open-source metrics engine beneath VictoriaMetrics Cloud—stateless components, PromQL compatibility, and high-cardinality performance . **Grafana Loki** is the open-source log aggregation engine beneath Grafana Cloud—label-indexed for cost-efficient retention . **Elasticsearch** provides the open-source core beneath Elastic Observability, with a new columnar metrics engine delivering **3.75 bytes per data point** and time-series queries **up to 160× faster** than earlier TSDS versions . The gap versus SaaS is **managed operations and vendor-backed SLAs**—Elastic Cloud Standard starts at **$99/month** with limited support, while Datadog Log Management charges **$0.10/GB ingested plus $1.70 per million indexed events** at 15-day retention .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Elastic Observability](https://www.elastic.co/observability)**  
  **Unified logs, metrics, and traces on a single backend**—the new **columnar metrics engine** is purpose-built for TSDS workloads, delivering **3.75 bytes per data point** for OpenTelemetry metrics, time-series queries **up to 160× faster** than earlier TSDS versions and **up to 30× faster than Prometheus**, and **up to 50% higher indexing throughput** . **Prometheus native support**: metrics arrive via Prometheus Remote Write and land in the same columnar store without semantic changes; **PromQL works natively in Kibana**—existing queries, dashboards, and alert rules migrate without modification . **ML anomaly detection** runs automatically on infrastructure metrics, so alerts include context on what changed and how severe the deviation is . **Elastic Cloud pricing**: **Standard $99/month** includes distributed Elasticsearch, AutoOps monitoring, Security (detection engine, prebuilt rules, CSPM/CNVM), Observability (APM, logs, metrics, synthetics), and **limited support with 3-business-day response** . **Gold $114/month** adds Reporting, Watcher, third-party alert actions. **Platinum $131/month** adds advanced security, ML anomaly detection, cross-cluster replication, **99.95% monthly uptime SLA**. **Enterprise $184/month** adds searchable snapshots, ES|QL data federation to S3, Elastic Inference Service, Agent Builder, SAML SSO . **Metrics pricing**: on Serverless, **TSDS metrics cost 25% of the standard Observability per-GB rate** for both ingest and retention . **Best for**: teams wanting logs and metrics in one backend with native PromQL and a fast columnar metrics engine—accepting that advanced features require Platinum or Enterprise .

- **[Datadog](https://www.datadoghq.com/)**  
  **Modular observability with ingest-plus-index log pricing**—**Log Management $0.10/GB ingested plus $1.70 per million indexed events** at 15-day retention ($1.27 at 7-day) . **Infrastructure Monitoring starts at $15/host/month** billed annually . **Critical billing behavior**: commitments are monthly—if you over-consume, the committed amount is subtracted and **on-demand usage is charged with a 50% premium** . **Log archiving without indexing** allows keeping data cheaply—only critical logs need indexing . **High-cardinality tags** generate large volumes of data and higher charges—each unique combination of a metric and its tags is a separate billable entity . **Best for**: cloud-native teams wanting the broadest product range—accepting that the bill climbs fastest on add-ons, custom metrics, and extended retention .

- **[Grafana Cloud](https://grafana.com/)**  
  **Managed LGTM stack with $19/month platform fee**—free tier includes **10k active series, 50 GB logs, 14-day retention** . **Pro** adds usage-based billing: **Metrics $6.50/1k series** (as low as **$3/1k** with annual commit), **Logs $0.050/GB process + $0.400/GB write + $0.100/GB retain** . **Retention**: **13 months for metrics**, **30 days for logs** on Pro . **Adaptive Metrics** eliminates unused time series through aggregation and cardinality optimization—**up to 80% optimization** . **Adaptive Logs** identifies commonly ingested log patterns and recommends dropping unused telemetry—**up to 50% ingest optimization** . **Enterprise starts at $25,000/year spend commit** with custom retention and deployment flexibility (Public Cloud, Federal Cloud, or Bring Your Own Cloud) . **Best for**: teams wanting a fully open-source-rooted stack with published per-GB and per-series rates—accepting that 14-day retention on free tier limits historical analysis .

- **[New Relic](https://newrelic.com/)**  
  **Single ingest-based pricing for logs, APM, and metrics**—**100 GB/month free ingest**, one full-platform user, unlimited free basic users, no credit card required . **Ingest beyond free allowance**: **$0.40/GB original** or **$0.60/GB Data Plus**; EU data center adds **$0.05/GB** . **User pricing**: **Full-platform $99 on Standard** (after $10 first user) or **$349/user annually on Pro**; **unlimited basic users cost $0** on every edition . **Pro and Enterprise** can choose **full consumption pricing with no user licenses**—everything covered by ingest alone . **One query language** across all telemetry—logs, traces, metrics, events, errors land in one store . **Pipeline Control and sampling** can trim volume before it counts . **Best for**: teams wanting one meter for all telemetry with a generous free tier—accepting that ingest dominates at high volume and user fees dominate at low volume with full-platform users .

- **[Splunk Cloud](https://www.splunk.com/)**  
  **Enterprise SIEM and observability with Activity-Based Pricing (ABP)**—commit to an annual dollar amount based on daily search and data ingest capacity; search and ingest usage tracked against commitment . **Included capacity package**: **Machine Data Lake up to 10 TB**, **Federated Search 100 searches/day** (weighted by compressed GB scanned: <10 GB = 1 search, 10–100 GB = 5 searches, >100 GB = 25 searches), **Ingest Processor 500 GB/day** . **Ingest-based subscriptions**: can exceed daily index volume **a maximum of five times in a calendar month**—beyond that, sales intervention or excess usage invoices . **ABP subscriptions** do not have the daily index-volume exceedance policy . **Best for**: large enterprises with high ingest needing mature SIEM—accepting annual commitments and capacity modeling .

- **[Sumo Logic](https://www.sumologic.com/)**  
  **Cloud-native SIEM and observability with Flex pricing**—**$0 ingest, unlimited users, cloud-scale, 100% indexed data immediately available** . **Pricing model**: credits as a flexible value pool—**no overage penalties from ingest spikes** . **Example**: **$3.14 per TB scanned** at 500–750 GB ingested per scan . **Small storage fee** for keeping data within the Sumo platform—customers typically retain data for post-incident analysis . **Best for**: security operations teams wanting SIEM with predictable credit-based pricing—accepting that scanned-data pricing rewards query efficiency .

- **[Coralogix](https://coralogix.com/)**  
  **Observability with units as a flexible currency**—**1 unit = $1.50 worth of logs, metrics, and traces** across pipelines . **Pipeline pricing examples**: **$0.42/GB** (frequent search), **$0.16/GB** (monitoring), **$0.06/GB** (compliance) . **AI tokens**: **$1.50 per 1M tokens** for AI Center workloads . **Critical billing rule**: **unused units or tokens expire at the end of the subscription term**—no carry-forward, refund, or credit toward future usage . **Pay-As-You-Go** allows ingesting up to **2× daily plan quota**; beyond that, data is temporarily blocked until 00:00 UTC . **S3 archiving**: logs and traces compress **5×** (effective **$0.003/GB**); metrics compress **30×** (effective **$0.000033/GB**) . **Best for**: teams wanting flexible unit-based pricing across logs, metrics, traces, and AI—accepting that unused units expire and daily quotas can block ingestion .

- **[VictoriaMetrics Cloud](https://victoriametrics.com/cloud/)**  
  **Managed metrics, logs, and traces with Compute Unit pricing**—**starts from less than $200/month**; **4 CU** benchmarked for **~32K logs/second** (>1 TB/day before compression) for under **$1,000/month** . **Cluster tiers**: scale from **~1 million to 100 million active time series**; move between tiers **without support intervention** . **Same pricing model for metrics, logs, and traces**—Compute Units across all signals . **No per-seat costs**—other platforms charge per user, which can become a problem for big organizations . **HA by default** on all cluster tiers—**99.95% SLA** . **Pay for what you use in compute units**—a spike overnight does not translate into an overage bill . **Best for**: teams wanting high-cardinality metrics and logs with managed operations—accepting CU-based pricing that rewards understanding your read/write profile .

- **[Cortex XCOR (formerly Chronosphere)](https://chronosphere.io/)**  
  **Observability platform pricing for persisted data, not collected data**—formerly Chronosphere, acquired by Palo Alto Networks in January 2026 and relaunched as Cortex XCOR on October 1, 2026 . **Core model**: scores incoming metrics, logs, and traces by use; customers set policies for how aggressively to filter what they store; **charged mainly for what persists** after policies apply, with **no separate charge for access** . **Claimed 89% average data reduction** through filtering . **OpenTelemetry-compliant collectors**—no proprietary agent lock-in . **Consumption budgets** can be partitioned by team, service, or environment—when one partition nears its cap, only its lower-priority data is shed . **Best for**: enterprises wanting to control telemetry volume through policy-driven filtering—accepting that filtering has a diagnosis cost when data is dropped .

- **[LogicMonitor](https://www.logicmonitor.com/)**  
  **Hybrid Unit (HU) licensing across three packages**—**On-prem resource**: 1 resource = 1 HU; **Cloud IaaS**: 1 instance = 1 HU; **Cloud PaaS**: 7 resources = 1 HU; **Kubernetes**: 7 pods = 1 HU; **OpenTelemetry metrics**: 100 GB = 1 HU; **Cloud cost analysis**: $6,000 in analyzed costs = 1 HU . **Packages**: **LM Essentials**, **LM Advanced**, **LM Signature**—each bundles a unified platform under a single license, with AI credit allowances scaling by package . **Example**: 120 on-prem devices + 120 cloud IaaS + 10 PaaS + 20 K8s pods + 10 APs + 200 GB OTel metrics + $12,000 cloud cost analysis = **274 HUs** . **Best for**: organizations wanting flexible hybrid resource units across on-prem, cloud, and Kubernetes—accepting that HU calculation requires careful resource inventory .

## Open-Source GitHub Projects

- **[VictoriaMetrics (open source)](https://github.com/VictoriaMetrics/VictoriaMetrics)**  
  **Fast, cost-effective time-series database**—the open-source engine beneath VictoriaMetrics Cloud, Apache 2.0 . **Architecture**: stateless components (vminsert, vmselect) uniquely suited to **Kubernetes HPA** . **Stack**: VictoriaMetrics (metrics, GA), VictoriaLogs (logs, pre-GA), VictoriaTraces (traces, pre-GA), vmalert (alerting, GA) . **Resource efficiency**: Go-based, **~700 MB total** for the stack . **Best for**: Kubernetes-native teams wanting a metrics-first stack with stateless components—accepting pre-GA logs/traces .

- **[Grafana Loki (open source)](https://github.com/grafana/loki)**  
  **Log aggregation system**—the open-source engine beneath Grafana Cloud Logs . **Design**: label-indexed—indexes only metadata labels rather than full text, reducing storage costs and enabling affordable retention on object storage . **Trade-off**: fast filtering is limited to promoted labels; full content is scanned at query time . **Best for**: teams already on Grafana wanting cost-efficient log storage—accepting that full-text search requires scanning .

- **[Elasticsearch (open source)](https://github.com/elastic/elasticsearch)**  
  **Distributed search and analytics engine**—the open-source core beneath Elastic Observability . **New columnar metrics engine**: purpose-built for TSDS workloads, delivering **3.75 bytes per data point** and time-series queries **up to 160× faster** than earlier TSDS versions . **PromQL native**: metrics arrive via Prometheus Remote Write and are queryable with PromQL in Kibana—existing queries and dashboards migrate without modification . **Best for**: teams wanting logs and metrics in one engine with native PromQL—accepting that the fastest metrics features are in Elastic Cloud, not self-managed .

- **[Prometheus (open source)](https://github.com/prometheus/prometheus)**  
  **Cloud-native metrics and alerting toolkit**—CNCF graduated, Apache 2.0 . **Pull-based model**: scrapes `/metrics` endpoints; local TSDB with ~1–2 bytes per sample; 15-day default retention . **Query**: PromQL with labeled metrics . **Best for**: Kubernetes and microservices environments where dynamic workloads change constantly—accepting that long-term retention requires remote storage (Thanos, Mimir, VictoriaMetrics) .

### Additional Strong Open-Source Options

- **Grafana (open source)** — Visualization layer for metrics and logs—connects to Prometheus/Mimir, Loki, and dozens of other sources . **Best for**: teams wanting dashboards on top of collected telemetry—accepting that you assemble and operate the backend .
- **OpenObserve** — Single-binary observability platform with Parquet columnar storage—claimed **140× lower storage cost than Elasticsearch** . **Best for**: teams wanting logs, metrics, and traces in one binary with dramatically lower storage costs—accepting AGPL licensing .
- **SigNoz** — OpenTelemetry-native APM with ClickHouse backing—logs, metrics, traces, and exceptions in one store . **Best for**: teams wanting a unified OTel-native backend—accepting ClickHouse operational ownership .

**Frameworks for building custom systems**: For **logs and metrics in one backend with native PromQL**, **Elastic Observability** provides a new columnar metrics engine delivering **3.75 bytes per data point** and queries up to **160× faster** than earlier TSDS—with PromQL working natively in Kibana . For **high-cardinality metrics with stateless Kubernetes-native components**, **VictoriaMetrics** provides the open-source engine beneath VictoriaMetrics Cloud . For **cost-efficient log storage on object storage**, **Grafana Loki** indexes only labels—accepting full-content scanning at query time . For **cloud-native metrics with PromQL**, **Prometheus** is the standard—accepting that long-term retention requires remote storage . **No open-source project matches Splunk's mature SIEM content ecosystem** or **Datadog's broad product range**—those are commercial platform capabilities .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Logging vs. metrics engines are converging but not identical**: Elastic Observability now stores logs, metrics, and traces in **one unified backend** with a columnar metrics engine purpose-built for TSDS . VictoriaMetrics Cloud uses the **same Compute Unit pricing for metrics, logs, and traces** . Grafana Cloud uses **Loki for logs and Mimir for metrics**—separate backends under one platform fee . Choose based on whether you need one engine or are comfortable with separate signal stores.
- **Datadog's overage premium is 50%**: Commitments are monthly—if you over-consume, the committed amount is subtracted and **on-demand usage is charged with a 50% premium** . A one-day spike may not cause overuse if your average daily consumption is close to expectations . **Indexing selectively**—archiving logs without indexing—keeps costs down .
- **Elastic Cloud Standard includes limited support**: **2 support contacts**, target response **3 business days** (Elastic Cloud Platform only) . **Platinum** adds **99.95% monthly uptime SLA** and enhanced support with **1-hour emergency response** . **Enterprise** adds **30-minute emergency response** . Verify support tiers before committing.
- **Coralogix unused units expire**: **Unused units or tokens automatically expire at the end of the subscription term**—no monetary value, no carry-forward, no refund . **Pay-As-You-Go** allows up to **2× daily plan quota**; beyond that, data is temporarily blocked until **00:00 UTC** .
- **Splunk's ingest-based subscriptions have a five-time exceedance limit**: You can exceed your daily index volume **a maximum of five times in a calendar month**—beyond that, sales may intervene or excess usage invoices apply . **Activity-Based Pricing** does not have this daily exceedance policy .
- **Cortex XCOR charges for persisted data, not collected data**: The platform scores incoming telemetry by use, filters it under customer-set policies, and bills mainly for what persists—**no separate charge for access** . **Claimed 89% average data reduction** through filtering . Filtering has a diagnosis cost when data is dropped—customers set the policies and accept the trade-off .
- **LogicMonitor Kubernetes counts pods, not nodes**: **7 Kubernetes pods = 1 HU**—pods, not nodes . **Cloud PaaS**: 7 resources = 1 HU . **OpenTelemetry metrics**: 100 GB = 1 HU . **Cloud cost analysis**: $6,000 analyzed = 1 HU .

---

**Made for platform engineers, SREs, and observability architects evaluating logging and metrics engine infrastructure.**  
Let's make logging and metrics choices more open, signal-aware, and honestly scoped.

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Logging-Metrics-Engine&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Logging-Metrics-Engine_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Logging-Metrics-Engine_growth.svg">
  </picture>
</a>
