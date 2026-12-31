# Awesome-Opentelemetry-Observability

## Top OpenTelemetry Observability Ecosystem

![Awesome OpenTelemetry Observability Banner](./assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Opentelemetry-Observability/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Opentelemetry-Observability?style=flat-square&logo=github&color=yellow" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Opentelemetry-Observability/forks"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Opentelemetry-Observability?style=flat-square&logo=github&color=blue" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Opentelemetry-Observability/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Opentelemetry-Observability?style=flat-square&logo=github&color=red" alt="GitHub Issues" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Opentelemetry-Observability/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Opentelemetry-Observability?style=flat-square&color=green" alt="License" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github" /></a>
</p>

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on OTLP Ingestion, Vendor-Neutral Instrumentation & Self-Hosted Backends*  

**Last updated: December 2026**

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **OpenTelemetry Observability**. These tools embrace OpenTelemetry (OTel) as the instrumentation standard—collecting traces, metrics, and logs via OTLP and sending them to backends without locking application code to a proprietary agent. The category spans commercial platforms that treat OTel data as first-class (Dynatrace, Datadog, New Relic, Honeycomb) and open-source backends that store and query OTLP natively (SigNoz, Grafana Tempo, Jaeger).

---

## Sector Overview & Market Dynamics

The **observability market** is estimated at **$2.8–$3.5B (2024)** and projected to reach **$5B+ by 2029** (CAGR ~12–15%). The **OpenTelemetry-native segment** is the fastest-growing sub-sector as enterprises standardize on OTLP to avoid vendor lock-in. The market is **moderately fragmented**—no single vendor commands >20% share; the top 4 (Datadog, Dynatrace, New Relic, Honeycomb/Splunk) collectively hold ~45–50%. Open-source backends (SigNoz, Grafana Tempo, Jaeger) are gaining rapid adoption for self-hosted and cost-sensitive deployments, creating a healthy dual-track dynamic: SaaS for managed scale & enterprise features, OSS for control & cost efficiency.

---

## 📊 SaaS/Hosted Platforms (Sorted by Company Revenue/Valuation ↓)

| Platform | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Revenue / Valuation) | Description |
|----------|------------------------|-------------------|-----------------------------------|-------------|
| **Datadog** | **$15/host/mo** (Infrastructure Basic) • **$31/host/mo** (APM Pro) • **$0.10/GB** logs ingest • **$0.10/1M spans** trace ingest | **14-day free trial** (full platform); No perpetual free tier | **$2.4B ARR (FY2024)** • **$40-45B market cap** (Dec 2024) | Multiple OTLP ingestion paths: Datadog Exporter for OTel Collector (stable for traces, metrics, logs), Datadog Connector (APM statistics from OTel data), OTLP ingestion in Datadog Agent, and direct OTLP API endpoints (Preview). DDOT Collector: Datadog Distribution of OpenTelemetry—OTel-native collector built into Datadog Agent, preserving Live Container Monitoring and advanced capabilities. Instrumentation choice: Full OTel SDK/API for vendor neutrality, OTel API with Datadog SDK for more Datadog features, or OTel instrumentation libraries to extend Datadog observability. Best for: Datadog customers wanting OTel ingestion without abandoning Datadog's ecosystem integrations. |
| **Dynatrace** | **$7/host/mo** (Foundation & Discovery) • **$29/host/mo** (Infrastructure) • **$58/host/mo** (Full-Stack) • **$1.40/GB** logs ingest | **14-day free trial** (full platform); No perpetual free tier | **$1.5B ARR (FY2024)** • **$13-14B market cap** (Dec 2024) | Multiple OTLP ingestion pathways: direct OTLP API, upstream OTel Collector, Dynatrace OTel Collector, and Dynatrace Bindplane OTel Collector. Flexible instrumentation: adopt OpenTelemetry where openness matters most, leverage OneAgent where enhanced features are needed—mix per service. Data enrichment: OTel data gets business context and advanced analytics, not just collection. Critical limitation: OpenTelemetry has **no stable RUM specification**—Dynatrace recommends OTel-instrumented backends with RUM JavaScript for web and OneAgent for mobile, linked via W3C trace context. Pure OTel frontend SDKs will **not** provide user sessions, Core Web Vitals, or Session Replay. Licensing: OTel data fully integrated into Dynatrace Platform Subscription. Best for: organizations wanting OTel vendor neutrality with Dynatrace's analytics enrichment and optional OneAgent depth. |
| **New Relic** | **$0.40/GB** (Standard ingest) • **$0.60/GB** (Pro ingest) • **$49/user/mo** (Full Platform User) | **Free tier forever**: **100 GB/month ingest** + unlimited basic users • 30-day Pro trial | **$1B ARR (FY2024)** • **$5-6B market cap** (Dec 2024) | First-class OpenTelemetry: OTLP data gets the same APM views, golden metrics, and alerting as native agent data. NRDOT: New Relic's own OpenTelemetry collector distributions tuned for Kubernetes and hosts—opinionated, supported, aligned with upstream. OpenTelemetry Lambda agents extend the same model to AWS functions. Unified querying: all telemetry queryable through NRQL regardless of source. Pipeline Control: rules-based telemetry filtering to drop low-value data before ingest billing. Best for: enterprises standardizing on OpenTelemetry wanting first-class OTel treatment with cost-control tooling. |
| **Honeycomb** | **$150/mo** (Pro, includes 20M events) • **$0.10/1M additional events** • Enterprise: custom | **Free tier forever**: **20M events/month** + **100M metrics data points** • 1 user • 60-day retention • Unlimited seats & querying on all plans | **~$50-100M ARR (est. 2024)** • **$1.6B valuation** (Series C, 2023) | OTel-native observability with Free plan supporting 20M events/month and 100M metrics data points—includes distributed tracing, BubbleUp, and OTel support. Pro starts at $150/month for 50M events (up to 750M) and 250M metrics data points (up to 3.75B), adding 100 triggers, 2 SLOs, and SSO. Enterprise adds Service Map, 300+ triggers, 100+ SLOs, and volume discounts. Unlimited seats and unlimited querying on all plans. Best for: teams wanting OTel-native tracing with BubbleUp root-cause analysis and predictable event-based pricing. |
| **Splunk (Cisco)** | **14-day free trial** • Splunk Cloud: custom pricing | **14-day free trial**; No perpetual free tier for cloud | **$3B+ observability ARR** • **Part of Cisco ($200B+)** | Full-stack observability with Splunk Observability Cloud. OTLP ingestion via Splunk Distribution of OpenTelemetry Collector. Strong in logs/SIEM heritage, expanding to metrics & traces. Best for: enterprises already on Splunk ecosystem needing unified security + observability. |
| **Coralogix** | **Logs: $0.42/GB** • **Traces: $0.16/GB** • **Metrics: $0.06/GB** • **AI: $1.50/1M tokens** • Units system: 1 unit = $1.50 data | **14-day free trial** (8 units quota); No perpetual free tier | **~$100M+ ARR (est. 2024)** • **$1.5-2B valuation** (Series D, 2024) | Real-time streaming analytics pipeline for observability—monitoring, visualization, and alerting without indexing challenges and excessive costs. Value-based pricing: choose hot/frequent search, monitoring, or compliance tiers to control spend without losing critical data. Strong OpenTelemetry support and APM capabilities including span metrics and in-stream processing. Gartner Peer Insights: reviewers praise unified observability across logs, metrics, traces, and profiles with low-latency alerts; note smaller catalog of native integrations requiring some setup. Best for: teams wanting cost-efficient OTel observability with tiered data-value pricing. |
| **Dash0** | **Logs/Spans/Web Events: $0.06/GB ingest** • **$0.54/GB/mo storage** • **Metrics: $0.02/GB ingest** • **$0.18/GB/mo storage** | **14-day unlimited free trial** (no credit card); No perpetual free tier | **~$5-10M ARR (est. 2024)** • **Pre-revenue/early stage** • **~$10-20M funding** (Seed) | OTel-native observability platform built on OpenTelemetry from the ground up. Consumption-based pricing with no host/user fees. Positioned for teams wanting vendor-neutral instrumentation with a managed backend. |
| **Aspecto (acquired by Bugsnag/SmartBear)** | Now part of Bugsnag pricing | Bugsnag free tier: limited error monitoring | **Part of Bugsnag/SmartBear** | Developer-first observability for microservices—acquired by Bugsnag. Now integrated into Bugsnag's distributed tracing offering. Best for: existing Bugsnag users wanting tracing. |

---

## 🌟 Open-Source GitHub Projects (Sorted by GitHub_Stars ↓)

| Project | GitHub_Stars | License | Description |
|---------|-------|---------|-------------|
| <a href="https://github.com/prometheus/prometheus/stargazers"><img src="https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white" alt="Prometheus Stars"/></a> **Prometheus** | 68,411 | Apache-2.0 | The Prometheus monitoring system and time series database. CNCF-graduated metrics collection and alerting toolkit, categorized in "Adopt" alongside OpenTelemetry in CNCF's 2026 survey. Pairs with Tempo/SigNoz for metrics. |
| <a href="https://github.com/SigNoz/signoz/stargazers"><img src="https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white" alt="SigNoz Stars"/></a> **SigNoz** | 32,858 | Apache-2.0 (open core) | Open-source **OpenTelemetry-native observability platform** built on OTel since day one. **Unified observability**: logs, metrics, traces, and exceptions in a single platform with correlated views. **APM**: out-of-box charts for p99 latency, error rate, Apdex, operations per second; database and external call monitoring. **Log management**: ClickHouse-powered instant search with quick filters and query builder. **Distributed tracing**: Flamegraphs and Gantt charts; click any span to see the entire trace. **Alerts**: on any telemetry signal (logs, metrics, traces) with threshold, anomaly, and Apdex-based detection; notification channels and alert history. **Metrics & dashboards**: query builder with aggregations, filters, formulas; multiple panel types. **Exceptions**: automatic monitoring in Python, Java, Ruby, JavaScript. Best for: teams wanting a self-hosted Datadog/New Relic alternative with native OTel support and ClickHouse-backed cost efficiency. |
| <a href="https://github.com/jaegertracing/jaeger/stargazers"><img src="https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white" alt="Jaeger Stars"/></a> **Jaeger** | 23,532 | Apache-2.0 | CNCF-graduated **distributed tracing platform**, now built on the OpenTelemetry Collector framework. 93% recommendation rate in CNCF's 2026 observability survey—but dominated by "likely to recommend" rather than "highly likely". CNCF assessment: "seen more as an additional utility than a tool developers are strongly advocating for". Best for: teams wanting a mature, vendor-neutral tracing backend with broad adoption. |
| <a href="https://github.com/fluent/fluent-bit/stargazers"><img src="https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white" alt="Fluent Bit Stars"/></a> **Fluent Bit** | 8,250 | Apache-2.0 | CNCF log collection tool with **99% recommendation rate** in CNCF's 2026 survey—"treated as the default choice for log collection". Fast and Lightweight Logs, Metrics and Traces processor for Linux, BSD, OSX and Windows. Pairs with OTel backends for log ingestion. |
| <a href="https://github.com/open-telemetry/opentelemetry-collector/stargazers"><img src="https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white" alt="OTel Collector Stars"/></a> **OpenTelemetry Collector** | 7,884 | Apache-2.0 | The vendor-neutral instrumentation and collection layer underlying every backend listed here. Not a backend itself—receives, processes, and exports telemetry to any OTLP-compatible destination. |
| <a href="https://github.com/grafana/tempo/stargazers"><img src="https://img.shields.io/github/stars/grafana/tempo?style=social&color=white" alt="Tempo Stars"/></a> **Grafana Tempo** | 5,628 | AGPL-3.0 | Open-source **distributed tracing backend** storing whole traces in object storage (S3, GCS, Azure, local PV) and retrieving them by ID or TraceQL. **OTLP always on**: gRPC 4317 and HTTP 4318—the 2026 wire standard. **Legacy Jaeger protocols opt-in**: every closed receiver is one less ingest surface. **Metrics generator**: derives service-graph and span metrics from trace stream and remote-writes to Prometheus—the seam that lights up Grafana's service map. **Architecture**: monolithic Tempo chart modeled as one StatefulSet; object storage required for more than one replica. Critical limitation: **Tempo stores traces—it does not instrument or collect them**. Applications or an OTel Collector send OTLP to Tempo's endpoints. You need Grafana to read traces in a UI. Best for: teams already on Grafana wanting a cost-efficient OTel trace backend with TraceQL querying. |

### Additional Strong Open-Source Options

- **OpenTelemetry SDKs & Instrumentation Libraries** — Language-specific auto-instrumentation and manual instrumentation libraries (Java, Go, Python, JS/TS, .NET, PHP, Ruby, C++, Rust, Erlang/Elixir).
- **OpenTelemetry Operator** — Kubernetes operator for managing OpenTelemetry Collector and auto-instrumentation injection.
- **Odigos** — Open-source distributed tracing platform with eBPF-based auto-instrumentation (Apache-2.0).
- **Grafana Mimir** — Horizontally scalable, highly available, multi-tenant TSDB for Prometheus metrics (AGPL-3.0).
- **Thanos** — Highly available Prometheus setup with long-term storage (Apache-2.0).
- **VictoriaMetrics** — Fast, cost-effective, scalable time-series database (MIT/Proprietary).
- **Quickwit** — Cloud-native search engine for observability logs and traces (GPL-3.0).
- **Parseable** — Lightweight, high-performance log analytics platform (Apache-2.0).
- **[OpenTelemetry GenAI span processing in Node.js](https://github.com/neomundi-io/neomundi-integrations/tree/main/integrations/otel-node)** — Open-source Node.js processor for measuring model calls already traced with OpenTelemetry GenAI spans. The optional hosted measurements use the NeoMundi API.

**Frameworks for building custom systems**: For a **self-hosted OTel-native observability platform**, **SigNoz** provides unified logs, metrics, traces, and exceptions in one ClickHouse-backed UI. For a **dedicated trace backend**, **Grafana Tempo** stores whole traces in object storage with TraceQL querying—but requires Grafana for UI and OTel Collector for ingestion. For **mature vendor-neutral tracing**, **Jaeger** is CNCF-graduated with broad adoption. For **the collection layer**, **OpenTelemetry Collector** is the standard—processing and exporting to any OTLP-compatible backend. None match Dynatrace's business-context enrichment, New Relic's NRDOT distributions and Pipeline Control, or Honeycomb's BubbleUp and SLOs out of the box.

---

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Collection vs. backend are distinct layers**: **OpenTelemetry Collector** instruments and exports—it does not store or visualize telemetry. **SigNoz**, **Grafana Tempo**, and **Jaeger** are **backends** that store and query traces. **Dynatrace**, **Datadog**, and **New Relic** are **commercial platforms** that ingest OTLP and add analytics. These solve different problems and are often combined.
- **Tempo requires Grafana for UI**: Tempo stores traces and retrieves them by ID or TraceQL—but you need Grafana to read them. Tempo also does **not** instrument or collect traces; applications or an OTel Collector must send OTLP to its endpoints.
- **OpenTelemetry RUM is not stable**: Dynatrace explicitly notes OTel has **no stable specification for Real User Monitoring**—pure OTel frontend SDKs will not provide user sessions, Core Web Vitals, or Session Replay. Use RUM JavaScript or OneAgent for those capabilities.
- **Pricing models vary significantly**: Honeycomb starts at **$150/month** with unlimited seats and querying. New Relic free tier includes **100 GB/month ingest and one full platform user**, with Standard at $0.40/GB and Pro at $0.60/GB. Dynatrace integrates OTel data into its Platform Subscription ($7-58/host/mo). Coralogix uses **value-based tiered pricing** per GB. Dash0 uses pure consumption-based pricing. Model total cost against your data volume and user count.

---

---

**Made for platform engineers, SREs, and observability architects evaluating OpenTelemetry-compatible backends and platforms.**  

Let's make OTel observability choices more open, layer-aware, and honestly scoped.

---

## ❤️ Support

If you find this curated list valuable, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team and network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support helps keep this list updated and comprehensive. Thank you! 🙏

---

## Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Opentelemetry-Observability&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Opentelemetry-Observability&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Opentelemetry-Observability&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Opentelemetry-Observability&type=date&legend=top-left)
