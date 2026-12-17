# Awesome-Opentelemetry-Observability

# Top OpenTelemetry Observability Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on OTLP Ingestion, Vendor-Neutral Instrumentation & Self-Hosted Backends*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **OpenTelemetry Observability**. These tools embrace OpenTelemetry (OTel) as the instrumentation standard—collecting traces, metrics, and logs via OTLP and sending them to backends without locking application code to a proprietary agent. The category spans commercial platforms that treat OTel data as first-class (Dynatrace, Datadog, New Relic, Honeycomb) and open-source backends that store and query OTLP natively (SigNoz, Grafana Tempo, Jaeger).

**Examples** include Dynatrace, Honeycomb, Datadog, New Relic, Grafana Tempo, SigNoz, Coralogix, Aspecto, Dash0, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **mature open-source foundation at the backend layer**, though the tools solve different observability jobs. **SigNoz** is the most complete open-source OTel-native platform—logs, metrics, traces, and exceptions in one ClickHouse-backed UI . **Grafana Tempo** is the dedicated trace backend, storing whole traces in object storage and retrieving them by ID or TraceQL . **Jaeger** is the CNCF-graduated tracing platform, now built on the OpenTelemetry Collector framework . The gap versus SaaS is **managed scale and enterprise features**—Dynatrace enriches OTel data with business context and OneAgent capabilities , New Relic offers NRDOT collector distributions and Pipeline Control for cost filtering , and Honeycomb provides BubbleUp and SLOs on top of OTel ingestion .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace](https://docs.dynatrace.com/latest/ingest/opentelemetry)**  
  **Multiple OTLP ingestion pathways**: direct OTLP API, upstream OTel Collector, Dynatrace OTel Collector, and Dynatrace Bindplane OTel Collector . **Flexible instrumentation**: adopt OpenTelemetry where openness matters most, leverage OneAgent where enhanced features are needed—mix per service . **Data enrichment**: OTel data gets business context and advanced analytics, not just collection . **Critical limitation**: OpenTelemetry has **no stable RUM specification**—Dynatrace recommends OTel-instrumented backends with RUM JavaScript for web and OneAgent for mobile, linked via W3C trace context . Pure OTel frontend SDKs will **not** provide user sessions, Core Web Vitals, or Session Replay . **Licensing**: OTel data fully integrated into Dynatrace Platform Subscription . **Best for**: organizations wanting OTel vendor neutrality with Dynatrace's analytics enrichment and optional OneAgent depth.

- **[Honeycomb](https://www.honeycomb.io/)**  
  **OTel-native observability** with Free plan supporting **20M events/month and 100M metrics data points**—includes distributed tracing, BubbleUp, and OTel support . **Pro starts at $150/month** for 50M events (up to 750M) and 250M metrics data points (up to 3.75B), adding 100 triggers, 2 SLOs, and SSO . **Enterprise** adds Service Map, 300+ triggers, 100+ SLOs, and volume discounts . **Unlimited seats and unlimited querying** on all plans . **Best for**: teams wanting OTel-native tracing with BubbleUp root-cause analysis and predictable event-based pricing.

- **[Datadog](https://docs.datadoghq.com/opentelemetry/)**  
  **Multiple OTLP ingestion paths**: Datadog Exporter for OTel Collector (stable for traces, metrics, logs), Datadog Connector (APM statistics from OTel data), OTLP ingestion in Datadog Agent, and direct OTLP API endpoints (Preview) . **DDOT Collector**: Datadog Distribution of OpenTelemetry—OTel-native collector built into Datadog Agent, preserving Live Container Monitoring and advanced capabilities . **Instrumentation choice**: Full OTel SDK/API for vendor neutrality, OTel API with Datadog SDK for more Datadog features, or OTel instrumentation libraries to extend Datadog observability . **Best for**: Datadog customers wanting OTel ingestion without abandoning Datadog's ecosystem integrations.

- **[New Relic](https://newrelic.com/solutions/opentelemetry)**  
  **First-class OpenTelemetry**: OTLP data gets the same APM views, golden metrics, and alerting as native agent data . **NRDOT**: New Relic's own OpenTelemetry collector distributions tuned for Kubernetes and hosts—opinionated, supported, aligned with upstream . **OpenTelemetry Lambda agents** extend the same model to AWS functions . **Unified querying**: all telemetry queryable through NRQL regardless of source . **Pipeline Control**: rules-based telemetry filtering to drop low-value data before ingest billing . **Pricing**: free tier includes **100 GB/month ingest and one full platform user**; Standard $99/user/year, Pro $349/user/year; Pro/Enterprise can opt for full consumption pricing with no user licenses . **Best for**: enterprises standardizing on OpenTelemetry wanting first-class OTel treatment with cost-control tooling.

- **[Coralogix](https://coralogix.com/)**  
  **Real-time streaming analytics pipeline** for observability—monitoring, visualization, and alerting without indexing challenges and excessive costs . **Value-based pricing**: choose hot/frequent search, monitoring, or compliance tiers to control spend without losing critical data . **Strong OpenTelemetry support** and APM capabilities including span metrics and in-stream processing . **Gartner Peer Insights**: reviewers praise unified observability across logs, metrics, traces, and profiles with low-latency alerts; note smaller catalog of native integrations requiring some setup . **Best for**: teams wanting cost-efficient OTel observability with tiered data-value pricing.

- **[Aspecto](https://github.com/aspecto-io)**  
  **Developer-first observability** for microservices—think "Chrome DevTools for microservices" . Proud contributor to OpenTelemetry; designed for local development through production . **Best for**: developers wanting deep local debugging with OTel instrumentation.

- **[Dash0](https://www.dash0.com/)**  
  **OTel-native observability** platform built on OpenTelemetry from the ground up. Positioned for teams wanting vendor-neutral instrumentation with a managed backend.

## Open-Source GitHub Projects

- **[SigNoz](https://github.com/SigNoz/signoz)**  
  Open-source **OpenTelemetry-native observability platform** (Apache-2.0, open core) built on OTel since day one . **Unified observability**: logs, metrics, traces, and exceptions in a single platform with correlated views . **APM**: out-of-box charts for p99 latency, error rate, Apdex, operations per second; database and external call monitoring . **Log management**: ClickHouse-powered instant search with quick filters and query builder . **Distributed tracing**: Flamegraphs and Gantt charts; click any span to see the entire trace . **Alerts**: on any telemetry signal (logs, metrics, traces) with threshold, anomaly, and Apdex-based detection; notification channels and alert history . **Metrics & dashboards**: query builder with aggregations, filters, formulas; multiple panel types . **Exceptions**: automatic monitoring in Python, Java, Ruby, JavaScript . **Best for**: teams wanting a self-hosted Datadog/New Relic alternative with native OTel support and ClickHouse-backed cost efficiency.

- **[Grafana Tempo](https://github.com/grafana/tempo)**  
  Open-source **distributed tracing backend** (AGPL-3.0) storing whole traces in object storage (S3, GCS, Azure, local PV) and retrieving them by ID or TraceQL . **OTLP always on**: gRPC 4317 and HTTP 4318—the 2026 wire standard . **Legacy Jaeger protocols opt-in**: every closed receiver is one less ingest surface . **Metrics generator**: derives service-graph and span metrics from trace stream and remote-writes to Prometheus—the seam that lights up Grafana's service map . **Architecture**: monolithic Tempo chart modeled as one StatefulSet; object storage required for more than one replica . **Critical limitation**: **Tempo stores traces—it does not instrument or collect them**. Applications or an OTel Collector send OTLP to Tempo's endpoints. You need Grafana to read traces in a UI . **Best for**: teams already on Grafana wanting a cost-efficient OTel trace backend with TraceQL querying.

- **[Jaeger](https://github.com/jaegertracing/jaeger)**  
  CNCF-graduated **distributed tracing platform** (Apache-2.0), now built on the OpenTelemetry Collector framework . **93% recommendation rate** in CNCF's 2026 observability survey—but dominated by "likely to recommend" rather than "highly likely" . **CNCF assessment**: "seen more as an additional utility than a tool developers are strongly advocating for" . **Best for**: teams wanting a mature, vendor-neutral tracing backend with broad adoption.

### Additional Strong Open-Source Options

- **OpenTelemetry Collector** — The vendor-neutral instrumentation and collection layer underlying every backend listed here. Not a backend itself—receives, processes, and exports telemetry to any OTLP-compatible destination.
- **Prometheus** — CNCF-graduated metrics collection and alerting toolkit, categorized in "Adopt" alongside OpenTelemetry in CNCF's 2026 survey . Pairs with Tempo/SigNoz for metrics.
- **Fluent Bit** — CNCF log collection tool with **99% recommendation rate** in CNCF's 2026 survey—"treated as the default choice for log collection" . Pairs with OTel backends for log ingestion.

**Frameworks for building custom systems**: For a **self-hosted OTel-native observability platform**, **SigNoz** provides unified logs, metrics, traces, and exceptions in one ClickHouse-backed UI . For a **dedicated trace backend**, **Grafana Tempo** stores whole traces in object storage with TraceQL querying—but requires Grafana for UI and OTel Collector for ingestion . For **mature vendor-neutral tracing**, **Jaeger** is CNCF-graduated with broad adoption . For **the collection layer**, **OpenTelemetry Collector** is the standard—processing and exporting to any OTLP-compatible backend . None match Dynatrace's business-context enrichment , New Relic's NRDOT distributions and Pipeline Control , or Honeycomb's BubbleUp and SLOs out of the box.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Collection vs. backend are distinct layers**: **OpenTelemetry Collector** instruments and exports—it does not store or visualize telemetry. **SigNoz**, **Grafana Tempo**, and **Jaeger** are **backends** that store and query traces. **Dynatrace**, **Datadog**, and **New Relic** are **commercial platforms** that ingest OTLP and add analytics. These solve different problems and are often combined.
- **Tempo requires Grafana for UI**: Tempo stores traces and retrieves them by ID or TraceQL—but you need Grafana to read them . Tempo also does **not** instrument or collect traces; applications or an OTel Collector must send OTLP to its endpoints .
- **OpenTelemetry RUM is not stable**: Dynatrace explicitly notes OTel has **no stable specification for Real User Monitoring**—pure OTel frontend SDKs will not provide user sessions, Core Web Vitals, or Session Replay . Use RUM JavaScript or OneAgent for those capabilities .
- **Pricing models vary significantly**: Honeycomb starts at **$150/month** with unlimited seats and querying . New Relic free tier includes **100 GB/month ingest and one full platform user**, with Standard at $99/user/year and Pro at $349/user/year . Dynatrace integrates OTel data into its Platform Subscription . Coralogix uses **value-based tiered pricing** . Model total cost against your data volume and user count.

---

**Made for platform engineers, SREs, and observability architects evaluating OpenTelemetry-compatible backends and platforms.**  
Let's make OTel observability choices more open, layer-aware, and honestly scoped.
