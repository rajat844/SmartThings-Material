# Redis Migration Master Guide — Redis 3.x → Redis 6 (Complete Edition)

## Samsung SmartThings IoT Backend · Vert.x Gateway + Spring Boot · Kafka · Redis Cluster 3.x → Redis 6.x

> **Purpose:** A durable technical reference for understanding, explaining, executing and defending the Redis 3 → Redis 6 migration of the SmartThings IoT backend in an SDE2 interview. It turns the short migration notes in `SmartThings-Material/` into a complete, production-grade design and runbook, in the same structure as the Redis 5.0 → 6.2 master guide.

> **Accuracy rule:** every claim carries one of three labels:
>
> | Label | Meaning | How to use it in an interview |
> | --- | --- | --- |
> | **[Notes]** | Stated in your SmartThings-Material notes (`Redis Migration.md`, `Project Related Questions.md`, `Samsung IoT Architecture Modules.md`) | State it plainly |
> | **[Established]** | A gap or contradiction in the notes closed with standard production practice; this is the mechanism this design uses | Explain confidently; check names against your code |
> | **[Illustrative]** | Sanitized names, sample values, planning arithmetic | Never present as a literal production value |
>
> The SmartThings Platform Atlas provides public platform context only. Nothing here claims internal Samsung names, hosts or private architecture.

> **⚠ One story per interview.** This guide and the Redis 5.0 → 6.2 guide describe different migrations with different numbers (20M vs 30M keys, 15K vs 10K RPS, 48 h vs 14-day rollback, two consumer groups vs one shared component). Pick one story and never mix its numbers with the other's. Section 0.4 lists the differences.

---

# 0. Executive summary — read this first

The SmartThings IoT backend ran an old **Redis 3.x Cluster**. It sat behind a **Vert.x connection gateway**, a stateful socket multiplexer holding 100K+ persistent CoAP-over-TCP device connections, and a fleet of **stateless Spring Boot microservices** connected through **Kafka** keyed by `device_uuid`. **[Notes]** Redis held the hot, ephemeral working set of the platform: **[Notes]**

* the **connection registry** (`device_uuid → gateway pod IP`) used by the cloud router to push commands to the right pod;
* **active device session state** (the bulk of the keys);
* **sliding-window rate-limit windows** (Redis `ZSET` + Lua) and **CoAP idempotency keys** (`SET NX EX 250`) at the gateway edge;
* **Pub/Sub fan-out channels** that push state changes to WebFlux WebSocket pods;
* the **latest device state**, served to mobile apps when they resynchronize.

Durable data lived elsewhere: DynamoDB for latest state and mappings, Cassandra for event history, Aurora MySQL for relational data. **[Notes]**

The migration moved about **20 million Redis keys** to a new, sharded **Redis 6 Cluster** while serving about **15,000 peak requests per second**, with zero downtime. **[Notes]** Redis 6 brought:

* **multithreaded network I/O**, for faster socket handling under reconnect storms;
* **native TLS** and **ACLs**, enabling least-privilege users per service;
* **RESP3**, which unlocked client-side caching for the cloud router afterwards.

**[Notes]**

Native replication was rejected. It would force a `BGSAVE` fork on a live primary, which at this key count and TPS risked a memory spike and stall; and a Redis 3 cluster cannot be cross-replicated into a separately formed Redis 6 cluster. **[Notes + Established wording]** The team chose a **defensive 4-phase rollout**: **[Notes]**

| Phase | What happened |
| --- | --- |
| **0 · Setup** | Empty sharded Redis 6 deployed; memory headroom verified so the backfill could not cause OOM; migration feature flags injected into the application layer; monitoring in place before any traffic moved |
| **1 · Dual write** | Reads stayed on Redis 3. State changes on the Kafka topic were consumed by **two isolated consumer groups**: the existing group writes Redis 3, a new group writes Redis 6, each with its own retries and DLQ. Gateway-owned keys were mirrored to Redis 6 asynchronously (fire-and-forget) **[Established reconciliation]** |
| **2 · Async backfill with versioning** | An adjustable SCAN migrator copied historical keys in batches of 800–1000. Keys absent from Redis 6 were created with a pipelined set-if-not-exists (`SET … NX` with expiry); keys already present were newer by definition. Live writes carried timestamps so older data never overwrote newer |
| **3 · Read switch / canary** | A background validation worker compared both clusters (checksums, TTL behavior, p95). Reads moved in stages (10% → 25% → 50% → 100%) behind LaunchDarkly flags, with instant redirect back |
| **4 · Cutover** | Redis 6 became the authoritative cache cluster. Dual writes back to Redis 3 continued for 48 hours as an immediate fallback, then the old cluster was spun down |

**How correctness was guaranteed [Established]:** every writer follows one written rule.

* **The backfill never overwrites.** Strings use `SET key val NX PXAT <absolute expiry>`. That is a single atomic command; never `SETNX` followed by `EXPIRE`, whose second step can corrupt the TTL of a live key. Hashes and ZSETs use a single-key Lua "create-if-absent" script. Lua was already allowed on the platform, because the rate limiter used it.
* **Live writers overwrite only when newer.** The Redis 6 consumer group writes through a single-key Lua compare-and-set on the value's timestamp.
* **Deletes leave a short-lived tombstone in Redis 6** while the backfill runs, so a delayed backfill write cannot resurrect a deleted session or device.
* **Ephemeral keys are not backfilled.** Rate-limit windows, idempotency keys and registry entries live minutes or less. They are mirrored live from Phase 1, so Redis 6 is fully converged after one TTL.

**Validation result:** the worker's raw comparison reached **99.99% consistency**. **[Notes]** The remaining 0.01% resolved on re-check as in-flight events or keys expiring between the two reads, so **true parity was 100%** before reads moved. **[Established reconciliation]**

## 0.1 The one-minute answer

> Our SmartThings IoT backend ran on an old Redis 3 cluster: the connection registry that tells the cloud router which Vert.x gateway pod holds a device's TCP socket, about 20 million active session and state keys, plus rate limiting, CoAP idempotency keys and Pub/Sub fan-out. We needed Redis 6 for multithreaded I/O, native TLS and ACLs, and RESP3, without downtime at around 15K requests per second.

> Native replication was out: a full sync forces a fork on a live primary, and you can't replicate a Redis 3 cluster into a separately formed Redis 6 cluster. So we did a four-phase migration. First we stood up an empty Redis 6 cluster, verified memory headroom and put feature flags in the application layer. Then we dual-wrote: the Kafka state topic got a second, isolated consumer group writing Redis 6 with its own retries and DLQ, so a problem in the new cluster could never hurt the old one.

> Next an adjustable SCAN migrator backfilled the historical keys in batches of about a thousand. The key rule was that the backfill could only create keys that didn't exist yet, using `SET NX` with the absolute expiry. Anything already in Redis 6 came from a live event and was newer. Live writes carried timestamps and used a compare-and-set, so old data could never overwrite new.

> A validation worker compared checksums and TTLs. Once we had full parity after re-checks, we moved reads 10, 25, 50 and 100 percent with LaunchDarkly. Then Redis 6 became authoritative, and we kept writing to Redis 3 for 48 hours as a fallback before spinning it down. We moved about 20 million keys with zero downtime.

## 0.2 What this story is — and is not

* It **is** an application-driven migration between two separately provisioned Redis clusters, across **three major versions** (3 → 6).
* It is **not** native replication, `REPLICAOF`, or a rolling in-place node upgrade.
* It is **not** an RDB/AOF restore into production.
* It is **not** a database migration. Redis is the cache and ephemeral-state tier; DynamoDB, Cassandra and Aurora are the durable stores.
* It is **not** a claim that Kafka moved the historical data. Kafka carried live changes; the SCAN migrator copied history.
* It is **not** the p95 350 ms → 150 ms latency achievement, the 35% MTTR reduction, or the 25% throughput gain. Those are **separate** resume bullets; do not attribute them to the migration.
* When you say "Redis 6 became the source of truth", qualify it: Redis 6 became the **authoritative cache cluster**. DynamoDB stayed the system of record for device state.

## 0.3 Why this migration is harder than a minor-version move

| Factor | Consequence |
| --- | --- |
| Three-major-version gap (3 → 4 → 5 → 6) | Command, protocol (RESP2 → RESP3 negotiation), replication-semantics, config-name and RDB-format differences all have to be reviewed (Section 13) |
| Hot, latency-critical keys on the gateway path (rate limit, idempotency, registry) | These cannot go through Kafka; they need a separate, non-blocking mirror strategy |
| Pub/Sub is not data | Channels cannot be "copied"; subscribers and publishers must be switched |
| Lua scripts in production (rate limiter) | Scripts must be loaded on Redis 6, and their replication semantics changed between versions |
| No TLS/ACL → TLS + ACL | Every client needs new connection and auth config, and ACLs must not break any command in use |

## 0.4 This story vs the Redis 5.0 → 6.2 story (do not mix)

| Dimension | Redis 3 → 6 (this guide) | Redis 5.0 → 6.2 guide |
| --- | --- | --- |
| Services | Vert.x gateway + Spring Boot + WebFlux | Java/Vert.x OCF microservices |
| Durable stores | DynamoDB, Cassandra, Aurora MySQL | PostgreSQL, ScyllaDB |
| Keys / traffic | ~20M keys, ~15K peak RPS | ~30M keys / 50 GB, ~10K RPS |
| Dual-write shape | One topic, **two isolated consumer groups** + gateway mirror | Existing groups extended with a shared component |
| Backfill batch | 800–1000 keys | `COUNT 1000` |
| Canary | 10% → 25% → 50% → 100% | 1% → 10% → 50% → 100% |
| Validation | Background worker, checksums, 99.99% raw → 100% after re-check | Shadow reads, 48 h zero mismatches |
| Rollback window | 48 h dual write after cutover | 14 days |

---

# 1. Project facts and boundaries

| Area | Detail | Label |
| --- | --- | --- |
| Product context | Samsung SmartThings IoT backend | [Notes] |
| Edge | Vert.x/Netty gateway; CoAP over TCP/TLS; 100K+ persistent device sockets across ~20 pods | [Notes] |
| Business tier | Stateless Spring Boot microservices; Spring WebFlux for WebSockets | [Notes] |
| Messaging | Kafka; message key `device_uuid` for per-device ordering | [Notes] |
| Durable stores | DynamoDB (latest state, mappings), Cassandra (history), Aurora MySQL (relational) | [Notes] |
| Old Redis | Redis 3.x Cluster (3.2 assumed as the last 3.x line) | [Notes] version; minor [Established assumption] |
| New Redis | Redis 6.x Cluster, sharded; 6.2 assumed (needed for `SET … PXAT`) | [Notes] version; minor [Established assumption] |
| Topology (shard counts, node sizes) | Not recorded in notes | Section 1.2 |
| Redis roles | Connection registry, session state, latest-state cache, rate-limit ZSETs, idempotency keys, Pub/Sub fan-out | [Notes] |
| Key count | ~20 million keys | [Notes]; see 1.1 #1 on the 30M figure |
| Traffic | ~15,000 peak requests/sec | [Notes]; see 1.1 #1 on the 10K figure |
| Why migrate | Multithreaded I/O, native TLS, ACLs, RESP3 client-side caching | [Notes] |
| Rejected | `SLAVEOF`/`REPLICAOF` + promote (fork/BGSAVE risk, cross-cluster impossibility) | [Notes] + [Established wording] |
| Race identified | Backfill could overwrite newer live data (check-and-set race) | [Notes] |
| Phase 0 | Empty sharded Redis 6, memory headroom verified, feature flags in the app layer, monitoring first | [Notes] |
| Phase 1 | Reads on Redis 3; Kafka topic → two isolated consumer groups (Redis 3 writer, Redis 6 writer); Redis 6 group has retry backoff + DLQ | [Notes] |
| Gateway-owned keys | Mirrored to Redis 6 asynchronously (fire-and-forget) | [Notes] ("fire-and-forget async callback") + [Established] scope |
| Self-healing | Device heartbeats refresh session/registry state; missing ephemeral data heals over time | [Notes] |
| Phase 2 | Adjustable SCAN migrator, 800–1000 keys per batch, pipelined set-if-not-exists, timestamp versioning | [Notes] |
| Backfill write | `SET NX PXAT` (String); Lua create-if-absent (Hash/ZSET) | [Established] |
| Live write guard | Lua single-key compare-and-set on timestamp (Redis 6 group) | [Established] |
| Deletes | Tombstones in Redis 6 during the backfill window | [Established] |
| Phase 3 | Validation worker (checksums, TTL behavior, p95 vs legacy); staged read shift 10 → 25 → 50% (→ 100%); LaunchDarkly; instant rollback | [Notes] |
| Validation result | 99.99% raw consistency; 100% after re-check classification | [Notes] + [Established] |
| Phase 4 | Redis 6 authoritative; Redis 3 dual write kept 48 h; old cluster spun down | [Notes] |
| Security | TLS in transit; ACL users per service (gateway write-scoped, router read-mostly) | [Notes] + [Established] refinements |
| Post-migration | RESP3 client tracking for the router's connection-registry lookups | [Notes]; delivered as a separate change [Established] |
| Observability | Datadog: consumer lag, Redis p99, active TCP connections, checksums, p95 | [Notes] |
| Downtime | Zero | [Notes] |

## 1.1 Resolution register — gaps and contradictions in the notes, now closed

| # | Gap / contradiction in notes | Established resolution | Detail |
| --- | --- | --- | --- |
| 1 | Notes say **20M keys at 15K peak RPS** (resume bullet, interview Q) and also **"30 million keys and 10,000 TPS"** (migration notes) | Use **~20M keys, ~15K peak RPS** consistently, because it appears in two sources including your resume line. If asked about 30M: "about 20 million at the time we migrated; it had been estimated higher before cleanup." Never quote both | 12.1 |
| 2 | "Kafka two consumer groups" vs "fire-and-forget async callback to the new cluster" | **Both, for different keys.** State/session changes flow through Kafka (two isolated consumer groups). Gateway-owned hot-path keys (registry, idempotency) are written by the Vert.x gateway itself and mirrored to Redis 6 with a non-blocking fire-and-forget call | 6.1–6.3 |
| 3 | "99.99% consistency" vs "100% data parity" | Raw comparison 99.99%. The 0.01% classified on re-check as `TRANSIENT_LAG` (event in flight to the Redis 6 group) or `EXPIRED_BETWEEN_READS`. **True mismatches: 0** | 10.2 |
| 4 | "Replication commands incompatible" | Accurate wording: in cluster mode a node cannot `REPLICAOF` an external master, and mixing 3.x and 6.x nodes in one cluster to fail over across the gap was unsupported and unsafe. Full sync also forks a live primary (`BGSAVE`). Do **not** say Redis 6 "can't read" Redis 3 data; it can load RDB v7 | 7.0 |
| 5 | "Pipelined `SETNX`" | `SETNX` cannot set an expiry, and a separate `EXPIRE` after a failed `SETNX` would change a **live** key's TTL. Used instead: `SET key val NX PXAT expireAt` (atomic). Hashes/ZSETs use a Lua create-if-absent script | 8.4, 9.4 |
| 6 | Atomicity of "timestamp versioning" | Redis 6 consumer group uses a single-key **Lua CAS** script (`EVALSHA`): compare stored `ts`, write only if newer. Lua was already permitted (rate limiter). Fallback without Lua: `WATCH`/`MULTI`/`EXEC` | 7.5 |
| 7 | Delete vs backfill | Tombstone value at the key in Redis 6 (24 h TTL) while the backfill runs; the backfill's `NX` fails on it; plus a reverse orphan pass | 9.3 |
| 8 | Gateway ACL "can only execute `ZADD` and `HSET`" | The gateway also needs the rate-limit script (`EVALSHA`), `ZREMRANGEBYSCORE`/`ZCARD`, `SET` (idempotency), `EXPIRE`, `PING`. Exact minimal set in 4.6. Redis 6 checks commands **inside** Lua scripts against the caller's ACL | 4.6 |
| 9 | "Router is strictly read-only" | The router also deletes a stale `pod_ip` after a gRPC `UNAVAILABLE` (Project Questions). Its user is **read-mostly**: `HGET`/`HGETALL` plus a conditional delete on `conn:*` only | 4.6 |
| 10 | Phase 3 mixes "read shifted 10→25→50%" with "only surfaced reads from v3" | Two sub-stages. **3a shadow:** a mirrored share of reads (10 → 25 → 50%) was compared, with only Redis 3 surfaced. **3b live canary:** reads actually served by Redis 6 at 10 → 25 → 50 → 100%, sticky per device | 10.1, 10.4 |
| 11 | Rate-limit windows and idempotency keys across cutover | **Idempotency keys mirrored** from Phase 1, so Redis 6 holds the full 250 s history long before cutover and there are no duplicate commands. **Rate-limit windows not mirrored:** at worst one window of leniency per device at its cutover moment, covered by the gateway's Caffeine L1 blocklist; saves doubling hot-path writes | 3.5, 6.3 |
| 12 | Pub/Sub not covered | WebFlux pods **dual-subscribe**, deduplicating by `event_id`; publishers are flag-switched from Redis 3 to Redis 6; then Redis 3 subscriptions are dropped. Mobile apps re-fetch state on reconnect, so a lost message is self-healing | 6.4 |
| 13 | Lua script migration | Scripts loaded on every Redis 6 primary at deploy time (clients also fall back from `NOSCRIPT` to `EVAL`). Replication semantics reviewed: Redis 5+ replicates script **effects** by default, so scripts calling `TIME` are safe without `redis.replicate_commands()` | 13.2 |
| 14 | "I guaranteed no OOM in Phase 2" — how | Dataset measured from an RDB produced on a **replica** (never the primary) with an offline memory analyzer, plus `INFO memory` per primary. New cluster sized for peak ≤ 70% of `maxmemory`; `evicted_keys` monitored at 0 | 4.5 |
| 15 | Where the new consumer group starts reading | Created **before** the backfill starts, with offsets reset to a timestamp just before Phase 1 (`kafka-consumer-groups --reset-offsets --to-datetime`). Every change after that point reaches Redis 6 | 6.2 |
| 16 | "Redis 6 becomes the source of truth" | Redis 6 becomes the authoritative **cache** cluster: write primacy flips to it. DynamoDB/Cassandra/Aurora remain systems of record | 10.7 |
| 17 | Who uses which client | Vert.x gateway: `vertx-redis-client`. Spring Boot services: Lettuce via Spring Data Redis (Boot's default). Migrator and validator: Lettuce. Redis 3 connections pinned to RESP2 (protocol negotiation off) | 5.3 |
| 18 | 48-hour rollback window — enough? | Yes for this data: everything in Redis is ephemeral or rebuildable and refreshed by heartbeats. 48 h covers two daily peaks. Any later rollback would be a rebuild from DynamoDB plus heartbeats, not a flag | 10.8 |

## 1.2 Items only you can supply

* Shard and replica counts and node sizes of both clusters (keep vague if unsure: "a sharded Redis 6 cluster with more headroom").
* Hosting model (self-managed on EC2 vs managed service).
* Team size and the exact split of work.
* Exact Redis 6 minor version. If it was 6.0, use `SET … NX PX <remaining>` computed at send time instead of `PXAT` (Section 8.7).
* Literal topic, group, flag and key names. Use the sanitized ones here.
* Calendar duration of each phase.

---

# 2. SmartThings IoT backend context

The SmartThings Platform Atlas (`SmartThings-Material/Claude Reference/07_SmartThings_Platform_Atlas.md`) is a public-source field guide. It reports Redis and Memcached as cache tiers, Kafka with per-device-key ordering, LaunchDarkly, resilience4j, Datadog, and "zero-downtime database migrations" as platform practice. Use it for context only.

## 2.1 End-to-end architecture (from your notes)

```
 [IoT devices] --CoAP/TCP/TLS--> [ Cloud LB ] --> [ Vert.x gateway pods (~20) ]
   (persistent tunnels,                             | 100K+ sockets
    app-level OCF pings)                            | rate limit (Redis ZSET + Lua)
                                                    | idempotency (SET NX EX 250)
                                                    | registry: conn:{uuid} -> pod_ip
                                                    v
                                            [ Kafka: key = device_uuid ]
                                                    |
                                                    v
                                     [ Spring Boot consumers (stateless) ]
                                       |               |               |
                                       v               v               v
                                  DynamoDB        Cassandra        Redis (session /
                                  latest state    history          latest state)
                                                                       |
                                                    PUBLISH user_events:shard_n
                                                                       v
                                                       [ Spring WebFlux pods ] --WS--> [ Mobile app ]

 Egress: [ Mobile ] -HTTP POST-> [ Spring API ] -> 202 Accepted
         [ Cloud router ] -- HGET conn:{uuid} pod_ip --> Redis
                          -- gRPC ForwardCommand ----> exact Vert.x pod
```

## 2.2 Why Redis was central

| Function | Why Redis | What breaks if Redis is wrong |
| --- | --- | --- |
| Connection registry | O(1) `device_uuid → pod_ip` lookup for every cloud-to-device command | Commands routed to the wrong or a dead pod |
| Session state | Hot per-device session data read on every message | Devices forced to re-authenticate (reconnect storm) |
| Rate limiting | Global sliding window across 20 gateway pods | Hot partitions in Kafka, DDoS exposure |
| Idempotency | Deduplicate CoAP CON retries (up to 4) for 250 s | Duplicate commands executed |
| Pub/Sub fan-out | Push state changes to the WebFlux pods holding the user's WebSocket | UI misses real-time updates (self-heals on reconnect) |
| Latest-state cache | Fast resync read when a WebSocket re-establishes | Slower resync (falls back to DynamoDB) |

## 2.3 What OCF/CoAP has to do with the migration

Nothing on the device side. Device firmware, CoAP, OCF batch interfaces and TLS to the gateway were unchanged. The migration happened entirely behind the gateway and the services.

> The devices never noticed. The protocol edge stayed exactly the same; we swapped the Redis tier underneath the gateway and the Spring services.

---

# 3. What data Redis held, and what was migrated

## 3.1 Key examples **[Illustrative]**

```
conn:{device_uuid}                Hash   pod_ip, channel_id, connected_at, ts      TTL ~300s, refreshed by heartbeat
session:{device_uuid}             String JSON session state + ts                    TTL (hours)
state:{device_uuid}               String JSON latest state + ts (cache of DynamoDB) TTL or persistent
rl:{device_uuid}                  ZSET   request timestamps (sliding window)        TTL = window
idem:{device_uuid}:{message_id}   String "1"                                        EX 250 (CoAP exchange lifetime)
user_events:shard_{1..50}         Pub/Sub channel (no stored data)
```

Example session value:

```json
{
  "deviceUuid": "9b2b3c0e-...",
  "status": "CONNECTED",
  "gatewayPod": "gw-7",
  "lastHeartbeat": 1794260000123,
  "ts": 1794260000123
}
```

## 3.2 TTL semantics

| `PTTL` | Meaning | Migration action |
| --- | --- | --- |
| > 0 | Remaining ms | `expireAt = readTimeMs + pttl`; write `PXAT expireAt` / `PEXPIREAT` |
| `-1` | No expiry | Write persistent |
| `-2` | Gone | Skip; never recreate |
| `0 < pttl < 60000` | Near expiry | Skip **[Established]** |

Redis 3.x already returns `-2` for missing keys (behavior since 2.8), so the classification works on the source.

## 3.3 Keyspace inventory and migration decision **[Established]**

Industry rule: an **allowlist** of keyspaces to migrate, plus an explicit strategy for everything else.

| Keyspace | Type | Lifetime | Writer | Durable source | Strategy | Why |
| --- | --- | --- | --- | --- | --- | --- |
| `session:*` | String | Hours | Spring consumers (Kafka) | Rebuildable from DynamoDB + heartbeats | **Backfill + Kafka dual write** | Bulk of the 20M; a cold start would force a re-auth storm |
| `state:*` | String | Long | Spring consumers (Kafka) | DynamoDB | **Backfill + Kafka dual write** | Hot resync path must be warm |
| `conn:*` | Hash | ~300 s | Vert.x gateway | None (live sockets) | **Mirror only, no backfill** | Converges within one TTL/heartbeat after the mirror starts |
| `idem:*` | String | 250 s | Vert.x gateway | None | **Mirror only** | Full history in Redis 6 after 250 s; prevents duplicate commands after cutover |
| `rl:*` | ZSET | ≤ window | Vert.x gateway (Lua) | None | **Neither: start fresh at per-device cutover** | At most one window of leniency; L1 blocklist covers abuse; avoids doubling hot-path writes |
| `user_events:*` | Pub/Sub | — | Spring consumers | — | **Dual-subscribe, switch publishers** | Channels hold no data |
| Anything else | — | — | — | — | **Excluded by default** | Allowlist safety |

**The ephemeral-key rule:** a key whose TTL is shorter than the time between "mirror enabled" and "cutover" needs no backfill. After one TTL, every live key in the old cluster has been rewritten in the new one.

---

# 4. Why Redis 6, infrastructure and security

## 4.1 Need of migration **[Notes]**

**Performance and resilience: multithreaded I/O.** Redis 3 is single-threaded for both command execution and network I/O. Redis 6 adds optional threaded I/O (`io-threads`) that parallelizes socket reads/writes and protocol parsing, while command execution stays single-threaded and atomic. During reconnect storms, when thousands of devices hit the gateway and the gateway hits Redis, network I/O is exactly the bottleneck.

> Precise wording: I/O threads parallelize socket handling, not command execution. The gain depends on `io-threads` being enabled and tuned, so say "we enabled I/O threading", not "Redis 6 is multithreaded".

**Enterprise security: native TLS and ACLs.** Redis 3 had no native TLS (it needed stunnel or network isolation) and only a single shared `requirepass`. Redis 6 adds TLS (including the cluster bus and replication) and ACL users with command, key and (in 6.2) Pub/Sub-channel restrictions. Device UUIDs and session data became encrypted in transit, and each service got only the commands it needs.

**Egress acceleration: RESP3 and client-side caching.** Redis 6's RESP3 protocol supports server-assisted client-side caching (`CLIENT TRACKING`). The cloud router can keep `device_uuid → pod_ip` mappings in JVM memory, and Redis pushes an invalidation only when a mapping actually changes. A ~2 ms network lookup becomes a ~0.1 ms local read. **[Notes; values Illustrative]**

> Sequencing [Established]: RESP3 and client tracking were enabled **after** the cutover, as a separate change. During the migration every client stayed on RESP2, to change one thing at a time.

**Support and patching [Established]:** Redis 3.x had long been out of support, with no security fixes. Staying on it was a growing security liability, independent of features.

## 4.2 Topology

```
OLD: Redis 3.x Cluster                    NEW: Redis 6.x Cluster
+---------------------------+             +---------------------------+
| N primaries + replicas    |             | M primaries + replicas    |
| no TLS, requirepass       |             | TLS (clients + bus)       |
| RESP2 only                |             | ACL users per service     |
| single-threaded I/O       |             | io-threads enabled        |
+---------------------------+             | RESP2 during migration,   |
                                          | RESP3 after               |
                                          +---------------------------+
16,384 hash slots split across primaries in both clusters
```

N and M are not in the notes (Section 1.2). If asked: "the new cluster was sharded with more headroom; IT sized it from the memory analysis I did in Phase 0."

## 4.3 Redis Cluster fundamentals (both versions)

* 16,384 hash slots; `CRC16(key) mod 16384` (or the hash tag only).
* Clients follow `MOVED` / `ASK`; topology is discovered from seed nodes.
* Replication is asynchronous.
* DB 0 only.
* Multi-key commands, transactions and Lua scripts need all keys in the **same slot**. Every script in this design touches one key.
* `SCAN`, `DBSIZE`, `INFO` and `SCRIPT LOAD` are **per node**.
* Redis 3.x cluster tooling was `redis-trib.rb`; Redis 5+ uses `redis-cli --cluster` (which can also query 3.x nodes for info).

## 4.4 Hosting boundary

Describe the clusters as provisioned by the infrastructure/DevOps side, with the application team owning the migration logic, unless you personally operated them. **[Established default]**

## 4.5 Phase 0 capacity guarantee — "no OOM during backfill" **[Notes + Established method]**

Redis 3.x lacks `MEMORY USAGE` (added in 4.0), so the dataset was measured differently:

1. **RDB from a replica, never the primary.** Trigger `BGSAVE` on a **replica** off-peak; the fork happens on a node serving no writes. Copy the RDB off-box.
2. **Offline memory analysis** of the RDB with an RDB memory-report tool: bytes per key prefix, type and encoding.
3. Cross-check against `INFO memory` (`used_memory`, `used_memory_rss`, `mem_fragmentation_ratio`) on every primary, and `redis-cli --bigkeys` for outliers.
4. Size the target: **[Illustrative]**

```
Dataset of migrated keyspaces (from analysis)        D GB
+ fragmentation allowance (x1.2–1.5)
+ replication / client output buffers (+10%)
+ growth during migration (mirrored ephemeral keys, tombstones) (+5%)
Target: peak used_memory <= 70% of maxmemory per primary
=> maxmemory per primary >= (D x 1.5 x 1.15) / (M primaries x 0.7)
```

5. Set `maxmemory-policy` identical to Redis 3. Alert on any `evicted_keys` increase: evictions during backfill would create false mismatches and silently lose sessions.

## 4.6 Security: TLS and least-privilege ACLs **[Notes + Established]**

**TLS:** `tls-port`, `tls-cluster yes`, `tls-replication yes`; CA truststore distributed to all clients; plaintext port disabled once all clients have migrated.

**ACL users:**

| User | Used by | Commands (sketch) | Keys / channels |
| --- | --- | --- | --- |
| `gw-edge` | Vert.x gateway | `+evalsha +eval +zadd +zremrangebyscore +zcard +expire +pexpire +set +get +hset +hget +del +ping` | `~conn:* ~rl:* ~idem:* ~session:*` (read) |
| `router-rm` | Spring cloud router | `+hget +hgetall +evalsha +ping +hello +client\|tracking` (conditional delete runs inside a script) | `~conn:*` |
| `state-writer` | Spring Kafka consumers | `+get +set +evalsha +pexpireat +del +publish +ping` | `~session:* ~state:*` `&user_events:*` |
| `ws-sub` | WebFlux pods | `+subscribe +psubscribe +unsubscribe +ping` | `&user_events:*` |
| `migrator` | Backfill utility | `+set +evalsha +script\|load +exists +ping +cluster\|nodes +cluster\|slots` | `~session:* ~state:*` |
| `validator` | Validation worker | `+get +hgetall +zrange +pttl +type +scan +dbsize +info +cluster\|nodes` | `~*` read |
| `default` | — | **disabled** (`user default off`) | — |

Notes:

* Redis 6 evaluates commands called **inside** Lua scripts against the calling user's ACL, so the gateway user needs the `ZSET` commands its rate-limit script calls, not just `EVALSHA`.
* Channel permissions (`&pattern`) exist from Redis 6.2. On 6.0, Pub/Sub channels are unrestricted.
* The Redis 3 side has no ACLs: migrator and validator used the existing password, with read-only commands only.

---

# 5. Client architecture

## 5.1 Who talks to Redis

```
 Vert.x gateway pods ---------- vertx-redis-client ----------+
   rate limit / idempotency / registry (+ fire-and-forget    |
   mirror to Redis 6)                                        |
                                                             |
 Spring Boot services --------- Lettuce (Spring Data Redis) -+--> Redis 3 (RESP2, no TLS)
   router (registry reads), APIs (state reads),              |
   consumers (session/state writes, PUBLISH)                 +--> Redis 6 (TLS, ACL)
                                                             |
 WebFlux pods ----------------- Lettuce reactive Pub/Sub ----+
 Backfill utility / validator - Lettuce (reactive, per node) +
```

## 5.2 Migration components added **[Established]**

| Component | Where | Responsibility |
| --- | --- | --- |
| `RedisRoutingConnectionFactory` | Spring Boot shared library | Two `LettuceConnectionFactory` beans; LaunchDarkly picks one per device for reads |
| `V6StateWriter` (new consumer group) | Spring Boot consumer service | Lua CAS writes to Redis 6; tombstones; retry + DLQ |
| `EdgeMirror` | Vert.x gateway | Non-blocking fire-and-forget mirror of `conn:*` and `idem:*` writes to Redis 6; bounded in-flight; drops on saturation |
| `DualSubscriber` | WebFlux | Subscribes to both clusters; deduplicates by `event_id` |
| `PublisherSwitch` | Spring consumers | Flag-controlled target for `PUBLISH` |
| Backfill migrator | Standalone Lettuce app | Per-node SCAN, create-only writes, checkpoints, throttle |
| Validation worker | Standalone Lettuce app | Sampled comparison (checksum + TTL), classification, Datadog metrics |

## 5.3 Configuration sketches **[Illustrative]**

**Vert.x gateway (Vert.x 4.x): two clients, Redis 3 without protocol negotiation:**

```java
Redis v3 = Redis.createClient(vertx, new RedisOptions()
    .setType(RedisClientType.CLUSTER)
    .addConnectionString("redis://:" + v3Pwd + "@redis3-a:6379")
    .setProtocolNegotiation(false)          // Redis 3 has no HELLO; stay on RESP2
    .setMaxPoolSize(32).setMaxPoolWaiting(256));

Redis v6 = Redis.createClient(vertx, new RedisOptions()
    .setType(RedisClientType.CLUSTER)
    .addConnectionString("rediss://gw-edge:" + v6Pwd + "@redis6-a:6379")
    .setProtocolNegotiation(false)          // RESP2 during migration
    .setMaxPoolSize(16).setMaxPoolWaiting(128)   // mirror pool kept small on purpose
    .setNetClientOptions(new NetClientOptions().setSsl(true)
        .setTrustOptions(new PfxOptions().setPath(truststore).setPassword(tsPwd))));
```

**Spring Boot: two connection factories, routing per device:**

```java
@Bean LettuceConnectionFactory redis3Factory() {
    var cluster = new RedisClusterConfiguration(List.of("redis3-a:6379", "redis3-b:6379"));
    cluster.setPassword(v3Pwd);
    var client = LettuceClientConfiguration.builder()
        .clientOptions(ClusterClientOptions.builder()
            .protocolVersion(ProtocolVersion.RESP2)          // Redis 3: no HELLO
            .topologyRefreshOptions(refresh()).build())
        .commandTimeout(Duration.ofMillis(500)).build();
    return new LettuceConnectionFactory(cluster, client);
}

@Bean LettuceConnectionFactory redis6Factory() {
    var cluster = new RedisClusterConfiguration(List.of("redis6-a:6379", "redis6-b:6379"));
    cluster.setUsername("state-writer");
    cluster.setPassword(v6Pwd);
    var client = LettuceClientConfiguration.builder()
        .useSsl().and()
        .clientOptions(ClusterClientOptions.builder()
            .protocolVersion(ProtocolVersion.RESP2)          // RESP3 later
            .topologyRefreshOptions(refresh()).build())
        .commandTimeout(Duration.ofMillis(500)).build();
    return new LettuceConnectionFactory(cluster, client);
}
```

## 5.4 Event-loop discipline at the gateway

* The mirror call to Redis 6 is **never awaited** on the device path. It is sent asynchronously and its result is only counted.
* A **bounded in-flight counter** (e.g. 2,000 per pod): if Redis 6 slows down, mirror writes are dropped and counted rather than queued. Hot-path latency and memory are protected; the dropped `conn:*` entries self-heal at the next heartbeat (Section 6.3).
* Heavy work stays off the event loop, consistent with the gateway's existing design (async `vertx-redis-client`, no blocking calls).

---

# 6. Write paths during the migration

There were **three** distinct write paths. Each needed its own strategy. **[Notes + Established]**

```
                 (A) KAFKA PATH                      (B) EDGE PATH               (C) PUB/SUB PATH
     state/session changes                   gateway-owned hot keys        real-time fan-out
                 |                                      |                          |
      Kafka topic (key=device_uuid)            Vert.x gateway               Spring consumer PUBLISH
           /                \                   /            \                 /          \
  group: redis3-writer  group: redis6-writer  Redis 3      Redis 6       Redis 3       Redis 6
  (existing)            (NEW, isolated)       (sync,       (async        (until switch) (after switch)
       |                      |               authoritative) fire&forget)      \          /
    Redis 3                Redis 6                                         WebFlux dual-subscribe
                                                                              (dedupe event_id)
```

## 6.1 (A) Kafka path: two isolated consumer groups **[Notes]**

* State changes are published once to the state topic, keyed by `device_uuid`, by unchanged producers.
* The **existing** group `redis3-writer` keeps writing Redis 3 exactly as before.
* A **new** group `redis6-writer` consumes the same topic independently and writes Redis 6.
* Isolation: each group has its own offsets, lag, retries and DLQ. If Redis 6 is slow or down, only `redis6-writer` lags and retries; Redis 3 and production reads are untouched.

> "By executing the v6 write asynchronously via Kafka with separate error tracking, we isolated the blast radius. We could test the new cluster under real traffic without turning a failure in the new environment into a failure for the existing system." **[Notes]**

**Trade-off:** the two groups progress independently, so Redis 6 may trail Redis 3 by the `redis6-writer` lag. That is fine while reads are on Redis 3, and it becomes a **cutover gate**: `redis6-writer` lag ≈ 0 before any read moves (Section 10.4).

## 6.2 Starting the new consumer group correctly **[Established]**

The new group must start from a point **before the backfill begins**, so no change can fall into the gap between "already scanned" and "not yet consumed".

```bash
# [Illustrative] create offsets for the new group at a time T0 just before Phase 1
kafka-consumer-groups --bootstrap-server $BROKERS --group redis6-writer \
  --topic device-state-changes --reset-offsets --to-datetime 2026-01-10T00:00:00.000 --execute
```

Order of operations: **T0 offsets set → `redis6-writer` running and caught up → tombstones on → backfill starts.** Kafka retention must comfortably exceed the longest Redis 6 outage you would tolerate during the migration (e.g. ≥ 3 days), so the group can always catch up.

## 6.3 (B) Edge path: gateway-owned keys **[Notes "fire-and-forget" + Established scope]**

The registry and idempotency keys are written by the Vert.x gateway on the device hot path. They cannot wait for Kafka.

| Key | Authoritative write (pre-cutover) | Mirror to Redis 6 | Self-healing |
| --- | --- | --- | --- |
| `conn:{uuid}` | `HSET` + `EXPIRE` on Redis 3 at connect | Fire-and-forget `HSET` + `EXPIRE` | **Every heartbeat re-asserts the full entry on Redis 6** (`HSET` + `EXPIRE`, not just `EXPIRE`), so a dropped mirror write heals within one heartbeat interval |
| `idem:{uuid}:{msgId}` | `SET NX EX 250` on Redis 3; its result decides duplicate vs new | Fire-and-forget `SET … EX 250` | Converged after 250 s |
| `rl:{uuid}` | Lua sliding window on Redis 3 | **Not mirrored** (decision 1.1 #11) | Fresh window at the device's cutover |

**Mirror rules:**

* Never awaited; bounded in flight; dropped (and counted) under pressure.
* Cross-pod race on reconnect (old pod's cleanup vs new pod's registration) is handled the same way on both clusters: cleanup uses a **compare-and-delete** script (`DEL` only if `pod_ip` is still mine), so an old pod cannot erase a new registration.
* Metrics: `edge.mirror{key_type,result=ok|dropped|error}`.

**Cutover of edge keys (Phase 3b/4):** the LaunchDarkly flag flips the **authoritative** cluster per device (sticky by `device_uuid`). The gateway then decides idempotency on Redis 6, which already holds the last 250 s of keys, runs the rate-limit script on Redis 6, and mirrors back to Redis 3 for the 48 h fallback.

## 6.4 (C) Pub/Sub path **[Established]**

Pub/Sub channels carry no data, so there is nothing to backfill. The problem is purely who is subscribed where.

1. **Dual-subscribe:** WebFlux pods subscribe to their `user_events:shard_n` channels on **both** clusters. Every message carries an `event_id`, and a small in-memory dedupe cache (60 s TTL) drops the second copy.
2. **Switch publishers:** the Spring consumers' `PublisherSwitch` flag moves `PUBLISH` from Redis 3 to Redis 6. Subscribers see no gap because they listen on both.
3. **Drop Redis 3 subscriptions** after the publisher switch has been stable for 24 h.
4. Safety net: Pub/Sub is fire-and-forget anyway. The mobile app re-fetches state with an HTTP GET whenever its WebSocket reconnects, so a lost message self-heals. **[Notes]**

> Scaling note: in Redis Cluster ≤ 6, `PUBLISH` is broadcast to every node over the cluster bus regardless of the application-level channel sharding. Redis 7's sharded Pub/Sub (`SPUBLISH`) removes that. It is a good "what next" answer, but it is not part of this migration.

## 6.5 Kafka consumer configuration and error handling **[Notes taxonomy + Established]**

The Redis 6 writer is a Spring Kafka listener:

```java
// [Illustrative]
@Bean DefaultErrorHandler redis6ErrorHandler(KafkaTemplate<String, byte[]> dlqTemplate) {
    var recoverer = new DeadLetterPublishingRecoverer(dlqTemplate,
        (rec, ex) -> new TopicPartition("device-state-changes.redis6.DLT", rec.partition()));
    var backoff = new ExponentialBackOffWithMaxRetries(5);
    backoff.setInitialInterval(100);  backoff.setMultiplier(2.0);  backoff.setMaxInterval(5_000);
    var handler = new DefaultErrorHandler(recoverer, backoff);
    handler.addNotRetryableExceptions(JsonParseException.class, SchemaViolationException.class);
    return handler;
}
```

```properties
spring.kafka.consumer.group-id=redis6-writer
spring.kafka.consumer.enable-auto-commit=false
spring.kafka.listener.ack-mode=RECORD
spring.kafka.consumer.max-poll-records=500
spring.kafka.producer.acks=all
spring.kafka.producer.properties.enable.idempotence=true
```

| Class | Examples | Action |
| --- | --- | --- |
| Transient | Timeout, connection reset, `CLUSTERDOWN`, `TRYAGAIN`, `LOADING` | Exponential backoff 100 ms → 5 s, 5 retries; offset not committed while retrying |
| Poison pill | Unparseable payload, schema violation | Straight to `….redis6.DLT` (acks=all); offset committed **after** the DLT write is acknowledged (`DeadLetterPublishingRecoverer` semantics) |
| Systemic | `NOAUTH`, `NOPERM`, TLS failure, every record failing | Pause the container (`KafkaListenerEndpointRegistry` / circuit breaker), page on-call. **Never drain systemic failures into the DLT** |

Delivery semantics: **at-least-once** per group. Replays are idempotent because the Lua CAS skips equal or older timestamps.

## 6.6 Ordering

Keying by `device_uuid` keeps one device's events in order within the topic, and each group processes a partition sequentially. Ordering is per partition, not global, and the backfill is not in Kafka at all. Correctness against the backfill therefore comes from the write rules in Section 9, not from Kafka ordering.

---

# 7. Live dual write in detail

## 7.0 Approaches rejected **[Notes + Established]**

| Approach | Why rejected |
| --- | --- |
| `SLAVEOF`/`REPLICAOF` the new cluster to the old, then promote | A cluster-mode node cannot replicate an external master. Joining 6.x nodes into the 3.x cluster to fail over across three major versions was unsupported, because cluster-bus and replication protocol had changed. A full resync forks the primary for `BGSAVE`: at ~20M keys and 15K RPS, copy-on-write memory spikes and fork latency risked stalling or crashing the live cluster **[Notes]** |
| RDB restore into Redis 6 | Point-in-time, so it misses changes after the snapshot and still needs a catch-up mechanism. It also copies ephemeral junk, and loading into a live cluster means downtime |
| Simple dual write + naïve copy script | The backfill would overwrite newer live data: the check-and-set race found in design **[Notes]** |
| Cold switch | The device fleet would re-authenticate en masse: a self-inflicted reconnect storm |
| **Chosen:** 4-phase rollout with Kafka groups, edge mirror, versioned create-only backfill, validation, canary | Isolated blast radius, resumable, rollback is a flag |

## 7.1 Before migration

```
Kafka -> redis3-writer -> Redis 3        Gateway -> Redis 3 (registry, idem, rl)
Reads: services, router, gateway -> Redis 3      Pub/Sub on Redis 3
```

## 7.2 During Phases 1–3a

```
Kafka --+--> redis3-writer --> Redis 3   (authoritative)
        +--> redis6-writer --> Redis 6   (Lua CAS, tombstones, DLQ)

Gateway --> Redis 3 (authoritative) --(fire-and-forget mirror: conn, idem)--> Redis 6
Reads   --> Redis 3 only (plus shadow comparisons)
Pub/Sub --> published on Redis 3, WebFlux subscribed to both
```

## 7.3 Why reads stayed on Redis 3

* Proven in production.
* Redis 6 was being filled and validated in parallel.
* Any defect in Redis 6 could not reach users.
* Spring Boot services held the flags, so if Redis 6 struggled they could time out or drop the async write, or flip back to legacy routing, without touching the edge. **[Notes]**

## 7.4 Write primacy **[Established]**

| Phase | Authoritative (must succeed) | Secondary (best effort, self-healing/DLQ) |
| --- | --- | --- |
| 1 – 3a | Redis 3 | Redis 6 |
| 3b canary | Per device: the cluster the device's flag bucket points to | The other |
| 4 (48 h) | Redis 6 | Redis 3 (`redis3-writer` keeps running; edge mirrors back to Redis 3) |
| After spin-down | Redis 6 | — |

## 7.5 Guarded write primitives (Redis 6 side) **[Established]**

Lua was already part of the platform (the rate limiter), so the guards are single-key Lua scripts: one round trip, atomic, cluster-safe.

**(a) Versioned upsert (String), used by `redis6-writer`:**

```lua
-- KEYS[1] = key ; ARGV[1] = new JSON ; ARGV[2] = new ts (ms) ; ARGV[3] = ttl ms (0 = none)
local cur = redis.call('GET', KEYS[1])
if cur then
  local ok, obj = pcall(cjson.decode, cur)
  if ok and obj.ts and tonumber(obj.ts) >= tonumber(ARGV[2]) then
    return 0                                  -- stale or duplicate: skip
  end
end
if tonumber(ARGV[3]) > 0 then
  redis.call('SET', KEYS[1], ARGV[1], 'PX', ARGV[3])
else
  redis.call('SET', KEYS[1], ARGV[1])
end
return 1
```

* Tombstones are JSON with `ts` too, so the same comparison makes an older event lose to a newer delete.
* Equal `ts` is treated as a duplicate, so at-least-once replays are no-ops.
* Without Lua the equivalent is `WATCH` → `GET` → compare → `MULTI`/`SET`/`EXEC` (retry on abort).

**(b) Delete, used by `redis6-writer`:**

| Window | Redis 6 action |
| --- | --- |
| Backfill running (`redis6-tombstones=true`) | `SET key {"__tombstone":true,"ts":T} PX 86400000`, via the same CAS so an older delete cannot erase a newer value |
| After backfill and reconciliation | Plain `DEL` (also through CAS-aware logic) |

**(c) Compare-and-delete (registry cleanup), both clusters:**

```lua
-- KEYS[1] = conn:{uuid} ; ARGV[1] = my pod_ip
if redis.call('HGET', KEYS[1], 'pod_ip') == ARGV[1] then
  return redis.call('DEL', KEYS[1])
end
return 0
```

**Script deployment:** `SCRIPT LOAD` on every Redis 6 primary at deploy. Clients use `EVALSHA` and fall back to `EVAL` on `NOSCRIPT` (for example after a failover to a replica that never loaded the script).

## 7.6 Asynchrony trade-off

Redis 6 can trail Redis 3 by the `redis6-writer` lag (Kafka path) or by a dropped mirror write until the next heartbeat (edge path). That is acceptable because reads stay on Redis 3 until validation passes. The validation worker re-checks before counting a difference, so lag is not mistaken for corruption.

## 7.7 Self-healing property **[Notes]**

> "The data being migrated is ephemeral. Because IoT devices periodically send heartbeat pings to refresh their session state, the devices naturally heal any missing data in the cache over time."

This is a safety net, **not** the primary mechanism. Quiet devices may not heartbeat often enough before cutover, and `state:*` is not heartbeat-driven. That is why the backfill exists.

---

# 8. Phase 2 — async backfill with versioning

## 8.1 Why a backfill

Kafka and the edge mirror only carry changes made after Phase 1 started. The ~20M existing session and state keys had to be copied, or cutover would trigger mass re-authentication and cold resync reads. **[Notes]**

## 8.2 Adjustable SCAN migrator **[Notes]**

* Processes keys in **batches of 800–1000**. "Adjustable" means the batch size and rate are tunable at runtime by flag/config.
* Runs **per primary**: `SCAN` is per node in Redis Cluster, so the migrator discovers Redis 3 primaries (`CLUSTER NODES`, flag `master`) and runs one reactive pipeline per primary.
* Filters keys **client-side** against the allowlist (`session:*`, `state:*`). `MATCH` would not reduce server work and would need one pass per pattern.

```
Redis 3 Cluster                                     Redis 6 Cluster
 P1  P2 ... PN   (SCAN per primary, COUNT 800–1000)   P1 ... PM
  \   |   /
   pipeline per primary (Lettuce reactive)
   SCAN -> filter allowlist -> TYPE / GET|HGETALL|ZRANGE WITHSCORES / PTTL
        -> skip missing, TTL < 60 s
        -> SET key val NX PXAT t   |   EVALSHA create_if_absent(...)  ---------->
        -> await all replies -> checkpoint cursor (Postgres/Aurora table)
   throttle: source CPU / latency guard per shard
```

## 8.3 Algorithm **[Established]**

```
for each Redis 3 primary (parallel, one pipeline each):
    cursor = checkpoint.load(shard) or "0"
    do:
        await throttle.permit(shard)
        next, keys = SCAN cursor COUNT batchSize          # batchSize 800–1000 (adjustable)
        keys = keys.filter(allowlist)
        pipeline: TYPE k ; then GET|HGETALL|ZRANGE…WITHSCORES k ; PTTL k
        readTimeMs = now()
        for each key:
            if value == nil or pttl == -2         -> missing++ ; continue
            if 0 < pttl < 60000                  -> ttlSkip++ ; continue
            expireAt = pttl > 0 ? readTimeMs + pttl : NONE
        strings -> pipeline  SET k v NX [PXAT expireAt]
        hashes  -> pipeline  EVALSHA create_hash_if_absent 1 k expireAt f1 v1 ...
        await all replies
        checkpoint.save(shard, next, counters)            # only after acks
        cursor = next
    while cursor != "0"
    checkpoint.complete(shard)
```

**Create-if-absent for Hashes (Lua, Redis 6):**

```lua
-- KEYS[1] = key ; ARGV[1] = expireAt ms (0 = none) ; ARGV[2..] = field, value pairs
if redis.call('EXISTS', KEYS[1]) == 1 then return 0 end   -- live data or tombstone wins
redis.call('HSET', KEYS[1], unpack(ARGV, 2))
if tonumber(ARGV[1]) > 0 then redis.call('PEXPIREAT', KEYS[1], ARGV[1]) end
return 1
```

(`HSET` with multiple field/value pairs needs Redis ≥ 4.0. It is fine on the Redis 6 target, but the Redis 3 code paths still use `HMSET`; see Section 13.)

## 8.4 Data-type handling

| Type | Source read (Redis 3) | Destination write (Redis 6) | Overwrites? |
| --- | --- | --- | --- |
| String | `GET` + `PTTL` | `SET k v NX PXAT t` (or `SET k v NX`) | Never |
| Hash | `HGETALL` + `PTTL` | Lua `create_hash_if_absent` | Never |
| ZSET (if any allowlisted) | `ZRANGE k 0 -1 WITHSCORES` + `PTTL` | Lua `create_zset_if_absent` | Never |
| Others | — | Skipped and counted | — |

**Why not `SETNX`:** `SETNX` has no expiry argument. `SETNX` followed by `EXPIRE` is two commands, and if `SETNX` returns 0 because a live write got there first, the `EXPIRE` would **rewrite the live key's TTL** to the old snapshot's value. `SET … NX PXAT` does both atomically and touches nothing if the key exists. This is a classic interview probe, so say it unprompted.

**Alternative:** `DUMP` on Redis 3 + `RESTORE key 0 payload ABSTTL` (no `REPLACE`) on Redis 6. It is atomic create-if-absent for any type (fails with `BUSYKEY`), and Redis 6 can restore older RDB-format payloads (v7 from 3.2). It was rejected because it is opaque binary: no inspection, no per-type metrics, no allowlist logic on values.

## 8.5 Bounded concurrency **[Illustrative values]**

| Control | Value |
| --- | --- |
| Pipelines | 1 per Redis 3 primary |
| Batch size | 800–1000 (adjustable live) |
| In-flight write batches per shard | 2 |
| Write timeout | 1 s; whole batch retried on failure (safe: create-only) |

Pipelining reduces round trips, but it is **not** a transaction. Per-key atomicity comes from `NX` and the Lua scripts.

## 8.6 Checkpointing

The per-shard cursor and counters are stored in a relational tracking table (Aurora MySQL, the platform's relational store **[Established]**):

```sql
CREATE TABLE redis_backfill_progress (
  run_id VARCHAR(64), shard_id VARCHAR(64), node_addr VARCHAR(128), slot_ranges VARCHAR(256),
  scan_cursor VARCHAR(32) NOT NULL DEFAULT '0',
  status ENUM('PENDING','RUNNING','PAUSED','COMPLETED','RESTARTED','FAILED') NOT NULL,
  keys_scanned BIGINT DEFAULT 0, keys_written BIGINT DEFAULT 0,
  keys_exist_skipped BIGINT DEFAULT 0, keys_ttl_skipped BIGINT DEFAULT 0,
  keys_missing BIGINT DEFAULT 0, keys_excluded BIGINT DEFAULT 0, batch_errors BIGINT DEFAULT 0,
  lease_owner VARCHAR(64), lease_expires_at DATETIME(3),
  updated_at DATETIME(3) NOT NULL, completed_at DATETIME(3),
  PRIMARY KEY (run_id, shard_id)
);
```

* **Write → ack → checkpoint.** A crash replays at most one batch, which is harmless.
* **Leases** stop two migrator instances from working the same shard.
* **Failover on a Redis 3 shard:** a SCAN cursor is only valid on the node that issued it, so that shard restarts from `0` (idempotent).
* **Change freeze:** no resharding of Redis 3 during the backfill.

## 8.7 TTL preservation

* `expireAt = readTimeMs + pttl`, applied with `PXAT` / `PEXPIREAT`, so there is no drift from batching or retries.
* **If the target was Redis 6.0** (no `PXAT`): send `SET k v NX PX (expireAt − now())`, computed at the moment of sending. The drift is the network time only. For Hashes, the Lua script uses `PEXPIREAT`, which exists in every version.
* Skip `< 60 s`; never recreate `-2`; keep `-1` persistent.

## 8.8 Throttling the source

Redis 3 is single-threaded, which matters even more for it, and it was serving production. **[Established]**

* Per-shard controller every 10 s: CPU from `INFO CPU` deltas, plus client-observed Redis 3 p99 from Datadog.
* **Pause** a shard when CPU > 70% **or** Redis 3 p99 > baseline +20%; **resume** below 55% for three samples (hysteresis).
* Off-peak preference; a LaunchDarkly kill switch (`redis-backfill-enabled`).
* The gate sits in front of each `SCAN` request in the reactive pipeline. No thread sleeps.

---

# 9. Correctness: backfill and live writes overlapping

## 9.1 Writer rules **[Established]**

| Writer | Cluster | Command | May replace an existing value? |
| --- | --- | --- | --- |
| `redis3-writer` (existing) | Redis 3 | Existing logic | Existing behavior |
| `redis6-writer` upsert | Redis 6 | Lua versioned CAS | **Only if `ts` is newer** |
| `redis6-writer` delete | Redis 6 | Tombstone via CAS (backfill window) / `DEL` | Only if newer |
| Backfill String | Redis 6 | `SET NX PXAT` | **Never** |
| Backfill Hash/ZSET | Redis 6 | Lua create-if-absent | **Never** |
| Edge mirror (`conn`, `idem`) | Redis 6 | `HSET`+`EXPIRE` / `SET EX` | Yes. These keys are owned by the live connection; the newest heartbeat is the truth |
| Registry cleanup | Both | Lua compare-and-delete | Only if still mine |
| Read-through on miss (Spring APIs) | Serving cluster | `SET NX PX` | **Never** |

**Invariant:** for migrated keyspaces, only a writer carrying a newer timestamp can replace a value. The backfill and cache population can only fill gaps.

## 9.2 Stale-overwrite race — closed

```
Redis 3: session:abc  ts=100
1. Backfill reads ts=100
2. Event ts=110: redis3-writer -> Redis 3 ; redis6-writer -> Redis 6 (CAS: applied)
3. Backfill: SET session:abc <ts100> NX PXAT ...   -> fails (key exists)
Result: Redis 6 keeps ts=110 ✓   (keys_exist_skipped++)
```

**The independent-group twist (unique to this design):** the two consumer groups run at different offsets.

| Case | What happens | Correct? |
| --- | --- | --- |
| `redis3-writer` **ahead** (Redis 3 has ts 110, `redis6-writer` still at ts 105) | Backfill reads ts 110 → `NX` creates ts 110 in Redis 6 (key absent) → `redis6-writer` later applies ts 105 → CAS: 105 < 110 → skip → then ts 110 → equal → skip | ✓ |
| `redis3-writer` **behind** (Redis 3 ts 100, Redis 6 already ts 110) | Backfill `NX` fails | ✓ |
| Key absent in both, event arrives mid-scan | `redis6-writer` creates it; backfill never saw it or `NX` fails | ✓ |

## 9.3 Delete-resurrection race — closed with tombstones

```
1. Backfill reads session:abc (ts=100) from Redis 3
2. Device deregistered, delete event ts=120
     redis3-writer: DEL on Redis 3
     redis6-writer: SET session:abc {"__tombstone":true,"ts":120} PX 24h on Redis 6
3. Backfill: SET session:abc <ts100> NX  -> fails (tombstone present) ✓
4. Device re-registers, event ts=200 -> CAS 200 > 120 -> replaces tombstone ✓
5. Late event ts=110 for deleted device -> CAS 110 < 120 -> skipped ✓
```

* Independent groups again: if `redis3-writer` processed the delete first, the backfill finds the key missing on Redis 3 and skips it, and `redis6-writer` tombstones it when it gets there. ✓
* Tombstones are enabled **before** the backfill starts and disabled after backfill + reconciliation. They expire within 24 h, before the read canary begins.
* Readers (`ValueCodec`) treat a tombstone as a miss.

## 9.4 The `SETNX` + `EXPIRE` trap — avoided

```
Wrong:  SETNX k old     -> 0 (live write already exists)
        PEXPIRE k oldTtl -> 1 (!! overwrote the LIVE key's TTL)
Right:  SET k old NX PXAT expireAt   -> nil, nothing touched
```

## 9.5 Why one pass is enough — plus reconciliation

One full SCAN pass is sufficient because:

* `redis6-writer` started before the scan;
* the backfill is create-only;
* tombstones block resurrection;
* checkpoints follow acks.

A **reconciliation pass** then proves it:

1. **Forward:** re-SCAN Redis 3 (allowlist), pipeline `EXISTS` on Redis 6, and copy anything missing with the same `NX` rules (expected ≈ 0).
2. **Reverse:** SCAN Redis 6, `EXISTS` on Redis 3. Orphans (present only in Redis 6, not tombstones) are re-checked after 5 s and allowing for `redis3-writer` lag, then removed with a CAS delete.
3. **Sampled deep comparison** of checksums and TTL (Section 10.2).

---

# 10. Validation, read switch and cutover

## 10.1 Background validation worker **[Notes + Established]**

> "A background validation worker queried the new v6 cluster, and our Datadog pipeline tracked the responses to verify data parity (checksums, TTL behavior) and compare p95 latency against the legacy cluster." **[Notes]**

```
Key sources for comparison
  (1) Sampled keys from live read traffic (mirrored reads, 3a)
  (2) Random SCAN sample of allowlisted keyspaces (both clusters)
                    |
                    v
          Validation worker (Lettuce, isolated, bounded concurrency)
            read Redis 3 + Redis 6 (value + PTTL)
            checksum = xxHash64(normalized value)  (JSON keys sorted; hash fields sorted)
            compare checksum, TTL (±2 s), type
            differ? -> re-read both after 1 s -> classify
                    |
                    v
          Datadog: validator.compare{result}, p95 per cluster, checksum mismatch samples
```

**Why checksums:** comparing a 64-bit hash of the normalized value avoids shipping and diffing full payloads for millions of comparisons. Only differing keys are fetched in full for the investigation log (with hashed device IDs).

## 10.2 Classification — how "99.99%" and "100%" are both true **[Established]**

| Class | Meaning | Counts as a defect? |
| --- | --- | --- |
| `MATCH` | Checksum, type equal; TTL within ±2 s | — |
| `TRANSIENT_LAG` | Differed, equal on re-read (event in flight to `redis6-writer`) | No (trended against consumer lag) |
| `EXPIRED_BETWEEN_READS` | Key expired on one side between the two reads | No |
| `MISSING_IN_V6` / `EXTRA_IN_V6` | Persisted after re-check | **Yes** |
| `VALUE_DIFF` / `TTL_DIFF` / `TYPE_DIFF` | Persisted after re-check | **Yes** |

* **Raw match rate** = `MATCH` / all ≈ **99.99%** **[Notes]**.
* **True parity** = 1 − defects / all = **100%** (zero defects) **[Established]**.
* Gate for moving reads: zero defects over a continuous 48 h window including two daily peaks, with a minimum comparison volume. Any defect stops the clock until its root cause is fixed.

## 10.3 Additional validation signals

* **Key counts per primary:** `DBSIZE` on every primary of each cluster, summed, or `redis-cli --cluster info` (on Redis 3, `redis-trib.rb info`). Compare **per-prefix** counts from a counting SCAN, because the clusters intentionally hold different keyspaces (`rl:*` not mirrored). Tolerance ≤ 0.1%.
* **Ephemeral convergence:** `conn:*` count on Redis 6 ≈ Redis 3 within 1% after one heartbeat interval; `idem:*` comparable after 250 s.
* **Shard distribution** on Redis 6: keys and memory per primary within ±10%; `evicted_keys = 0`.
* **Lag:** `redis6-writer` lag ≈ 0; DLT at baseline; edge-mirror drop rate < 0.1%.
* **Latency:** Redis 6 p95/p99 (shadow) at or below Redis 3.

## 10.4 Read switch: Phase 3a (shadow) then 3b (live canary) **[Notes stages + Established structure]**

| Stage | Reads served by | What moves | Hold | Gate to advance | Abort trigger |
| --- | --- | --- | --- | --- | --- |
| **3a shadow 10%** | Redis 3 | 10% of reads also sent to Redis 6 for comparison | 24 h | Zero defects; Redis 6 shadow p95 ≤ Redis 3 | Any defect |
| **3a shadow 25%** | Redis 3 | 25% mirrored | 24 h | Same | Same |
| **3a shadow 50%** | Redis 3 | 50% mirrored | 48 h (zero-defect window) | Section 10.2 gate | Same |
| **3b canary 10%** | Redis 6 for 10% of devices | Reads + edge authority, sticky per `device_uuid` | 24 h incl. peak | Error rate, p95/p99 ≤ Redis 3; no defects | p99 > Redis 3 × 1.2 for 15 min; error rate +0.1 pp; any defect |
| **3b canary 25%** | Redis 6 for 25% | Same | 24 h | Same | Same |
| **3b canary 50%** | Redis 6 for 50% | Same | 24–48 h | Same; Redis 6 shard CPU < 60% | Same; shard CPU > 75% |
| **3b 100%** | Redis 6 | All reads + all edge authority | → Phase 4 | — | Flag back |

> "Traffic was only shifted forward when Datadog confirmed the v6 cluster matched or beat the v3 cluster's performance without errors. If the new v6 cluster exhibited errors, memory anomalies, or unexpected latency, read traffic could be instantly redirected back to the old cluster without requiring another data migration." **[Notes]**

## 10.5 LaunchDarkly flags **[Established]**

| Flag | Type | Context | Purpose |
| --- | --- | --- | --- |
| `redis-read-source` | Multivariate `V3`/`V6`, % rollout | `device_uuid` | Read routing in Spring services and router, edge authority at the gateway; sticky per device |
| `redis-shadow-pct` | Number | service | Mirrored-read share in 3a |
| `redis6-writer-enabled` | Boolean | global | Pause/resume the new consumer group |
| `edge-mirror-enabled` | Boolean | global | Gateway mirror to Redis 6 |
| `redis6-tombstones` | Boolean | global | Tombstone window |
| `redis-backfill-enabled` / `redis-backfill-batch` | Boolean / number | global | Kill switch and adjustable batch (800–1000) |
| `pubsub-publish-target` | `V3`/`V6` | global | Publisher switch |
| `redis-write-primary` | `V3`/`V6` | global | Phase 4 authority flip (which cluster's write must succeed) |

**Sticky bucketing:** a device always reads one cluster, so it never flickers between slightly different copies. **SDK fallback** = `V3` until Phase 4 completes.

```java
// [Illustrative] Spring read routing
public Mono<DeviceState> getState(String uuid) {
    String src = ld.stringVariation("redis-read-source", LDContext.create(uuid), "V3");
    ReactiveRedisTemplate<String, String> t = "V6".equals(src) ? v6Template : v3Template;
    Mono<DeviceState> read = t.opsForValue().get("state:" + uuid).map(codec::decode);
    if ("V3".equals(src)) shadow.maybeCompare(uuid, read);          // bounded, async
    return read.switchIfEmpty(Mono.defer(() -> readThrough(uuid, t)));  // DynamoDB + SET NX PX
}
```

## 10.6 Cache misses during and after the switch **[Established]**

A miss on the serving cluster reads DynamoDB and populates **only that cluster** with `SET NX PX`, so a newer Kafka-driven value is never overwritten by a slower DynamoDB read. Both clusters stay current through their consumer groups.

## 10.7 Phase 4: authoritative-cluster cutover **[Notes]**

* Redis 6 becomes the **authoritative cache cluster**. `redis-write-primary=V6`: gateway edge decisions (idempotency, rate limit, registry) run on Redis 6; Pub/Sub publishes on Redis 6.
* **Dual writes back to Redis 3 continue for 48 hours** **[Notes]**: `redis3-writer` keeps consuming, and the edge mirror reverses direction (Redis 6 → Redis 3).
* Once stability is proven under peak load, the Redis 3 dual write is deprecated and the legacy cluster is spun down. **[Notes]**

## 10.8 Rollback

| When | How | Data work |
| --- | --- | --- |
| 3a | `redis-shadow-pct=0` | None |
| 3b | `redis-read-source` → previous % / `V3` | None. Redis 3 is still authoritative for the remaining devices and still written by `redis3-writer` |
| Phase 4 (48 h) | `redis-read-source=V3`, `redis-write-primary=V3` | None. Redis 3 is still current via `redis3-writer` + reverse mirror |
| After spin-down | Rebuild path: DynamoDB baselines + heartbeats + Kafka replay | Hours |

**Why 48 h was enough:** everything in Redis was ephemeral or rebuildable and continually refreshed by heartbeats. Two daily peaks under full load were the meaningful risk window. **[Established rationale]**

---

# 11. Observability with Datadog

## 11.1 Dashboard **[Notes signals + Established panels]**

| Panel | Metric [Illustrative names] | Why |
| --- | --- | --- |
| Redis 3 vs 6 latency p95/p99 | `redis.client.latency{cluster,op}` | Gate and regression detection **[Notes]** |
| Kafka lag per group | `kafka.consumer_lag{group:redis3-writer\|redis6-writer}` | Redis 6 freshness **[Notes]** |
| Vert.x active TCP connections | `gateway.tcp.active` | Edge health during any switch **[Notes]** |
| Redis 6 writer outcomes | `redis6.write{result=applied\|stale\|tombstoned\|error}` | CAS health |
| DLT volume | `kafka.dlt.produced{topic}` | Poison pills |
| Edge mirror | `edge.mirror{key_type,result}` | Hot-path mirror health |
| Backfill progress | `backfill.keys{shard,result}`, `% complete`, throttle state | Phase 2 |
| Validation | `validator.compare{result}`, raw vs true parity | Phase 3 gate **[Notes]** |
| Memory, keys, evictions per primary | `redis.mem.used`, `redis.keys`, `redis.evicted` | OOM guard **[Notes]** |
| Read share | `redis.read.source{cluster}` | Confirms flag effect |
| Pub/Sub | `ws.events.delivered`, `ws.events.deduped{source}` | Fan-out continuity |

## 11.2 Monitors **[Established, Illustrative thresholds]**

| Monitor | Condition | Action |
| --- | --- | --- |
| Validation defect | `validator.compare{result:defect_*} > 0` | Freeze rollout; RCA |
| Redis 6 p99 regression | > Redis 3 × 1.2 for 15 min | Hold or roll back the stage |
| `redis6-writer` lag | > 2× normal peak for 10 min | Investigate; holds the read gate |
| Edge mirror drops | > 0.1% for 10 min | Check Redis 6 latency or pool |
| Evictions | Any increase | Stop backfill; capacity review |
| Redis 3 CPU during backfill | > 80% for 5 min | Kill switch |
| TCP connections drop | > 2% sudden drop | Possible edge impact; roll back the last change |

## 11.3 Reported results

* **Zero downtime; ~20M keys migrated at ~15K peak RPS.** **[Notes]**
* **Parity:** 99.99% raw → 100% true parity before reads moved.
* Latency: compare Redis 6 vs Redis 3 p95/p99 for the same week-aligned windows (Section 12.3). Quote numbers only if you remember them.
* **Post-migration:** RESP3 client-side caching turned the router's ~2 ms registry lookups into ~0.1 ms local reads. **[Notes, Illustrative]**

---

# 12. Scale and performance reasoning

## 12.1 Numbers

* ~20M keys, ~15K peak requests/sec. **[Notes]**
* Redis ops per request (planning): gateway message path ≈ rate limit (1 `EVALSHA`) + idempotency (1 `SET NX`) + session read (1), so roughly 2–3 ops per message → **~30–45K Redis ops/s at peak**. **[Illustrative]**
* Dataset size: from the Phase 0 RDB analysis. Not recorded in the notes, so do not invent it.

## 12.2 Backfill planning arithmetic **[Illustrative]**

```
~20M keys, ~80–90% in allowlisted session/state keyspaces -> ~17M keys to copy
N primaries in parallel, ~1,000 keys/s per shard while unthrottled
e.g. N = 6 -> ~6,000 keys/s -> ~47 min of unthrottled work
with off-peak windows and throttle pauses -> one to a few nights
```

## 12.3 Where the latency win comes from

* `io-threads` on Redis 6 (if enabled) parallelizes socket I/O: the exact reconnect-storm bottleneck.
* More shards and headroom mean lower per-shard queueing.
* A fresh dataset with lower fragmentation.
* After the migration, RESP3 client tracking removes the network hop for registry lookups entirely.

## 12.4 Protecting the gateway hot path

* The mirror is non-blocking, bounded and drop-on-saturation (Section 5.4).
* The Redis 6 mirror pool is deliberately small, so a slow Redis 6 cannot consume gateway connection resources.
* Rate-limit windows are not mirrored, so hot-path Redis writes do not double.

---

# 13. Redis 3 → 6 compatibility and security checklist **[Established]**

## 13.1 Commands and data

| Item | Redis 3 | Redis 6 | Action |
| --- | --- | --- | --- |
| Multi-field `HSET` | Not available (`HMSET` only) | Available (`HMSET` deprecated but works) | Keep `HMSET` in legacy-path code until cleanup; use `HSET` in new code |
| `SET … PXAT` / `EXAT` | No | 6.2+ | Use only against Redis 6 |
| `UNLINK` / lazy free | No (4.0+) | Yes | Avoid large `DEL`s on Redis 3; may adopt `UNLINK` on Redis 6 |
| `MEMORY USAGE` | No (4.0+) | Yes | RDB analysis for sizing |
| `SLAVEOF` | Yes | Alias of `REPLICAOF` | Ops scripts updated |
| RDB format | v7 (3.2) | v9 | Redis 6 reads older payloads (relevant only to `DUMP`/`RESTORE`) |
| `PTTL` −2 for missing | Yes | Yes | Same classification |
| DB 0 only (cluster) | Yes | Yes | — |

## 13.2 Lua scripts

* Script **effects replication** is the default from Redis 5. On 3.x, scripts were replicated verbatim unless `redis.replicate_commands()` was called. A rate-limiter script that reads `TIME` and then writes is therefore safe on Redis 6 without changes, but check it was correct on Redis 3.
* Scripts must declare every key in `KEYS[]`, all in one slot (unchanged rule).
* Load scripts on every Redis 6 primary; handle `NOSCRIPT` → `EVAL` fallback.
* ACL: commands inside scripts are checked against the caller's ACL in Redis 6.

## 13.3 Protocol and clients

* Redis 3 understands **RESP2 only** and has no `HELLO`. Disable protocol negotiation for Redis 3 connections: Vert.x `setProtocolNegotiation(false)`, Lettuce `protocolVersion(RESP2)`.
* Keep Redis 6 on RESP2 during the migration; enable RESP3 and client tracking afterwards.
* `AUTH username password` (ACL) on Redis 6 vs `AUTH password` on Redis 3. Separate connection configs.
* Verify client library versions support TLS + ACL: Vert.x 4.x, Lettuce 6.x, Spring Data Redis 2.2+ for `username`.
* RESP3 client-side caching: verify your client's support in **cluster** mode before promising it. If it is unsupported, the router can use broadcast-mode tracking or a local Caffeine cache invalidated through Pub/Sub.

## 13.4 Configuration

* Config names renamed `slave-*` → `replica-*` (old names still accepted).
* `protected-mode` (3.2+) and `bind` reviewed. TLS: `tls-port`, `tls-cert-file`, `tls-key-file`, `tls-ca-cert-file`, `tls-cluster yes`, `tls-replication yes`.
* `io-threads N`, `io-threads-do-reads yes`, tuned by load test.
* `maxmemory-policy` identical to Redis 3 during the migration; LFU policies (4.0+) evaluated afterwards.
* ACL file with `user default off`.

---

# 14. Failure modes

| Failure | Detection | Response | Interview point |
| --- | --- | --- | --- |
| Redis 6 slow/down in Phases 1–3a | `redis6-writer` lag, mirror drops | Group retries, DLT, lag; mirror drops; Redis 3 unaffected | Isolated consumer groups = blast radius isolation |
| `redis6-writer` crash | Lag | Resumes from committed offset; CAS makes replay idempotent | At-least-once |
| Poison pill | DLT | DLT then commit | Partition never blocked |
| Systemic ACL/TLS error | Breaker | Pause container; fix; resume | Don't drain to DLT |
| Backfill crash | Lease expiry | Resume from cursor | Durable progress |
| Redis 3 failover mid-scan | Topology refresh | Restart shard from 0 | Cursor per node |
| Redis 3 CPU high | Throttle | Pause/resume with hysteresis | Protect single-threaded source |
| Stale backfill vs live write | `exist_skipped` | `NX` fails | Newer wins |
| Delete vs backfill | Tombstone counters | Tombstone blocks `NX` | No resurrection |
| Groups at different offsets | — | CAS + `NX` handle both orders | Independent progress is safe |
| Dropped edge mirror write | Mirror metric | Next heartbeat re-asserts | Self-healing |
| Old pod deletes new registration | — | Compare-and-delete script | Pre-existing race closed |
| Duplicate CoAP command at cutover | Idempotency metrics | `idem:*` mirrored ≥ 250 s before cutover | No duplicates |
| Rate-limit leniency at cutover | Rate-limit metrics | ≤ 1 window per device; Caffeine L1 blocklist | Conscious trade-off |
| Lost Pub/Sub message during switch | Dedupe metrics | Dual-subscribe; app re-fetches on reconnect | Fan-out continuity |
| `NOSCRIPT` after failover | Errors | `EVAL` fallback | Script hygiene |
| Validation defect | Monitor | Freeze; RCA; reset window | Zero-defect gate |
| Canary regression | Monitor | Flag back | Instant rollback |
| Evictions on Redis 6 | Monitor | Stop; resize | OOM guarantee |
| LaunchDarkly outage | SDK | Fallback `V3` until Phase 4 | Safe default |

---

# 15. Complete production runbook — the 4-phase rollout, step by step **[Notes phases + Established detail]**

## 15.1 RACI

| Activity | You (migration lead) | Backend team | Infra / DevOps | On-call / SRE |
| --- | --- | --- | --- | --- |
| Keyspace inventory, memory analysis, design | **A/R** | R | C | I |
| Redis 6 provisioning, TLS, ACL, network | C | I | **A/R** | I |
| Spring routing factory, `redis6-writer`, Lua scripts | **A/R** | R | I | I |
| Gateway edge mirror, Pub/Sub dual-subscribe | **A** | **R** | I | C |
| Backfill migrator, validation worker | **A/R** | R | C | I |
| Datadog dashboard, monitors, flags | **A/R** | C | C | C |
| Go/No-Go | **A/R** | C | C | C |
| Spin-down of Redis 3 | C | I | **A/R** | I |

## 15.2 Phase map

```
Phase 0  SETUP ───────► Phase 1  DUAL WRITE ───────► Phase 2  BACKFILL (versioned)
 empty Redis 6,           redis6-writer group,          SCAN 800–1000, SET NX PXAT,
 headroom, flags,         edge mirror, Pub/Sub          tombstones, reconciliation
 monitoring               dual-subscribe
                                                               │
                                                               ▼
Phase 5  CLEANUP ◄─── Phase 4  CUTOVER ◄────────── Phase 3  READ SWITCH
 RESP3 tracking,          Redis 6 authoritative,        3a shadow 10/25/50% (48h zero defects)
 code + flag removal      48h Redis 3 dual write,       3b canary 10/25/50/100% (sticky)
                          spin-down
```

---

## Phase 0 — Setup **[Notes]**

> Goal (notes): establish infrastructure, monitoring and routing controls before a single byte of live traffic is shifted, so the migration can be aborted instantly with no user impact.

**Entry:** migration approved.

**Steps**

1. **Inventory keyspaces** on Redis 3: prefix sampling via `SCAN` on a replica, `TYPE`/`PTTL` distributions, `redis-cli --bigkeys`. Classify into backfill / mirror / fresh / Pub/Sub / excluded (Section 3.3).
2. **Measure the dataset** from an RDB produced on a **replica** (`BGSAVE` on the replica, off-peak) using an offline RDB memory report, cross-checked with `INFO memory` per primary (Section 4.5).
3. **Capacity request** to infra: Redis 6 shard count and `maxmemory` with peak ≤ 70%, `io-threads`, TLS (`tls-cluster`, `tls-replication`), ACL users (Section 4.6), same `maxmemory-policy`.
4. **Provision and verify Redis 6:**

   ```bash
   redis-cli --tls --cacert ca.pem --user validator --askpass -c -h redis6-a -p 6379 CLUSTER INFO
   #   cluster_state:ok  cluster_slots_assigned:16384
   redis-cli ... ACL WHOAMI
   redis-cli ... SET probe x PXAT $(( $(date +%s%3N) + 60000 ))    # PXAT available (6.2)
   redis-cli ... --latency -i 1
   ```

5. **ACL negative tests:** `gw-edge` cannot `FLUSHALL`/`KEYS`/`CONFIG`; `ws-sub` cannot write; the rate-limit script runs successfully as `gw-edge` (inner-command ACL check).
6. **Load-test** Redis 6 at 2× the expected peak ops mix with TLS on; tune `io-threads`; record p95/p99.
7. **Failover drill:** promote a replica; confirm Vert.x and Lettuce clients recover, and that `EVALSHA` falls back to `EVAL` on `NOSCRIPT`.
8. **Deploy the migration code dark:** Spring routing factory, `redis6-writer` (disabled), edge mirror (off), dual-subscriber (off), publisher switch (`V3`), Lua scripts loaded on Redis 6. All flags at safe defaults (Section 10.5).
9. **Dashboard and monitors** live (muted until their phase). Create the backfill tracking table, the DLT topic, and the Kafka offsets for `redis6-writer` at T0 (Section 6.2).
10. **Change freeze** on Redis 3 resharding until Phase 2 completes.

**Exit gate:** Redis 6 healthy with verified headroom; load test p99 ≤ Redis 3 baseline; dark deploy shows zero behavior change.

**Rollback:** redeploy the previous release; nothing uses Redis 6 yet.

---

## Phase 1 — Dual write **[Notes]**

> Reads stay on Redis 3. Writes are duplicated without blocking the main application threads.

**Steps**

1. `redis6-tombstones=true`.
2. `redis6-writer-enabled=true`. The group consumes from its T0 offset; watch it catch up to lag ≈ 0. Watch applied / stale / tombstoned outcomes, DLT at ≈ 0, error rate < 0.1%.
3. `edge-mirror-enabled=true`. Gateway mirrors `conn:*` and `idem:*` fire-and-forget, with heartbeats re-asserting registry entries. Watch the mirror drop rate (< 0.1%), gateway event-loop latency and TCP connections (unchanged).
4. After one registry TTL / heartbeat interval: `conn:*` count on Redis 6 ≈ Redis 3 (±1%). After 250 s: `idem:*` comparable.
5. Enable **Pub/Sub dual-subscribe** on WebFlux. Watch `ws.events.deduped{source}` (copies arriving only from Redis 3, as publishers still target Redis 3).
6. Hold ≥ 24 h including a peak.

**Exit gate:** `redis6-writer` lag at baseline; mirror healthy; no impact on Redis 3 latency, gateway latency or connections.

**Rollback:** turn off `redis6-writer-enabled` and/or `edge-mirror-enabled`. Instant, with no user impact.

---

## Phase 2 — Async backfill with versioning **[Notes]**

**Entry:** Phase 1 gate (the new group is running and caught up; tombstones on).

**Steps**

1. **Pilot** on one Redis 3 shard with a low rate. Verify counters, spot-check 1,000 keys (value, type, TTL), and kill/restart to prove checkpoint resume.
2. Create one progress row per Redis 3 primary; `redis-backfill-enabled=true`; batch size 800 to start, raised toward 1000 while Redis 3 CPU allows (the "adjustable" migrator).
3. Monitor: Redis 3 CPU per primary (pause > 70%, resume < 55%), Redis 3 p99 (≤ baseline +10%), Redis 6 memory per primary (< 70%), `evicted_keys = 0`, progress per shard, `exist_skipped` share. A high share for heartbeat-driven sessions is expected and proves the `NX` rule is working.
4. On a Redis 3 failover, the shard restarts from cursor 0 automatically.
5. When all shards are `COMPLETED`, run **reconciliation** (forward, reverse, sampled checksum comparison; Section 9.5).
6. `redis6-tombstones=false`; deletes revert to `DEL`. Start the 24 h tombstone-expiry wait. Lift the change freeze.

**Exit gate:** every shard complete; reconciliation forward-missing ≈ 0 and orphans resolved; per-prefix counts within 0.1%; no evictions; Redis 3 unaffected.

**Rollback:** `redis-backfill-enabled=false` (pauses within 10 s). If Redis 6 data is suspect: stop the new group, flush **Redis 6 only**, reset `redis6-writer` offsets to T0, and redo Phases 1–2.

---

## Phase 3 — Read switch and canary **[Notes]**

### 3a. Shadow validation

1. `redis-shadow-pct=10`: mirrored reads compared by the validation worker; responses still served by Redis 3.
2. Raise to 25%, then 50%, holding 24 h at each with zero defects.
3. At 50%, run the **48 h zero-defect window** (two peaks, minimum volume). Raw match ≈ 99.99%; every non-match classified as transient/expired; defects = 0.

**Go/No-Go #1** (Section 15.3).

### 3b. Live canary

4. `redis-read-source` → **10%** of devices (sticky by `device_uuid`). For those devices: Spring reads, router registry lookups and gateway edge authority (idempotency, rate limit) use Redis 6. Hold 24 h including a peak. **Rollback drill:** 10% → 0% → 10%, measuring time-to-effect.
5. **25%**, hold 24 h. **50%**, hold 24–48 h. Watch Redis 6 shard CPU (< 60%), p95/p99, error rate, TCP connections, rate-limit and idempotency metrics.
6. **Pub/Sub publisher switch:** `pubsub-publish-target=V6` (subscribers are already on both). Watch delivery and dedupe metrics.

**Go/No-Go #2**, then **100%**.

**Rollback:** `redis-read-source` → previous % / `V3`; `pubsub-publish-target=V3`. Instant.

---

## Phase 4 — Authoritative cutover and spin-down **[Notes]**

1. `redis-write-primary=V6`: Redis 6 is the authoritative cache cluster. The edge mirror reverses (Redis 6 → Redis 3), and `redis3-writer` keeps consuming, so Redis 3 stays current.
2. **48 h fallback window** **[Notes]**: daily checks of Redis 6 p99 vs baseline, errors, `redis3-writer` lag, reverse mirror health, TCP connections; at least two daily peaks.
3. Confirm no client still reads Redis 3: `INFO commandstats` read counters flat, `CLIENT LIST` shows only the writer and mirror connections.
4. **Go/No-Go #3** → stop `redis3-writer` (pause, then delete the consumer group), disable the reverse mirror, and remove the Redis 3 subscriptions from WebFlux.
5. Observe 24 h with Redis 3 ops ≈ 0.
6. Infra spins down Redis 3; revoke its password; remove the network rules.

**Rollback (within 48 h):** `redis-read-source=V3`, `redis-write-primary=V3`, `pubsub-publish-target=V3`. Redis 3 is current. After spin-down: rebuild Redis 6 from DynamoDB + heartbeats + Kafka replay.

---

## Phase 5 — Cleanup and follow-up **[Established]**

1. Remove the routing factory's Redis 3 branch, the edge mirror, the dual-subscriber, tombstone handling (after one release) and the flags.
2. Disable the `migrator` and `validator` ACL users; rotate credentials used during the migration; disable the plaintext port.
3. Archive the backfill table and DLT.
4. **RESP3 + client tracking** for the router's registry lookups, as a separate, flagged change with its own canary **[Notes outcome]**.
5. Blameless review: keys moved, `exist_skipped` share, parity results, latency comparison, incidents, lessons.

## 15.3 Go/No-Go checklists

**#1 — before any live read (end of 3a)**

* [ ] `redis6-writer` lag at baseline ≥ 72 h; DLT at baseline
* [ ] Backfill complete; reconciliation done; per-prefix counts within 0.1%
* [ ] Tombstone window closed ≥ 24 h
* [ ] 48 h zero validation defects at 50% shadow (raw ≈ 99.99%, all non-matches transient)
* [ ] Redis 6 shadow p95/p99 ≤ Redis 3
* [ ] Ephemeral convergence (`conn:*`, `idem:*`) within 1%
* [ ] `evicted_keys = 0`; memory < 70% per primary; shard spread ±10%
* [ ] Rollback flags rehearsed in staging; on-call briefed

**#2 — before 100% (end of 50% canary)**

* [ ] 10/25/50% held for their minimum with no abort trigger
* [ ] Rollback drill done
* [ ] Publisher switch stable ≥ 24 h
* [ ] Redis 6 shard CPU < 60% at 50%

**#3 — before spin-down (end of 48 h)**

* [ ] Two peaks at 100% with Redis 6 authoritative, no rollback trigger
* [ ] No Redis 3 readers
* [ ] Stakeholder sign-off

## 15.4 Rollback matrix

| Where | Trigger | Action | Time | Data work |
| --- | --- | --- | --- | --- |
| Phase 1 | Redis 6 errors/latency | `redis6-writer-enabled=false`, `edge-mirror-enabled=false` | Seconds | None |
| Phase 2 | Redis 3 impact | `redis-backfill-enabled=false` | ≤ 10 s | None |
| Phase 2 | Suspect Redis 6 data | Flush Redis 6, reset group to T0, redo 1–2 | Hours | Re-backfill |
| 3a | Validation defect | Hold; RCA; fix; restart the 48 h window | — | Targeted repair |
| 3b | Abort trigger | `redis-read-source` → previous / `V3` | Seconds | None |
| Phase 4 (48 h) | Regression | All flags → `V3` | Seconds | None |
| After spin-down | Data loss | Rebuild from DynamoDB + heartbeats + Kafka | Hours | Rebuild |

---

# 16. Your personal contribution

Describe only what you actually did. The notes say **"I guaranteed that the new cluster will not hit an out-of-memory state during the Phase 2 backfill"**, so the capacity analysis is yours. **[Notes]** A suggested framing **[Established; adjust to reality]**:

* Led the migration design: the 4-phase plan, writer rules, rejection of native replication.
* Phase 0 capacity analysis and the no-OOM guarantee (replica RDB analysis, headroom targets).
* Designed the isolated `redis6-writer` consumer group with retries/DLQ and the Lua versioned CAS.
* Built the adjustable SCAN backfill migrator (create-only writes, TTL preservation, checkpoints, throttle).
* Built the validation worker and the Datadog migration dashboard (checksums, TTL behavior, p95 comparison).
* Drove the LaunchDarkly read switch and Go/No-Go decisions; coordinated infra for provisioning, TLS/ACL and spin-down.

> I led the migration from the application side. I designed the four-phase plan and the rule that made it safe — the backfill could only create keys, never overwrite them — and personally did the capacity analysis that guaranteed the new cluster wouldn't run out of memory during the backfill. I built the backfill migrator and the validation pipeline, and drove the staged read switch with LaunchDarkly and Datadog.

---

# 17. Interview answers: likely deep dives

## Q: Why move from Redis 3 to Redis 6?

> Three reasons. Performance: Redis 3 does all network I/O on one thread, and during reconnect storms socket handling was the bottleneck; Redis 6's I/O threads parallelize that while commands stay single-threaded and atomic. Security: Redis 3 had no native TLS and one shared password; Redis 6 gave us TLS and ACLs, so the gateway, the router and the consumers each got only the commands they needed. And RESP3, which let us add client-side caching for the router's registry lookups afterwards. Redis 3 was also long out of support.

## Q: Why not just add Redis 6 as a replica and promote it?

> That was the first idea. But a cluster-mode node can't replicate an external master, and mixing Redis 3 and Redis 6 nodes in one cluster across three major versions wasn't a supported path. Even ignoring that, a full sync forces the primary to fork for a BGSAVE. At around 20 million keys and 15K requests a second, the copy-on-write memory spike and fork stall could have taken down the live cluster.

## Q: Walk me through the phases.

> Phase 0: stand up an empty Redis 6 cluster, prove memory headroom and inject feature flags, so we could abort at any time. Phase 1: dual write. A new, isolated Kafka consumer group wrote Redis 6 while the existing group kept writing Redis 3; gateway-owned keys were mirrored fire-and-forget. Phase 2: an adjustable SCAN migrator backfilled history with create-only writes. Phase 3: a validation worker compared checksums and TTLs, then we shifted reads 10, 25, 50, 100 percent behind LaunchDarkly. Phase 4: Redis 6 became authoritative, with dual writes back to Redis 3 for 48 hours before spinning it down.

## Q: Why two consumer groups instead of one consumer writing both?

> Blast-radius isolation. Each group has its own offsets, retries and dead-letter topic. If Redis 6 was slow or down, only the new group lagged; the Redis 3 group and production reads were untouched. The cost is that Redis 6 can trail by the new group's lag, so "lag near zero" was a gate before any read moved, and the write rules had to be correct even when the groups were at different offsets.

## Q: How did you stop the backfill overwriting newer data?

> The backfill could only create keys that didn't exist. The new consumer group was running before the scan started, so if a key existed in Redis 6 it came from a live event and was newer than our snapshot. For strings we used `SET key value NX PXAT expiry` — one atomic command. Not SETNX followed by EXPIRE: if SETNX fails because live data is there, the EXPIRE would overwrite the live key's TTL. For hashes we used a tiny Lua create-if-absent script. Live writes carried a timestamp and went through a Lua compare-and-set, so an older event could never replace a newer value either.

## Q: The groups run at different offsets — doesn't that break it?

> No, and I checked both orders. If the Redis 3 group is ahead, the backfill may copy a newer value into Redis 6 first; when the Redis 6 group later replays the older events, the compare-and-set sees a newer timestamp and skips them. If the Redis 3 group is behind, the backfill's NX simply fails because Redis 6 already has newer data.

## Q: What about deletes?

> While the backfill ran, a delete in Redis 6 wrote a tombstone, a small value with the delete timestamp and a 24-hour TTL, instead of a plain DEL. A delayed backfill write is NX, so it fails on the tombstone and can't resurrect the key. A re-registration with a newer timestamp replaces the tombstone; a late older event loses to it. Afterwards we ran a reverse orphan check and turned tombstones off before any read moved.

## Q: How did you handle the gateway's hot keys — rate limit, idempotency, the registry?

> Those don't go through Kafka; the Vert.x gateway writes them directly. We mirrored registry and idempotency writes to Redis 6 fire-and-forget, never awaited, bounded and dropped under pressure, so the device path never waited on the new cluster. Heartbeats re-assert the registry entry, so a dropped mirror write heals within one heartbeat. Idempotency keys only live 250 seconds, so Redis 6 had the full history long before cutover and no CoAP retry could execute twice. Rate-limit windows we deliberately didn't mirror: the worst case is one window of leniency per device at its cutover moment, the Caffeine blocklist covers abuse, and we avoided doubling hot-path writes.

## Q: And Pub/Sub?

> Pub/Sub has no data to copy, so the problem is who's subscribed where. WebFlux pods subscribed to both clusters and deduplicated by event ID, then we flipped publishers to Redis 6 with a flag and later dropped the old subscriptions. Even if a message were lost, the app re-fetches state over HTTP when its WebSocket reconnects.

## Q: How did you validate? You said 99.99% — what about the other 0.01%?

> A background worker compared both clusters using a checksum of the normalized value plus the TTL, on sampled live reads and random keys. The raw match rate was 99.99%. Every difference was re-checked a second later, and all of that 0.01% turned out to be events still in flight to the new consumer group or keys that expired between the two reads. True defects were zero, and the gate was zero defects over 48 hours including two peaks.

## Q: How did you make sure Redis 6 wouldn't run out of memory?

> Redis 3 doesn't have MEMORY USAGE, so I took an RDB from a replica — never the primary, to avoid the fork — and analyzed it offline for bytes per keyspace, cross-checked against INFO memory on each primary. We sized Redis 6 so peak usage stays under 70% of maxmemory, with allowances for fragmentation, buffers, mirrored ephemeral keys and tombstones, and alerted on any eviction. An eviction during the backfill would have silently dropped sessions and corrupted validation.

## Q: How did the read switch work?

> First a shadow stage: 10, 25, then 50% of reads were mirrored and compared while users still got Redis 3 results. Then the live canary: 10, 25, 50, 100% of devices actually read from Redis 6, bucketed by device UUID in LaunchDarkly so a device never flips between clusters. We only advanced when Datadog showed Redis 6 matching or beating Redis 3 on p95 and errors, and we rehearsed rolling back at 10%.

## Q: How long could you roll back, and why only 48 hours?

> For 48 hours after cutover, the old consumer group kept writing Redis 3 and the gateway mirrored back to it, so Redis 3 stayed current and rollback was a flag. 48 hours was enough because all the data is ephemeral or rebuildable and refreshed by heartbeats; the real risk was the first couple of peak periods under full load.

## Q: What was hard about jumping three major versions?

> Compatibility details. Redis 3 only speaks RESP2 and has no HELLO, so the clients had protocol negotiation turned off for Redis 3. Multi-field HSET doesn't exist on 3, so legacy paths kept HMSET. Lua scripts replicate by effects by default from Redis 5, which changed how scripts using TIME behave, and Redis 6 checks commands inside scripts against ACLs, so the gateway's ACL user needed the ZSET commands its rate-limit script calls. We also kept everything on RESP2 during the migration and enabled RESP3 client caching only afterwards.

---

# 18. Technical details an interviewer may challenge — with answers

| Challenge | Answer |
| --- | --- |
| "Isn't `SETNX` + `EXPIRE` fine?" | No. If `SETNX` fails because live data exists, `EXPIRE` rewrites the live key's TTL. Use `SET NX PXAT` (atomic) |
| "Is the timestamp check atomic?" | Yes. A single-key Lua script compares and writes in one atomic execution (or `WATCH`/`MULTI`/`EXEC` without Lua) |
| "Does Kafka ordering guarantee correctness?" | Only per partition, per group. The backfill is not in Kafka and the groups are independent; correctness comes from create-only backfill + CAS |
| "Is Redis 6 multithreaded?" | Only network I/O, if `io-threads` is enabled; command execution is single-threaded |
| "Is the system strongly consistent?" | No: async replication and independent consumers. It converges, which is right for an ephemeral cache tier |
| "SCAN guarantees?" | Every key present for the whole scan is returned at least once; duplicates possible; keys changing mid-scan handled by live writes, `NX` and tombstones |
| "Pipelining is atomic?" | No. It saves round trips; per-key atomicity comes from `NX` and Lua |
| "`DBSIZE` for the cluster?" | It is per node; sum the primaries and compare per-prefix counts, because the keyspaces differ by design |
| "Why not mirror rate limits?" | Cost vs value: one window of leniency at cutover vs doubling hot-path writes; L1 blocklist covers abuse |
| "What if the gateway mirror drops writes?" | Bounded and counted; registry heals at the next heartbeat; idempotency converges in 250 s |
| "Redis as source of truth?" | Authoritative **cache** cluster; DynamoDB/Cassandra/Aurora are the systems of record |
| "Why checksums?" | Cheap comparison at volume; full values fetched only for mismatches |

---

# 19. Timeline — end to end

```
PHASE 0  SETUP
   | inventory, replica-RDB memory analysis, Redis 6 provisioned (TLS, ACL, io-threads)
   | load test, failover drill, dark deploy of routing/writer/mirror, flags, dashboard, T0 offsets
   v
PHASE 1  DUAL WRITE
   | tombstones ON; redis6-writer group (Lua CAS, retries, DLT) catches up
   | gateway edge mirror (conn, idem) fire-and-forget; Pub/Sub dual-subscribe
   v
PHASE 2  ASYNC BACKFILL WITH VERSIONING
   | per-primary SCAN, batch 800–1000 (adjustable); SET NX PXAT / Lua create-if-absent
   | skip TTL < 60 s; checkpoints after acks; throttle 70%/55%
   | reconciliation (forward, reverse, sampled checksums); tombstones OFF
   v
PHASE 3  READ SWITCH
   | 3a shadow 10 -> 25 -> 50% ; 48 h zero defects (99.99% raw, 100% true)
   | 3b canary 10 -> 25 -> 50 -> 100% sticky by device_uuid ; publisher switch
   v
PHASE 4  CUTOVER
   | Redis 6 authoritative; redis3-writer + reverse mirror for 48 h; spin-down
   v
PHASE 5  CLEANUP
   | remove migration code/flags; rotate creds; RESP3 client tracking for router
```

---

# 20. Cheat sheet

## 20.1 Numbers

| Number | Meaning | Label |
| --- | --- | --- |
| Redis 3.x → 6.x | Versions (6.2 assumed) | [Notes] |
| ~20M | Keys migrated | [Notes] |
| ~15K/s | Peak requests | [Notes] |
| 100K+ / ~20 pods | Device sockets / gateway pods | [Notes] |
| 2 | Isolated consumer groups (Redis 3 writer, Redis 6 writer) | [Notes] |
| 800–1000 | Backfill batch size (adjustable) | [Notes] |
| 250 s | Idempotency key TTL (CoAP exchange lifetime) | [Notes] |
| 60 s | Skip keys with less remaining TTL | [Established] |
| 70% / 55% | Backfill pause / resume CPU | [Established] |
| 24 h | Tombstone TTL | [Established] |
| ±2 s / 1 s | TTL tolerance / re-check delay | [Established] |
| 99.99% → 100% | Raw match → true parity | [Notes] / [Established] |
| 48 h | Zero-defect validation window | [Established] |
| 10 / 25 / 50 / 100% | Read switch stages | [Notes] |
| p99 × 1.2 / 15 min | Canary abort trigger | [Established] |
| 48 h | Redis 3 dual-write fallback after cutover | [Notes] |
| ≤ 70% maxmemory | Capacity target (no-OOM guarantee) | [Established] |
| ~2 ms → ~0.1 ms | Router lookup after RESP3 client caching | [Notes, Illustrative] |

## 20.2 Five pillars

1. **Defensive setup:** headroom proven, flags and monitoring before any traffic.
2. **Isolated dual write:** a separate consumer group for Redis 6, plus a non-blocking edge mirror and Pub/Sub dual-subscribe.
3. **Versioned, create-only backfill:** `SET NX PXAT`, Lua create-if-absent, tombstones.
4. **Evidence-based validation:** checksums + TTL, re-check classification, zero defects.
5. **Reversible cutover:** device-sticky canary and a 48 h warm fallback.

## 20.3 Thirty-second architecture

```
Kafka (key=device_uuid) --+--> redis3-writer --> Redis 3
                          +--> redis6-writer --> Redis 6   (Lua CAS, tombstones, DLT)
Vert.x gateway --> Redis 3 --fire&forget--> Redis 6       (conn, idem; heartbeat heals)
SCAN migrator: Redis 3 --SET NX PXAT--> Redis 6           (create-only)
Validator: checksums + TTL -> 99.99% raw / 100% true
Reads: shadow 10/25/50% -> canary 10/25/50/100% -> Redis 6 authoritative -> 48h -> spin down
```

## 20.4 Three sentences that defuse the hardest follow-ups

1. "The backfill could only create keys, using `SET NX` with the absolute expiry in one atomic command, never `SETNX` then `EXPIRE`, so live data always won."
2. "Redis 6 had its own consumer group with its own retries and DLQ, so a failure in the new cluster could never touch the old one."
3. "Ephemeral keys didn't need a backfill. Once we'd mirrored them for longer than their TTL, the new cluster had all of them."

---

# 21. Verification checklist — gaps in the notes, closed

* [x] 20M vs 30M keys / 15K vs 10K RPS: use 20M / 15K consistently (1.1 #1).
* [x] Kafka groups vs fire-and-forget: both, for different key families (6.1–6.3).
* [x] 99.99% vs 100%: raw vs true parity after re-check (10.2).
* [x] Replication rejection: accurate wording (7.0).
* [x] `SETNX` → `SET NX PXAT` (8.4, 9.4).
* [x] Timestamp atomicity: Lua CAS (7.5).
* [x] Deletes: tombstones + reverse orphan pass (9.3, 9.5).
* [x] Gateway/router ACL scope corrected (4.6).
* [x] Phase 3 split into shadow (3a) and live canary (3b) (10.4).
* [x] Rate-limit / idempotency / registry cutover strategy (3.3, 6.3).
* [x] Pub/Sub migration (6.4).
* [x] Lua script loading and replication semantics (7.5, 13.2).
* [x] No-OOM guarantee method (4.5).
* [x] New group start offset (6.2).
* [x] "Source of truth" wording (0.2, 10.7).
* [x] Client split and RESP2 pinning for Redis 3 (5.3, 13.3).

**Before the interview:** fill in Section 1.2 (topology, team, exact Redis 6 minor version, durations) from memory, or keep those answers generic.

---

# 22. Reference notes

## 22.1 SmartThings-Material (supplied)

* `SmartThings-Material/Redis Migration.md`: need for migration (I/O threads, TLS/ACL, RESP3); rejected `REPLICAOF`; the check-and-set race; 4-phase rollout; two consumer groups with DLQ; SCAN 800–1000 with `SETNX`; canary 10→25→50%; validation worker; 48 h dual write.
* `SmartThings-Material/Project Related Questions.md`: zero-downtime migration of 20M keys at 15K RPS; fire-and-forget async writes; validation worker at 99.99%; LaunchDarkly; gateway Redis usage (ZSET + Lua rate limit, `SET NX EX 250` idempotency, connection registry, sharded Pub/Sub); DLQ taxonomy; Datadog golden signals.
* `SmartThings-Material/Samsung IoT Architecture Modules.md`: end-to-end modules, persistence (Cassandra, DynamoDB, Aurora), observability results.
* `SmartThings-Material/Claude Reference/07_SmartThings_Platform_Atlas.md`: public platform context.

## 22.2 Technical documentation

* Redis SET (`NX`, `PX`, `PXAT` 6.2+): https://redis.io/docs/latest/commands/set/
* Redis SETNX (and why `SET NX` is preferred): https://redis.io/docs/latest/commands/setnx/
* Redis SCAN: https://redis.io/docs/latest/commands/scan/
* Redis PTTL / PEXPIREAT: https://redis.io/docs/latest/commands/pttl/ · https://redis.io/docs/latest/commands/pexpireat/
* Redis Lua scripting and effects replication: https://redis.io/docs/latest/develop/interact/programmability/eval-intro/
* Redis transactions: https://redis.io/docs/latest/develop/interact/transactions/
* Redis ACL: https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/
* Redis TLS: https://redis.io/docs/latest/operate/oss_and_stack/management/security/encryption/
* Redis client-side caching (RESP3 tracking): https://redis.io/docs/latest/develop/reference/client-side-caching/
* Redis Cluster specification: https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/
* Redis 6 I/O threads (redis.conf `io-threads`): https://raw.githubusercontent.com/redis/redis/6.2/redis.conf
* Lettuce: https://redis.github.io/lettuce/ · Spring Data Redis: https://docs.spring.io/spring-data/redis/reference/
* Vert.x Redis client: https://vertx.io/docs/vertx-redis-client/java/
* Spring Kafka error handling / DLT: https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html
* Kafka consumer group offset reset: https://kafka.apache.org/documentation/#basic_ops_consumer_group
* LaunchDarkly percentage rollouts: https://docs.launchdarkly.com/home/releases/percentage-rollouts
* Stripe, "Online migrations at scale": https://stripe.com/blog/online-migrations

---

# Final reminder

* **Phase 0 made it abortable:** headroom, flags and monitoring before any traffic.
* **Phase 1 isolated the risk:** a separate consumer group, a non-blocking edge mirror, Pub/Sub dual-subscribe.
* **Phase 2 made it correct:** create-only backfill, versioned live writes, tombstones.
* **Phase 3 proved it:** checksums, TTLs, re-check classification, a staged device-sticky switch.
* **Phase 4 kept it reversible:** a 48 h warm fallback, then spin-down.

Three major versions, three write paths, one rule: **only a newer timestamp may overwrite; everything else may only create.**
