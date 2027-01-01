![Awesome Logging & Metrics Engine Banner](assets/banner.svg)

# Awesome Logging & Metrics Engine

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 📊 Top Observability, Log Management & Time-Series Metrics Ecosystem

**Curated List of SaaS Observability Platforms & Open-Source GitHub Projects**  
*Focused on Unified Telemetry Storage, Columnar Metrics Engines, OpenTelemetry, PromQL & Self-Hosted Observability Backends*  
**Last updated: March 2026**

This repository tracks leading **SaaS observability platforms** and **open-source projects** for **Logging & Metrics Engines**. These tools ingest, store, and query high-volume telemetry signals—logs, time-series metrics, and traces—often in a unified backend so platform engineers and SREs can correlate a metric spike with the exact log lines that explain it, without switching tools or query languages.

**Examples** include Elastic Observability, Datadog, Grafana Cloud, New Relic, Splunk Cloud, Sumo Logic, Coralogix, VictoriaMetrics Cloud, Chronosphere (Cortex XCOR), LogicMonitor, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the storage and query-engine layers**. **VictoriaMetrics** is the open-source metrics engine beneath VictoriaMetrics Cloud—stateless components, PromQL compatibility, and high-cardinality performance . **Grafana Loki** is the open-source log aggregation engine beneath Grafana Cloud—label-indexed for cost-efficient retention . **Elasticsearch** provides the open-source core beneath Elastic Observability, with a new columnar metrics engine delivering **3.75 bytes per data point** and time-series queries **up to 160× faster** than earlier TSDS versions . The gap versus SaaS is **managed operations and vendor-backed SLAs**—Elastic Cloud Standard starts at **$99/month** with limited support, while Datadog Log Management charges **$0.10/GB ingested plus $1.70 per million indexed events** at 15-day retention .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## 🌐 Sector Overview & Market Dynamics

The global observability and log/metrics management market is estimated at **$25B–$30B+ in 2026**, growing at ~15–18% CAGR driven by cloud-native adoption, microservices, and OpenTelemetry standardization. The market is **moderately fragmented**: large enterprise suites (Splunk, Datadog, Elastic, New Relic) capture the majority of commercial spend, while high-efficiency open-source engines (VictoriaMetrics, Grafana Loki, Prometheus, OpenObserve) and specialized SaaS challengers compete aggressively on ingestion cost and cardinality efficiency.

## ☁️ SaaS/Hosted Platforms

| Platform | Key Capabilities & Best For | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Splunk Cloud](https://www.splunk.com/)** | Enterprise SIEM and observability with Activity-Based Pricing (ABP), Machine Data Lake (up to 10 TB), and Federated Search. Best for large enterprises needing mature SIEM. | Starts at **~$150/GB/mo** (or ~$1,800/yr for 5 GB/day ingest) | **14-day free trial** (Splunk Cloud); 60-day trial (Splunk Enterprise, 500 MB/day) | **~$4.2B ARR** (acquired by Cisco for $28B) |
| **[Datadog](https://www.datadoghq.com/)** | Modular observability with ingest-plus-index log pricing, log archiving, and broad integrations. Best for cloud-native teams wanting the broadest product range. | Starts at **$15/host/mo** (Infra, annual); Logs **$0.10/GB** ingested + **$1.70/1M** indexed events | **14-day free trial** (up to 5 hosts free forever on Infra Free tier) | **~$2.7B ARR** (~$45B market cap) |
| **[Elastic Observability](https://www.elastic.co/observability)** | Unified logs, metrics, and traces on a single columnar metrics engine (3.75 bytes/data point, up to 160× faster TSDS queries, native PromQL in Kibana). Best for teams wanting unified logs & metrics with native PromQL. | Starts at **$99/mo** (Standard); Gold $114/mo, Platinum $131/mo, Enterprise $184/mo | **14-day free trial** on Elastic Cloud (or free-forever self-managed Basic tier) | **~$1.4B ARR** (~$10B market cap) |
| **[New Relic](https://newrelic.com/)** | Single ingest-based pricing for logs, APM, and metrics with one query language (NRQL). Best for teams wanting one meter for all telemetry. | **$0.40/GB** ingest beyond free tier; **$99/user/mo** (Standard) or **$349/user/mo** (Pro) | **Free forever**: 100 GB/mo ingest, 1 full-platform user, unlimited basic users | **~$1.0B ARR** (acquired for $6.5B) |
| **[Sumo Logic](https://www.sumologic.com/)** | Cloud-native SIEM and observability with Flex pricing ($0 ingest, unlimited users, credits for scanned data). Best for SecOps teams wanting predictable credit-based pricing. | Starts at **$3.14/TB** scanned (Flex credits, $0 ingest fee) | **Free forever**: 1 GB/day logs, 300 MB/day metrics, 7-day retention | **~$300M+ ARR** (acquired for $1.7B) |
| **[Grafana Cloud](https://grafana.com/)** | Managed LGTM stack (Loki, Grafana, Tempo, Mimir) with Adaptive Metrics (up to 80% optimization) and Adaptive Logs. Best for teams wanting an open-source-rooted stack. | Starts at **$19/mo** platform fee (Pro) + **$6.50/1k** series, **$0.40/GB** log write | **Free forever**: 10k active series, 50 GB logs, 14-day retention | **~$250M+ ARR** ($6B valuation) |
| **[LogicMonitor](https://www.logicmonitor.com/)** | Hybrid Unit (HU) licensing across on-prem, cloud IaaS/PaaS, Kubernetes pods, and OTel metrics. Best for hybrid infrastructure monitoring. | Starts at **~$22/resource/mo** (Hybrid Unit licensing) | **14-day free trial** | **~$200M+ est. rev** ($2.4B valuation) |
| **[Cortex XCOR (formerly Chronosphere)](https://chronosphere.io/)** | Policy-driven observability charging for persisted data rather than collected data (claimed 89% average reduction), OTel-native. Best for enterprises controlling telemetry volume. | Starts at **~$25,000/yr** (enterprise contract) | **Guided demo / custom trial** on request (no self-serve free tier) | **~$1.6B valuation** (acquired by Palo Alto Networks) |
| **[Coralogix](https://coralogix.com/)** | Observability with flexible unit currency (1 unit = $1.50), tiered pipelines, and S3 archiving (5×–30× compression). Best for teams wanting flexible unit-based pricing. | **$1.50/unit** (~$0.42/GB frequent search, $0.16/GB monitoring, $0.06/GB compliance) | **14-day free trial** with full platform access | **~$100M+ ARR** (~$1B+ valuation) |
| **[VictoriaMetrics Cloud](https://victoriametrics.com/cloud/)** | Managed high-cardinality metrics, logs, and traces with Compute Unit (CU) pricing, no per-seat costs, and 99.95% SLA. Best for high-cardinality metrics & logs. | Starts at **<$200/mo** (4 CU for ~32K logs/sec under $1,000/mo) | **14-day free trial** (up to $200 in cloud credits) | **~$20M+ est. rev** (bootstrapped/profitable) |

## 🛠️ Open-Source GitHub Projects

- **[Elasticsearch](https://github.com/elastic/elasticsearch)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/elasticsearch?style=social&color=white)](https://github.com/elastic/elasticsearch/stargazers)  
  **Distributed search and analytics engine**—the open-source core beneath Elastic Observability. **Columnar metrics engine**: purpose-built for TSDS workloads, delivering **3.75 bytes per data point** and time-series queries **up to 160× faster** than earlier TSDS versions. **PromQL native**: metrics arrive via Prometheus Remote Write and are queryable with PromQL in Kibana. **Best for**: teams wanting logs and metrics in one engine with native PromQL.

- **[Grafana](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  **Open-source observability visualization and dashboarding platform**—connects to Prometheus, Mimir, Loki, Elasticsearch, and dozens of other telemetry sources. **Best for**: teams wanting unified dashboards and alerting on top of self-hosted or cloud backends.

- **[Prometheus](https://github.com/prometheus/prometheus)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  **Cloud-native metrics and alerting toolkit**—CNCF graduated, Apache 2.0. **Pull-based model**: scrapes `/metrics` endpoints; local TSDB with ~1–2 bytes per sample and PromQL query engine. **Best for**: Kubernetes and microservices environments where dynamic workloads change constantly.

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  **High-performance columnar OLAP database**—widely adopted as a unified storage backend for high-volume logs, metrics, and traces with extreme compression and fast analytical queries. **Best for**: engineering teams building custom, high-throughput observability pipelines.

- **[Grafana Loki](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  **Log aggregation system**—the open-source engine beneath Grafana Cloud Logs. **Design**: label-indexed—indexes only metadata labels rather than full text, reducing storage costs and enabling affordable retention on object storage. **Best for**: teams already on Grafana wanting cost-efficient log storage.

- **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  **OpenTelemetry-native observability platform**—backed by ClickHouse, unifying logs, metrics, traces, and exceptions in one store. **Best for**: teams wanting a unified OTel-native open-source alternative to Datadog/New Relic.

- **[OpenObserve](https://github.com/openobserve/openobserve)** [![GitHub_Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  **Single-binary observability platform**—built in Rust with Parquet columnar storage, claiming **140× lower storage cost than Elasticsearch**. **Best for**: teams wanting logs, metrics, and traces in one lightweight binary with low storage overhead.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  **Fast, cost-effective time-series database**—the open-source engine beneath VictoriaMetrics Cloud, Apache 2.0. **Architecture**: stateless components (`vminsert`, `vmselect`) suited to Kubernetes HPA, plus VictoriaLogs and `vmalert` in **~700 MB total** RAM. **Best for**: Kubernetes-native teams wanting high-cardinality metrics and logs with minimal resource usage.

- **[Fluent Bit](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  **Fast, lightweight log and metrics processor and forwarder**—CNCF graduated, written in C for high-throughput telemetry collection and routing to any backend. **Best for**: edge, Kubernetes DaemonSet, and high-volume telemetry ingestion pipelines.

**Frameworks for building custom systems**: For **logs and metrics in one backend with native PromQL**, **Elastic Observability** provides a new columnar metrics engine delivering **3.75 bytes per data point** and queries up to **160× faster** than earlier TSDS—with PromQL working natively in Kibana . For **high-cardinality metrics with stateless Kubernetes-native components**, **VictoriaMetrics** provides the open-source engine beneath VictoriaMetrics Cloud . For **cost-efficient log storage on object storage**, **Grafana Loki** indexes only labels—accepting full-content scanning at query time . For **cloud-native metrics with PromQL**, **Prometheus** is the standard—accepting that long-term retention requires remote storage . **No open-source project matches Splunk's mature SIEM content ecosystem** or **Datadog's broad product range**—those are commercial platform capabilities .

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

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

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Logging-Metrics-Engine&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Logging-Metrics-Engine&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Logging & Metrics Engine**! If this curated guide helped you evaluate observability platforms or open-source telemetry backends, please **star**, **fork**, and **share** this repository with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-ea4aaa?style=for-the-badge&logo=github-sponsors&logoColor=white)](https://github.com/sponsors/ishandutta2007)

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Logging-Metrics-Engine&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Logging-Metrics-Engine_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Logging-Metrics-Engine_growth.svg">
  </picture>
</a>
