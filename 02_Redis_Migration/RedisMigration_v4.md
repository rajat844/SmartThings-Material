# Redis Migration Master Guide — Version 4 (Complete Edition)

## Samsung SmartThings / OCF · Java + Vert.x · Kafka · Managed Redis Cluster 5.0 → Redis 6.2

> **Purpose:** A durable technical reference for understanding, explaining, executing and defending the application-side Redis migration in an SDE2 interview. Version 4 keeps every confirmed project fact from Version 3 and closes the items Version 3 left open: it adds a concrete answer for each one, a complete phase-by-phase runbook, and production-grade gates, thresholds and rollback procedures.

> **Accuracy rule:** Version 4 tags every claim with one of three labels so you always know how hard you can defend it:
>
> | Label | Meaning | How to use it in an interview |
> | --- | --- | --- |
> | **[Confirmed]** | A project detail you supplied (carried over from Version 3) | State it plainly |
> | **[Established]** | A Version 3 open item closed using the SmartThings-Material reference notes and industry-standard production practice; it is the mechanism this design uses | Explain the mechanism confidently; check that the code names match your repository |
> | **[Illustrative]** | Sanitized names, sample values and planning arithmetic | Never present as a literal production value |
>
> Public SmartThings architecture material (the Platform Atlas) gives platform context only. Nothing in this guide claims internal Samsung topic names, hostnames, or private architecture.

---

# 0. Executive summary — read this first

You led the application-side migration for a group of Samsung SmartThings OCF microservices built with Java and Vert.x. The application used an internally managed Redis Cluster running Redis 5.0. Samsung IT provisioned a separate managed Redis 6.2 Cluster. The destination cluster was larger: 8 primaries and 8 replicas, compared with 6 primaries and 6 replicas in the old cluster, and approximately 30% more memory capacity. **[Confirmed]**

Redis held device state, session information and cached API responses for low-latency reads. PostgreSQL and ScyllaDB were the persistent sources of truth for their domains. Redis was a read-through cache, not the durable system of record. If Redis data was lost, the application could rebuild the required state by replaying event history from Kafka and loading baselines from the persistent databases. **[Confirmed]**

The migration was driven by the application and did not copy RDB or AOF files. It used two complementary data flows. **[Confirmed]**

1. **Live change propagation:** Existing Java/Vert.x producers kept publishing the same JSON events to about 8–10 scenario-specific Kafka topics, unchanged. The Redis-writing consumer groups gained a temporary shared migration component that wrote each event to both the legacy cluster and Redis 6.2. Kafka offsets were committed manually, only after both writes had completed (or after a failure had been durably recorded; see below). Delivery was at-least-once, with timestamp-based idempotency.
2. **Historical backfill:** A custom reactive Java utility scanned each legacy primary individually with `SCAN ... COUNT 1000`. It fetched String and Hash values, read remaining TTLs, and pipelined the writes into Redis 6.2. Per-shard cursors and completion markers lived in a PostgreSQL tracking table. Keys with less than 60 seconds of TTL left were skipped, and stale telemetry keyspaces were deliberately excluded.

**How correctness was guaranteed [Established]:** every writer to Redis 6.2 follows a written writer rule.

* **Backfill never overwrites.** Strings are written with the single atomic command `SET key value NX PXAT <absolute-expiry>`, which uses Redis 6.2's absolute-expiry option. Hashes are written in a `WATCH` / `EXISTS` / `MULTI` / `HSET` / `PEXPIREAT` / `EXEC` optimistic transaction. If a key already exists in Redis 6.2, a live Kafka event wrote it, so it is by definition newer than the scan snapshot. This is how the race is closed without Lua.
* **Live consumers overwrite only when newer.** The shared component performs an optimistic compare-and-set (`WATCH` → `GET` → compare timestamps → `MULTI` / `SET` / `EXEC`). Per-device Kafka partitioning serializes consumer-versus-consumer writes, and `WATCH` closes the remaining cross-writer window.
* **Deletes leave tombstones** in Redis 6.2 for as long as the backfill is running. A delete event writes a short-lived tombstone value at the key instead of a bare `DEL`. Because the key then exists, a delayed backfill write (which is `NX`) cannot resurrect it.
* **Read-through population on a cache miss** also uses `SET NX`, so a slow database read can never overwrite a newer event.

During the migration, application reads stayed on legacy Redis. A sampled share of reads was also compared asynchronously against Redis 6.2 (shadow reads). After 48 hours with zero true mismatches and a stable P99, LaunchDarkly moved reads to Redis 6.2 in stages of 1%, 10%, 50% and finally 100%, bucketed by device ID so each device consistently read from one cluster. **[Confirmed; bucketing Established]** Kafka consumers kept dual-writing for 14 days after full cutover, so the old cluster stayed current and rollback was just a flag flip. DevOps tore down the legacy cluster after coordinating with you. **[Confirmed]**

The migration covered about 30 million device-related keys and around 50 GB of data. It finished without a device-facing downtime window, and P99 read latency on the new cluster was about 15% lower. **[Confirmed]**

## 0.1 The one-minute answer

> We had an internally managed Redis 5.0 Cluster backing our Samsung SmartThings OCF microservices. It served low-latency device state, session information and cached API responses, while PostgreSQL and ScyllaDB remained the persistent sources of truth. We needed to move to a newly provisioned Redis 6.2 Cluster without interrupting traffic from a fleet of around 30 million devices.

> Samsung IT owned the Redis infrastructure and provisioned the new 8-primary, 8-replica cluster. I led the application-side migration with two other backend engineers. We extended the existing Redis-writing Kafka consumers with a shared migration component, so every relevant event asynchronously updated both clusters. The producers and event payloads did not change.

> In parallel, I built a reactive Java SCAN utility. It iterated over each old-cluster primary, copied the active String and Hash keyspaces with their remaining TTLs, and tracked progress per shard in PostgreSQL. The key correctness rule was that backfill never overwrote anything. It used `SET NX` with an absolute expiry, or a `WATCH`-guarded transaction for hashes, so a value already written by a live event always won. Live consumers used a timestamp compare-and-set, and deletes left a tombstone so the backfill could not bring deleted keys back.

> Reads stayed on the legacy cluster while we shadow-compared against Redis 6.2. After 48 hours of zero mismatches and a stable P99, LaunchDarkly moved reads through 1%, 10%, 50% and 100%. Dual writes continued for another 14 days so rollback stayed a flag flip. We migrated roughly 30 million keys, around 50 GB, with no device-facing downtime, and P99 read latency dropped by about 15%.

## 0.2 What this story is — and is not

* It is an **application-side migration between two separately provisioned managed Redis Clusters**.
* It is **not** a Redis Docker-image rebuild or a Kubernetes Redis deployment performed by you.
* It is **not** an OCF protocol migration. OCF is the device-facing integration context; the work was a backend cache migration.
* It is **not** an RDB/AOF restore. Historical keys were copied with an application-driven SCAN utility.
* It is **not** native replication (`REPLICAOF`). That was rejected; see Section 7.0.
* It is **not** a claim that Kafka alone moved the old dataset. Kafka propagated live changes; SCAN copied historical data.
* It is **not** a claim that Redis was the durable source of truth. PostgreSQL/ScyllaDB were the persistent sources of truth.

## 0.3 What changed from Version 3

| Area | Version 3 status | Version 4 resolution |
| --- | --- | --- |
| Client libraries | Vert.x client vs Lettuce unclear | Split defined (Section 5.3) |
| Atomic timestamp check | Open | `NX` / `PXAT` for backfill, `WATCH` CAS for consumers (Sections 7.5, 9) |
| Delete vs backfill race | Open | In-place tombstones during the backfill window, plus an orphan reconciliation pass (Section 9.3) |
| Cached API responses | Open | Excluded from backfill; repopulated on demand through read-through `SET NX` (Section 3.5) |
| Connection exhaustion | Open | Fixed by four combined changes: bounded concurrency, load shedding, client resources and pool sizing (Section 12.4) |
| 70% CPU throttle | Open | Per-shard controller on a dedicated scheduler, with hysteresis (Section 8.8) |
| DLQ | Open | Per-record; commit only after the DLQ produce is acknowledged with `acks=all`; separate repair topic (Section 6.5) |
| Topic responsibilities | Open | Sanitized topic-to-keyspace mapping (Section 6.1) |
| Cursor/write coordination | Open | Checkpoint after the batch is acknowledged; replay is safe because writes are `NX` (Section 8.6) |
| DBSIZE method | Open | Per-primary `DBSIZE` plus per-prefix counts plus sampled deep comparison (Section 10.3) |
| Runbook | High-level timeline only | Full step-by-step runbook with gates, owners and rollback (Section 15) |

---

# 1. Confirmed project facts and boundaries

| Area | Project detail | Label / boundary |
| --- | --- | --- |
| Product context | Samsung SmartThings / OCF microservices | [Confirmed] |
| Application runtime | Java + Vert.x | [Confirmed] |
| Team size | Three backend engineers; you led the migration module | [Confirmed] |
| Old Redis | Internally managed Redis 5.0 Cluster | [Confirmed] |
| Old topology | 6 primaries + 6 replicas | [Confirmed] |
| New Redis | Newly provisioned managed Redis 6.2 Cluster | [Confirmed] |
| New topology | 8 primaries + 8 replicas | [Confirmed] |
| Capacity change | About 30% more memory capacity | [Confirmed]; exact node size not stated |
| Infrastructure owner | Samsung IT / infrastructure; DevOps later handled teardown | [Confirmed] |
| Application owner | You led application-side work and coordinated cutover | [Confirmed] |
| Redis Docker image | Your team did not create a new Redis image | [Confirmed] |
| Redis use | Device state, sessions, cached API responses | [Confirmed] |
| Durable source of truth | PostgreSQL / ScyllaDB, depending on the domain | [Confirmed]; per-keyspace mapping in Section 3.5 |
| Recovery | Rebuild by replaying Kafka events and fetching baselines from persistent DB | [Confirmed] |
| Value encoding | JSON | [Confirmed] |
| Redis types | Strings and Hashes primarily | [Confirmed] |
| TTL | Temporary/session keys expire (example 24h); core metadata may be persistent | [Confirmed] |
| Migration scope | Active device state, session and metadata keyspaces; stale telemetry excluded | [Confirmed] |
| API-response cache | Not copied; repopulated on demand after cutover | [Established] |
| Redis logical DB | DB 0 only | [Confirmed]; required by Redis Cluster |
| Kafka | About 8–10 relevant topics, separated by scenario | [Confirmed] |
| Consumer groups | Multiple per topic; only Redis-writing groups changed | [Confirmed] |
| Producers | Existing producers and payloads unchanged | [Confirmed] |
| Consumer framework | Vert.x Kafka Client | [Confirmed] |
| Offset policy | Manual commit after both Redis writes succeed, or after the failure is durably recorded | [Confirmed] + [Established] refinement |
| Delivery semantics | At-least-once | [Confirmed] |
| Ordering field | `timestamp` stored in the cached JSON; equal timestamp = duplicate (skip) | [Established] |
| Service Redis client | Vert.x Redis Client (`vertx-redis-client`) | [Established] |
| Backfill / validation client | Lettuce (reactive API, cluster-aware) | [Established] |
| Historical backfill | Custom Java reactive SCAN utility | [Confirmed] |
| SCAN batch hint | `COUNT 1000` | [Confirmed]; COUNT is a hint, not a page size |
| Backfill tracking | Per-shard cursor and completion state persisted in PostgreSQL | [Confirmed] |
| TTL migration | `PTTL` read; expiry applied as an absolute timestamp (`PXAT` / `PEXPIREAT`); skip below 60 seconds | [Confirmed] + [Established] |
| Backfill write semantics | Never overwrite: `SET NX` (String), `WATCH`-guarded `HSET` (Hash) | [Established] |
| Delete handling | Tombstone at the key in Redis 6.2 while the backfill runs | [Established] |
| Lua | Not used | [Confirmed] |
| Pipelining | Hundreds of batched writes in flight concurrently | [Confirmed] |
| Backpressure | Pause a shard's scan when legacy primary CPU > 70%; resume below 55% | [Confirmed] threshold + [Established] hysteresis |
| Read behavior during migration | Legacy Redis remained the read source | [Confirmed] |
| Shadow reads | Asynchronous, percentage-based, bounded concurrency, re-check before counting a mismatch | [Confirmed] + [Established] |
| Read switching | LaunchDarkly; 1%, 10%, 50%, 100%; bucketed by device ID | [Confirmed] + [Established] |
| Read validation | Zero true mismatches over 48 hours; stable P99 | [Confirmed] |
| Dual-write soak | 14 days after 100% cutover | [Confirmed] |
| Data scale | About 30M device-related keys and 50 GB | [Confirmed] estimate; definition in Section 12.1 |
| Traffic | About 10K OCF requests/sec and 25K–30K Redis operations/sec | [Confirmed] estimate |
| Result | No device-facing downtime; about 15% lower P99 read latency | [Confirmed] |
| Datadog | Custom migration dashboard built by you | [Confirmed] |
| Security changes | Redis 6.2 used TLS and separate ACL credentials | [Confirmed] |

## 1.1 Resolution register — Version 3 open items, now closed

Each item below was listed as "do not invent" in Version 3. The resolution is the mechanism this design uses. Its basis is either the SmartThings-Material reference notes or standard production practice for online datastore migrations.

| # | Version 3 open item | Established resolution | Basis | Detail |
| --- | --- | --- | --- | --- |
| 1 | Vert.x Redis Client vs Lettuce | Vert.x services and Kafka consumers used `vertx-redis-client` (non-blocking, event-loop friendly). The standalone backfill utility and the shadow-validation worker used Lettuce: reactive API, per-node connections for per-primary `SCAN`, dedicated connections for transactions. | Reference notes ("we used the asynchronous `vertx-redis-client`"; "background validation worker"); the original recollection of Lettuce exhaustion during shadow reads | 5.3 |
| 2 | Atomic timestamp check without Lua | **Backfill:** `SET key val NX PXAT t` (one atomic command). **Hash backfill:** `WATCH key` → `EXISTS` → `MULTI` / `HSET` / `PEXPIREAT` / `EXEC`. **Consumers:** `WATCH key` → `GET` → compare `timestamp` → `MULTI` / `SET` / `EXEC`, retried up to 3 times on abort. Fast path when the key is absent: `SET NX`. | Reference notes ("pipelined `SETNX` for keys not yet in v6; any key already present was newer"); Redis transaction semantics | 7.5, 9 |
| 3 | Delete vs backfill race | While the backfill runs, deletes write a tombstone to Redis 6.2 at the same key (`{"__tombstone":true,"timestamp":T}`, 24h TTL) instead of a plain `DEL`. Backfill is `NX`, so a tombstoned key cannot be resurrected. Afterwards a reverse orphan-reconciliation pass removes any key that exists in Redis 6.2 but not in legacy. | Industry tombstone pattern (Cassandra, CDC sagas); see also Project Questions Q on tombstone deletes | 9.3 |
| 4 | Cached API responses | Not backfilled. These entries are short-lived, populated by the read path and derived from the DB. After cutover they repopulate on demand through read-through `SET NX PX`. Event-driven invalidations were dual-applied so Redis 6.2 never served a stale entry during canary. The gradual cutover doubled as cache warm-up. | Cache-aside practice; Atlas lists Redis/Memcached as cache tiers | 3.5 |
| 5 | Connection exhaustion during shadow reads | Root cause: unbounded fan-out of shadow requests. The fix combined four changes: (a) bounded in-flight shadow reads with a semaphore and shed load when full (shadow is best-effort); (b) right-sized Lettuce `ClientResources` I/O and computation threads; (c) bounded `requestQueueSize` with `REJECT_COMMANDS` on disconnect plus command timeouts; (d) a separately sized pool for transactional connections. | Project Questions (Redis connection-pool exhaustion seen in Datadog); Lettuce client model | 12.4 |
| 6 | 70% CPU throttle thread | The backfill was a standalone Lettuce/Reactor process, not a Vert.x event loop. Each shard has its own pipeline, and a controller on a dedicated scheduler samples `INFO CPU` every 10 seconds. Above 70% it gates that shard's pipeline (no new `SCAN` request); below 55% it resumes. No `Thread.sleep()` anywhere. | Reactive programming practice | 8.8 |
| 7 | DLQ behavior | Per-record. A permanent (poison) failure is produced to the DLQ with `acks=all` and an idempotent producer. The source offset is committed only after that produce is acknowledged. If the DLQ publish fails, the partition is paused and nothing is committed. Systemic failures trip a circuit breaker and do **not** drain into the DLQ. | Project Questions (DLQ taxonomy); Kafka practice | 6.5 |
| 8 | Topic/group responsibilities | Sanitized mapping: state → `device:{id}:state`; connectivity → status fields in state + session; lifecycle → metadata hash + deletes; session → `device:{id}:session`. Only the `*-cache-writers` groups changed. | Sanitized; Version 3 topic model | 6.1 |
| 9 | Timestamp vs version as ordering field | `timestamp` (server-assigned at ingestion, epoch ms) stored in the cached JSON is authoritative, because it is already in every cached value and needs no schema change. Equal timestamps count as a duplicate and are skipped. `version` is only for diagnostics. | Version 3 event envelope | 6.4 |
| 10 | Cursor persistence vs pipelined writes | The checkpoint is written only after every reply in the batch has been received. A crash replays at most one batch, which is harmless because backfill writes are `NX`. On failover or topology change, that shard restarts from cursor 0. | At-least-once checkpointing practice | 8.6 |
| 11 | DBSIZE across primaries | Run `DBSIZE` on every primary and sum the results (coarse check). Add per-prefix counts from a counting SCAN (allowlisted keyspaces) and a random-sample deep comparison of value and TTL. | Redis Cluster semantics | 10.3 |
| 12 | Definition of 30M keys / 50 GB | 30M = keys in the migrated keyspaces, summed across all legacy primaries (not devices). 50 GB = approximate in-memory dataset of those keyspaces per Redis memory metrics, uncompressed. Sanity check: about 1.7 KB per key, consistent with JSON state. | Definition | 12.1 |
| 13 | Baseline for the 15% P99 reduction | Client-observed Redis read P99 from the Datadog timer in the shared repository. Compare 7 weekday-aligned days before cutover (legacy) with 7 days after 100% (Redis 6.2), as a relative reduction. | Measurement method | 11.4 |
| 14 | Cache misses during/after cutover | A miss is read through from PostgreSQL/ScyllaDB and populated with `SET NX PX` into the cluster that served the read only. Dual-written Kafka events keep both clusters current. | Cache-aside practice | 10.6 |

## 1.2 Items only you can supply

These cannot be found in any reference and do not need to be. Keep them generic in interviews.

* Literal internal topic, consumer-group, host and flag names. Use the sanitized labels in this guide.
* Absolute baseline milliseconds behind the 15% P99 figure. Speak in relative terms unless you remember them.
* The exact calendar duration of each phase.
* Exact node instance sizes provisioned by IT.

---

# 2. SmartThings and OCF context: where the project fits

The SmartThings Platform Atlas in `SmartThings-Material/` is a field guide compiled from public sources, not an internal Samsung architecture document. It says plainly that Samsung has not published the complete end-to-end internal architecture, and it labels claims as documented, reported or inferred. Use it to understand the ecosystem, not as proof of internal service boundaries.

## 2.1 SmartThings mental model

At platform level, SmartThings brings together:

* The SmartThings app and other clients.
* Cloud services that manage devices, state, events and automations.
* Hubs and local device protocols.
* Devices connected through different integration paths (hub, MQTT direct, OCF direct, partner cloud).
* Developer and partner integrations.

OCF is one of several device-facing integration paths. Samsung appliances and TVs use OCF (CoAP over TCP/TLS to an OCF cloud endpoint). Third-party Wi-Fi devices use MQTT, and hub devices use Zigbee, Z-Wave or Matter. Your migration concerned the OCF microservice path only.

Public context that supports the shape of this migration (Atlas, labeled *Reported*):

* Redis and Memcached are used as **cache tiers**; durable stores are Cassandra-family, DynamoDB and relational databases.
* The event pipeline is **Kafka with per-device-key ordering** and reactive consumers.
* Platform resilience practice includes **LaunchDarkly feature flags**, resilience4j circuit breakers, and **zero-downtime database migrations**.
* Observability is **Datadog**-centred.

## 2.2 Conceptual position of your services

```
              Samsung SmartThings ecosystem
                           |
            +--------------+---------------+
            |                              |
            v                              v
      SmartThings app                Smart devices
                                           |
                                    OCF device path
                                     (CoAP / TCP / TLS)
                                           v
                                +----------------------+
                                | OCF cloud ingress    |
                                | (internal details    |
                                |  not public)         |
                                +----------+-----------+
                                           |
                                           v
                                +----------------------+
                                | OCF microservices    |
                                | Java + Vert.x        |
                                +----------+-----------+
                                           |
                              +------------+------------+
                              |                         |
                              v                         v
                         Kafka events              Redis reads
                              |                         |
                              v                         v
                     Scenario-specific          Legacy Redis 5.0
                     processing pipelines           Cluster
```

This diagram is a contextual model. It does not claim that all SmartThings traffic enters your services or that the OCF ingress implementation is public.

## 2.3 What OCF is not in this migration

OCF defines how devices and resources interact and how they are secured. The Redis migration changed the cloud application's data infrastructure. Neither the device protocol nor the firmware had to change because the backend moved from Redis 5.0 to Redis 6.2.

> OCF is the device integration context for the services I worked on. The migration itself was below that layer: we changed the Redis backing those Java/Vert.x services, while keeping the device-facing service behavior available.

---

# 3. Why Redis was there, and what data it held

## 3.1 Role of Redis

Redis was a **read-through cache** in front of durable stores: **[Confirmed]**

```
                 Request / OCF service
                          |
                          v
                 +------------------+
                 | Application      |
                 +--------+---------+
                          |
                     Cache lookup
                          |
                 +--------v---------+
                 | Redis Cluster    |
                 | low-latency read |
                 +--------+---------+
                          |
                    Cache miss
                          |
                          v
                 +------------------+
                 | PostgreSQL /     |
                 | ScyllaDB         |
                 | persistent SoT   |
                 +------------------+
                          |
                          v
              Cache population (SET NX PX)   <- [Established] writer rule
```

## 3.2 Why the cache mattered

* OCF services needed low-latency access to frequently requested state.
* Session and temporary state could be read repeatedly without a database hit on every request.
* JSON values were inspectable and shared across several microservices.
* Because the cache could be rebuilt from durable baselines and replayable events, migrating to a separate cluster was far less risky than migrating a durable database.

## 3.3 Key examples

These are sanitized examples of the key shape, not literal production keys: **[Illustrative]**

```
device:{deviceId}:state
    -> JSON string: online/offline status, current properties, update timestamp

device:{deviceId}:session
    -> JSON string: temporary session data, with TTL

device:{deviceId}:metadata
    -> Hash: independently updated fields + updatedAt
```

Example String value:

```json
{
  "deviceId": "device-101",
  "status": "ONLINE",
  "properties": { "temperature": 22, "switch": "ON" },
  "timestamp": 1794260000123
}
```

Example Hash:

```
HGETALL device:{deviceId}:metadata

manufacturer -> Samsung
model        -> example-model
firmware     -> 4.2.1
updatedAt    -> 1794260000123
```

**Hash-tag note [Established]:** if the braces are literal Redis Cluster hash tags, all keys for one device share a hash slot. The design in this guide deliberately needs **only single-key atomicity** (`SET NX`, single-key `WATCH`), so it is correct whether or not the braces are literal.

## 3.4 TTL semantics

* Session keys and temporary states expire (24 hours is the example given). **[Confirmed]**
* Core device metadata can be persistent until explicitly deleted. **[Confirmed]**
* TTL is a correctness property, not just cleanup. Resetting a key that has 10 minutes left to a fresh 24 hours changes application behavior.
* A key with no expiry must stay persistent, and a missing key must never be recreated by accident.

| `PTTL` return | Meaning | Migration action |
| --- | --- | --- |
| Positive ms | Remaining lifetime | `expireAt = sourceReadTimeMs + pttl`; write with `PXAT expireAt` (String) or `PEXPIREAT` (Hash) |
| `-1` | Key exists without expiry | Write without expiry |
| `-2` | Key no longer exists | Skip; never recreate |
| `0 < pttl < 60000` | Near expiry | Skip (60-second rule) **[Confirmed]** |

**Why absolute expiry [Established]:** Redis 6.2 added `PXAT` / `EXAT` to `SET`. Converting the remaining TTL to an absolute Unix-millisecond deadline at read time means that pipeline delays, retries and batch replays never stretch a key's lifetime. A relative `PX` applied seconds later would. `PEXPIREAT` covers Hashes. Both clusters use NTP-synchronized clocks managed by IT. The 60-second skip window absorbs normal skew.

## 3.5 Keyspace inventory and migration decision **[Established]**

Industry practice is an **allowlist**: migrate only keyspaces that are explicitly named, and skip everything else by default.

| Keyspace (sanitized) | Type | TTL | Source of truth | Live writer | Decision | Rationale |
| --- | --- | --- | --- | --- | --- | --- |
| `device:{id}:state` | String (JSON) | Persistent or long | ScyllaDB (state/event history) | state + connectivity consumers | **Migrate** | Hot read path; must be warm at cutover |
| `device:{id}:session` | String (JSON) | ~24h | PostgreSQL (session/account domain) | session + connectivity consumers | **Migrate** (skip TTL < 60s) | Avoid forcing millions of devices to re-establish sessions |
| `device:{id}:metadata` | Hash | Persistent | PostgreSQL (device registry) | lifecycle consumers | **Migrate** | Low churn, high read value |
| API-response cache | String | Short (minutes) | Derived from DB | Read path (cache-aside) | **Exclude; repopulate on demand** | Cheap to rebuild; copying adds mismatch noise and no value |
| Stale telemetry | Various | Mixed/none | ScyllaDB history | Legacy telemetry flows | **Exclude; purge with legacy** | Saves memory in the new cluster **[Confirmed]** |
| Short-lived operational keys (idempotency, rate-limit windows), if present | String / ZSET | Seconds to minutes | None | Gateway | **Exclude** | TTL shorter than any cutover window; recreated naturally |

**How the excluded API cache was handled across cutover:**

1. During the dual-write phase, consumers that **invalidated** API-cache entries on device events applied the invalidation to both clusters. Without this, a Redis 6.2 entry populated during canary could go stale.
2. During canary, a request routed to Redis 6.2 that missed loaded from the DB and populated Redis 6.2 with `SET NX PX`.
3. The 1% → 10% → 50% → 100% ramp therefore also warmed the API cache gradually, which avoided a thundering herd of misses on PostgreSQL/ScyllaDB.

---

# 4. Redis infrastructure: managed clusters, topology, security

## 4.1 Who hosted Redis?

Redis was an internally managed service. Samsung IT provisioned and operated the clusters; the application team consumed them through cluster endpoints and credentials. **[Confirmed]**

```
+-----------------------------------------------------+
| Samsung infrastructure / IT                         |
|                                                     |
|  Provision nodes, shard layout, replicas, capacity, |
|  network access, TLS, ACL users, infrastructure ops |
+--------------------------+--------------------------+
                           |
                 managed Redis endpoints
                           |
                           v
+-----------------------------------------------------+
| Java / Vert.x OCF application team                  |
|                                                     |
|  Redis client setup, dual-cluster integration,      |
|  data migration, validation, read routing, cutover  |
+-----------------------------------------------------+
```

"Managed" does not necessarily mean a public product such as ElastiCache. Describe it as an internally managed Redis service.

## 4.2 Old and new topology

```
OLD: Redis 5.0 Cluster                 NEW: Redis 6.2 Cluster

+---------------------+                +---------------------+
| Primary 1 / Rep 1   |                | Primary 1 / Rep 1   |
| Primary 2 / Rep 2   |                | Primary 2 / Rep 2   |
| Primary 3 / Rep 3   |                | Primary 3 / Rep 3   |
| Primary 4 / Rep 4   |                | Primary 4 / Rep 4   |
| Primary 5 / Rep 5   |                | Primary 5 / Rep 5   |
| Primary 6 / Rep 6   |                | Primary 6 / Rep 6   |
+---------------------+                | Primary 7 / Rep 7   |
                                       | Primary 8 / Rep 8   |
                                       +---------------------+
  6 primaries + 6 replicas             8 primaries + 8 replicas
  ~2,731 slots per primary             2,048 slots per primary
                                       ~30% more memory capacity
```

This was both a version upgrade and a capacity scale-up. The new cluster was provisioned separately; it was not an in-place upgrade.

## 4.3 Redis Cluster fundamentals you should be able to explain

* Redis Cluster divides the keyspace into 16,384 hash slots: `slot = CRC16(key) mod 16384`, or the CRC of the hash tag only if `{...}` is present.
* Each primary owns a subset of slots; a key is routed to the primary that owns its slot.
* Replicas provide failover for primaries.
* A cluster-aware client discovers the topology from seed nodes and handles `MOVED` (permanent) and `ASK` (in-progress slot migration) redirections.
* Replication is asynchronous. Reading from primaries avoids replica lag but does not make the Kafka/cache workflow linearizable.
* Only logical database 0 is supported; `SELECT n` for n ≠ 0 is rejected.
* Multi-key commands and `WATCH`/`MULTI` work only when every key involved maps to the same slot. This design only uses single-key transactions.
* `SCAN` and `DBSIZE` are **per node**. A client must run them on each primary.

## 4.4 Why 8 primaries instead of 6?

The new cluster was scaled up for growth, with about 30% more memory. **[Confirmed]** More primaries spread the slot range and the workload over more nodes, raising aggregate memory and throughput. They also add nodes to monitor and add per-shard validation targets. The 8-primary design was an infrastructure sizing decision made with IT; the migration did not require it.

## 4.5 Capacity planning check **[Established]**

Before backfill, verify that the destination can absorb the migrated dataset with headroom. Planning arithmetic, using your 50 GB figure: **[Illustrative]**

```
Migrated dataset (logical)               ~50 GB
Per-primary share (8 primaries)          ~50 / 8 ≈ 6.25 GB
Fragmentation allowance (ratio ~1.2)     ~7.5 GB per primary
Replication + client output buffers      +5–10%
Target: peak used_memory <= 70% of maxmemory per primary
=> required maxmemory per primary        >= ~11–12 GB
```

Gate: IT confirms `maxmemory` per primary meets the requirement, and the same `maxmemory-policy` as legacy is configured. Any eviction during backfill or shadow validation would produce false mismatches, so `evicted_keys` must stay at 0 for the whole migration.

## 4.6 Connection configuration

The application received several seed-node endpoints per cluster. During the migration it held separate configuration for each cluster. **[Confirmed]**

```properties
# [Illustrative] sanitized
redis.legacy.nodes=legacy-node-a:6379,legacy-node-b:6379
redis.legacy.tls.enabled=false            # legacy relied on network isolation
redis.legacy.password=${LEGACY_REDIS_PASSWORD}

redis.v6.nodes=redis6-node-a:6379,redis6-node-b:6379
redis.v6.tls.enabled=true
redis.v6.tls.truststore=/etc/ocf/redis6-ca.p12
redis.v6.username=ocf-app-rw              # ACL user
redis.v6.password=${REDIS6_APP_PASSWORD}

redis.database=0
redis.connect.timeout.ms=2000
redis.command.timeout.ms=500
redis.read.from=PRIMARY
```

Never put real hostnames, credentials, VPC identifiers or internal endpoint names in an interview answer or a document.

## 4.7 Redis 5.0 → Redis 6.2 security changes

* The legacy cluster relied on network-level isolation and a shared password. **[Confirmed]**
* Redis 6.2 required TLS in transit. **[Confirmed]**
* Redis 6.2 used distinct ACL credentials instead of one shared default password. **[Confirmed]**
* IT provisioned the destination-side security configuration; the application used the matching endpoint, CA and credentials. **[Confirmed]**

**ACL users per responsibility, least privilege [Established]:**

| ACL user | Used by | Commands (sketch) | Key pattern |
| --- | --- | --- | --- |
| `ocf-app-rw` | Vert.x services and consumers | `+@read +@write +@transaction +@connection -@dangerous -@admin` | `~device:*` and API-cache prefix |
| `ocf-migrator` | Backfill utility (on Redis 6.2) | `+set +hset +pexpireat +watch +unwatch +multi +exec +exists +ping +cluster\|slots +cluster\|nodes` (`+@transaction` is enough to grant watch/unwatch/multi/exec) | `~device:*` |
| `ocf-validator` | Shadow / reconciliation worker | `+@read +info +dbsize +scan +cluster\|nodes` (plus `+watch +multi +exec +del` for the orphan-delete job only) | `~device:*` |

On legacy Redis 5.0 there are no ACLs. The backfill used the existing password, and the utility only issued read commands there (`SCAN`, `TYPE`, `GET`, `HGETALL`, `PTTL`, `INFO`, `CLUSTER NODES`).

Redis 6 also added optional I/O threading. It is a capability, not a guaranteed win. Unless IT confirmed `io-threads` was enabled and tuned, do not credit it for the latency improvement.

---

# 5. Java, Vert.x, Redis client architecture

## 5.1 Shared reactive data-access layer

Redis access was standardized through a shared reactive client/repository abstraction used by several OCF microservices. **[Confirmed]** For the migration it gained four migration-only components. **[Established]**

```
               OCF microservices / Kafka consumers
       +-------------+  +-------------+  +-------------+
       | Service A   |  | Service B   |  | Consumer C  |
       | Vert.x      |  | Vert.x      |  | Vert.x      |
       +------+------+  +------+------+  +------+------+
              |                |                |
              +----------------+----------------+
                               |
                               v
   +----------------------------------------------------------+
   | Shared reactive Redis repository layer                   |
   |                                                          |
   |  RedisClusterRegistry   -> legacy + v6 clients, config   |
   |  ReadRouter             -> LaunchDarkly: LEGACY | V6     |
   |  ShadowReader           -> sampled, bounded, async       |
   |  DualWriter             -> guarded write to both,        |
   |                            phase-aware primary/secondary |
   |  GuardedWriter          -> WATCH CAS, SET NX, tombstones |
   |  ValueCodec             -> JSON, timestamp, tombstone    |
   |  Metrics                -> Datadog timers/counters       |
   +--------------------------+-------------------------------+
                              |
                  +-----------+-----------+
                  |                       |
                  v                       v
            Legacy Redis 5.0        Redis 6.2 (TLS + ACL)
```

Business code calls domain methods such as `getDeviceState(deviceId)` and `applyStateEvent(event)` and never sees cluster details. Removing the migration later meant deleting these components, not touching business logic.

## 5.2 Producer and consumer deployments

Kafka producers and Redis-writing consumers were separate deployable Vert.x applications. **[Confirmed]**

```
+----------------------------+
| Vert.x OCF service         |
| Publishes existing JSON    |
| events to Kafka (unchanged)|
+-------------+--------------+
              |
              v
       Scenario Kafka topics
              |
              v
+----------------------------+
| Existing Vert.x consumers  |
| Redis-writing groups       |
| (extended for migration)   |
+-------------+--------------+
              |
              v
+----------------------------+
| Shared migration component |
| DualWriter + GuardedWriter |
+----------------------------+
```

## 5.3 Client-library split **[Established]**

| Component | Client | Why |
| --- | --- | --- |
| Vert.x services (read path, read-through populate) | **Vert.x Redis Client** (`io.vertx:vertx-redis-client`) | Native to the Vert.x event loop; callbacks/Futures never block it |
| Kafka consumer shared migration component | **Vert.x Redis Client** | Same runtime as the consumers; one connection model |
| Standalone backfill utility | **Lettuce** (`io.lettuce:lettuce-core`, reactive API) | Per-node connections for per-primary `SCAN`, Reactor operators for bounded concurrency and throttling, dedicated connections for `WATCH`/`MULTI` |
| Shadow-validation and reconciliation worker | **Lettuce** | Same tooling as the backfill; isolated from the request path; the source of the exhaustion incident (Section 12.4) |

They are two independent libraries. Do **not** say "the Vert.x Redis Client is backed by Lettuce".

**Vert.x client configuration sketch [Illustrative, Vert.x 4.x]:**

```java
RedisOptions v6Options = new RedisOptions()
    .setType(RedisClientType.CLUSTER)
    .setUseReplicas(RedisReplicas.NEVER)            // read from primaries
    .addConnectionString("rediss://ocf-app-rw:" + pwd + "@redis6-node-a:6379")
    .addConnectionString("rediss://ocf-app-rw:" + pwd + "@redis6-node-b:6379")
    .setMaxPoolSize(32)                              // per verticle instance
    .setMaxPoolWaiting(256)                          // bounded wait queue
    .setMaxWaitingHandlers(2048)
    .setNetClientOptions(new NetClientOptions()
        .setSsl(true)
        .setTrustOptions(new PfxOptions().setPath(truststore).setPassword(tsPwd))
        .setConnectTimeout(2000));

Redis v6 = Redis.createClient(vertx, v6Options);
```

**Lettuce configuration sketch [Illustrative, Lettuce 6.x]:**

```java
ClientResources resources = DefaultClientResources.builder()
    .ioThreadPoolSize(4)
    .computationThreadPoolSize(4)
    .build();

RedisURI v6Seed = RedisURI.Builder.redis("redis6-node-a", 6379)
    .withSsl(true)
    .withAuthentication("ocf-migrator", pwd.toCharArray())
    .withTimeout(Duration.ofMillis(1000))
    .build();

RedisClusterClient v6Client = RedisClusterClient.create(resources, List.of(v6Seed));
v6Client.setOptions(ClusterClientOptions.builder()
    .topologyRefreshOptions(ClusterTopologyRefreshOptions.builder()
        .enablePeriodicRefresh(Duration.ofSeconds(30))
        .enableAllAdaptiveRefreshTriggers()
        .build())
    .requestQueueSize(10_000)                       // bounded, not unbounded
    .disconnectedBehavior(ClientOptions.DisconnectedBehavior.REJECT_COMMANDS)
    .timeoutOptions(TimeoutOptions.enabled(Duration.ofMillis(1000)))
    .build());
```

## 5.4 Event-loop discipline

Vert.x relies on a few non-blocking event-loop threads.

* Every Redis call in services and consumers is asynchronous (`Future` composition). Nothing blocks.
* `WATCH`/`MULTI`/`EXEC` in consumers runs on a **dedicated connection** borrowed from the pool (`redis.connect()`) for that key's transaction and returned afterwards. A transaction must not share a multiplexed connection with unrelated commands. If your Vert.x version does not support transactions on its cluster client, the GuardedWriter opens the connection to the slot-owning primary through a node-targeted standalone client; confirm which applies to your version.
* JSON parsing of large payloads stays small. Anything heavy goes to `executeBlocking` / worker verticles.
* The 70% CPU throttle lives in the standalone Lettuce backfill process, on its own scheduler, so it can never stall a Vert.x event loop (Section 8.8).

---

# 6. Kafka architecture: topics, consumer groups, ordering

## 6.1 Topic-to-keyspace responsibility map **[Established, sanitized]**

About 8–10 core topics were relevant, separated by scenario. **[Confirmed]** The sanitized responsibility map:

| Topic (sanitized) | Partition key | Redis-writing group (changed) | Keyspaces written | Other groups (unchanged) |
| --- | --- | --- | --- | --- |
| `topic-device-state` | `deviceId` | `cache-state-writers` | `device:{id}:state` (CAS upsert) | `audit-to-scylla` |
| `topic-device-connectivity` | `deviceId` | `connectivity-cache-writers` | `status` in state; refresh `device:{id}:session` | `connectivity-analytics` |
| `topic-device-lifecycle` | `deviceId` | `lifecycle-cache-writers` | `device:{id}:metadata` (Hash); **delete all device keys** on deletion | `lifecycle-audit` |
| `topic-device-session` | `deviceId` | `session-cache-writers` | `device:{id}:session` | — |
| `topic-...` (other scenario topics) | `deviceId` | `*-cache-writers` | API-cache **invalidations** for affected entries | various |

```
Kafka cluster
  |
  +-- topic-device-state
  |       +-- cache-state-writers         <- extended (dual write)
  |       +-- audit-to-scylla             <- unchanged
  |
  +-- topic-device-lifecycle
  |       +-- lifecycle-cache-writers     <- extended (dual write + tombstones)
  |       +-- lifecycle-audit             <- unchanged
  |
  +-- topic-device-connectivity
  |       +-- connectivity-cache-writers  <- extended (dual write)
  |       +-- connectivity-analytics      <- unchanged
  |
  +-- ... other scenario topics
```

All names are examples, not internal names.

## 6.2 Why multiple consumer groups?

A consumer group is one logical subscriber. Consumers within a group divide the partitions; separate groups each read the full stream with their own offsets.

* Topics represented different processing scenarios.
* A topic could have more than one group: some maintained Redis, others handled workflows such as audit persistence in ScyllaDB.
* Only the Redis-writing groups were modified.
* Groups scaled independently. High-volume connectivity heartbeats had more consumer instances than lower-volume lifecycle processing.

**Alternative considered and rejected [Established]:** a separate, new consumer group dedicated to writing Redis 6.2 (one group per cluster). It isolates failures well, but the two groups progress independently, so Redis 6.2 could lag legacy by an unbounded amount and a slow group cannot be correlated with the other. Extending the existing groups keeps both writes for one event in the same processing step and the same offset. Isolation comes instead from the phase-aware secondary policy in Section 7.4.

## 6.3 Device ID as partition key

Events were partitioned by `deviceId`. **[Confirmed]** That preserves per-device order within a topic, as long as the consumer processes each partition's records **sequentially**. **[Established]**

```
Topic: device-state (example)

Partition 0: device-101 events -> offset 10, 11, 12 ...
Partition 1: device-202 events -> offset 20, 21, 22 ...

Consumer group:
  Consumer A -> Partition 0   (records processed one-by-one, async chain)
  Consumer B -> Partition 1
```

Kafka ordering is per partition, not global. A state event and a lifecycle-delete event for the same device sit on **different topics**, so they can interleave. That is exactly why the write path needs the CAS and tombstone rules in Section 9 instead of relying on partition order alone.

## 6.4 Event envelope and ordering field

The existing payload was JSON with the device ID, event type, timestamp/version and nested data. **[Confirmed]** **[Illustrative]** values:

```json
{
  "deviceId": "device-101",
  "eventType": "DEVICE_STATE_UPDATED",
  "timestamp": 1794260000123,
  "version": 42,
  "payload": { "status": "ONLINE" }
}
```

**Authoritative ordering field [Established]:** `timestamp`. It is assigned server-side at ingestion (not by the device's clock) and already stored in every cached JSON value, so comparisons need no schema change. Rules:

* `incoming.timestamp > cached.timestamp` → apply.
* `incoming.timestamp <= cached.timestamp` → skip. Equal counts as a duplicate redelivery, which makes at-least-once replay idempotent.
* Hashes compare against the `updatedAt` field.
* `version` is logged for diagnostics only.

## 6.5 Consumer offset handling, retries, DLQ and repair topic

**Consumer configuration [Established, Illustrative values]:**

```properties
enable.auto.commit=false
max.poll.records=500
isolation.level=read_committed
max.poll.interval.ms=300000
# Producer for DLQ / repair topics
acks=all
enable.idempotence=true
```

**Processing model [Established]:**

1. Records are processed **sequentially per partition** (an async Future chain per partition) and **in parallel across partitions**.
2. For each record, the DualWriter applies the guarded write to both clusters concurrently.
3. A record is "done" when both writes succeed, **or** when the failure has been durably produced to the DLQ or repair topic.
4. The consumer commits `lastDoneOffset + 1` per partition every 500 records or 1 second, whichever comes first. It never commits past an unfinished record.

```
Kafka record
    |
    v
GuardedWrite(legacy) ----+---- GuardedWrite(v6)       (concurrent, async)
                         |
                  both succeeded?
                   /           \
                 yes            no
                  |              |
                  v              v
          mark done        classify error
                            /      |        \
                   transient   permanent   secondary-only failure
                       |        (poison)    (after retries)
                       v           |              |
              retry w/ backoff     v              v
              (partition paused)  DLQ produce   REPAIR produce
                       |          acks=all      acks=all
                 exhausted?         |              |
                   -> treat as      v              v
                   secondary or   ack received? -> mark done
                   breaker        no -> pause partition, alert, DO NOT commit
                         |
                         v
          commit lastDoneOffset+1 per partition (batched)
```

**Error taxonomy [Established]:**

| Class | Examples | Action |
| --- | --- | --- |
| Transient | Command timeout, connection reset, `CLUSTERDOWN`, `TRYAGAIN`, `LOADING`, `EXEC` aborted (CAS conflict) | In-place retry: 5 attempts, exponential backoff 100 ms × 2ⁿ with full jitter, capped at 5 s. Pause that partition (`consumer.pause(tp)`) while retrying so the group keeps heartbeating |
| Permanent, per record (poison pill) | Unparseable JSON, schema violation, unexpected `WRONGTYPE` on a non-tombstone key | DLQ with payload, headers, error class, attempts, source topic/partition/offset |
| Secondary-cluster only | Retries exhausted on the cluster that is **not** currently primary | Repair topic `redis-repair-v6` (or `redis-repair-legacy` after cutover); commit; a replayer re-syncs the key later |
| Systemic | `NOAUTH`, `NOPERM`, TLS handshake failure, every record failing | **Circuit breaker opens:** pause consumption, page on-call. Never drain systemic failures into the DLQ |

**Delivery guarantee:** at-least-once. Crashing after the writes but before the commit replays records, and the timestamp rule makes the replay idempotent.

## 6.6 Failure handling summary

| Scenario | Behavior | Consequence |
| --- | --- | --- |
| Redis 6.2 transient failure | Partition paused; bounded exponential retry | Offset not committed; lag rises briefly |
| Legacy write ok, Redis 6.2 fails after retries (pre-cutover) | Record goes to repair topic; commit | Legacy is never blocked by the new cluster; Redis 6.2 is repaired asynchronously |
| Redis 6.2 write ok, legacy fails after retries (post-cutover) | Record goes to `redis-repair-legacy`; commit | Rollback target is repaired asynchronously |
| Primary-cluster failure | Retry; never skip; breaker if systemic | Correctness of the serving cluster comes first |
| Consumer unavailable | Events wait in Kafka within retention | Resumes from last committed offset |
| Poison pill | DLQ (acks=all) then commit | One bad device never blocks a partition |
| DLQ publish fails | Pause partition, alert, no commit | No silent data loss |
| Crash after writes, before commit | Redelivery | Idempotent: equal or older timestamp is skipped |

## 6.7 Timestamp-based idempotency

```
incoming event timestamp = 120
current cached timestamp = 125
120 <= 125  -> skip (stale or duplicate)

incoming event timestamp = 130
current cached timestamp = 125
130 >  125  -> apply (via CAS; see Section 7.5)
```

The comparison is made atomic with the write by `WATCH`. If another writer modifies the key between the `GET` and the `EXEC`, `EXEC` returns null, and the consumer re-reads and re-compares (Section 7.5).

---

# 7. Live dual-write migration through Kafka

## 7.0 Approaches considered and rejected **[Established]**

| Approach | Why it was rejected |
| --- | --- |
| Native replication (`REPLICAOF` the new cluster to the old) | Separately managed clusters, different versions and topologies (6 → 8 shards), new TLS/ACL boundary. A full sync makes the source primary `BGSAVE`/fork: at ~50 GB and 25K–30K ops/s, the copy-on-write memory spike and fork latency risked the live cluster. |
| RDB/AOF snapshot restore | Point-in-time only, so changes after the snapshot are lost unless a second mechanism catches up. It also copies excluded keyspaces (telemetry), cannot be selective, and a restore into a live 8-shard cluster needs downtime or tooling IT did not offer. |
| Big-bang switch with a cold cache | Tens of millions of misses would fall on PostgreSQL/ScyllaDB at once: a thundering herd and device-facing latency. |
| Dual write from the request path (synchronous) | Couples device latency to the new cluster's health and requires changing the producers. |
| **Chosen:** Kafka consumer dual write + SCAN backfill + shadow reads + flag cutover | Producers unchanged, new cluster isolated from user latency, selective and resumable, and rollback is a flag. |

## 7.1 Before migration

```
Vert.x OCF producers
       |
       v
Scenario-specific Kafka topics
       |
       v
Existing Redis-writing consumer groups
       |
       v
Legacy Redis 5.0 Cluster

Application reads: Legacy Redis 5.0
```

## 7.2 During migration

```
                         Kafka cluster
                   (8–10 scenario topics)
                              |
                 +------------+------------+
                 v            v            v
              Topic A      Topic B      Topic C
                 |            |            |
            Redis group  Redis group  Redis group
                 +------------+------------+
                              |
                              v
                 Shared migration component
                 (DualWriter + GuardedWriter)
                              |
                  +-----------+-----------+
                  |                       |
                  v                       v
          Legacy Redis 5.0          Redis 6.2 Cluster
          (PRIMARY pre-cutover)     (SECONDARY pre-cutover)

Application read path:  Application -> Legacy Redis 5.0
Shadow path (sampled):  Application -> async compare vs Redis 6.2
```

Only the Redis-writing consumer groups changed. Audit and other groups kept their existing responsibilities.

## 7.3 Why keep the old cluster as the read source?

* The old Redis was already proven in production.
* The new Redis was populated and validated in parallel.
* The new environment could be exercised with real writes without changing device-facing reads.
* A problem in Redis 6.2 could not affect the primary response path.

## 7.4 Phase-aware primary/secondary write policy **[Established]**

Requiring both writes before every commit has a hidden danger: an outage in the new cluster would stall consumption, so the legacy cache would go stale and production would suffer for a cluster that serves no reads. The DualWriter therefore knows which cluster is **primary**, controlled by a LaunchDarkly flag `redis-write-primary`.

| Phase | Primary (must succeed) | Secondary (best effort, repaired) |
| --- | --- | --- |
| Dual write, backfill, shadow, canary (1–50%) | Legacy 5.0 | Redis 6.2 |
| 100% read cutover and 14-day soak | Redis 6.2 | Legacy 5.0 |
| After decommission | Redis 6.2 only | — |

* Both writes are always attempted, and in the normal case both succeed before the commit. **[Confirmed]**
* After retries are exhausted, a **secondary-only** failure is recorded to the repair topic before the commit. A **primary** failure is never skipped.
* A Redis 6.2 outage during the shadow phase therefore shows up as repair-topic volume and a dashboard alert, never as stale production reads.
* The repair replayer reads the current value from the primary cluster and applies it to the secondary with the same guarded upsert (newer wins).

## 7.5 The guarded write primitives **[Established]**

The GuardedWriter exposes three primitives, applied identically to whichever cluster is being written.

**(a) Guarded upsert (String), used by live consumers:**

```
guardedUpsert(key, newJson, newTs, ttlPolicy):
  repeat up to 3 times:
     WATCH key
     cur = GET key
     if cur == nil:
         UNWATCH
         r = SET key newJson NX [PX ttl]        # fast path, atomic
         if r == OK: return APPLIED
         continue                                # someone created it; re-check
     if isTombstone(cur) and newTs <= cur.timestamp:
         UNWATCH; return SKIPPED_DELETED
     if not isTombstone(cur) and newTs <= cur.timestamp:
         UNWATCH; return SKIPPED_STALE           # idempotent replay
     MULTI
       SET key newJson [PX ttl]
     EXEC                                        # nil if key changed since WATCH
     if EXEC != nil: return APPLIED
  return CAS_CONFLICT_RETRY_EXHAUSTED            # -> transient retry policy
```

**Illustrative Vert.x 4 shape:**

```java
Future<Outcome> guardedUpsert(RedisConnection c, String key, String json, long ts, long ttlMs) {
  return c.send(Request.cmd(Command.WATCH).arg(key))
    .compose(v -> c.send(Request.cmd(Command.GET).arg(key)))
    .compose(cur -> {
      if (cur == null) {
        return c.send(Request.cmd(Command.UNWATCH))
          .compose(v -> c.send(setNx(key, json, ttlMs)))
          .map(r -> r != null ? Outcome.APPLIED : Outcome.RETRY);
      }
      CachedValue cv = codec.decode(cur.toString());
      if (ts <= cv.timestamp()) {
        return c.send(Request.cmd(Command.UNWATCH))
          .map(v -> cv.tombstone() ? Outcome.SKIPPED_DELETED : Outcome.SKIPPED_STALE);
      }
      return c.batch(List.of(
              Request.cmd(Command.MULTI),
              set(key, json, ttlMs),
              Request.cmd(Command.EXEC)))
          .map(rs -> rs.get(2) == null ? Outcome.RETRY : Outcome.APPLIED);
    });
}
```

**(b) Guarded upsert (Hash fields), used by lifecycle consumers:** the same loop, comparing against `HGET key updatedAt`. If the key holds a String tombstone (`TYPE` = string) older than the event, the transaction is `MULTI` → `DEL key` → `HSET key f v ... updatedAt ts` → `EXEC`.

**(c) Guarded delete, used by lifecycle delete events:**

| Cluster | Backfill window open (`redis-v6-tombstones=true`) | Backfill finished and reconciled |
| --- | --- | --- |
| Legacy (pre-cutover primary) | `DEL key` (existing behavior) | `DEL key` |
| Redis 6.2 | `SET key {"__tombstone":true,"timestamp":T} PX 86400000` | `DEL key` |

The tombstone overwrites any type unconditionally (`SET` replaces Hashes too), and it carries the delete timestamp so a later re-onboarding event with a newer timestamp can replace it.

**Why no Lua [Established rationale]:** Lua would have made every check a single round trip. It was avoided for three reasons: managed-Redis ACL policy for application users did not grant `@scripting`; scripts would have to be loaded and versioned on two clusters of different versions; and every guarantee needed here is achievable with single-key `NX` and `WATCH`. Cost: the CAS needs two round trips and a dedicated connection per in-flight transaction. That is acceptable because consumer writes are a small fraction of the 25K–30K ops/s, which are dominated by reads.

## 7.6 Why asynchronous propagation?

The producer never waited for the new Redis write as part of the device-facing flow. Kafka separated event production from cache synchronization, so the consumer side could retry and scale independently. The trade-off is propagation lag: Redis 6.2 may briefly trail legacy while an event is in Kafka or being retried. That is acceptable because reads stayed on legacy until the destination passed validation. Shadow comparison re-checks before counting a mismatch (Section 10.2) so lag is not mistaken for corruption.

## 7.7 Rollout of the dual write itself **[Established]**

Dual writes were enabled **per consumer group**, behind the flag `redis-dual-write-enabled` with the consumer group as context:

1. `lifecycle-cache-writers` first (lowest volume, exercises Hash and delete/tombstone paths).
2. `session-cache-writers`.
3. `cache-state-writers`.
4. `connectivity-cache-writers` last (highest volume, heartbeat-driven).

Each step had a 2–4 hour hold watching Redis 6.2 write errors, CAS-conflict rate, consumer lag and P99 consumer processing time, before the next group was enabled. All groups must be dual-writing **before** the backfill starts. Otherwise a change to a key the backfill has already copied would never reach Redis 6.2.

---

# 8. Historical backfill with a custom SCAN utility

## 8.1 Why a separate backfill was necessary

Kafka dual writes only carry changes published after the flow is active. Redis 6.2 also needed the existing active device-state, session and metadata entries, and the SCAN utility copied that historical keyspace. **[Confirmed]** Devices that heartbeat often would eventually heal their own session state through live events, but persistent metadata and quiet devices would not, so a backfill was required for a warm, complete cutover.

## 8.2 Cluster-aware scanning

The utility discovered the legacy topology and targeted **each primary individually**, with a separate cursor and completion marker per primary. **[Confirmed]**

```
Legacy Redis 5.0 Cluster

+------------------+       +------------------+
| Primary 1        |       | Replica 1        |
| SCAN cursor 1    |       | not scanned      |
+------------------+       +------------------+
             ...
+------------------+       +------------------+
| Primary 6        |       | Replica 6        |
| SCAN cursor 6    |       | not scanned      |
+------------------+       +------------------+

  Each primary iterated by its own reactive pipeline.
  Each cursor/checkpoint persisted in PostgreSQL.
  Each pipeline independently throttled by that primary's CPU.
```

**Why primaries and not replicas [Established]:** scanning a replica would offload the source, but replicas trail asynchronously. The backfill already loses to live writes by design (`NX`), so staleness itself is harmless. However, a replica that lags behind a delete could still feed a value that the tombstone then blocks, adding reconciliation noise. Primaries plus CPU-based throttling was the simpler, defensible choice. Mention replica scanning as an option you weighed.

**Illustrative Lettuce node targeting:**

```java
StatefulRedisClusterConnection<String, String> legacy = legacyClient.connect();
List<RedisClusterNode> primaries = legacy.getPartitions().stream()
    .filter(n -> n.is(RedisClusterNode.NodeFlag.UPSTREAM))   // MASTER in older 6.x
    .toList();

for (RedisClusterNode node : primaries) {
    RedisClusterReactiveCommands<String, String> nodeCmds =
        legacy.getConnection(node.getNodeId()).reactive();
    shardPipelines.add(new ShardPipeline(node, nodeCmds, checkpointRepo, throttle));
}
```

## 8.3 SCAN loop

`SCAN cursor COUNT 1000` **[Confirmed]**. `COUNT` is a work hint, not a page size: keep following the returned cursor until it is `0` for that node. There is **no `MATCH`** filter. `MATCH` filters after the scan work is done, so it saves no work, and one SCAN per pattern would multiply the passes. Allowlist filtering happens client-side instead. **[Established]**

```
for each legacy primary (in parallel, one pipeline per primary):
    cursor = checkpoint.load(shard) or "0"(start)
    do:
        await throttle.permit(shard)                    # CPU gate, Section 8.8
        nextCursor, keys = SCAN cursor COUNT 1000
        keys = keys.filter(allowlist.matches)           # Section 3.5

        # Source read: pipelined, per key
        for key in keys: pipeline TYPE key
        for key in keys:
            if type == string: pipeline GET key, PTTL key
            if type == hash:   pipeline HGETALL key, PTTL key
            else:              count(skipped_type); continue
        readTimeMs = now()

        # Classify
        for each key:
            if value == nil or pttl == -2:   count(missing);   continue
            if 0 < pttl < 60000:             count(ttl_skip);  continue
            expireAt = pttl > 0 ? readTimeMs + pttl : NONE

        # Destination write (never overwrite)
        strings -> pipeline SET key val NX [PXAT expireAt]      # bounded batch
        hashes  -> WATCH/EXISTS/MULTI/HSET/PEXPIREAT/EXEC each  # dedicated conns

        await all replies of this batch
        checkpoint.save(shard, nextCursor, counters)            # after acks only
        cursor = nextCursor
    while cursor != "0"
    checkpoint.complete(shard)
```

SCAN is incremental and avoids the blocking behavior of `KEYS *`. It guarantees that every key present for the whole iteration is returned at least once. It may return duplicates, and keys added or removed mid-scan may or may not appear. The writer rules make both outcomes harmless: duplicates are `NX` no-ops, keys created mid-scan reach Redis 6.2 through the live dual write, and keys deleted mid-scan are covered by tombstones.

## 8.4 Data-type handling

| Redis type | Source read | Destination write | Overwrite? |
| --- | --- | --- | --- |
| String | `GET key` + `PTTL key` | `SET key value NX PXAT expireAt` (or `SET key value NX` if persistent) | Never |
| Hash | `HGETALL key` + `PTTL key` | `WATCH key` → `EXISTS key` → (if 0) `MULTI` / `HSET key f v ...` / `PEXPIREAT key expireAt` / `EXEC`; if 1 → `UNWATCH`, skip | Never |
| Other | — | Skipped and counted (`skipped_type`) | — |

The JSON schema and key naming stayed the same, so no data-model rewrite was needed. **[Confirmed]**

**Hash transaction note [Established]:** `WATCH` requires a dedicated connection to the primary that owns the slot. The utility keeps a small pool of standalone Lettuce connections per Redis 6.2 primary, resolves the owner with `SlotHash.getSlot(key)` → `partitions.getPartitionBySlot(slot)`, and on `MOVED` refreshes the topology and retries. Hashes (one metadata key per device) are a minority of keys, so the extra round trip is affordable.

**Alternative considered:** `DUMP` on legacy + `RESTORE key 0 payload ABSTTL` on Redis 6.2 **without** `REPLACE` gives an atomic "create if absent" for any type (it fails with `BUSYKEY` if the key exists) and is pipelinable. Redis 5.0 and 6.2 share RDB format version 9, so payloads are compatible. It was not chosen because it is an opaque binary copy: it bypasses the value inspection, allowlist logic and per-type metrics the team wanted. It is a good answer to "how else could you have done hashes?".

## 8.5 Pipelining and bounded concurrency

The utility pipelined hundreds of destination writes **[Confirmed]** with explicit bounds **[Established, Illustrative values]**:

| Control | Value | Purpose |
| --- | --- | --- |
| Shard pipelines | 6 (one per legacy primary) | Independent progress and throttling |
| SCAN COUNT | 1000 | Work per SCAN call |
| Write batch size | ~500 commands per pipeline flush | Fewer round trips without huge bursts |
| In-flight write batches per shard | 2 | Bounded memory and destination load |
| Hash CAS concurrency per shard | 16 | Bounded dedicated connections |
| Destination write timeout | 1 s | Fail fast, then retry the batch |

```
SCAN batch on legacy primary
          |
          v
Pipeline TYPE / GET|HGETALL / PTTL  (source)
          |
          v
Filter (allowlist, missing, TTL < 60s)
          |
          v
Pipeline SET NX PXAT  |  WATCH-guarded HSET   (destination)
          |
          v
Await all replies  ->  persist cursor  ->  next SCAN
```

Pipelining cuts round trips but does not make a batch atomic. If a batch partly fails, the whole batch is retried. That is safe because every destination write is "create if absent".

## 8.6 Progress tracking

A separate PostgreSQL tracking table persisted per-shard progress. **[Confirmed]** The full schema **[Established, Illustrative column names]**:

```sql
CREATE TABLE redis_backfill_progress (
    run_id             TEXT        NOT NULL,
    shard_id           TEXT        NOT NULL,     -- legacy node id
    node_addr          TEXT        NOT NULL,
    slot_ranges        TEXT        NOT NULL,     -- e.g. "0-2730"
    scan_cursor        TEXT        NOT NULL DEFAULT '0',
    status             TEXT        NOT NULL,     -- PENDING|RUNNING|PAUSED|COMPLETED|RESTARTED|FAILED
    keys_scanned       BIGINT      NOT NULL DEFAULT 0,
    keys_written       BIGINT      NOT NULL DEFAULT 0,
    keys_exist_skipped BIGINT      NOT NULL DEFAULT 0,   -- NX lost to newer live data
    keys_ttl_skipped   BIGINT      NOT NULL DEFAULT 0,
    keys_missing       BIGINT      NOT NULL DEFAULT 0,
    keys_excluded      BIGINT      NOT NULL DEFAULT 0,
    batch_errors       BIGINT      NOT NULL DEFAULT 0,
    lease_owner        TEXT,
    lease_expires_at   TIMESTAMPTZ,
    started_at         TIMESTAMPTZ,
    updated_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at       TIMESTAMPTZ,
    PRIMARY KEY (run_id, shard_id)
);
```

Checkpoint update, performed only after every write reply in the batch has been received:

```sql
UPDATE redis_backfill_progress
   SET scan_cursor = :next_cursor,
       keys_scanned = keys_scanned + :scanned,
       keys_written = keys_written + :written,
       keys_exist_skipped = keys_exist_skipped + :exist_skipped,
       keys_ttl_skipped = keys_ttl_skipped + :ttl_skipped,
       updated_at = now(),
       lease_expires_at = now() + interval '2 minutes'
 WHERE run_id = :run_id AND shard_id = :shard_id AND lease_owner = :me;
```

**Checkpoint rules [Established]:**

* **Write, acknowledge, then checkpoint.** A crash replays at most one batch, and the replay is a no-op because of `NX`.
* **Lease** (`lease_owner`, `lease_expires_at`). Only one utility instance can drive a shard at a time, and a dead instance's lease expires so another can take over.
* **Failover or topology change on a legacy shard:** a SCAN cursor is only meaningful on the instance that issued it. If the node ID owning the slot range changes, the shard is marked `RESTARTED` and rescanned from cursor `0` on the new primary. This is idempotent; it only costs time.
* **Change freeze:** IT agreed not to reshard or migrate slots on legacy during the backfill. A slot migration mid-scan can make keys move between nodes unseen. The reconciliation pass (Section 9.5) is the safety net.

## 8.7 TTL preservation

For each key the utility read `PTTL` in the same pipeline as the value and recorded `readTimeMs`. **[Confirmed]** It then wrote an **absolute** deadline: `expireAt = readTimeMs + pttl`, applied with `SET ... PXAT expireAt` or `PEXPIREAT key expireAt`. **[Established]**

* Positive PTTL → absolute expiry preserved, with no drift from pipeline delay or retries.
* `-1` → written persistent.
* `-2` / nil value → skipped, never recreated.
* Under 60 s → skipped **[Confirmed]**. The entry would expire before validation, and copying it only produces mismatch noise.

Shadow comparison allows a TTL tolerance of ±2 s to absorb clock skew between nodes (Section 10.2).

## 8.8 Adaptive backpressure (70% CPU)

The scan ran mainly off-peak and yielded whenever legacy CPU crossed 70%. **[Confirmed]** The controller design **[Established]**:

```
Every 10 s, per legacy primary (dedicated single-thread scheduler):
    info = INFO CPU on that primary
    cpu% = Δ(used_cpu_sys + used_cpu_user) / Δwallclock × 100
    also read: instantaneous_ops_per_sec, client-observed P99 from Datadog

    state machine per shard:
      RUNNING --(cpu% > 70  OR  legacy P99 > baseline+20%)--> PAUSED
      PAUSED  --(cpu% < 55 for 3 consecutive samples)-------> RUNNING
      any     --(outside off-peak window and flag says off-peak-only)--> PAUSED

    RUNNING rate: token bucket, starts at N SCAN calls/s, +10% per stable minute
                  (additive increase), halves on any latency breach
                  (multiplicative decrease)
```

* The gate sits **in front of each SCAN request** in the Reactor pipeline (`Mono.defer(...).delaySubscription(throttle.permit(shard))`). A paused shard simply stops requesting work. No thread sleeps, and other shards keep going.
* The 55% resume threshold provides **hysteresis**, so the shard does not flap around 70%.
* Redis executes commands on one main thread, so `INFO CPU` deltas measure the busiest resource directly. Datadog's per-node CPU metric is shown alongside on the dashboard.
* A LaunchDarkly kill switch `redis-backfill-enabled` pauses every shard within one control interval.

---

# 9. The hardest correctness issue: SCAN and live Kafka writes overlap

This is the core distributed-systems problem in the story, and Version 4 closes it fully.

## 9.1 Writer rules — the single table that guarantees convergence **[Established]**

| Writer | Cluster(s) | Command(s) | May overwrite an existing value? |
| --- | --- | --- | --- |
| Live consumer: upsert String | Both | `WATCH`/`GET`/compare/`MULTI`/`SET`/`EXEC`; fast path `SET NX` | **Only if its timestamp is newer** |
| Live consumer: upsert Hash | Both | `WATCH`/`HGET updatedAt`/compare/`MULTI`/`HSET`/`EXEC` | **Only if newer** |
| Live consumer: delete | Legacy: `DEL`; Redis 6.2: tombstone during the backfill window | `SET key <tombstone> PX 24h` | Yes (deletes always win when they are the newest event) |
| Backfill: String | Redis 6.2 | `SET key val NX [PXAT t]` | **Never** |
| Backfill: Hash | Redis 6.2 | `WATCH`/`EXISTS`/`MULTI`/`HSET`/`PEXPIREAT`/`EXEC` | **Never** |
| Read-through on miss | Serving cluster | `SET key val NX PX ttl` | **Never** |
| Repair replayer | Secondary | Guarded upsert using the primary's current value | **Only if newer** |
| Reconciler orphan delete | Redis 6.2 | `WATCH`/`GET`/verify/`MULTI`/`DEL`/`EXEC` | Only if unchanged since verification |

**Invariant:** the only writers allowed to replace an existing value are the ones carrying a **newer timestamp** (live events and repair). Everyone else can only fill a gap. A newer value therefore never regresses to an older one.

## 9.2 Stale backfill overwrite — closed

Legacy contains:

```
device:101:state -> OFFLINE, timestamp=100
```

1. SCAN reads the old value (ts 100).
2. A new event (`ONLINE`, ts 110) arrives; the consumer writes ts 110 to both clusters.
3. The delayed backfill issues `SET device:101:state <ts100> NX PXAT ...` to Redis 6.2.
4. **`NX` fails because the key exists.** Redis 6.2 keeps ts 110.

```
SCAN backfill reads ts 100
              |
              | delayed write: SET ... NX
              v
         Redis 6.2  <-------------- Kafka consumer writes ts 110 (CAS)
              |
              v
    NX rejected -> newer value preserved (keys_exist_skipped++)
```

The reverse ordering is also safe. If the backfill writes ts 100 **first**, the consumer's CAS sees ts 100 < 110 and replaces it.

**Every interleaving of one consumer write C(ts_c) and one backfill write B(ts_b), with ts_b ≤ ts_c as is always the case for a legacy snapshot:**

| Order | Result in Redis 6.2 | Correct? |
| --- | --- | --- |
| C then B | B's `NX` fails → ts_c | Yes |
| B then C | C's CAS sees ts_b < ts_c → ts_c | Yes |
| C's `GET` (nil) … B … C's `SET NX` | C's `NX` fails → C retries the loop, sees ts_b < ts_c, CAS → ts_c | Yes |
| C's `WATCH`+`GET` (ts_b) … another writer … C's `EXEC` | `EXEC` aborts (key changed) → retry | Yes |

**Why ts_b ≤ ts_c except during replays:** the backfill copies from legacy, which receives the same events from the same consumer. A replay after a crash can make the consumer process an event older than what legacy already holds. In that case the CAS sees a newer value and skips, as it should.

## 9.3 Delete-versus-backfill race — closed with tombstones

The dangerous sequence without protection:

1. SCAN fetches `device:101:state`.
2. A device-deletion event reaches Kafka.
3. The consumer deletes the key from both clusters.
4. The delayed SCAN batch writes the old value into Redis 6.2 and **resurrects** the device.

**The fix [Established]:**

```
While redis-v6-tombstones = true (backfill running):

  Delete event ts=120
     |
     +--> Legacy:    DEL device:101:state
     |
     +--> Redis 6.2: SET device:101:state {"__tombstone":true,"timestamp":120} PX 86400000

  Delayed backfill: SET device:101:state <old ts=100> NX
     -> NX fails (tombstone exists) -> no resurrection

  Device re-onboarded later, event ts=200:
     -> consumer CAS sees tombstone ts=120 < 200 -> replaces tombstone with live value

  Stale state event for the deleted device, ts=110 (cross-topic interleave):
     -> consumer CAS sees tombstone ts=120 >= 110 -> SKIPPED_DELETED
```

* **Tombstone lifetime:** 24 h. That is far longer than any in-flight backfill batch (seconds) and covers a replayed Kafka backlog.
* **Window:** enabled before the backfill starts. It is disabled only after every shard is `COMPLETED` **and** the reconciliation pass has finished. After that, deletes go back to plain `DEL`.
* **Readers:** the shared `ValueCodec` treats a tombstone as a cache miss. `WRONGTYPE` on a Hash read of a tombstoned key is also decoded as a miss. The shadow comparator treats a tombstone as "absent".
* **Cutover gate:** read cutover starts only after the window closes plus 24 h, so no tombstone is still live when Redis 6.2 begins serving reads. The codec handling is defense in depth.
* **Bonus:** tombstones also fix the pre-existing cross-topic race between a lifecycle delete and a late state event for the same device.

## 9.4 TTL-related races — closed

| Race | Protection |
| --- | --- |
| Key expires between SCAN and GET | GET returns nil / PTTL −2 → skipped |
| Key nearly expired | < 60 s → skipped |
| Pipeline delay stretches TTL | Absolute `PXAT` / `PEXPIREAT` from `readTimeMs` |
| Backfill writes an expired absolute time | Redis deletes immediately on write with a past `PXAT`. Harmless, but counted |
| Live write refreshes TTL after backfill | Live write is the newer truth; its TTL follows business rules |

## 9.5 Why one SCAN pass is sufficient — with a verification pass

One full SCAN pass ran while dual writes were active. **[Confirmed]** It is enough because:

* The scan covered all relevant legacy primaries (per-shard completion markers).
* All live updates reached Redis 6.2, because dual writes were enabled on every Redis-writing group **before** the scan started.
* Backfill writes could not overwrite newer events (`NX`).
* Deletes could not be resurrected (tombstones).
* Checkpoints were written only after acknowledgment.

**Verification and reconciliation pass [Established]**, run off-peak with the same throttle:

1. **Forward existence check:** a lightweight re-SCAN of legacy pipelines `EXISTS` against Redis 6.2 for allowlisted keys. Missing keys are copied with the same `NX` rules (expected: near zero; the count is recorded).
2. **Reverse orphan check:** SCAN each Redis 6.2 primary and pipeline `EXISTS` against legacy. A key present in Redis 6.2 but absent from legacy (and not a tombstone) is re-checked after 5 s. If it is still absent and not in the repair topic, it is removed with a `WATCH`-guarded `DEL`, which aborts if the key changed in the meantime.
3. **Sampled deep comparison:** 1 million random allowlisted keys, comparing normalized JSON / hash fields and TTL within ±2 s.

"One SCAN pass" is not the consistency guarantee. The writer rules are, and the verification pass proves that the guarantee held.

---

# 10. Shadow reads, validation and cutover

## 10.1 Shadow read model

The application kept returning the legacy result while a sampled share of reads was compared asynchronously against Redis 6.2. **[Confirmed]**

```
                   Incoming application read
                              |
                              v
                      ReadRouter (LaunchDarkly)
                              |
              +---------------+----------------+
              |                                |
              v                                v
        Legacy Redis 5.0                 (sampled, async, bounded)
        authoritative result             ShadowReader -> Redis 6.2
              |                                |
              v                                v
        Return to caller                 Compare (normalized)
                                               |
                                     mismatch? re-check after 1 s
                                               |
                                               v
                                 Record MATCH / TRANSIENT / TRUE_MISMATCH
                                 + latency both sides (Datadog)
```

**Shadow implementation rules [Established]:**

* **Never on the response path.** The legacy result is returned immediately. The shadow is fire-and-forget on a separate component, and its failures are swallowed and counted.
* **Bounded in-flight concurrency** (semaphore, e.g. 200 per instance). If the bound is reached the shadow read is **dropped** and counted (`shadow.shed`). This was part of the connection-exhaustion fix.
* **Sample rate** from the LaunchDarkly number flag `redis-shadow-read-pct`: 1% to start, raised to 10% after the client tuning, and lowered automatically if the shed rate exceeds 1%.
* **Scope:** only the migrated keyspaces. API cache and telemetry are excluded from comparison.

## 10.2 Mismatch classification **[Established]**

| Class | Definition | Counts against the gate? |
| --- | --- | --- |
| `MATCH` | Normalized JSON equal (key order ignored); hash fields equal; TTL within ±2 s | — |
| `TRANSIENT_LAG` | Differed initially, equal on re-read of **both** clusters after 1 s (event in flight) | No, but tracked; a sustained rise means consumer lag |
| `MISSING_IN_V6` | Present in legacy, absent in Redis 6.2 after re-check | **Yes** |
| `EXTRA_IN_V6` | Absent in legacy, present in Redis 6.2 after re-check (not a tombstone) | **Yes** |
| `VALUE_DIFF` | Different content after re-check | **Yes** |
| `TTL_DIFF` | TTL differs by more than 2 s, or persistent vs expiring | **Yes** |
| `TYPE_DIFF` | String vs Hash | **Yes** |

**"Zero mismatches over 48 hours" [Confirmed]** means zero gate-counting mismatches over a continuous 48-hour window that includes two daily peaks, with a minimum comparison volume. **[Established]** Any true mismatch resets the 48-hour clock after root-cause analysis and a fix.

## 10.3 Validation signals

**Readiness criteria [Confirmed + Established detail]:**

1. Zero true shadow mismatches over 48 hours.
2. Stable P99 read latency on Redis 6.2: at or below legacy P99, with no upward trend.
3. **Key counts, done correctly for a cluster:**
   * `DBSIZE` on **every primary**, summed per cluster. Coarse check: Redis 6.2 total ≈ legacy total − excluded keyspaces (telemetry, API cache) ± churn.
   * **Per-prefix counts** from a counting SCAN (allowlisted prefixes) on both clusters. Tolerance: difference ≤ 0.1%, explained by expiries and in-flight churn.
4. Per-shard key counts and `used_memory` on the 8 primaries: distribution within ±10% of the mean, with no hot shard.
5. Repair topic empty (or fully replayed), DLQ volume at baseline, consumer lag at baseline.
6. Reconciliation pass complete, with the forward-missing and orphan counts recorded.

**How to run the per-primary counts [Illustrative]:**

```bash
# Per-node key counts for the whole cluster (prints keys per primary)
redis-cli --tls --user ocf-validator --askpass -h redis6-node-a -p 6379 --cluster info redis6-node-a:6379

# Or explicitly per primary
for node in $(redis-cli ... CLUSTER NODES | awk '/master/ {print $2}' | cut -d@ -f1); do
  redis-cli ... -h ${node%:*} -p ${node#*:} DBSIZE
done | paste -sd+ | bc
```

## 10.4 Gradual read cutover with LaunchDarkly

Reads moved through a dynamic LaunchDarkly flag with no deployment. **[Confirmed]** The full stage plan **[Confirmed stages + Established holds and gates]**:

| Stage | Redis 6.2 read share | Minimum hold | Advance gate | Abort trigger (any one) |
| --- | --- | --- | --- | --- |
| Shadow validation | Sampled async only | 48 h | Section 10.3 criteria | Any true mismatch (resets clock) |
| Canary 1 | 1% | 24 h incl. a daily peak | Error rate and P99 at or below legacy; shadow stays clean | P99 > legacy +20% for 15 min; error rate > baseline +0.1 pp; any true mismatch |
| Canary 2 | 10% | 24 h incl. peak | Same; DB read QPS from cache misses within budget | Same; DB miss load > 2× baseline |
| Canary 3 | 50% | 48 h incl. two peaks | Same; Redis 6.2 per-shard CPU < 60% | Same; any shard CPU > 75% sustained |
| Final | 100% + **write primary swapped to Redis 6.2** | Start of 14-day soak | — | Same; rollback = flag back to legacy |

**Rollback drill [Established]:** during Canary 1, the team deliberately flipped the flag from 1% to 0% and back and measured time-to-effect (SDK streaming update within seconds). This proved the rollback path before it was needed.

## 10.5 The LaunchDarkly flag design **[Established]**

| Flag | Type | Context key | Purpose |
| --- | --- | --- | --- |
| `redis-read-source` | Multivariate (`LEGACY`, `V6`), percentage rollout | `deviceId` | Read routing; sticky per device |
| `redis-shadow-read-pct` | Number (0–100) | service | Shadow sampling |
| `redis-dual-write-enabled` | Boolean | consumer group | Per-group dual-write enablement |
| `redis-write-primary` | Multivariate (`LEGACY`, `V6`) | global | Which cluster's failures block commits |
| `redis-v6-tombstones` | Boolean | global | Tombstone window during backfill |
| `redis-backfill-enabled` | Boolean | global | Backfill kill switch |

**Sticky bucketing by `deviceId`:** LaunchDarkly percentage rollouts hash the context key, so a device stays in the same bucket at 1% and remains in it at 10%, 50% and 100%. One device therefore never alternates between clusters on consecutive requests, which would expose tiny propagation differences as state flicker.

**SDK fallback value:** if LaunchDarkly is unreachable, the code default is `LEGACY` until the soak completes. Only the post-soak cleanup release changes the default (and then removes the flag).

```java
// [Illustrative] read routing inside the shared repository
Future<DeviceState> getDeviceState(String deviceId) {
    LDContext ctx = LDContext.builder(deviceId).kind("device").build();
    String source = ld.stringVariation("redis-read-source", ctx, "LEGACY");
    Future<DeviceState> primary = "V6".equals(source)
        ? v6Repo.getDeviceState(deviceId)
        : legacyRepo.getDeviceState(deviceId);
    if ("LEGACY".equals(source)) {
        shadowReader.maybeCompare(deviceId, primary);   // sampled, bounded, async
    }
    return primary.compose(s -> s != null ? Future.succeededFuture(s)
                                          : readThrough(deviceId, source));
}
```

## 10.6 Cache-miss handling during and after cutover **[Established]**

* A miss on the serving cluster loads the baseline from PostgreSQL/ScyllaDB and populates **only the serving cluster** with `SET key val NX PX ttl`.
* `NX` matters: if a Kafka event for that key lands while the DB read is in flight, the newer event value must win over the DB snapshot.
* The other cluster stays current through Kafka dual writes. A read-through-only entry (API cache) missing on the rollback target simply repopulates on demand after a rollback.
* Miss rate on Redis 6.2 was watched per canary stage. It is expected to be slightly above legacy at first, because API cache is not backfilled, and it converges as the cache warms.

## 10.7 Fourteen-day rollback window

After 100% read cutover: **[Confirmed]**

* Kafka consumers kept dual-writing to both clusters for 14 days, with Redis 6.2 now primary and legacy secondary plus repair.
* Legacy Redis stayed available **and current**.
* Rollback = set `redis-read-source` back to `LEGACY` and `redis-write-primary` back to `LEGACY`. No data movement is needed.
* DevOps/IT tore down the legacy infrastructure after the retention window and coordination.

The old cluster was not just powered on: it kept receiving live changes. That is what makes this a strong rollback story.

---

# 11. Observability with Datadog

You built a custom dashboard to compare the two environments and track the migration. **[Confirmed]**

## 11.1 Dashboard panels

| Panel | Metric (sanitized names) [Illustrative] | Why it mattered |
| --- | --- | --- |
| Legacy vs Redis 6.2 read latency P50/P95/P99 | `ocf.redis.read.latency{cluster}` (client-side timer) | Baseline vs destination; cutover gate |
| Dual-write outcomes | `ocf.redis.write{cluster,outcome=applied\|skipped_stale\|skipped_deleted\|cas_retry\|error}` | Consistency and CAS health |
| Repair / DLQ volume | `ocf.redis.repair.produced{target}`, `ocf.kafka.dlq.produced{topic}` | Secondary health; poison pills |
| Kafka consumer lag | `kafka.consumer_lag{group}` for each `*-cache-writers` | Propagation keeping up |
| SCAN progress | `ocf.backfill.keys{shard,result=written\|exist_skipped\|ttl_skipped\|missing\|excluded}`, `% complete` | Backfill visibility |
| Throttle state | `ocf.backfill.shard_state{shard}`, legacy `redis.cpu.percent{node}` | 70% CPU control in action |
| Memory and keys by shard | `redis.mem.used{node}`, `redis.keys{node}`, `redis.keys.evicted{node}` | Capacity, distribution, no evictions |
| Shadow results | `ocf.shadow.compare{result}`, `ocf.shadow.shed` | 48-hour gate |
| Read share | `ocf.redis.read.source{cluster}` | Confirms flag rollout took effect |
| Cache miss → DB load | `ocf.cache.miss{cluster}`, DB read QPS | Thundering-herd guard |
| Application error rate | Service 5xx / OCF error responses | Device-facing impact |

## 11.2 Monitors and alerts **[Established, Illustrative thresholds]**

| Monitor | Condition | Action |
| --- | --- | --- |
| Shadow true mismatch | `ocf.shadow.compare{result:true_*} > 0` over 5 min | Freeze rollout; investigate; reset 48 h clock |
| Redis 6.2 P99 regression | P99 > legacy P99 × 1.2 for 15 min | Pause or roll back the canary stage |
| Dual-write error rate | Redis 6.2 errors > 0.1% of writes for 10 min | Investigate; repair topic absorbs |
| Consumer lag | Lag > 2× normal peak for 10 min | Check retries, breaker, Redis health |
| DLQ spike | > 10× baseline in 15 min | Possible systemic issue mislabeled as poison |
| Repair backlog | Repair topic lag > 0 for 30 min | Replayer health |
| Evictions | `evicted_keys` increases on either cluster | Stop and review capacity |
| Shard memory | Any primary > 70% `maxmemory` | Capacity review with IT |
| Legacy CPU during backfill | > 80% for 5 min despite throttle | Kill switch on backfill |

## 11.3 Signals to watch together

```
Kafka consumer lag rising
          -> Redis 6.2 may be behind live source events
          -> expect TRANSIENT_LAG in shadow to rise too

Redis 6.2 write errors rising
          -> repair topic volume rises; secondary consistency at risk

SCAN throughput falling + legacy CPU > 70%
          -> throttle engaged correctly; source cluster is hot

Shadow true mismatches > 0
          -> do not increase read traffic to Redis 6.2

Redis 6.2 P99 rising after a canary step
          -> pause rollout / investigate / flag back
```

## 11.4 Reported result and how it was measured

The new cluster delivered about **15% lower P99 read latency**. **[Confirmed]**

**Measurement method [Established]:**

* Metric: client-side Redis read latency, measured by the shared repository's Datadog timer, from the OCF services' point of view.
* Windows: 7 days on legacy before Canary 1 vs 7 days on Redis 6.2 after 100%, weekday-aligned to remove weekly seasonality.
* Expressed as a relative reduction, e.g. **[Illustrative]** 4.0 ms → 3.4 ms. Do not invent your baseline.
* Plausible contributors: 8 vs 6 primaries (lower per-shard load and queueing); a fresh dataset with lower fragmentation and no stale telemetry; newer infrastructure. Only credit `io-threads` if IT confirmed they were enabled.

---

# 12. Scale and performance reasoning

## 12.1 Reported traffic and data definitions

* OCF microservice ingress: about 10,000 requests/second. **[Confirmed]**
* Redis operations: about 25,000–30,000 operations/second. **[Confirmed]**
* A typical request used 2–3 Redis commands. **[Confirmed]**
* Historical dataset: about 30 million keys and 50 GB. **[Confirmed]**

**Definitions [Established]:**

* **30M keys** = keys in the migrated keyspaces (`state`, `session`, `metadata`), summed across all legacy primaries. That is a key count, not a device count; one device can have several keys.
* **50 GB** = approximate in-memory size of those keyspaces from Redis memory metrics (uncompressed, logical dataset), not an RDB file size.
* **Sanity check:** 50 GB ÷ 30M ≈ 1.7 KB/key, consistent with JSON device state plus key and Redis overhead.

## 12.2 Why Redis operations exceed request QPS

```
One OCF request
      |
      +----> validate session        (Redis command 1)
      +----> read device state       (Redis command 2)
      +----> optional metadata read  (Redis command 3)
```

10K requests/s × 2–3 commands ≈ 20K–30K commands/s, which matches the 25K–30K estimate.

## 12.3 Backfill versus live traffic

The old cluster served live traffic while also being the backfill source, so the SCAN utility:

* Ran mainly off-peak.
* Paused per shard above 70% legacy CPU, resuming below 55%.
* Used bounded pipelines rather than unbounded concurrency.
* Was monitored through SCAN throughput and per-shard CPU/memory.

**Planning arithmetic [Illustrative, not a recollection]:**

```
30M keys across 6 legacy primaries      -> ~5M keys per shard
If each shard sustains ~1,000 keys/s     -> ~5,000 s ≈ 1.4 h per shard (in parallel)
With off-peak-only (~6 h/night) and
throttling pauses (assume 50% duty)      -> completes within one to a few nights
```

Use this to explain how you would size a backfill, not as the actual duration.

> We did not let the backfill consume the source cluster. Each primary had its own pipeline with bounded batches, and a controller paused that shard's SCAN whenever its CPU crossed 70%, because legacy was still serving production reads and live writes.

## 12.4 Connection exhaustion during shadow reads — resolved

**Symptom [Confirmed recollection]:** when shadow reads were first enabled, the Lettuce-based validation path exhausted its connections/resources. Datadog showed Redis command latency on the shadow path climbing to seconds, pending-command queues growing, and timeouts, while the device-facing legacy path stayed healthy because it was isolated.

**Root cause [Established]:** shadow reads were triggered for every sampled request with **no bound on in-flight work**. At peak, sampled traffic arrived faster than the shadow worker drained it. Lettuce's per-connection command queue grew without limit, transactional/pool connections were all borrowed, and the small default computation pool fell behind on response decoding and comparison.

**Fix: a combination, not one knob [Established]:**

| Change | Setting | Effect |
| --- | --- | --- |
| Bound in-flight shadow work | Semaphore / Reactor `flatMap(..., 200)` per instance | Caps concurrency regardless of traffic |
| Shed instead of queue | Drop the shadow read if no permit; count `shadow.shed` | Validation degrades gracefully; never backs up |
| Reactive thread sizing | `ClientResources.ioThreadPoolSize` and `computationThreadPoolSize` sized to cores; comparison moved to a bounded scheduler | Decoding/compare keeps up; event loops not starved |
| Bounded client queue | `requestQueueSize=10_000`, `DisconnectedBehavior.REJECT_COMMANDS`, 500 ms–1 s command timeout | Fail fast instead of unbounded buffering |
| Separate pools | Shared multiplexed connection for plain reads; a small separate pool only for `WATCH`/`MULTI` work | Transactions cannot starve reads |
| Adaptive sample rate | Lower `redis-shadow-read-pct` automatically if shed > 1% | Self-protecting |

> Increasing a worker pool by itself does not create more Redis connections; Lettuce multiplexes many commands over one connection per node. The real fix was bounding concurrency and shedding the best-effort shadow work, plus sizing the client's thread resources so responses were processed promptly.

---

# 13. Security and compatibility

## 13.1 Redis 6.2 security changes

* TLS in transit, with the CA truststore distributed through the services' secret management. **[Confirmed]**
* Separate ACL users per responsibility (app, migrator, validator) instead of one shared password. **[Confirmed + Established split]**
* Application config gained new endpoints and credentials, managed as secrets and rotated after the migration. **[Confirmed + Established]**
* VPC peering/network access was coordinated with IT/DevOps. **[Confirmed]**

## 13.2 Redis 5.0 → 6.2 compatibility checklist **[Established]**

| Check | Result / action |
| --- | --- |
| Client versions | `vertx-redis-client` 4.x and Lettuce 6.x support Redis 6 `AUTH username password`, TLS and RESP3. Versions verified before Phase 2 |
| Protocol | **RESP2 kept** for both clusters during the migration, to change one thing at a time. RESP3/client-side caching were deferred to a later, separate change |
| Commands used | `GET`, `SET` (with `NX`, `PX`, and 6.2's `PXAT`), `HGETALL`, `HSET`, `HGET`, `PEXPIREAT`, `DEL`, `EXISTS`, `PTTL`, `TYPE`, `WATCH`, `MULTI`, `EXEC`, `SCAN`, `DBSIZE`, `INFO` all exist in both versions, except `PXAT`, which is used on Redis 6.2 only |
| Multi-key ops | None across slots; all transactions are single-key |
| `SELECT` | DB 0 only on both |
| Eviction policy | Same `maxmemory-policy` as legacy, configured by IT |
| Key/JSON schema | Unchanged **[Confirmed]** |
| TLS overhead | Measured in the Phase 1 load test; connection reuse (multiplexing) keeps handshake cost negligible |

## 13.3 Redis data structures

The migration copied String and Hash keys. **[Confirmed]** No Lua scripts. **[Confirmed]** No RDB/AOF files copied. **[Confirmed]** DB 0 only. **[Confirmed]**

---

# 14. Failure modes and how to defend the design

| Failure | Detection | Design response | Interview point |
| --- | --- | --- | --- |
| Consumer crashes before Redis writes | Lag, pod restart | Uncommitted → reprocessed | At-least-once |
| Consumer crashes after writes, before commit | — | Replay; timestamp equal/older → skip | Idempotency |
| Legacy write ok, Redis 6.2 fails (pre-cutover) | Write-error panel | Retries → repair topic → commit | Legacy never blocked by the new cluster |
| Redis 6.2 fully unavailable (pre-cutover) | Breaker, error spike | Secondary failures go to repair; replay when back | Blast radius isolated |
| Primary cluster fails | Breaker | Retry, never skip; pause consumption; page | Serving-cluster correctness first |
| Poison pill | DLQ panel | DLQ (acks=all) then commit | Partition never blocked |
| DLQ produce fails | Alert | Pause partition; no commit | No silent loss |
| Systemic auth/TLS error | Breaker opens | Pause; fix credentials/ACL/CA; resume | Don't drain systemic errors to the DLQ |
| SCAN utility crashes | Lease expiry | Resume from per-shard PostgreSQL cursor | Durable progress |
| Legacy shard failover mid-scan | Topology refresh | Shard restarted from cursor 0 (idempotent) | Cursor is per instance |
| Legacy CPU high | Throttle panel | Pause shard (>70%), resume (<55%) | Protect live traffic |
| Key expires during scan | Counters | PTTL −2 / nil → skip; < 60 s → skip | TTL race mitigation |
| Event update races with SCAN | `exist_skipped` counter | Backfill `NX`; consumer CAS | Newer always wins |
| Delete races with SCAN | Tombstone counter | Tombstone blocks `NX` resurrection; orphan pass | No resurrection |
| Cross-topic delete vs late state event | `skipped_deleted` counter | Tombstone timestamp beats older state | Fixed a latent race too |
| Shadow mismatch | Monitor | Freeze rollout; RCA; reset 48 h clock | Zero-mismatch gate |
| Shadow overload | `shadow.shed` | Bounded, shed, auto-lower sample rate | Best-effort validation |
| Redis 6.2 P99 regresses at canary | Monitor | Hold or flag back | Feature-flag rollback |
| Miss storm on cutover | Miss/DB QPS panels | Gradual ramp warms cache; `SET NX` populate | No thundering herd |
| Rollback after cutover | — | Legacy still current via dual writes for 14 days | Warm rollback target |
| LaunchDarkly outage | SDK logs | Fallback `LEGACY` until soak ends | Safe default |
| New cluster memory uneven | Shard panels | Per-primary key/memory checks; IT rebalances if needed | 8-shard distribution |
| Evictions | Monitor | Stop; capacity review | Evictions invalidate validation |

---

# 15. Complete production runbook — phase by phase **[Established]**

This is the executable plan. Every phase has an owner, entry criteria, numbered steps, an exit gate and a rollback. Durations are minimum holds, not recollections.

## 15.1 Roles and responsibilities (RACI)

| Activity | You (migration lead) | Backend engineers (2) | Samsung IT / Infra | DevOps | On-call / SRE |
| --- | --- | --- | --- | --- | --- |
| Keyspace inventory and design | **A/R** | R | C | I | I |
| Cluster provisioning, TLS, ACL, network | C | I | **A/R** | R | I |
| Shared repository + DualWriter/GuardedWriter | **A/R** | R | I | I | I |
| Backfill utility + checkpoint table | **A/R** | R | C | I | I |
| Shadow reader, validation, reconciliation | **A** | **R** | I | I | C |
| Datadog dashboard and monitors | **A/R** | C | C | C | C |
| LaunchDarkly flags and rollout | **A/R** | C | I | I | C |
| Go/No-Go decisions | **A/R** | C | C | C | C |
| Legacy decommission | C (coordinates) | I | C | **A/R** | I |

A = accountable, R = responsible, C = consulted, I = informed.

## 15.2 Phase map

```
P0 Discovery & design ──► P1 Provision & verify ──► P2 Dual-client deploy (dark)
        │                                                     │
        ▼                                                     ▼
P3 Dual-write enable (per group) ──► P4 Backfill + reconciliation ──► P5 Shadow (48h)
                                                                          │
                                                                          ▼
                       P8 Decommission ◄── P7 14-day soak ◄── P6 Canary 1→10→50→100%
                              │
                              ▼
                       P9 Cleanup & review
```

---

## Phase 0 — Discovery, inventory and design

**Owner:** You · **Entry:** Migration approved; IT agrees to provision Redis 6.2.

**Steps**

1. **Inventory the keyspaces** on legacy, off-peak, from a replica if IT allows:
   * Sample with `SCAN` to list key prefixes and their share. Use `redis-cli --bigkeys` and `MEMORY USAGE` on samples for size per prefix.
   * Record type (`TYPE`), TTL distribution (`PTTL` histogram), and average value size per prefix.
2. **Classify every prefix** as migrate / exclude / repopulate (Section 3.5). Write the allowlist.
3. **Map writers:** for each prefix, which topic and consumer group writes it, which read paths read it, and which durable store is its source of truth (Section 6.1).
4. **Capture baselines** for 7 days: legacy P50/P95/P99 read latency (client-side), ops/s, CPU and memory per primary, consumer lag per group, cache miss rate, DB read QPS.
5. **Design review** of the writer rules (Section 9.1), the tombstone window, phase-aware write primacy, the flag plan (Section 10.5) and the gates (Section 10.4).
6. **Capacity request** to IT: dataset size, per-primary memory requirement with headroom (Section 4.5), throughput target, TLS/ACL users (Section 4.7), network paths from consumers, services and the backfill host.
7. **Risk register and success criteria** agreed: no device-facing downtime; zero true mismatches for 48 h before reads move; P99 at or below baseline; rollback possible for 14 days.

**Exit gate:** allowlist signed off; writer-rules design reviewed; capacity request accepted by IT; baselines captured.

**Rollback:** not applicable (no production change).

---

## Phase 1 — Provision and verify the destination

**Owner:** IT (R), you (verification) · **Entry:** Phase 0 gate.

**Steps**

1. IT provisions Redis 6.2: 8 primaries + 8 replicas, `maxmemory` per Section 4.5, same `maxmemory-policy` as legacy, TLS enabled, ACL users `ocf-app-rw`, `ocf-migrator`, `ocf-validator`.
2. Network: VPC peering / security groups from the consumer, service and backfill hosts to Redis 6.2 port(s). Legacy access from the backfill host.
3. **Smoke tests** (from an application host):

   ```bash
   redis-cli --tls --cacert ca.pem --user ocf-app-rw --askpass -c -h redis6-node-a -p 6379 CLUSTER INFO
   #   expect: cluster_state:ok, cluster_slots_assigned:16384, cluster_known_nodes:16
   redis-cli ... CLUSTER NODES        # 8 masters + 8 replicas, slots evenly split
   redis-cli ... ACL WHOAMI           # ocf-app-rw
   redis-cli ... SET probe:1 x PXAT $(( $(date +%s%3N) + 60000 ))   # PXAT works
   redis-cli ... --latency -i 1       # baseline round-trip incl. TLS
   ```

4. **ACL negative tests:** `ocf-app-rw` cannot run `FLUSHALL`, `KEYS` or `CONFIG`; `ocf-validator` cannot write except the orphan-delete permissions.
5. **Load test** the empty cluster with `memtier_benchmark` (TLS on): the expected 25K–30K ops/s mix plus 2× headroom. Record P99.
6. **Failover drill:** IT triggers `CLUSTER FAILOVER` on one replica. Verify that both clients (Vert.x, Lettuce) refresh topology and recover with no errors beyond brief retries.
7. Ask IT for a **change freeze** on legacy resharding until the backfill completes.

**Exit gate:** cluster healthy; TLS/ACL verified; load test P99 at or below legacy baseline; failover recovery verified; change freeze confirmed.

**Rollback:** not applicable (no traffic yet).

---

## Phase 2 — Deploy dual-client support dark

**Owner:** You + backend engineers · **Entry:** Phase 1 gate.

**Steps**

1. Release the shared repository with `RedisClusterRegistry` (legacy + v6 clients), `ReadRouter`, `ShadowReader`, `DualWriter`, `GuardedWriter`, `ValueCodec` (tombstone-aware) and the new metrics.
2. Create the LaunchDarkly flags with **safe defaults**: `redis-read-source=LEGACY` (0%), `redis-shadow-read-pct=0`, `redis-dual-write-enabled=false` (all groups), `redis-write-primary=LEGACY`, `redis-v6-tombstones=false`, `redis-backfill-enabled=false`.
3. Roll out services and consumers through the normal deployment pipeline. Behavior is unchanged: the new client connects but serves nothing.
4. Verify in production: the Redis 6.2 client connects from every pod (health check `PING` on both clusters), with no TLS/auth errors and no extra legacy latency.
5. Publish the Datadog migration dashboard and monitors (Section 11), with monitors muted until their phase starts.
6. Create the PostgreSQL `redis_backfill_progress` table, plus Kafka topics `redis-repair-v6` / `redis-repair-legacy` and the DLQ topics if they do not already exist.

**Exit gate:** all pods connected to both clusters; zero behavior change; dashboard live.

**Rollback:** redeploy the previous release. Nothing writes to Redis 6.2 yet.

---

## Phase 3 — Enable Kafka dual writes (group by group)

**Owner:** You · **Entry:** Phase 2 gate.

**Steps**

1. Set `redis-v6-tombstones=true` **before** the first group writes, so deletes in Redis 6.2 leave tombstones from the start.
2. Enable `redis-dual-write-enabled` per group in this order: `lifecycle-cache-writers` → `session-cache-writers` → `cache-state-writers` → `connectivity-cache-writers` (Section 7.7). Hold 2–4 h between groups.
3. For each group, watch: Redis 6.2 write errors (< 0.1%), CAS retry rate, `skipped_stale` and `skipped_deleted` rates, consumer lag (at baseline), consumer P99 processing time (< baseline +20%), repair topic (≈ 0), DLQ (at baseline).
4. Confirm Redis 6.2 per-primary `DBSIZE` is growing and keys spread across all 8 primaries.
5. Enable the repair replayer (Redis 6.2 as target).
6. Confirm via the API-cache invalidation path that invalidations hit both clusters.

**Exit gate:** all Redis-writing groups dual-writing for ≥ 24 h; error and lag within thresholds; repair topic drained.

**Rollback:** turn `redis-dual-write-enabled` off for the affected group (instant). Production reads were never affected.

---

## Phase 4 — Historical backfill and reconciliation

**Owner:** You · **Entry:** Phase 3 gate (all groups dual-writing).

**Steps**

1. **Dry run** in staging with a production-like keyspace. Then in production, run a **single-shard pilot**: one legacy primary with an aggressive throttle. Verify the counters (`written`, `exist_skipped`, `ttl_skipped`, `missing`, `excluded`), spot-check 1,000 keys, and confirm cursor persistence by deliberately killing and restarting the process.
2. Insert one row per legacy primary into `redis_backfill_progress` (status `PENDING`, cursor `0`).
3. Set `redis-backfill-enabled=true`, off-peak window only. The utility acquires shard leases and starts six parallel shard pipelines.
4. Monitor continuously: legacy CPU per primary (throttle engages at 70%, resumes at 55%), legacy client P99 (≤ baseline +10% during backfill), Redis 6.2 memory per primary (< 70%), `evicted_keys = 0`, SCAN progress per shard.
5. On a legacy failover or topology change, the shard auto-restarts from cursor `0`. Confirm on the dashboard.
6. When all shards are `COMPLETED`, run the **reconciliation pass** (Section 9.5): forward existence check, reverse orphan check, then a 1M-key sampled deep comparison. Record the counts.
7. Set `redis-v6-tombstones=false`. Deletes go back to plain `DEL`. Start the 24-hour tombstone-expiry timer, which the cutover gate needs.
8. Lift the legacy change freeze with IT.

**Exit gate:** every shard `COMPLETED`; reconciliation forward-missing ≈ 0 and orphans resolved; per-prefix counts within 0.1%; no evictions; legacy P99 unaffected.

**Rollback:** set `redis-backfill-enabled=false` (pauses within 10 s). If data in Redis 6.2 were ever suspected to be corrupt, ask IT to `FLUSHALL` Redis 6.2 only (never legacy), then restart from Phase 3. Production reads are unaffected throughout.

---

## Phase 5 — Shadow validation (48 hours)

**Owner:** You + backend engineers · **Entry:** Phase 4 gate.

**Steps**

1. Set `redis-shadow-read-pct=1`. Verify the shed rate is ≈ 0, shadow latency is reasonable, and there is no connection pressure (the Section 12.4 tuning is in place).
2. Raise to 10% once stable for 2 h.
3. Unmute the shadow monitors. **Start the 48-hour clock.**
4. Triage every non-`MATCH` result. `TRANSIENT_LAG` is acceptable but trended. Any `MISSING_IN_V6`, `EXTRA_IN_V6`, `VALUE_DIFF`, `TTL_DIFF` or `TYPE_DIFF` stops the clock: find the root cause, fix it, then restart the 48 hours.
5. At the end of the window, re-run per-primary `DBSIZE`, per-prefix counts and the shard distribution check.

**Exit gate (Go/No-Go #1, see Section 15.3):** 48 continuous hours with zero true mismatches and two daily peaks; minimum comparison volume met; Redis 6.2 shadow P99 at or below legacy; tombstone window closed ≥ 24 h ago.

**Rollback:** set `redis-shadow-read-pct=0`.

---

## Phase 6 — Gradual read cutover

**Owner:** You · **Entry:** Go/No-Go #1 passed.

**Steps**

1. **Canary 1 — 1%** (`redis-read-source` percentage rollout on `deviceId`). Hold 24 h including a peak. Run the **rollback drill** (1% → 0% → 1%) and record time-to-effect.
2. **Canary 2 — 10%.** Hold 24 h. Watch the cache-miss rate on Redis 6.2 and DB read QPS (API cache warming).
3. **Canary 3 — 50%.** Hold 48 h with two peaks. Watch Redis 6.2 per-shard CPU (< 60%) and memory.
4. **Go/No-Go #2**, then **Final — 100%** reads to Redis 6.2 **and** `redis-write-primary=V6` in the same change window. Retarget the repair replayer to legacy (`redis-repair-legacy`).
5. At every stage, apply the abort triggers in Section 10.4. Breaching any one means holding or stepping back to the previous percentage.

**Exit gate:** 100% reads on Redis 6.2 for 24 h with all signals at or better than baseline.

**Rollback:** set `redis-read-source` back to the previous percentage, or to `LEGACY` (seconds, no deployment). At 100%, also set `redis-write-primary=LEGACY`.

---

## Phase 7 — Fourteen-day soak

**Owner:** You (on-call aware) · **Entry:** Phase 6 exit.

**Steps**

1. Keep dual writes on: Redis 6.2 primary, legacy secondary plus repair. **[Confirmed 14 days]**
2. Daily check: Redis 6.2 P99 vs baseline, errors, consumer lag, `redis-repair-legacy` drained, legacy still receiving writes (ops/s > 0), legacy read ops ≈ 0.
3. Run a **reverse shadow** at 1% (compare reads against legacy) for the first 72 h, so legacy is proven current as a rollback target.
4. Watch weekly seasonality: the soak covers two full weekly cycles.
5. Confirm no client still reads legacy. Check `INFO commandstats` read counts and `CLIENT LIST` on the legacy primaries for unexpected clients such as forgotten batch jobs or tools.

**Exit gate:** 14 days with no rollback trigger; no unexpected legacy clients; stakeholders sign off (Go/No-Go #3).

**Rollback:** flip both flags back to `LEGACY`. Legacy is current, so no data movement is needed.

---

## Phase 8 — Decommission legacy

**Owner:** DevOps (R), you (coordinate) · **Entry:** Go/No-Go #3.

**Steps**

1. Set `redis-dual-write-enabled=false` for the legacy leg (consumers write Redis 6.2 only). Stop the legacy repair replayer.
2. Observe for 48–72 h that legacy ops/s ≈ 0 and nothing in the application regresses.
3. Optional, per IT data policy: IT takes a final RDB snapshot of legacy for audit retention, then deletes it according to the retention schedule.
4. Revoke the legacy password from secret stores; remove legacy endpoints from config.
5. DevOps tears down the legacy cluster, removes VPC peering/firewall rules, and updates the CMDB and network diagrams. **[Confirmed: DevOps executed teardown]**

**Exit gate:** legacy cluster deleted; no references to legacy config remain in any deployed service.

**Rollback:** after teardown there is no flag rollback. The recovery path is the documented rebuild: replay Kafka events and load baselines from PostgreSQL/ScyllaDB into Redis 6.2. **[Confirmed recovery approach]**

---

## Phase 9 — Cleanup and post-migration review

**Owner:** You · **Entry:** Phase 8 complete.

**Steps**

1. Code cleanup release: remove `DualWriter`, `ShadowReader`, legacy client and tombstone handling (keep the `ValueCodec` tolerance for one more release), and change the `ReadRouter` default to Redis 6.2. Then remove the flag checks.
2. Archive the LaunchDarkly flags (flag-debt hygiene).
3. Archive the `redis_backfill_progress` table and delete the repair topics after retention.
4. Rotate Redis 6.2 credentials that were used during the migration by the migrator and validator users; disable those ACL users.
5. Keep the Datadog dashboard as the new performance baseline; retire the migration-only monitors.
6. **Blameless post-migration review:** timeline, metrics (keys migrated, `exist_skipped` share, shadow results, 15% P99 improvement), incidents (connection exhaustion during shadow reads) and lessons learned. Publish the runbook as a reusable template.

---

## 15.3 Go/No-Go checklists

**Go/No-Go #1 — before any read moves (end of Phase 5)**

* [ ] All Redis-writing consumer groups dual-writing ≥ 72 h
* [ ] Backfill: every shard `COMPLETED`; reconciliation done; counts within 0.1%
* [ ] Tombstone window closed ≥ 24 h
* [ ] 48 h continuous with zero true shadow mismatches (two peaks included; minimum volume met)
* [ ] Redis 6.2 P99 (shadow) at or below legacy P99
* [ ] Repair topic drained; DLQ at baseline; consumer lag at baseline
* [ ] `evicted_keys = 0`; every primary < 70% memory; shard distribution within ±10%
* [ ] Rollback flags tested in staging; on-call briefed; change window booked

**Go/No-Go #2 — before 100% (end of Canary 3)**

* [ ] 1%, 10% and 50% stages each held for their minimum with no abort trigger
* [ ] Rollback drill done; time-to-effect recorded
* [ ] Cache-miss and DB read QPS back to baseline after warm-up
* [ ] Redis 6.2 per-shard CPU < 60% at 50% share
* [ ] `redis-write-primary` swap and repair retarget rehearsed in staging

**Go/No-Go #3 — before decommission (end of soak)**

* [ ] 14 days at 100% with no rollback trigger
* [ ] Reverse shadow clean; `redis-repair-legacy` drained daily
* [ ] No legacy readers in `CLIENT LIST` / `commandstats`
* [ ] Product, IT and DevOps sign-off

## 15.4 Rollback decision matrix

| Where you are | Trigger | Rollback action | Time to effect | Data work needed |
| --- | --- | --- | --- | --- |
| Phase 3 dual write | Redis 6.2 errors / consumer lag | `redis-dual-write-enabled=false` (group) | Seconds | None |
| Phase 4 backfill | Legacy CPU/P99 impact | `redis-backfill-enabled=false` | ≤ 10 s | None (resume later from cursor) |
| Phase 4 backfill | Suspected bad data in Redis 6.2 | Stop backfill; IT flushes Redis 6.2 only; redo P3/P4 | Hours | Re-backfill |
| Phase 5 shadow | Shadow overload | `redis-shadow-read-pct=0` or lower | Seconds | None |
| Phase 6 canary | Abort trigger | `redis-read-source` → previous % / `LEGACY` | Seconds | None |
| Phase 6 at 100% / Phase 7 | Regression | `redis-read-source=LEGACY` + `redis-write-primary=LEGACY` | Seconds | Replay `redis-repair-legacy` if non-empty |
| After Phase 8 | Redis 6.2 data loss | Rebuild from Kafka replay + DB baselines | Hours | Rebuild path |

## 15.5 Communication plan **[Established]**

* A dedicated migration channel; phase start/end announcements; dashboard link pinned.
* On-call briefed before Phases 3, 4, 6 and 8 with the rollback matrix.
* Canary steps happen during business hours on weekdays, never before a weekend or a release freeze.
* Each Go/No-Go decision is recorded with evidence (dashboard screenshots/links).

---

# 16. Your personal contribution

You led the application-side migration module, working with two other backend engineers. **[Confirmed]**

## 16.1 Work you personally owned

* Designed and implemented the dual-cluster Redis client abstraction in the shared repository layer.
* Implemented the shared migration component: dual writes with phase-aware write primacy, the guarded CAS upsert, and delete tombstones.
* Extended the existing Redis-writing Kafka consumers (manual commits, retry taxonomy, DLQ and repair topics). Producers and event schemas did not change.
* Implemented the reactive Java SCAN backfill utility: per-primary pipelines, `SET NX PXAT` / `WATCH`-guarded Hash writes, TTL handling, and the 70% CPU throttle.
* Added per-primary cursor persistence with leases in PostgreSQL.
* Implemented LaunchDarkly read routing with device-sticky bucketing and the flag plan.
* Built the Datadog migration dashboard and monitors.
* Wrote and drove the runbook and the Go/No-Go gates.
* Coordinated with IT/DevOps on provisioning, TLS/ACL, VPC peering, the change freeze, cutover and decommission. DevOps executed the teardown.

**Team split [Established suggestion]:** the two backend engineers owned the shadow-validation/reconciliation worker (including the connection-exhaustion fix) and the consumer-group rollouts under your design. If your split was different, state yours.

## 16.2 Best answer to "What exactly did you do?"

> I led the application-side migration with a team of three backend engineers. The infrastructure team provisioned and operated the new managed Redis 6.2 Cluster. I owned the application integration: the dual-cluster Redis abstraction, the shared component in the existing Kafka consumers that dual-wrote with a timestamp compare-and-set, the reactive SCAN backfill utility whose writes could never overwrite newer data, LaunchDarkly read routing, and the Datadog dashboard. I also wrote the runbook with explicit Go/No-Go gates, and I coordinated with IT/DevOps on network access, the cutover and the final teardown.

---

# 17. Interview answers: likely deep dives

## Q: Why did you migrate from Redis 5.0 to Redis 6.2?

> The old cluster was approaching end of support, and we wanted Redis 6's security model: native TLS and ACL users with least privilege instead of one shared password on a network-isolated cluster. The new environment also added capacity, going from six primaries and six replicas to eight and eight with about 30% more memory. IT provisioned the new cluster; I handled the application-side migration.

## Q: Did you create a new Redis Docker image?

> No. Redis was an internally managed service. The infrastructure team provisioned and operated the Redis 6.2 Cluster. On the application side I updated the client configuration for TLS and ACL credentials and added support for connecting to both clusters during the migration.

## Q: Why not just make the new cluster a replica of the old one?

> We considered it. The clusters were separately managed, on different versions, with different topologies and a new TLS/ACL boundary, so native replication across them was not an option IT offered. A full sync also forces a fork for `BGSAVE` on a live primary. At around 50 GB and 25 to 30 thousand ops per second, that copy-on-write memory spike was a real risk to production. An application-driven approach also let us exclude stale telemetry.

## Q: What exactly did you migrate?

> The active device-state, session and metadata keyspaces used by the OCF services: mostly JSON Strings and Hashes, with key names and JSON schema preserved and remaining TTLs preserved. Stale telemetry was deliberately excluded. We also did not copy the API-response cache: those entries are short-lived and derived from the database, so after cutover they repopulated on demand, and the gradual rollout doubled as cache warm-up.

## Q: How did you avoid downtime?

> Legacy stayed the read source while the new cluster was populated. Producers kept publishing the same events; the Redis-writing consumers were extended to update both clusters. In parallel a SCAN utility copied the historical data. After 48 hours of zero shadow mismatches and stable P99, we moved reads through 1%, 10%, 50% and 100% with LaunchDarkly. The old cluster kept receiving writes for 14 more days, so rollback was a flag flip.

## Q: How did the Kafka integration work?

> We only modified the consumer groups responsible for the relevant cache keyspaces. A shared migration component in the Vert.x consumer wrote each event to both clusters asynchronously. Offsets were committed manually: a record counted as done when both writes succeeded, or when a failure had been durably produced to a DLQ or repair topic with acks=all. That gives at-least-once delivery, and a timestamp compare-and-set made replays idempotent.

## Q: If the new cluster went down, didn't that block your consumers and stale the production cache?

> That was a deliberate design point. The dual writer knew which cluster was primary. Before cutover that was legacy: a failure on the new cluster was retried, then recorded to a repair topic, and the offset was committed, so legacy was never blocked by a cluster that served no reads. A replayer re-synced those keys later. At 100% cutover we swapped primacy, so legacy became the best-effort side during the 14-day soak.

## Q: How did SCAN work across Redis Cluster?

> SCAN is per node, so the utility discovered the topology and ran one reactive pipeline per legacy primary, using SCAN with COUNT 1000 and no MATCH. We filtered against an allowlist client-side, because MATCH doesn't reduce server work. For each batch it pipelined TYPE, GET or HGETALL, and PTTL; skipped missing keys and keys with under 60 seconds left; pipelined writes into Redis 6.2; waited for every reply; and only then saved the cursor in PostgreSQL. A crash replays at most one batch, which is harmless because the writes are create-if-absent.

## Q: How did you stop stale backfill values overwriting newer Kafka updates — without Lua?

> By making the backfill unable to overwrite anything. Live dual writes were running before the scan started, so if a key already existed in Redis 6.2, it had come from a live event and was by definition newer than our snapshot. For Strings the backfill used a single atomic command, `SET key value NX PXAT expiry`. For Hashes it used a WATCH, EXISTS, MULTI, HSET, PEXPIREAT, EXEC transaction on that one key. On the other side, live consumers used an optimistic compare-and-set: WATCH the key, GET it, compare timestamps, then MULTI/SET/EXEC. If anything touched the key in between, EXEC aborted and we retried. Per-device partitioning serialized consumers with each other, and WATCH covered every other writer.

## Q: What about a delete event racing the backfill?

> While the backfill was running, a delete in the new cluster wrote a tombstone at the same key: a small value with the delete timestamp and a 24-hour TTL. Because the key existed, a delayed backfill write, which was NX, simply failed, so a deleted device couldn't be resurrected. If the device was re-onboarded later, its newer event beat the tombstone's timestamp and replaced it. Once all shards finished we ran a reverse orphan check, turned tombstones off, and waited out their TTL before any read moved. Readers treated a tombstone as a cache miss.

## Q: How did you handle TTL?

> We read PTTL with the value and converted it to an absolute deadline at read time, then wrote it with Redis 6.2's `SET ... PXAT` or `PEXPIREAT` for hashes. That way, pipeline delays and retries could never stretch a key's lifetime. Persistent keys stayed persistent, missing keys were never recreated, and keys with under 60 seconds left were skipped.

## Q: How did you protect the old cluster during the backfill?

> Each primary had its own pipeline and a controller sampling that primary's CPU every 10 seconds. Above 70% it stopped requesting new SCAN batches for that shard, and it resumed below 55%, so it didn't flap. It ran on a dedicated scheduler in the standalone utility, never a Vert.x event loop, and nothing called Thread.sleep. We mostly ran off-peak, and there was a LaunchDarkly kill switch.

## Q: What if one Redis write failed?

> Transient errors were retried in place with exponential backoff and jitter while that partition was paused. A poison record went to the DLQ, and we committed only after the DLQ acknowledged it. A failure on the secondary cluster went to a repair topic. Systemic errors like auth or TLS failures opened a circuit breaker and paused consumption rather than flooding the DLQ.

## Q: How did you verify Redis 6.2 was correct?

> Three layers. Counts: DBSIZE on every primary summed, plus per-prefix counts, which matter because we excluded some keyspaces. A reconciliation pass after the backfill checked existence in both directions. And shadow reads compared normalized JSON and TTL; any difference was re-checked after a second so in-flight events weren't counted. The gate was zero true mismatches for 48 hours, including two daily peaks.

## Q: You mentioned connection exhaustion during shadow reads — what happened?

> When we first turned shadow reads on, the Lettuce-based validation path had no bound on in-flight work. At peak, the command queue grew, the connections were saturated, and shadow latency went to seconds. Production wasn't affected because the shadow path was isolated. The fix was a combination: a semaphore bounding in-flight shadow reads, with excess dropped and counted because shadow is best-effort; right-sized Lettuce I/O and computation threads; a bounded request queue with timeouts; and a separate small pool for transactional connections. After that, we raised sampling from 1% to 10%.

## Q: How did rollback work?

> For 14 days after 100% cutover both clusters received every relevant Kafka update, and anything the legacy write missed went to a repair topic and was replayed. Legacy stayed current, so rollback was flipping the read-source and write-primary flags. We even rehearsed it during the 1% canary.

## Q: Why bucket the canary by device ID?

> So a device always reads from the same cluster. With random per-request routing, consecutive reads for one device could alternate between clusters and surface millisecond propagation differences as flicker. LaunchDarkly hashes the context key, so a device in the 1% bucket stays in it through 10%, 50% and 100%.

## Q: What performance improvement did you achieve?

> About 15% lower P99 read latency, measured client-side from the services, comparing a week on legacy with a week after full cutover, weekday-aligned. The new cluster had eight primaries instead of six and about 30% more memory, plus a fresh dataset without stale telemetry. The services handled around 10K OCF requests per second, which is roughly 25 to 30K Redis operations per second.

---

# 18. Technical details an interviewer may challenge — with answers

## 18.1 "Strong consistency" wording

Redis Cluster replication is asynchronous. Do not claim strong consistency.

> We read from primaries to avoid stale replica data. The migration's consistency model was ordered per-device events, at-least-once processing, timestamp compare-and-set, create-only backfill, tombstones, then validation and a controlled cutover. It converges; it isn't linearizable across systems.

## 18.2 SCAN COUNT 1000

COUNT is a hint. Follow the cursor to `0`. Duplicates and keys that change mid-scan are tolerated because every backfill write is create-if-absent.

## 18.3 Pipelining is not a transaction

Pipelining saves round trips but is not atomic. A partially failed batch is replayed whole, which is safe because of `NX`. The per-key atomicity comes from `SET NX` and `WATCH`, not from the pipeline.

## 18.4 `DBSIZE` in a cluster

`DBSIZE` is per node. Sum it over primaries only, and prefer per-prefix counts because the clusters intentionally hold different keyspaces (telemetry excluded, API cache repopulated).

## 18.5 Kafka ordering is not global

Ordering holds per partition, not across topics. State and lifecycle events for one device live in different topics. That is why the CAS and tombstone timestamps matter.

## 18.6 Timestamp comparison must be atomic — how it was

* Backfill: `SET NX PXAT` (one atomic command) / `WATCH`-guarded `HSET`.
* Consumer: `WATCH` → `GET` → compare → `MULTI`/`SET`/`EXEC`, retried on abort.
* Single-key only, so it works in Redis Cluster without hash-tag gymnastics.
* Cost: two round trips plus a dedicated connection per in-flight CAS. Acceptable because writes are a minority of the 25K–30K ops/s.

## 18.7 Delete events — how they were handled

A tombstone at the key during the backfill window blocks `NX` resurrection. Its timestamp also beats late state events from other topics. A reverse orphan pass then double-checks. The window closes and tombstones expire before cutover.

## 18.8 Lettuce connection exhaustion — what was changed

Bounded in-flight concurrency plus shedding, `ClientResources` thread sizing, a bounded request queue with timeouts, and separate pools. Worker thread count is not the same as connection count: Lettuce multiplexes many commands per connection.

## 18.9 Redis 6 I/O threading

Optional, and it only parallelizes socket reads and writes; command execution remains single-threaded. Only credit it if IT confirmed it was enabled.

## 18.10 "Why not compare `version` instead of `timestamp`?"

The cached JSON already stored `timestamp` (server-assigned), so comparing it needed no schema change and no producer change, and equal timestamps became the natural duplicate check. If the timestamp had come from device clocks, a monotonic per-device `version` would have been the better choice.

## 18.11 "What does `keys_exist_skipped` tell you?"

It is the number of keys the backfill found already written by live events. It is the evidence that the race was real and that `NX` resolved it. A high share for heartbeat-driven session keys was expected.

---

# 19. Migration timeline — end to end

```
PHASE 0  Discovery & design
   | Inventory keyspaces (types, TTLs, sizes); allowlist; writer map; SoT map
   | 7-day baselines; writer-rules + tombstone + flag design review; capacity request
   v
PHASE 1  Provision & verify destination (IT)
   | Redis 6.2: 8 primaries + 8 replicas, ~30% more memory, TLS, ACL users
   | Smoke tests, ACL negative tests, load test, failover drill, legacy change freeze
   v
PHASE 2  Dual-client support (dark)
   | Shared repository: registry, router, shadow, dual writer, guarded writer, codec
   | Flags created with safe defaults; dashboard; repair/DLQ topics; PG tracking table
   v
PHASE 3  Kafka dual-write enablement
   | Tombstones ON; enable per group: lifecycle -> session -> state -> connectivity
   | Commit after both writes (or durable DLQ/repair record); legacy = write primary
   v
PHASE 4  Historical backfill + reconciliation
   | Per-primary SCAN COUNT 1000; allowlist; TYPE/GET|HGETALL/PTTL
   | SET NX PXAT / WATCH-guarded HSET; skip TTL < 60s; checkpoint after acks
   | Throttle >70% CPU, resume <55%; forward + reverse reconciliation; tombstones OFF
   v
PHASE 5  Shadow validation
   | 1% -> 10% sampled, bounded, async; normalized compare; re-check before counting
   | Gate: 48h zero true mismatches, stable P99, counts and distribution OK
   v
PHASE 6  Gradual read cutover (LaunchDarkly, sticky by deviceId)
   | 1% (24h, rollback drill) -> 10% (24h) -> 50% (48h) -> 100% + write-primary swap
   v
PHASE 7  14-day rollback soak
   | Dual writes continue; legacy secondary + repair; reverse shadow 72h; no legacy readers
   v
PHASE 8  Decommission
   | Stop legacy writes; observe 48–72h; revoke creds; DevOps teardown
   v
PHASE 9  Cleanup & review
   | Remove migration code and flags; rotate migration creds; blameless review
   v
COMPLETE
```

---

# 20. Interview cheat sheet

## 20.1 Numbers to remember

| Number | Meaning | Label |
| --- | --- | --- |
| Redis 5.0 → 6.2 | Legacy → destination version | [Confirmed] |
| 6 + 6 → 8 + 8 | Primaries + replicas | [Confirmed] |
| ~30% | Additional memory capacity | [Confirmed] |
| 16,384 | Hash slots (2,048 per primary on the new cluster) | Fact |
| 8–10 | Relevant Kafka topics | [Confirmed] |
| 1000 | SCAN COUNT hint | [Confirmed] |
| 60 s | Skip keys with less remaining TTL | [Confirmed] |
| 70% / 55% | Pause / resume legacy CPU thresholds for backfill | [Confirmed] / [Established] |
| 24 h | Tombstone TTL; wait after the window closes before cutover | [Established] |
| ±2 s | TTL tolerance in shadow comparison | [Established] |
| 1 s | Re-check delay before counting a shadow mismatch | [Established] |
| 1% → 10% | Shadow sample rate ramp | [Established] |
| 48 h | Zero-mismatch shadow readiness window | [Confirmed] |
| 1%, 10%, 50%, 100% | Read cutover stages (24 h / 24 h / 48 h holds) | [Confirmed] / [Established] |
| P99 +20% / 15 min | Canary abort trigger | [Established] |
| 14 days | Dual-write rollback soak after 100% | [Confirmed] |
| 5 retries, 100 ms → 5 s | Consumer transient retry policy | [Established] |
| ~30 million | Keys in migrated keyspaces | [Confirmed] |
| ~50 GB | In-memory dataset of migrated keyspaces (~1.7 KB/key) | [Confirmed] |
| ~10K/s | OCF request ingress | [Confirmed] |
| ~25K–30K/s | Redis operations | [Confirmed] |
| 2–3 | Redis commands per request | [Confirmed] |
| ~15% | P99 read-latency reduction (7d vs 7d) | [Confirmed] |
| 3 | Backend engineers; you led | [Confirmed] |

## 20.2 Five pillars of the project

1. **Infrastructure separation:** IT provisioned and operated managed Redis; you owned the application migration.
2. **Live event propagation:** producers unchanged; Redis-writing consumers dual-wrote with timestamp CAS and phase-aware write primacy.
3. **Historical data movement:** a per-primary reactive SCAN utility with create-only writes (`NX` / `PXAT`), absolute TTLs, checkpoints and CPU throttling.
4. **Consistency and validation:** writer rules, tombstones, reconciliation, shadow comparison, and the 48-hour gate.
5. **Safe cutover:** device-sticky LaunchDarkly ramp, a rehearsed rollback, and a 14-day warm rollback window.

## 20.3 Thirty-second architecture summary

```
Java + Vert.x OCF producers (unchanged)
             |
             v
    8–10 scenario Kafka topics (key = deviceId)
             |
             v
    Redis-writing consumer groups
             |
             v
    Shared migration component
    (CAS upsert · tombstone delete · DLQ/repair)
          /       \
         v         v
    Redis 5.0   Redis 6.2
     Cluster     Cluster
        |            ^
        +--SCAN------+   Backfill: SET NX PXAT / WATCH-guarded HSET
                          (never overwrites newer data)

Reads: legacy -> shadow compare -> LaunchDarkly 1/10/50/100% -> Redis 6.2
Rollback: 14-day dual write keeps legacy current
```

## 20.4 Three sentences that defuse the hardest follow-ups

1. "The backfill could never overwrite anything. It used `SET NX` with an absolute expiry, so any value written by a live event always won."
2. "Deletes left a timestamped tombstone during the backfill window, so a delayed backfill write failed on `NX` instead of resurrecting the key."
3. "Before cutover, a failure on the new cluster went to a repair topic instead of blocking commits, so legacy production was never held hostage by a cluster that wasn't serving reads."

---

# 21. Final verification checklist — Version 3 open items, closed

* [x] **Vert.x Redis Client vs Lettuce:** Vert.x client in services and consumers; Lettuce in the backfill and validation worker (5.3).
* [x] **Timestamp check atomicity without Lua:** backfill `SET NX PXAT` / `WATCH`-guarded `HSET`; consumer `WATCH` CAS (7.5, 9.1–9.2).
* [x] **Delete vs delayed backfill:** tombstones during the window plus a reverse orphan pass (9.3, 9.5).
* [x] **API-response cache:** excluded; repopulated on demand with `SET NX`; invalidations dual-applied (3.5, 10.6).
* [x] **Topic-to-keyspace responsibilities:** sanitized map; only `*-cache-writers` changed (6.1).
* [x] **DLQ durability before commit:** per-record, `acks=all`, commit after acknowledgment; pause if the DLQ publish fails (6.5).
* [x] **70% CPU throttle thread:** per-shard gate on a dedicated scheduler in the standalone utility; hysteresis at 55% (8.8).
* [x] **Lettuce connection exhaustion:** bounded concurrency, shedding, thread sizing, bounded queue, separate pools (12.4).
* [x] **Ordering field:** cached `timestamp`; equal timestamp = duplicate (6.4, 18.10).
* [x] **Cursor vs pipelined writes:** checkpoint after acknowledgment; replay-safe through `NX`; restart the shard on failover (8.6).
* [x] **DBSIZE method:** per primary, summed, plus per-prefix counts and a sampled deep comparison (10.3).
* [x] **30M keys / 50 GB definition:** keys in migrated keyspaces; in-memory dataset; ~1.7 KB/key (12.1).
* [x] **15% P99 window and baseline:** client-side timer; 7 days vs 7 days, weekday-aligned; relative (11.4).
* [x] **Cache misses during and after cutover:** read-through to the serving cluster only, with `SET NX PX` (10.6).

**Before the interview, align these Established names with your real code (2 minutes):** the class names (`DualWriter`, `GuardedWriter`, etc.), the flag names, and whether your Vert.x version ran `WATCH`/`MULTI` on the cluster client or on a node-targeted connection.

---

# 22. Reference notes

## 22.1 SmartThings-Material (supplied)

* `SmartThings-Material/Claude Reference/07_SmartThings_Platform_Atlas.md`: public-source platform field guide. Context used: OCF as one integration path; Redis/Memcached as cache tiers; Kafka with per-device ordering; LaunchDarkly, resilience4j and zero-downtime migrations reported as platform practice; Datadog observability.
* `SmartThings-Material/Redis Migration.md`: earlier migration notes. Mechanisms adopted: rejection of native replication because of `BGSAVE` fork risk; the check-and-set race and the versioning fix; `SETNX`-style backfill ("any key already present was newer"); background validation worker; canary cutover with instant redirect.
* `SmartThings-Material/Project Related Questions.md`: `vertx-redis-client` for non-blocking access; DLQ error taxonomy (transient retry vs poison → DLQ); idempotency with `SET NX`; Datadog golden signals and the Redis connection-pool-exhaustion incident pattern; tombstone deletes through events.
* `SmartThings-Material/Samsung IoT Architecture Modules.md`: Vert.x event-loop discipline, device-ID partition keys, observability practice.

> Where these notes conflict with the Version 3 master guide (they mention v3→v6, 20M keys, separate consumer groups per cluster, a 48-hour dual-write retention), **Version 3's confirmed facts win**: Redis 5.0 → 6.2, ~30M keys, the shared component inside the existing groups, and 14-day retention. Only the *mechanisms* were adopted from the notes.

## 22.2 Technical documentation (general behavior)

* Redis SCAN: https://redis.io/docs/latest/commands/scan/
* Redis SET (`NX`, `PX`, `PXAT` since 6.2): https://redis.io/docs/latest/commands/set/
* Redis PEXPIREAT: https://redis.io/docs/latest/commands/pexpireat/
* Redis PTTL: https://redis.io/docs/latest/commands/pttl/
* Redis transactions (`WATCH`/`MULTI`/`EXEC`): https://redis.io/docs/latest/develop/interact/transactions/
* Redis RESTORE (`ABSTTL`, `BUSYKEY`): https://redis.io/docs/latest/commands/restore/
* Redis Cluster specification: https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/
* Redis DBSIZE: https://redis.io/docs/latest/commands/dbsize/
* Redis ACL: https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/
* Redis TLS: https://redis.io/docs/latest/operate/oss_and_stack/management/security/encryption/
* Lettuce reference guide: https://redis.github.io/lettuce/
* Vert.x Redis client: https://vertx.io/docs/vertx-redis-client/java/
* Vert.x Kafka client: https://vertx.io/docs/vertx-kafka-client/java/
* Kafka consumer offsets and delivery semantics: https://kafka.apache.org/documentation/#semantics
* LaunchDarkly percentage rollouts and context bucketing: https://docs.launchdarkly.com/home/releases/percentage-rollouts
* Stripe, "Online migrations at scale" (dual-write / backfill / cutover pattern): https://stripe.com/blog/online-migrations
* GitHub Scientist (shadow comparison pattern): https://github.com/github/scientist
* Google SRE Workbook, "Canarying releases": https://sre.google/workbook/canarying-releases/

---

# Final reminder

The strongest way to present this project is not to memorize every Redis command but to understand the separation of responsibilities and the writer rules:

* **IT provisioned the infrastructure.**
* **Your Java/Vert.x application produced and consumed events; producers never changed.**
* **Kafka propagated live changes, and consumers wrote both clusters with a timestamp compare-and-set.**
* **Your SCAN utility copied the historical keyspaces with create-only writes and absolute TTLs.**
* **Tombstones stopped deleted data from coming back.**
* **Shadow reads, reconciliation and Datadog proved the destination correct.**
* **LaunchDarkly controlled a device-sticky cutover, and 14 days of dual writes kept rollback warm.**

The story is compelling because it combines application architecture, distributed messaging, data migration, cache correctness, performance engineering and production rollout discipline. Version 4 gives you a concrete, defensible mechanism for every place a strong interviewer is likely to probe.
