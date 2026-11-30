# Datadog Observability for the SmartThings Backend

Companion diagram: `Architecture_Datadog_Observability.excalidraw`. It shows every service, what it emits, how the data is collected, where Datadog stores it, and who gets alerted.

The pictures in this document are in `Datadog_Observability_diagrams/`. Each PNG has a `.mmd` (Mermaid) source next to it, so you can edit it or paste it into a Mermaid / mind-map tool.

## How to read this document

Each claim carries a tag saying where it comes from. Before you say a claim in an interview, check its tag.

| Tag | Meaning | How to use it in the interview |
|---|---|---|
| **[Project]** | From your own notes (`Project Related Questions.md`, `Samsung IoT Architecture Modules.md`, `Redis Migration.md`) | Say it as your work. |
| **[Reported]** | Publicly reported SmartThings stack (atlas section 10) | Say "SmartThings uses...". |
| **[Industry]** | Standard practice or documented Datadog / AWS behaviour | Say "the standard way is..." |
| **[Proposal]** | A design choice or number I picked to fill a gap | Say "I would..." or "a reasonable target is...", or confirm it first. |
| **[Inferred]** | Reasoned from public dates and the shape of the stack, not documented | Say "most likely" or "as I understand it". |

---

## Visual map: start here

### The whole topic on one page (mind map)

Six branches: **why** Datadog, how data is **collected**, which **signals** exist, the **latency** story, how we **act** on it, and the **guardrails** that keep cost and cardinality under control. Every later section expands one branch.

![Datadog mind map](Datadog_Observability_diagrams/01_mindmap.png)

### What Datadog looks like inside

Our side runs only small collectors. Datadog runs the stores and the UI. The yellow hexagon is the real product: **shared tags + trace_id** are what let you jump from a metric spike to the trace and its logs.

![Datadog anatomy](Datadog_Observability_diagrams/02_anatomy.png)

### Where Datadog sits in the HLD

Read it left to right. The solid arrows are the existing HLD. The dotted arrows are telemetry leaving each tier. The purple boxes are the only things the Datadog rollout added.

![Datadog over the HLD, tier level](Datadog_Observability_diagrams/03_hld_overlay.png)

The same picture per component, from `Architecture_Datadog_Observability.excalidraw`:

![Full architecture with Datadog](Datadog_Observability_diagrams/00_full_architecture.png)

### Where Datadog sits in the LLD: inside one EKS node

Each JVM carries `dd-java-agent` (traces) and Micrometer (metrics). Logs go to stdout. One Agent pod per node collects all three and ships them over HTTPS. The Cluster Agent runs the cluster-wide checks once and feeds the HPA.

![LLD: one EKS node](Datadog_Observability_diagrams/04_lld_node.png)

---

## 0. The 60-second version

> "Our device-to-app event path crosses five hops and two asynchronous boundaries: the Vert.x gateway, Kafka, a Spring Boot consumer, DynamoDB, then Redis Pub/Sub to the WebFlux WebSocket tier. When something broke, the only symptom was 'the app is unresponsive', and engineers grepped raw logs to tell Kafka lag from a database lock from a network problem. **[Project]**
>
> We instrumented every hop with Datadog. The gateway starts a trace when the CoAP payload hits the NIC and puts the trace context and a timestamp into the Kafka headers. The WebFlux tier closes it when it writes the WebSocket frame. That gave us a boundary-to-boundary p95, which we brought from about 350 ms to under 150 ms. **[Project]**
>
> We built one dashboard on three signals: Kafka consumer lag, Redis p99 command latency and Vert.x active TCP connections. In one incident, connections spiked, lag was zero and Redis latency was 2 s, which pointed straight to Redis connection-pool exhaustion. MTTR went down 35%. **[Project]**
>
> We picked Datadog over self-hosted Prometheus/Grafana and the other SaaS tools for three reasons. It was already the company's metrics platform. It correlates metrics, traces, logs and DB queries on a single trace_id. And we run no telemetry databases ourselves."

---

## 1. Why Datadog was needed

### 1.1 Before

| Problem | Effect | Source |
|---|---|---|
| The only symptom was "Mobile App is unresponsive" | Engineers grepped raw logs per pod to guess whether the cause was Kafka lag, a DB lock or the network | [Project] |
| Signals sat in separate tools: metrics in Datadog, logs in Sumo Logic, traces in Zipkin/Brave (spans shipped via SQS) | Three UIs and no shared trace_id, so correlation was done by hand | [Reported] |
| The event path is asynchronous (Kafka, then Redis Pub/Sub) | No single request log tells the whole story; you need a trace that survives the queue | [Industry] |
| Hundreds of pods each compute their own p95 | Averaging per-pod p95 values is mathematically wrong, so fleet latency was unknown | [Industry] |
| 100K+ sockets per gateway pod, reconnect storms | Failures show up as slowness first and errors later | [Project] socket count from the HLD |
| Redis v3 -> v6 migration at 15,000 RPS | Needed an objective go / no-go signal for each traffic step | [Project] |

### 1.2 After

- **One dashboard with three signals:** Kafka consumer lag, Redis command latency p99, Vert.x active TCP connections. **[Project]**
- **Incident example:** TCP connections spiked, Kafka lag was 0 and Redis latency was 2 s, so the cause was Redis connection-pool exhaustion. It was not Kafka and not the database. **[Project]**
- **MTTR down 35%.** **[Project]**
- **p95 state propagation went from about 350 ms to under 150 ms**, verified in Datadog. **[Project]**
- **The Redis canary moved 10% -> 25% -> 50% only when Datadog showed v6 p95 and parity at or better than v3.** **[Project]**

**Why latency predicted that incident (Little's law) [Industry]:** requests in flight = arrival rate x latency.

1. Redis latency jumped from about 1 ms to 2 s, roughly 2000x.
2. At the same request rate, about 2000x more commands were in flight.
3. A fixed connection pool (say 64 connections, an illustrative number) was exhausted almost immediately.
4. Gateway work queued up, devices timed out and reconnected, and the TCP connection count spiked.

So latency is the **leading** indicator and errors are the **lagging** one. That is why a latency signal sits on the main dashboard.

**How the three signals diagnose an incident.** The yellow leaf is the real incident from your project; the rest of the tree is **[Proposal]**.

![Incident decision tree](Datadog_Observability_diagrams/07_incident_tree.png)

---

## 2. The role of latency

### 2.1 Why latency is the primary signal

1. **It is the product promise.** "Tap -> light turns on" and "door opens -> app updates" are latency promises before they are availability promises. **[Industry]**
2. **It is a saturation early-warning.** By Little's law, latency rises before pools, queues and sockets run out (see 1.2). **[Industry]**
3. **It is in our contracts.** Schema partners have targets of about 4 s for discovery and 5 s for commands, and the app gives up after 25 s. **[Reported]**
4. **Percentiles, not averages.**
   - p50 shows the typical user.
   - p95 is the SLO.
   - p99 and p99.9 show the tail: GC pauses, retries, hot partitions.
   - Your -30% GC pause improvement shows up mainly in p99. **[Project] + [Industry]**
5. **Percentiles must be merged correctly.**
   - Datadog **distribution** metrics use DDSketch, so p95/p99 are computed across all pods and all hosts.
   - That is different from averaging each pod's p95. **[Industry]**

### 2.2 How the end-to-end SLI is measured

**Scope:** the clock starts when the CoAP payload hits the Vert.x gateway NIC and stops when WebFlux writes the JSON frame to the WebSocket. Device-side and phone-side network time are excluded because they are outside our control; RUM covers the phone view. **[Project]**

**How one trace survives Kafka and Redis.** The trace context and `t0` ride in the Kafka headers; every service reports to Datadog through its node Agent.

![Trace propagation T0 to T5](Datadog_Observability_diagrams/05_trace_sequence.png)

**Where the 150 ms goes** (per-hop budget, **[Proposal]**):

![Latency budget](Datadog_Observability_diagrams/06_latency_budget.png)

| Point | What happens | Instrumentation | Budget to the next point [Proposal] |
|---|---|---|---|
| **T0** Gateway receives | Vert.x reads the CoAP payload | Manual span (CoAP over raw TCP has no auto-instrumentation). `t0` and the trace context go into the Kafka headers. **[Project]** | ~20 ms: rate limit, dedupe, produce ack |
| **T1** Kafka ack | Broker acks the write | Producer latency metric. A slow ack triggers `socket.pause()` (backpressure) | ~15 ms: time in the queue (= lag in seconds) |
| **T2** Consumer poll | Spring Boot consumer picks up the batch | `dd-java-agent` continues the same trace from the headers | ~50 ms: batch wait + `BatchWriteItem` |
| **T3** DB write OK | DynamoDB confirms | AWS SDK client span | ~5 ms |
| **T4** Redis PUBLISH | Sharded Pub/Sub to the WebFlux pod that owns the user | Lettuce client span | ~10 ms |
| **T5** WebSocket write | Frame written to the socket | Span ends. Emit `st.event.e2e_latency = t5 - t0` | **~100 ms planned + ~50 ms headroom = 150 ms p95** |

**Three details interviewers probe:**

1. **Spans are sampled, so the SLI must be a metric.**
   - Datadog APM keeps only a sample of traces. By default the Agent targets about 10 traces per second per Agent. **[Industry]**
   - So the SLI is emitted as a **distribution metric on every event (100%)**, and traces are kept for drill-down. **[Proposal]**
   - Your notes say spans were aggregated in Datadog to verify p95 **[Project]**. Both statements fit: traces for the per-hop breakdown, the metric for the fleet-wide number.
2. **Clock skew.**
   - `t0` is stamped on the gateway host and `t5` on the WebFlux host.
   - With chrony and the Amazon Time Sync Service, skew is typically well under 1 ms, which is negligible against 150 ms.
   - The Datadog Agent's NTP check reports `ntp.offset`; alert if it exceeds 10 ms. **[Industry]**
3. **Tags on the SLI must be bounded.**
   - Use `path:event|command`, `region`, `service`, `version`.
   - **Never use `device_uuid`** as a metric tag (see 4.6).

### 2.3 Latency SLOs

| SLI | Target | Source |
|---|---|---|
| Event end-to-end (gateway NIC -> WebSocket write) | **p95 < 150 ms** (was ~350 ms) | [Project] |
| Event end-to-end | p99 < 400 ms | [Proposal] |
| Command delivery (REST in at NGINX -> frame written to the device socket) | p95 < 200 ms | [Proposal] |
| Onboarding, cloud side (first TLS connect -> device online event), per device model | p95 < 10 s | [Proposal] |
| Redis command latency | p99 < 5 ms; page at > 50 ms for 5 min (the incident hit 2 s) | [Proposal] |
| Kafka consumer lag (in seconds, from Data Streams Monitoring) | p95 < 1 s; page at > 30 s | [Proposal] |
| DynamoDB `SuccessfulRequestLatency` (BatchWriteItem) | p99 < 25 ms | [Proposal] |
| Schema partner calls | discovery 4 s, commands 5 s | [Reported] |

**How to express a p95 target as a Datadog SLO [Industry]:** either works.

- **Metric-based SLO:** emit a counter `st.event.count` tagged `within_budget:true|false`. The SLO is good / total >= 95% (the same statement as p95 < 150 ms) over 30 days.
- **Time-slice SLO:** "p95 < 150 ms in each 5-minute slice, for 99.5% of slices over 30 days."

**Burn-rate alerts (Google SRE Workbook pattern) [Industry]:**

| Burn rate | Long window | Short window | Action |
|---|---|---|---|
| 14.4x | 1 h | 5 min | Page: 2% of the monthly budget burned in an hour |
| 6x | 6 h | 30 min | Page |
| 1x | 3 days | 6 h | Ticket |

### 2.4 Where latency comes from, per hop

| Hop | Typical cause of added latency | What we watch |
|---|---|---|
| Vert.x gateway | Blocked event loop, GC pauses, TLS handshake storms after a reconnect wave | `vertx` blocked-thread warnings, `jvm.gc.pause`, handshakes/s, active connections |
| Kafka produce | Broker slow, ISR shrink with `acks=all` | Producer request latency, `pause()` count, under-replicated partitions |
| Kafka queue | Consumers behind | Lag in seconds (DSM), not only in messages |
| Consumer batch | Batch wait trades latency for throughput | Batch size, batch wait time; budget it explicitly |
| DynamoDB | Throttling on hot keys, SDK retries with backoff | `ThrottledRequests`, client retry count, client span duration |
| Redis | Slow commands, big keys, pool exhaustion, failover | Command p99, slowlog, pool active/pending, connected clients |
| WebFlux push | Slow phones (bad network) fill send buffers | Per-session send queue, dropped frames, GET-after-reconnect rate |

### 2.5 Latency as a release gate [Project]

- **Steps:** Redis v3 -> v6 moved 10% -> 25% -> 50% using LaunchDarkly flags.
- **Gate:** each step advanced only when Datadog showed v6 p95 and error rate equal to or better than v3, plus parity from the validation workers (checksums, TTL behaviour).
- **Rollback:** a 48-hour dual-write window.
- **How to build the comparison:** tag the client metrics `redis_cluster:v3|v6` so one query shows both lines. **[Proposal]**

![Redis canary gate](Datadog_Observability_diagrams/13_canary_gate.png)

The 100% step is assumed; your notes stop at 50%.
- **Generalising it:** Spinnaker's canary analysis (Kayenta) can read Datadog metrics, so every deploy can be gated the same way. **[Reported]** Spinnaker; **[Industry]** Kayenta + Datadog.

### 2.6 Monitoring must not spend the latency budget [Industry]

- Send DogStatsD over a Unix domain socket. In Vert.x, use a non-blocking client and never block the event loop on telemetry.
- Make the sampling decision once at the head (the gateway) and propagate it, so downstream services don't re-decide.
- Measure `dd-java-agent` overhead in a canary before full rollout.

---

## 3. Extra database and storage needed

### 3.1 Short answer

**With Datadog as SaaS, we add no telemetry database.**

- Datadog stores metrics (15 months), traces (trace metrics 15 months, indexed spans 15 days by default) and indexed logs. **[Industry]**
- What we do add is small:

| # | Extra item | Why | Notes |
|---|---|---|---|
| 1 | **S3 bucket for the log archive** (lifecycle to Glacier) | Keep every log cheaply for 13+ months. Index only what we search daily; rehydrate a time window into Datadog when needed | The only real new storage. SSE-KMS; bucket policy for the Datadog role. **[Industry]** |
| 2 | **Aurora MySQL: Database Monitoring setup** | Query samples, explain plans, wait events | Turn on `performance_schema` (a static parameter, so it **needs a reboot**: plan a failover window). Create a read-only `datadog` user (PROCESS, REPLICATION CLIENT, SELECT on `performance_schema.*`), a `datadog` schema with the explain procedure, and enable the statement consumers. **[Industry]** |
| 3 | **Redis 6: monitoring user + config** | Latency, slowlog, client counts | An ACL user `datadog` limited to INFO, SLOWLOG, LATENCY, CLIENT LIST. Set `slowlog-log-slower-than` and `latency-monitor-threshold`. On ElastiCache these go in the parameter group (assumption: Redis is on ElastiCache). **[Industry]** |
| 4 | **Kafka: JMX + a read-only principal** | Broker health and consumer lag | Expose JMX on brokers. Grant a principal Describe on topics and groups for the `kafka_consumer` lag check. **[Industry]** |
| 5 | **Cassandra: JMX access** | Read/write p99, compactions, dropped mutations | Turn on driver metrics in the services. **[Industry]** |
| 6 | **DynamoDB: nothing in the table** | Metrics come from CloudWatch | IAM role for the Datadog AWS integration. CloudWatch Metric Stream -> Firehose, with a small S3 bucket for failed deliveries. **[Industry]** |
| 7 | **Kafka disk for the trace headers** | Each message carries trace context | See 3.2. |
| 8 | **Secrets** | Datadog API key | Secrets Manager / Kubernetes secret, rotated. **[Industry]** |

**Do we need a database for the SLI?** No. It is a metric. **[Proposal]**

**The same list as a picture.** Yellow means new or changed by us; purple is Datadog.

![Extra storage and DB changes](Datadog_Observability_diagrams/09_extra_storage.png)

**Where each kind of telemetry ends up and for how long.** Only the yellow S3 archive is storage we own.

![Telemetry storage and retention](Datadog_Observability_diagrams/08_storage_pipeline.png)

### 3.2 The hidden storage cost: Kafka headers [Industry + illustrative numbers]

- **Header size:** propagating Datadog, W3C (`traceparent`/`tracestate`) and B3 headers, plus the DSM pathway header and our `t0`, adds roughly **300-400 bytes per message**.
- **Example:** at 15,000 msg/s (illustrative; your Redis peak) that is about 4.5-6 MB/s, or **about 390-520 GB/day before compression and replication**.
- **Compare it to your average payload:** for small device events the headers can be a large share of each message.
- **Mitigation:** once Zipkin/Brave is retired, propagate only W3C `tracecontext` (Datadog reads it natively) and drop B3. Size Kafka retention with the headers included.

### 3.3 What a self-hosted stack would have needed instead

| Signal | Open-source store | What we would run and operate, per region |
|---|---|---|
| Metrics | Prometheus (local TSDB, ~15 days) + Thanos or Mimir | S3 object store, compactor, store gateways, query frontend, for 13-month retention and a global view across 4 regions |
| Logs | Elasticsearch/OpenSearch, or Loki | ES hot/warm nodes on EBS with ILM, or Loki chunks on S3 + index |
| Traces | Jaeger (Cassandra or OpenSearch backend), or Tempo | Tempo on S3, or another Cassandra/OpenSearch cluster |
| Dashboards and alerts | Grafana + Alertmanager | Grafana's MySQL/Postgres metadata DB; an Alertmanager cluster |

**The real cost is people:** sizing, upgrades, HA in four regions, and an on-call rotation for the monitoring stack itself ("who monitors the monitor"). **[Industry]**

---

## 4. Choices we made

| # | Decision | Choice | Why | Alternative not taken |
|---|---|---|---|---|
| 4.1 | Agent deployment | Datadog Agent as a **DaemonSet** on EKS (Operator or Helm) + **Cluster Agent**; host Agent on EC2 | Node-local means low latency (UDS) and automatic Kubernetes tags. The Cluster Agent runs cluster checks once, not per node | Sidecar per pod: more memory, no shared node metrics |
| 4.2 | Tracing | **`dd-java-agent`** auto-instrumentation for Spring Boot, WebFlux, Kafka clients, Lettuce, AWS SDK, gRPC, Cassandra driver, JDBC. **Manual spans** in the Vert.x CoAP code | Auto-instrumentation covers about 90% for free; CoAP over raw TCP has none | Fully manual OpenTelemetry everywhere: more code to maintain |
| 4.3 | Trace propagation | `DD_TRACE_PROPAGATION_STYLE=datadog,tracecontext,b3multi` during Zipkin coexistence, then `tracecontext` only | Brave and Datadog spans join one trace during migration; fewer header bytes later (3.2) | Datadog-only headers: would break the legacy Zipkin services |
| 4.4 | Custom metrics | **Micrometer -> DogStatsD over UDS**: active connections, CoAP 4.29 (Too Many Requests) rejects, dedupe drops (SET NX hits), `pause()` count, e2e latency distribution | Micrometer is vendor-neutral; UDS avoids UDP drops on busy nodes | Datadog client library calls in code: lock-in |
| 4.5 | SLI source | **Distribution metric** on 100% of events; traces for drill-down | Sampling makes span-based percentiles approximate (2.2) | p95 from indexed spans only |
| 4.6 | Tagging | **Unified service tagging** `env`, `service`, `version`, plus `region`, `az`, `team`, `path`, `device_model`. **Banned as metric tags:** `device_uuid`, `user_id`, `location_id` | Every unique tag combination is a billed time series; millions of devices would mean millions of series. Put IDs on spans and logs, where they are searchable but not billed per series | Tag everything: cost and slow queries |
| 4.7 | Trace sampling and retention | Head-based decision at the gateway; **retention filters keep 100% of errors and every trace slower than 150 ms**, plus a small baseline | Slow and failed traces are the ones you debug | Keep everything: very expensive at 15K events/s |
| 4.8 | Logs | JSON logs with `trace_id`/`span_id` injected (`DD_LOGS_INJECTION=true`). Pipelines parse them; index WARN+ and sampled INFO; generate metrics from logs before exclusion filters; **archive everything to S3**; Sensitive Data Scanner for tokens and emails | One click from a slow trace to its logs; control cost without losing data | Keep Sumo Logic for logs: no trace_id correlation in one UI **[Reported]** status quo |
| 4.9 | AWS managed services | **CloudWatch Metric Streams** -> Firehose -> Datadog; Forwarder Lambda for ALB access logs | Data in minutes instead of the default 10-minute API polling | Polling only: too slow for paging |
| 4.10 | Kafka | Broker JMX check + `kafka_consumer` lag check + **Data Streams Monitoring** | DSM reports lag in **seconds** and end-to-end pathway latency, which maps directly to the SLI | Lag in messages only: does not say how late users are |
| 4.11 | Databases | **DBM on Aurora**; integrations for Redis and Cassandra; CloudWatch for DynamoDB | Find the slow query, not just "DB is slow" | Slow-query log grepping |
| 4.12 | Autoscaling | Cluster Agent external metrics -> **HPA scales consumers on lag** **[Proposal]** | Scale on what users feel | CPU-based HPA: consumers can be idle-CPU yet behind. Note: replicas cannot usefully exceed the partition count |
| 4.13 | Monitors, SLOs, dashboards | **Terraform (Datadog provider)**, reviewed in PRs. Every monitor has an owner `team` tag, severity and runbook link | Reviewable, reproducible in all regions | Click-ops: drift, no history |
| 4.14 | Alerting philosophy | **Page on symptoms** (SLO burn, composite monitors); **causes** (Redis p99, lag) go on dashboards and into composites | Avoid alert fatigue; one page per incident | Page on every cause metric |
| 4.15 | Black-box checks | **Synthetics from private locations** in each region: a synthetic device connects, sends an event and expects the WebSocket push | Tests the SLI path even with no real traffic | Only internal metrics |
| 4.16 | Data residency | Datadog site chosen per regulation (EU data to the EU site) **[Proposal: confirm]** | GDPR | One global site |
| 4.17 | Datadog outage plan | A few CloudWatch alarms on P1 signals as a backup; the Agent buffers briefly | The monitor is a dependency too | Blind during a vendor outage |
| 4.18 | Cost guardrails | Usage attribution by `team` tag, custom-metric budget, per-index log quotas, monitors on estimated usage | Cost is the main Datadog risk | Discover it on the invoice |

**Composite monitor built from the incident [Proposal]:** `gateway connections spike` AND `Redis p99 > 500 ms` AND `Kafka lag flat`. It pages as "Redis pool exhaustion" with the runbook link. That encodes the diagnosis you made by hand. **[Project]**

**Alert routing (4.13, 4.14).** Symptoms page a person. Causes only warn in Slack and feed the dashboards.

![Alert routing](Datadog_Observability_diagrams/12_alert_routing.png)

---

## 5. Per-service monitoring matrix

All thresholds are **[Proposal]**. Tune them with real baselines.

| Component | How instrumented | Key signals | Example monitor |
|---|---|---|---|
| SmartThings app | RUM mobile SDK | App start, API/WebSocket timings, crashes; linked to backend traces | Crash-free sessions < 99.5% |
| NLB / ALB | AWS integration (Metric Streams) | ActiveFlowCount, NewFlowCount, TCP resets, UnHealthyHostCount; ALB TargetResponseTime, 5xx. NLB access logs exist **only for TLS listeners**, so with TCP pass-through use metrics + NPM. **[Industry]** | UnHealthyHostCount > 0 for 5 min; NewFlowCount anomaly (reconnect storm) |
| OCF gateway (Vert.x) | Manual spans + DogStatsD + JVM metrics | Active connections, TLS handshakes and failures, 4.29 rejects, dedupe drops, Kafka produce latency, `pause()` count, GC, blocked event loop | Connections drop > 20% in 5 min; any blocked event loop |
| Great Gate (MQTT) | DogStatsD + APM | Sessions, connects/s, auth failures, registration latency, TLS handshake failures by `device_model` | Auth failures anomaly per model |
| NGINX API gateway | nginx integration + tracing module | Requests, 4xx/5xx, upstream latency | 5xx > 1% for 5 min |
| Cloud Router | `dd-java-agent` | ACCEPTED latency, gRPC UNAVAILABLE, stale-registry heals | gRPC UNAVAILABLE > 0.5% |
| Kafka brokers | JMX integration | Under-replicated partitions, ISR shrinks, request latency, disk | URP > 0 for 10 min |
| Kafka consumers | `dd-java-agent` + DSM + lag check | Lag (seconds), batch size/wait, DLQ count, processing time | Lag > 30 s; DLQ rate > 0 |
| WebFlux push tier | `dd-java-agent` + DogStatsD | **E2E SLI**, active sessions, send queue, GET-after-reconnect | SLO burn rate (2.3) |
| Redis | `redisdb` check + client metrics | Command p99, ops/s, clients, memory, evictions, slowlog, pool pending | p99 > 50 ms for 5 min; pool pending > 0 |
| DynamoDB | AWS integration + client spans | SuccessfulRequestLatency, ThrottledRequests, SystemErrors, consumed vs provisioned | Throttles > 0 for 5 min |
| Cassandra | JMX integration + driver metrics | Read/write p99, pending compactions, dropped mutations, GC | Dropped mutations > 0 |
| Aurora MySQL | DBM + AWS integration | Top normalised queries, waits, replica lag, connections, deadlocks; Debezium CDC lag | Replica lag > 1 s; CDC lag > 60 s |
| Schema + hub tiers | APM + Synthetics | Partner p95 vs 4 s / 5 s, hub links online | Partner p95 > 4 s |
| EKS / nodes | Agent + kube-state-metrics | Pod restarts, OOMKilled, node pressure, HPA replicas | OOMKilled > 0 in 10 min |

---

## 6. The onboarding team's view [Proposal]

Your notes do not describe the onboarding team's own monitoring, so this section is a proposed design. It matches `Architecture_Interview_45min_Onboarding.excalidraw`.

![Onboarding funnel monitoring](Datadog_Observability_diagrams/14_onboarding_funnel.png)

- **Funnel dashboard.** Count devices at each stage, split by `device_model`, `firmware_version` (bounded) and `region`. The stages:
  1. TLS connect
  2. Sign-up / sign-in (CoAP `/oic/sec/*`)
  3. Registration
  4. Profile resolution
  5. First event / online
- **SLOs:**
  - Success rate per model.
  - p95 time-to-online, cloud side.
  - Sign-in availability, which depends on Samsung Account.
- **TLS handshake failures by device model.** This is the atlas's own monitoring tip **[Reported]**. A new firmware with a bad certificate chain shows up here first.
- **Monitors:**
  - Success rate for a model falls below its baseline (anomaly).
  - A new firmware's failure rate exceeds the fleet's.
  - Identity-dependency latency or error rate rises.
- **Single-device debugging.** Support searches by `device_uuid` in **log and span attributes** (not metric tags) to see one device's onboarding trace end to end.

---

## 7. Industry options and why Datadog

### 7.1 The options

| Option | Type | Strengths | Weak spots for this system |
|---|---|---|---|
| **Prometheus + Grafana + Loki + Tempo/Jaeger (+ Thanos/Mimir)** | Open source, self-hosted | No licence cost; open standards (PromQL, OpenTelemetry); Kubernetes-native; huge community | We would run 4+ stateful systems per region (3.3). Very high cardinality is hard. 13-month retention needs Thanos/Mimir. Cross-signal correlation must be wired up by hand. No built-in equivalent of DBM or Kafka DSM |
| **Grafana Cloud** | Managed version of the above | Same open standards, no ops, usually cheaper per signal | APM, DB monitoring and Kafka-pathway features less deep; more assembly |
| **Elastic (ELK) / OpenSearch + Elastic APM** | Self-hosted or cloud | Excellent log search, flexible | Elasticsearch clusters at high log volume are costly to run and tune; metrics in ES are less efficient |
| **AWS CloudWatch + X-Ray** (+ Managed Prometheus/Grafana) | Cloud-native | No new vendor, IAM-integrated, cheap to start | Weak for self-managed Kafka/Cassandra; cross-region and cross-account views are clunky; Logs Insights is slower and costlier at scale; several consoles |
| **New Relic** | SaaS, full stack | Strong APM, NRQL, simple per-GB pricing | Per-user pricing for a large engineering org; the company already had Datadog |
| **Dynatrace** | SaaS / managed | OneAgent auto-discovery, Davis AI root cause, strong Java support | More opinionated; less flexible for custom metrics and dashboards; premium pricing |
| **Splunk Observability Cloud (SignalFx) + Splunk** | SaaS | Real-time streaming metrics, no-sampling tracing, best-in-class log analytics | Two product lines, high cost, SPL learning curve |
| **Honeycomb** | SaaS | High-cardinality event analysis (`device_uuid` is fine as a field), BubbleUp | Traces/events only: infra metrics, logs and DB monitoring still need other tools |
| **Status quo: Datadog metrics + Sumo Logic logs + Zipkin traces** **[Reported]** | Mixed | Each tool is good at its own job | Three UIs and no shared trace_id: the root cause of the slow MTTR |

**The options on one chart.** Placement is a judgement call, not a benchmark. Top-left (low ops burden, one correlated platform) is what we wanted.

![Options quadrant](Datadog_Observability_diagrams/11_quadrant.png)

### 7.2 Why Datadog was there in the first place [Inferred]

No document says why SmartThings first picked Datadog. The reasoning below comes from public dates and from the stack it ended up with, so present it as "most likely".

![Timeline of the observability choices](Datadog_Observability_diagrams/10_timeline.png)

**The situation in 2012-2014.**
- SmartThings started in 2012 as a startup on AWS and was acquired by Samsung in 2014. **[Industry]** public dates.
- The atlas shows a JVM backend sending metrics to Datadog from inside the process, for example the "in-process Cassandra reporter". **[Reported]**
- A small team needed metrics for a fleet of EC2 instances that scale up and down, without hiring people to run monitoring.

**The realistic choices at the time, and why each one lost:**

| Option in 2012-2014 | Why it most likely lost |
|---|---|
| **Graphite + StatsD + Nagios**, self-hosted (the common open-source stack then) | The team would have to run it. Graphite names metrics as fixed paths like `host123.cassandra.latency`, which breaks when instances come and go. Graphite's storage was hard to scale. Nagios checks say only up or down, with no trends. |
| **New Relic** | APM-first at the time; infrastructure and custom metrics were its weaker side. SmartThings' first need was fleet and database metrics. |
| **AWS CloudWatch** | 5-minute resolution by default (1-minute paid). It covered AWS resources only: JVM and app metrics meant paid custom metric calls. Dashboards and alerting were basic then. |
| **Prometheus** | Not an option. It was internal to SoundCloud until it went public in 2015. |
| **Other SaaS metrics tools** (e.g. Librato) | Similar idea, but far fewer ready-made integrations. |

**The pros that most likely made Datadog win:**
1. **SaaS, nothing to run.** For a small startup team this matters most.
2. **Tags instead of fixed metric names.** You can ask for `cassandra latency where role:history, region:us-east-1` across whatever instances exist right now. That fits AWS auto scaling; Graphite's fixed names do not.
3. **Drop-in for StatsD.** DogStatsD accepts existing StatsD calls and adds tags, so the switch costs little code.
4. **JVM-friendly.** Reporters for the standard JVM metrics library (Dropwizard/Codahale) send metrics from inside the process. This matches the atlas's "in-process Cassandra reporter". **[Reported]**
5. **Ready-made integrations for what SmartThings ran:** Cassandra, Redis, Kafka, NGINX, AWS.
6. **One place for AWS, host, JVM and database metrics,** with monitors and a PagerDuty integration built in.
7. **Predictable per-host pricing,** easy for a startup to budget.

**Why it stayed after the Samsung acquisition:**
- **Switching cost compounds.** Every year added more dashboards, monitors, runbooks and engineers who knew the tool.
- **Datadog grew into the gaps:** APM (GA 2017), Log Management (GA 2018), Synthetics and RUM (2019), Database Monitoring (2021), Data Streams Monitoring (2022). Each gap SmartThings had could later be filled without adding a vendor. **[Industry]** public launch dates.

**Why logs and traces lived elsewhere.** When SmartThings needed log search and distributed tracing, Datadog did not offer them yet. Sumo Logic (cloud logs since about 2012) and Zipkin (open-sourced by Twitter in 2012) were the obvious choices. That explains the three-tool stack in the atlas, and why consolidating later made sense. **[Inferred]**

**How to say it in the interview:**
> "Datadog was most likely chosen early because SmartThings was a small AWS team with an auto-scaling JVM fleet. It needed SaaS metrics with tags and ready-made Cassandra, Redis and AWS integrations, and the open-source alternatives meant running Graphite and Nagios. It stayed because switching cost grew and Datadog kept adding the products we were missing. So when we needed end-to-end tracing across Kafka, extending Datadog beat adding a fourth tool."

### 7.3 Why Datadog: the answer to give

1. **It was already there, for good reasons (7.2).** Datadog was the company's metrics platform **[Reported]**: contract, Agents and skills existed. It had won originally on SaaS, tags, StatsD compatibility and integrations. Extending it to APM, DSM, DBM and logs was incremental, not a migration. This is the strongest reason, and it is honest.
2. **Correlation in one place.** The incident needed gateway connections, Kafka lag and Redis latency on one screen, then a jump to the trace and its logs by trace_id. That is what cut MTTR by 35%. **[Project]**
3. **It covers our exact stack out of the box:** Vert.x/JVM, WebFlux, Kafka (with DSM), Redis, Cassandra, DynamoDB, Aurora (DBM), NGINX, EKS, NLB/ALB. **[Industry]**
4. **Correct fleet percentiles.** Distribution metrics make the p95/p99 SLI accurate across hundreds of pods. **[Industry]**
5. **No telemetry databases to run.** A small team spends its time on the product, not on running Thanos and Elasticsearch in four regions.
6. **Alerting depth:** SLOs with burn-rate alerts, composite monitors, Watchdog anomaly and faulty-deployment detection, all manageable as code with Terraform.
7. **The same numbers gate releases.** Datadog metrics drove the LaunchDarkly canary steps in the Redis migration **[Project]** and can drive Spinnaker/Kayenta canaries.

**One-line answers to "why not X":**

| X | Answer |
|---|---|
| Prometheus/Grafana | "Great tech, but we'd be running a second distributed system in four regions just to watch the first one, and we'd still wire correlation by hand." |
| CloudWatch | "Good for AWS-managed pieces, which is why we stream it into Datadog, but weak for Kafka, Cassandra and cross-region views." |
| New Relic / Dynatrace / Splunk | "Comparable products. Switching would have been a migration with no clear gain, because Datadog was already in place and covered the stack." |
| Honeycomb | "Excellent for high-cardinality debugging, but it doesn't replace infra metrics, logs and DB monitoring." |

### 7.4 Trade-offs accepted and how we contain them

| Trade-off | Mitigation |
|---|---|
| **Cost** (custom-metric cardinality, log ingest, APM hosts) | Tag rules (4.6), log exclusion + S3 archive (4.8), retention filters (4.7), usage attribution and budgets per team (4.18) |
| **Vendor lock-in** | Instrument with Micrometer and OpenTelemetry-compatible W3C trace context; Datadog accepts OTLP. Leaving later means changing exporters, not code. |
| **Data leaves our VPC** | Sensitive Data Scanner, no PII in tags, site chosen per data-residency rules (4.16) |
| **SaaS dependency** | Backup CloudWatch alarms for P1 signals (4.17) |
| **Agent overhead** | Measured in canary; UDS transport; head sampling (2.6) |

---

## 8. Rollout plan [Proposal]

| Phase | Scope | Exit criterion |
|---|---|---|
| 0 | Tagging standard, cardinality rules, Terraform repo, site choice | Standard reviewed and approved |
| 1 | Agents + Cluster Agent; AWS Metric Streams; Kafka/Redis/Cassandra integrations | Infra dashboards in all 4 regions |
| 2 | `dd-java-agent` on Spring Boot / WebFlux / consumers; log injection + pipelines + S3 archive | Click from a trace to its logs works |
| 3 | Manual Vert.x spans, `t0` + trace context in Kafka headers, DSM | One trace spans T0 -> T5 |
| 4 | E2E SLI metric, SLOs, burn-rate alerts, the three-signal dashboard, composite monitor | First incident diagnosed from the dashboard alone |
| 5 | DBM on Aurora (needs the reboot window), Synthetics, RUM, onboarding funnel | All rows of section 5 live |
| 6 | Retire Zipkin/B3 headers; move logs off Sumo Logic if agreed | Header bytes reduced; one log UI |

---

## 9. Interview Q&A, quick answers

**Q: How do you compute p95 across 200 pods?**
A: A distribution metric. Datadog merges the sketches from all pods, so the percentile is global. Averaging per-pod p95s is wrong.

**Q: Traces are sampled. How is your p95 accurate?**
A: The SLI is a metric emitted for every event. Traces are for finding which hop is slow; we keep 100% of slow and failed traces.

**Q: The start time and end time come from different machines. What about clock skew?**
A: Chrony + Amazon Time Sync keeps skew well under 1 ms against a 150 ms target. We alert on `ntp.offset` above 10 ms.

**Q: How does the trace survive Kafka?**
A: The trace context and `t0` travel as Kafka record headers. The consumer's agent extracts them and continues the same trace.

**Q: Millions of devices. How do you avoid high cardinality?**
A: `device_uuid` is never a metric tag. It lives on spans and logs, where it is searchable without creating a time series per device. Metric tags stay bounded: service, region, device model.

**Q: What extra database did you need?**
A: No telemetry database, because Datadog stores it. We added an S3 log archive, a monitoring user and `performance_schema` on Aurora (with a reboot), a Redis ACL user, JMX on Kafka and Cassandra, and Kafka disk headroom for trace headers.

**Q: What if Datadog itself is down?**
A: The Agent buffers briefly, and a handful of CloudWatch alarms cover P1 signals as a backup.

**Q: How did Datadog help the Redis migration?**
A: Each traffic step (10 -> 25 -> 50%) needed v6 p95, error rate and parity to match or beat v3 on the same dashboard. There was a 48-hour dual-write rollback window.

**Q: How did you control cost?**
A: Tag rules, log exclusion with an S3 archive, trace retention filters, per-team usage attribution and budgets.

**Q: Why Datadog and not Prometheus?**
A: See 7.2 and 7.3. It was chosen early for SaaS, tags and integrations, and stayed because of switching cost. Today it gives one place to correlate, covers the stack and needs no telemetry databases.

**Q: Why was Datadog already there? Who chose it and why?**
A: Most likely, early SmartThings was a small AWS team with an auto-scaling JVM fleet. Datadog was SaaS, used tags instead of Graphite-style names, accepted StatsD calls and had Cassandra/Redis/AWS integrations. Prometheus wasn't public yet. Say "as I understand it", because this is inferred (7.2).

---

## 10. Sources and open assumptions

**From your notes [Project]:**
- p95 350 -> <150 ms, and the boundary-to-boundary method.
- Spans aggregated in Datadog; the three-signal dashboard; the Redis-pool incident; MTTR -35%.
- Redis canary gating and the 48 h dual write; 15,000 RPS; 20M keys.
- +25% throughput, -30% GC pauses.

**From the atlas [Reported]:**
- Datadog for metrics; Sumo Logic for logs; Zipkin/Brave via SQS for traces; some OpenTelemetry and Prometheus/Grafana.
- Spinnaker, LaunchDarkly, EKS/EC2, Terraform; 4 regions.
- Monitoring tip: TLS handshake failures by device model.
- Schema targets of 4 s / 5 s.

**Confirm before claiming:**
1. Whether your team replaced Sumo Logic and Zipkin with Datadog, or added Datadog APM alongside them. Sections 4.3 and 4.8 describe the consolidated target.
2. Whether Redis is ElastiCache or self-managed.
3. Whether Kafka is MSK or self-managed.
4. Which Datadog site is used.
5. All **[Proposal]** thresholds, budgets and SLO targets.
