# Redis Migration Master Guide — Version 3

## Samsung SmartThings / OCF · Java + Vert.x · Kafka · Managed Redis Cluster 5.0 → Redis 6.2

&gt; **Purpose:** A durable technical reference for understanding, explaining, and defending the application-side Redis migration in an SDE2 interview. This version incorporates the detailed project answers supplied after the first two editions.

&gt; **Accuracy rule:** Project-specific statements in this guide are based on the details you supplied. Public SmartThings architecture material is used only for platform context. General technical notes are clearly separated from claims about what your team actually implemented. If a detail is uncertain, it is marked rather than silently invented.

\-------------------------------------------------------------------------------- 

# 0\. Executive summary — read this first

You led the application-side migration for a group of Samsung SmartThings OCF microservices built with Java and Vert.x. The application used an internally managed Redis Cluster running Redis 5.0\. Samsung IT provisioned a separate managed Redis 6.2 Cluster. The destination cluster was larger: 8 primaries and 8 replicas, compared with 6 primaries and 6 replicas in the old cluster, and approximately 30% more memory capacity.

The Redis data was used for low-latency retrieval of device state, session information, and cached API responses. PostgreSQL and ScyllaDB were the persistent sources of truth for the relevant domains. Redis was treated as a read-through cache rather than the durable system of record. If Redis data was lost, the application could rebuild the required state from event history in Kafka and baselines from the persistent databases.

The migration was application-driven and did not copy RDB or AOF files. It used two complementary data flows:

1. **Live change propagation:** Existing Java/Vert.x event producers continued publishing the existing JSON events to approximately 8–10 scenario-specific Kafka topics. The producers did not need to change. The Redis-writing consumer groups were extended with a temporary shared migration component. Those consumers processed events asynchronously and wrote to both the legacy Redis Cluster and the new Redis 6.2 Cluster. Kafka offsets were manually committed only after both Redis writes had completed successfully. The processing guarantee was at-least-once, with timestamp-based idempotency to tolerate duplicates and older events.
2. **Historical backfill:** A custom Java-based reactive migration utility scanned the legacy Redis Cluster primary shards individually using `SCAN` with `COUNT 1000`. It fetched String and Hash values, checked remaining TTLs, and pipelined writes into Redis 6.2\. It saved per-shard scan cursors and completion markers in a PostgreSQL tracking table. Keys with less than 60 seconds of remaining TTL were skipped. Stale telemetry keyspaces were intentionally excluded from the migration.

During the migration, application reads continued to use legacy Redis. A percentage of reads was also sent asynchronously to Redis 6.2 for shadow comparison. After 48 hours of zero data mismatches and stable P99 latency, LaunchDarkly controlled a gradual read cutover of 1%, 10%, 50%, and finally 100%. Kafka consumers continued dual-writing for 14 days after full cutover. The old cluster stayed available and current during that period, making a feature-flag rollback possible. The infrastructure teardown was performed by DevOps after coordination with you.

The migration covered approximately 30 million device-related keys and around 50 GB of data, completed without a device-facing downtime window, and delivered an approximately 15% reduction in P99 read latency on the new cluster.

## 0.1 The one-minute answer

&gt; We had an internally managed Redis 5.0 Cluster backing our Samsung SmartThings OCF microservices. It was used for low-latency device state, session information, and cached API responses, while PostgreSQL and ScyllaDB remained the persistent sources of truth. We needed to move to a newly provisioned Redis 6.2 Cluster without interrupting traffic from a fleet of around 30 million devices.

&gt; Samsung IT owned the Redis infrastructure and provisioned the new 8-primary, 8-replica cluster. I led the application-side migration with two other backend engineers. We extended the existing Kafka consumers with a shared migration component so that relevant events asynchronously updated both the old and new Redis clusters. The producers and existing event payloads did not need to change.

&gt; In parallel, I implemented a Java-based SCAN utility that iterated over each old-cluster primary, fetched the active String and Hash keyspaces, preserved remaining TTLs, and pipelined writes into Redis 6.2\. We tracked scan progress in PostgreSQL. Application reads stayed on the legacy cluster while we ran shadow reads against Redis 6.2 and compared the results.

&gt; After 48 hours of zero mismatches and stable P99 latency, we used LaunchDarkly to move reads gradually through 1%, 10%, 50%, and 100%. We kept dual writes running for another 14 days so the old cluster remained warm for rollback. We migrated roughly 30 million device-related keys, around 50 GB, without a device-facing downtime window, and saw about a 15% reduction in P99 read latency.

## 0.2 What this story is — and is not

* It is an **application-side migration between two separately provisioned managed Redis Clusters**.
* It is **not** a Redis Docker-image rebuild or a Kubernetes Redis deployment performed by you.
* It is **not** an OCF protocol migration. OCF is the device-facing integration context; the work was a backend cache migration.
* It is **not** an RDB/AOF restore. Historical keys were copied with an application-driven SCAN utility.
* It is **not** a claim that Kafka alone moved the old dataset. Kafka propagated live changes; SCAN copied historical data.
* It is **not** a claim that Redis was the durable source of truth. Your description says PostgreSQL/ScyllaDB were persistent sources of truth.

\-------------------------------------------------------------------------------- 

# 1\. Confirmed project facts and boundaries

| Area                           | Project detail                                                                   | Confidence / boundary                                          |
| ------------------------------ | -------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Product context                | Samsung SmartThings / OCF microservices                                          | Supplied project context                                       |
| Application runtime            | Java + Vert.x                                                                    | Supplied project context                                       |
| Team size                      | Three backend engineers; you led the migration module                            | Your recollection                                              |
| Old Redis                      | Internally managed Redis 5.0 Cluster                                             | Your recollection                                              |
| Old topology                   | 6 primaries + 6 replicas                                                         | Your recollection                                              |
| New Redis                      | Newly provisioned managed Redis 6.2 Cluster                                      | Your recollection                                              |
| New topology                   | 8 primaries + 8 replicas                                                         | Your recollection                                              |
| Capacity change                | About 30% more memory capacity                                                   | Your recollection; exact unit/capacity not specified           |
| Infrastructure owner           | Samsung IT / infrastructure team; DevOps later handled teardown                  | Your recollection                                              |
| Application owner              | You led application-side work and coordinated cutover                            | Your recollection                                              |
| Redis Docker image             | Your team did not create a new Redis image                                       | Confirmed by your answer                                       |
| Redis use                      | Device state, sessions, cached API responses                                     | Your answer                                                    |
| Durable source of truth        | PostgreSQL / ScyllaDB, depending on the domain                                   | Your answer; exact ownership per key family should be verified |
| Recovery                       | Rebuild by replaying Kafka events and fetching baselines from persistent DB      | Your answer                                                    |
| Key encoding                   | JSON                                                                             | Your answer                                                    |
| Redis types                    | Strings and Hashes primarily                                                     | Your answer                                                    |
| TTL                            | Temporary/session keys expire; example 24h; core metadata may be persistent      | Your answer                                                    |
| Migration scope                | Active device state and session keyspaces; stale telemetry excluded              | Your answer                                                    |
| Redis logical DB               | DB 0 only                                                                        | Your answer; expected for Redis Cluster                        |
| Kafka                          | About 8–10 relevant topics, separated by scenarios                               | Your answer                                                    |
| Consumer groups                | Multiple per topic; only Redis-writing groups changed                            | Your answer                                                    |
| Producers                      | Existing producers and payloads were unchanged                                   | Your answer                                                    |
| Consumer framework             | Vert.x Kafka Client                                                              | Your answer                                                    |
| Consumer offset policy         | Manual commit after async writes to both Redis clusters succeed                  | Your answer                                                    |
| Delivery semantics             | At-least-once                                                                    | Your answer                                                    |
| Historical backfill            | Custom Java reactive SCAN utility                                                | Your answer                                                    |
| SCAN batch hint                | `COUNT 1000 `                                                                    | Your answer; COUNT is a hint, not a guaranteed page size       |
| Backfill tracking              | Per-shard cursor and completion state persisted in PostgreSQL                    | Your answer                                                    |
| TTL migration                  | `PTTL`; destination expiration applied from remaining TTL; skip below 60 seconds | Your answer                                                    |
| Pipelining                     | Hundreds of batched writes concurrently                                          | Your answer                                                    |
| Read behavior during migration | Legacy Redis remained the application read source                                | Your answer                                                    |
| Shadow reads                   | Asynchronous percentage-based shadow comparison                                  | Your answer                                                    |
| Read switching                 | LaunchDarkly; 1%, 10%, 50%, 100%                                                 | Your answer                                                    |
| Read validation                | Zero mismatches over 48 hours; stable P99                                        | Your answer                                                    |
| Dual-write soak                | 14 days after 100% cutover                                                       | Your answer                                                    |
| Legacy retention               | 14 days after full cutover                                                       | Your answer                                                    |
| Data scale                     | Approximately 30M device-related keys and 50 GB                                  | Your estimate                                                  |
| Traffic                        | About 10K OCF requests/sec and 25K–30K Redis operations/sec                      | Your estimate                                                  |
| Result                         | No device-facing downtime; about 15% lower P99 read latency                      | Your answer                                                    |
| Datadog                        | Custom migration dashboard built by you                                          | Your answer                                                    |
| Security changes               | Redis 6.2 used TLS and separate ACL credentials                                  | Your answer                                                    |

## 1.1 Important unresolved details — do not invent these

Some answers need a final technical clarification before you present the story as a precise implementation narrative:

1. **Vert.x Redis Client versus Lettuce:** These are separate Java Redis client libraries. Your answers mention both. A likely split is that Vert.x services used the Vert.x Redis Client while the standalone Java SCAN utility used Lettuce, but that is not yet confirmed. State the exact division only after checking your code/dependencies.
2. **Atomic timestamp check:** You said backfill writes respected timestamps and Kafka consumers rejected older timestamps, while also saying no Lua scripts were used. A simple `GET → compare timestamp → SET` sequence is not atomic against another writer. Be ready to explain whether you used `WATCH/MULTI`, a per-key serialization/locking mechanism, a version-aware shared component, or another guard.
3. **Delete-versus-backfill race:** A delete event can remove a key while a SCAN batch that fetched the old value is still waiting to write it. Without a tombstone/version marker or another ordering mechanism, the stale backfill can resurrect the deleted key. The precise protection needs confirmation.
4. **Cached API responses:** You initially said Redis stored cached API responses, but the migration scope you later specified was active device state and session keyspaces, with stale telemetry purged. Confirm whether API-response cache entries were copied, deliberately expired, or simply repopulated on demand.
5. **Client connection exhaustion:** You remember shadow reads causing Lettuce connection exhaustion and resolving it by adjusting reactive thread-pool sizing. Connection-pool limits and in-flight concurrency are related but not identical. Confirm whether you changed pool size, bounded concurrency, worker/event-loop sizing, or more than one setting.
6. **Backpressure at 70% CPU:** You described sleeping the thread when legacy Redis CPU crossed 70%. In a reactive Vert.x system, this should be a dedicated backfill worker/scheduler, not a Vert.x event-loop thread. Verify which thread was paused or throttled.
7. **DLQ behavior:** Confirm whether the source offset was committed only after the failed record had been durably published to the DLQ, and whether the DLQ flow was per-record or per-batch.
8. **Exact topic/group responsibilities:** Use sanitized labels in interviews. Do not invent internal topic names or imply that every platform topic wrote to Redis.

These are not reasons to discard the story. They are the handful of details most likely to attract a deeper follow-up from a strong interviewer.

\-------------------------------------------------------------------------------- 

# 2\. SmartThings and OCF context: where the project fits

The SmartThings Platform Atlas supplied with this project is a public-source field guide, not an internal Samsung architecture document. It explicitly states that Samsung has not published the complete end-to-end internal architecture and that some component descriptions are reported or inferred. Use it to understand the ecosystem, not as proof of every internal service boundary.

## 2.1 SmartThings mental model

At platform level, SmartThings brings together:

* The SmartThings app and other clients.
* Cloud services that manage devices, state, events and automations.
* Hubs and local device protocols.
* Devices connected through different integration paths.
* Developer and partner integrations.

The Atlas explains that OCF is one of several device-facing integration paths. Samsung appliances and TVs can use OCF; other devices can connect through MQTT, hubs, partner clouds, or other supported paths. Your migration concerned the OCF microservice path, not every SmartThings device path.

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
                                           |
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

This diagram is a contextual model. It does not assert that all SmartThings traffic enters your services or that the OCF ingress implementation is publicly known.

## 2.3 What OCF is not in this migration

OCF defines device/resource interaction and security. Redis migration changes the cloud application's data infrastructure. The device protocol and device firmware did not need to change merely because the backend moved from Redis 5.0 to Redis 6.2.

A useful interview sentence:

&gt; OCF is the device integration context for the services I worked on. The migration itself was below that layer: we changed the Redis backing those Java/Vert.x services, while keeping the device-facing service behavior available.

\-------------------------------------------------------------------------------- 

# 3\. Why Redis was there, and what data it held

## 3.1 Role of Redis

Your description is a **read-through cache** backed by durable stores:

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
                   Cache population

```

The primary database differs by domain. Do not say every Redis key was sourced from both PostgreSQL and ScyllaDB unless that is accurate for your service.

## 3.2 Why the cache mattered

* OCF services needed low-latency access to frequently requested state.
* Session and temporary state could be read repeatedly without hitting the durable database on every request.
* JSON made values inspectable and interoperable across multiple microservices.
* The cache could be rebuilt from durable baselines and replayable events, which made a separate cluster migration more practical than a durable-database migration.

## 3.3 Key examples

These are sanitized examples based on the key shape you supplied, not literal production keys:

```
device:{deviceId}:state
    -&gt; JSON string containing online/offline status,
       current properties, and update timestamp

 device:{deviceId}:session
    -&gt; temporary session data, generally with TTL

device:{deviceId}:metadata
    -&gt; Hash containing independently updated fields

```

Example String value:

```
{
  "deviceId": "device-101",
  "status": "ONLINE",
  "properties": {
    "temperature": 22,
    "switch": "ON"
  },
  "timestamp": 1794260000
}

```

Example Hash:

```
HGETALL device:{deviceId}:metadata

manufacturer -&gt; Samsung
model        -&gt; example-model
firmware     -&gt; 4.2.1

```

The braces in `device:{deviceId}:...` may be Redis Cluster hash tags if they were literal. If so, keys for one device are placed in the same hash slot. Confirm whether the braces were actual key syntax or merely notation in this guide.

## 3.4 TTL semantics

* Session keys and temporary states had expirations; 24 hours is an example you gave.
* Core device metadata could be persistent until explicitly deleted.
* TTL is a correctness property, not just a cleanup feature. Extending a 10-minute-old key to a fresh 24 hours changes application behavior.
* A key with no expiry must remain persistent. A missing key must not be recreated accidentally.

For `PTTL`:

| Return                | Meaning                   | Migration action                                       |
| --------------------- | ------------------------- | ------------------------------------------------------ |
| Positive milliseconds | Remaining lifetime        | Apply a corresponding remaining TTL to the destination |
| `-1 `                 | Key exists without expiry | Write destination key without expiry                   |
| `-2 `                 | Key no longer exists      | Skip it; do not recreate it                            |

The SCAN utility skipped keys with less than 60 seconds remaining to avoid carrying near-expiry entries into the destination during the backfill race window.

## 3.5 Migration scope

You specified that the migration preserved active device-state and session keyspaces and intentionally purged stale telemetry keyspaces to save memory. The API-response cache's precise treatment remains to be verified. Do not say “we migrated every key in Redis” if some keyspaces were intentionally excluded.

\-------------------------------------------------------------------------------- 

# 4\. Redis infrastructure: managed clusters, topology, security

## 4.1 Who hosted Redis?

Redis was an internally managed service. Samsung IT / infrastructure provisioned and operated the Redis clusters. Your application team consumed them through cluster endpoints and credentials.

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
| Java / Vert.x OCF application team                   |
|                                                     |
|  Redis client setup, dual-cluster integration,       |
|  data migration, validation, read routing, cutover  |
+-----------------------------------------------------+

```

The service being “managed” does not mean it was necessarily a public managed product such as ElastiCache. Describe it as an internally managed Redis service unless you know the underlying product.

## 4.2 Old and new topology

```
OLD: Redis 5.0 Cluster                 NEW: Redis 6.2 Cluster

+---------------------+                +---------------------+
| Primary 1           |                | Primary 1           |
| Replica 1           |                | Replica 1           |
+---------------------+                +---------------------+
| Primary 2           |                | Primary 2           |
| Replica 2           |                | Replica 2           |
+---------------------+                +---------------------+
| Primary 3           |                | Primary 3           |
| Replica 3           |                | Replica 3           |
+---------------------+                +---------------------+
| Primary 4           |                | Primary 4           |
| Replica 4           |                | Replica 4           |
+---------------------+                +---------------------+
| Primary 5           |                | Primary 5           |
| Replica 5           |                | Replica 5           |
+---------------------+                +---------------------+
| Primary 6           |                | Primary 6           |
| Replica 6           |                | Replica 6           |
+---------------------+                +---------------------+
                                        | Primary 7           |
                                        | Replica 7           |
                                        +---------------------+
                                        | Primary 8           |
                                        | Replica 8           |
                                        +---------------------+

  6 primaries + 6 replicas             8 primaries + 8 replicas
                                         ~30% more memory capacity

```

This was both a version upgrade and a capacity scale-up. The new cluster was separately provisioned, not an in-place Redis upgrade performed by your application.

## 4.3 Redis Cluster fundamentals you should be able to explain

* Redis Cluster divides the keyspace into 16,384 hash slots.
* Each primary owns a subset of slots; keys are routed to the primary responsible for their slot.
* Replicas provide failover capability for primaries.
* A cluster-aware client uses seed nodes to discover the topology and route commands. Redirections such as `MOVED` and `ASK` are part of the cluster protocol.
* Cluster replication is asynchronous. Reading from primaries avoids ordinary replica-read lag, but it does not make the entire Redis Cluster or the multi-system Kafka/cache workflow linearizable.
* Redis Cluster supports logical database 0 only; `SELECT` to a different logical database is not supported.

## 4.4 Why 8 primaries instead of 6?

Your answer was that the new cluster was scaled up for growth and had about 30% more memory. More primaries distribute the hash-slot range and workload across more nodes, increasing aggregate capacity and potential throughput. It also increases the number of nodes to monitor and the number of shard-level migration/validation targets.

Do not claim the migration itself needed eight primaries. The 8-primary design was an infrastructure sizing decision made with IT.

## 4.5 Connection configuration

The application received multiple seed-node endpoints rather than assuming a single fixed node. The cluster-aware client discovered topology and routed commands to the correct primary. The application needed separate configuration for old and new clusters during migration.

Conceptual configuration (sanitized):

```
redis.legacy.nodes=legacy-node-a:6379,legacy-node-b:6379
redis.v6.nodes=redis6-node-a:6379,redis6-node-b:6379
redis.database=0
redis.connect.timeout=...
redis.command.timeout=...
redis.username=...
redis.password=...
redis.tls.enabled=true

```

This is illustrative. Do not provide actual hostnames, credentials, VPC identifiers, or internal endpoint names in an interview.

## 4.6 Redis 5.0 → Redis 6.2 security changes

Your description:

* Legacy cluster relied on network-level isolation.
* Redis 6.2 required TLS encryption in transit.
* Redis 6.2 used distinct ACL credentials rather than one shared default password.
* IT provisioned the destination-side security configuration; the application had to use the corresponding endpoint and credentials.

Redis 6 introduced ACLs and TLS support. ACLs allow separate users with restricted command and key permissions. Redis 6 I/O threading is a capability, but it is not safe to say that it automatically improved performance: server configuration and workload determine whether it was enabled and beneficial.

\-------------------------------------------------------------------------------- 

# 5\. Java, Vert.x, Redis client architecture

## 5.1 Shared reactive data-access layer

Redis access was standardized through a shared reactive client/repository abstraction used by multiple OCF microservices.

```
               OCF microservices

       +-------------+  +-------------+  +-------------+
       | Service A   |  | Service B   |  | Service C   |
       | Vert.x      |  | Vert.x      |  | Vert.x      |
       +------+------+  +------+------+  +------+
              |                |                |
              +----------------+----------------+
                               |
                               v
                 +---------------------------+
                 | Shared reactive Redis     |
                 | client / repository layer|
                 |                           |
                 | - cluster configuration   |
                 | - connection lifecycle    |
                 | - command abstraction     |
                 | - timeouts and errors     |
                 +-------------+-------------+
                               |
                   +-----------+-----------+
                   |                       |
                   v                       v
             Legacy Redis 5.0        Redis 6.2

```

The application code did not need to contain Redis host/port details in every business operation. The shared layer could centralize connection management and domain-specific access methods.

## 5.2 Producer and consumer deployments

Kafka producers and Redis-consuming processors were separate deployable Vert.x applications:

```
+----------------------------+
| Vert.x OCF service         |
|                            |
| Receives/processes events  |
| Publishes existing JSON    |
| events to Kafka            |
+-------------+--------------+
              |
              v
       Scenario Kafka topics
              |
              v
+----------------------------+
| Existing Vert.x consumers  |
|                            |
| Redis-writing groups       |
| Extended for migration     |
+-------------+--------------+
              |
              v
+----------------------------+
| Shared temporary Redis     |
| migration component        |
|                            |
| write old + new cluster    |
+----------------------------+

```

The producers and event payload schemas did not need to change. The application change was on the Redis-consuming side.

## 5.3 Client-library clarification

Your recollection mentions both the Vert.x Redis Client and Lettuce. These are distinct Java client libraries, not two names for the same client. The cleanest working interpretation is:

* Vert.x Redis Client was used by the Vert.x application/consumer pipeline.
* Lettuce was used by the standalone Java SCAN migration utility, or in a specific shared adapter.

This split is plausible but not yet confirmed. Before an interview, check Maven/Gradle dependencies or the code imports. The official Lettuce guide describes synchronous, asynchronous and reactive APIs plus cluster support. Vert.x also has its own Redis client API. Do not say “Vert.x Redis Client is backed by Lettuce” unless your implementation actually wrapped it that way.

## 5.4 Event-loop discipline

Vert.x relies on non-blocking event loops. Network calls should be asynchronous; CPU-heavy or blocking migration work should run on a worker/executor rather than blocking the event loop. The adaptive backfill pause at 70% legacy Redis CPU should throttle the migration worker or scheduled backfill flow, not call `Thread.sleep()` on an event-loop thread.

\-------------------------------------------------------------------------------- 

# 6\. Kafka architecture: topics, consumer groups, ordering

## 6.1 Topic model

Approximately 8–10 core topics were relevant to device state and session synchronization. Topics represented different scenarios, including:

* Device state updates.
* Device lifecycle events such as onboarding and deletion.
* Device connectivity changes such as online/offline heartbeats.
* Other scenario-specific device/session synchronization flows.

Use generic names during interview preparation unless the actual internal names are safe and you remember them:

```
Kafka cluster
  |
  +-- topic-device-state
  |       +-- consumer group: cache-state-writers
  |       +-- consumer group: audit-to-scylla
  |
  +-- topic-device-lifecycle
  |       +-- consumer group: lifecycle-cache-writers
  |       +-- consumer group: lifecycle-audit
  |
  +-- topic-device-connectivity
  |       +-- consumer group: connectivity-cache-writers
  |       +-- consumer group: connectivity-analytics
  |
  +-- ... other scenario topics

```

These labels are examples, not actual internal topic/group names.

## 6.2 Why multiple consumer groups?

A consumer group is a logical subscriber. Consumers inside one group divide the topic's partitions among themselves. A separate group independently reads its own copy of the topic stream and maintains its own offsets.

For your system:

* Topics represented different processing scenarios.
* Each topic could have more than one consumer group.
* Some groups wrote cache data to Redis.
* Other groups handled a different workflow, such as audit persistence in ScyllaDB.
* Only the Redis-writing groups were modified for dual-cluster writes.
* Groups scaled independently; high-volume connectivity heartbeat processing had more consumer instances than lower-volume lifecycle processing.

## 6.3 Device ID as partition key

Events were partitioned by `deviceId`. This preserves ordering for a device within a topic/partition, provided the producer consistently uses the same key and processing within the consumer does not reorder asynchronous writes.

```
Topic: device-state (example)

Partition 0: device-101 events -&gt; offset 10, 11, 12 ...
Partition 1: device-202 events -&gt; offset 20, 21, 22 ...
Partition 2: device-303 events -&gt; offset 30, 31, 32 ...

Consumer group:
  Consumer A -&gt; Partition 0
  Consumer B -&gt; Partition 1
  Consumer C -&gt; Partition 2

```

Kafka ordering is per partition, not global across the entire topic or across different topics. Since you said different topics generally maintained distinct keyspaces, cross-topic key contention was reduced. Do not claim cross-topic total ordering.

## 6.4 Event envelope

The existing producer payload was JSON and included the device identifier, event type, timestamp/version and nested data. A sanitized example:

```
{
  "deviceId": "device-101",
  "eventType": "DEVICE_STATE_UPDATED",
  "timestamp": 1794260000,
  "version": 42,
  "payload": {
    "status": "ONLINE"
  }
}

```

The sample field names and values are illustrative. The important confirmed detail is that producers already supplied the device state, timestamp and version required by consumers; the producers did not need to be modified for the migration.

## 6.5 Consumer offset handling

You used manual offset commits. The consumer committed the source offset only after asynchronous writes to both Redis clusters completed successfully.

```
Kafka record
    |
    v
Consumer receives record
    |
    v
Write to legacy Redis -----+
    |                      |
    v                      v
Write to Redis 6       both async operations
    |                      |
    +----------+-----------+
               |
         both succeeded?
           /       \
         yes       no
          |         |
          v         v
   commit offset  bounded retry
                    |
              exhausted?
                /   \
              no     yes
              |       |
          retry    failure/DLQ

```

The effective delivery guarantee was at-least-once. If both writes succeeded but the process failed before the offset commit, Kafka could redeliver the event. The consumer therefore needed idempotent Redis updates.

For permanent poison-pill records, the consumer used a DLQ. A safe pattern is to commit the source offset only after the failed record has been durably accepted by the DLQ; verify that this was the actual behavior.

## 6.6 Failure handling

| Scenario                             | Your described behavior                               | Consequence                                                          |
| ------------------------------------ | ----------------------------------------------------- | -------------------------------------------------------------------- |
| Redis 6 transient failure            | Catch exception, bounded exponential backoff retry    | Offset not committed; event is retried                               |
| Legacy write succeeds, Redis 6 fails | Fail message processing; retry both idempotent writes | Legacy may receive same event more than once                         |
| Consumer unavailable                 | Events accumulate in Kafka within retention           | Consumer resumes from last committed offset                          |
| Persistent poison pill               | DLQ path and alerting                                 | Must ensure durable DLQ publication before advancing source offset   |
| Crash after writes but before commit | Kafka can redeliver                                   | At-least-once semantics; idempotency prevents duplicate state change |

## 6.7 Timestamp-based idempotency

The consumer compared the incoming event timestamp with the timestamp already stored in the Redis JSON payload. Older updates were ignored; newer updates were applied.

Conceptually:

```
incoming event timestamp = 120
current cached timestamp = 125

120 &lt; 125  -&gt; ignore stale event

incoming event timestamp = 130
current cached timestamp = 125

130 &gt; 125  -&gt; apply newer state

```

This protects against out-of-order or replayed state updates when the comparison and write are correctly coordinated. The atomicity mechanism is one of the important implementation details to verify (see Section 14).

\-------------------------------------------------------------------------------- 

# 7\. Live dual-write migration through Kafka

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

```

Application reads came from legacy Redis 5.0.

## 7.2 During migration

```
                         Kafka cluster
                   (8–10 scenario topics)
                              |
                 +------------+------------+
                 |            |            |
                 v            v            v
              Topic A      Topic B      Topic C
                 |            |            |
                 v            v            v
            Redis group  Redis group  Redis group
                 |            |            |
                 +------------+------------+
                              |
                              v
                 Shared temporary migration
                         component
                              |
                  +-----------+-----------+
                  |                       |
                  v                       v
          Legacy Redis 5.0          Redis 6.2
             Cluster                Cluster

Application read path during this phase:
              Application -&gt; Legacy Redis 5.0

```

Only the Redis-writing consumer groups were changed. Audit or other consumer groups continued their existing responsibilities.

## 7.3 Why keep the old cluster as the read source?

* The old Redis was already proven in production.
* New Redis was being populated and validated in parallel.
* The new environment could be tested without changing device-facing read behavior.
* A migration issue in Redis 6.2 did not immediately affect the primary response path.

## 7.4 Why asynchronous propagation?

The producer did not wait for the new Redis write to complete as part of the device-facing flow. Kafka separated event production from cache synchronization. This improved isolation and allowed the consumer side to retry and scale independently.

The trade-off is propagation lag: Redis 6.2 may temporarily be behind the old cluster while an event is waiting in Kafka or being retried. This is acceptable during migration only because application reads continued to use legacy Redis until the destination passed validation.

\-------------------------------------------------------------------------------- 

# 8\. Historical backfill with a custom SCAN utility

## 8.1 Why a separate backfill was necessary

Kafka dual writes only carry changes published after that flow is active. Redis 6.2 also needed the pre-existing active device-state and session entries. The SCAN utility copied that historical keyspace.

The migration deliberately did not restore an RDB/AOF file. It was application-driven, selective, and domain-aware.

## 8.2 Cluster-aware scanning

The utility connected using the legacy cluster endpoint and discovered topology. It then explicitly targeted each primary shard individually, tracking a separate cursor and completion marker per primary.

```
Legacy Redis 5.0 Cluster

+------------------+       +------------------+
| Primary 1        |       | Replica 1        |
| SCAN cursor 1    |       | not scanned      |
+------------------+       +------------------+

+------------------+       +------------------+
| Primary 2        |       | Replica 2        |
| SCAN cursor 2    |       | not scanned      |
+------------------+       +------------------+

             ...

+------------------+       +------------------+
| Primary 6        |       | Replica 6        |
| SCAN cursor 6    |       | not scanned      |
+------------------+       +------------------+

       Each primary is iterated separately.
       Each cursor/checkpoint is persisted.

```

## 8.3 SCAN loop

You used `SCAN` with `COUNT 1000`. COUNT is a work-size hint, not a promise that exactly 1,000 keys will be returned in every response. The utility must continue using the returned cursor until it reaches `0` for that node.

Pseudocode:

```
for each legacy primary node:
    load saved cursor for this node

    while cursor != 0:
        nextCursor, keys = SCAN(cursor, COUNT 1000)

        for each key in keys:
            inspect key type
            fetch String or Hash value
            read PTTL
            skip if key disappeared
            skip if remaining TTL &lt; 60 seconds
            apply timestamp / stale-write guard
            enqueue destination write

        pipeline a bounded batch of writes to Redis 6.2
        persist nextCursor in PostgreSQL
        cursor = nextCursor

    mark this primary complete in PostgreSQL

```

SCAN is incremental and avoids the production-blocking behavior associated with using `KEYS *` across a large keyspace. However, the keyspace may change during iteration and SCAN has limited guarantees; a migration must tolerate duplicates and concurrent updates.

## 8.4 Data-type handling

The backfill utility focused on String and Hash keys.

| Redis type | Source read    | Destination write                                    |
| ---------- | -------------- | ---------------------------------------------------- |
| String     | `GET key `     | `SET key value` plus expiry if needed                |
| Hash       | `HGETALL key ` | `HSET key field value ...` plus key expiry if needed |

The JSON schema and key naming scheme remained the same. No domain-level schema rewrite was required.

## 8.5 Pipelining and bounded concurrency

The utility pipelined hundreds of destination writes to improve throughput and reduce round-trip overhead. This was paired with adaptive backpressure so the migration did not overload the legacy cluster.

```
SCAN batch on legacy primary
          |
          v
Fetch and inspect values
          |
          v
Build bounded write batch
          |
          v
Pipeline SET / HSET to Redis 6.2
          |
          v
Wait for batch completion
          |
          v
Persist cursor and continue

```

Pipelining reduces network round trips; it does not make an arbitrary group of independent commands an atomic transaction. The utility still needed bounded concurrency, error handling and checkpoint discipline.

## 8.6 Progress tracking

A separate PostgreSQL tracking table persisted:

* Source cluster/shard identifier.
* Current SCAN cursor for that primary.
* Whether the shard scan had completed.
* Migration progress metadata needed to resume safely.

This allowed the utility to resume from stored progress instead of restarting every shard from the beginning after a process restart.

A conceptual tracking table:

| shard\_id | scan\_cursor | completed | updated\_at |
| --------- | ------------ | --------- | ----------- |
| primary-1 | 18432        | false     | ...         |
| primary-2 | 0            | true      | ...         |
| primary-3 | 917          | false     | ...         |

This table is illustrative; exact column names are not known.

## 8.7 TTL preservation

For each key, the utility queried `PTTL` on the legacy cluster. It applied the corresponding remaining lifetime to the destination key. Keys with less than 60 seconds remaining were skipped to avoid copying entries that were about to expire.

Be precise when explaining TTLs: a positive PTTL is milliseconds remaining; `-1` indicates no expiry; `-2` indicates the key no longer exists. The implementation should preserve persistent keys as persistent, skip missing keys, and apply an expiration only to keys that actually had one.

If there is a delay between reading source PTTL and applying the destination write, the exact implementation should account for elapsed time if strict TTL equivalence is required. Your recollection is that PTTL was checked and remaining TTL applied; do not claim finer precision than you can defend.

## 8.8 Adaptive backpressure

You throttled the historical scan primarily during off-peak hours and paused/delayed work when legacy Redis CPU crossed 70%.

This protects the live service by making the migration yield when the source cluster is under pressure. In a Vert.x/reactive application, ensure the sleep or wait happens on a dedicated migration worker/scheduler, never on a Vert.x event-loop thread.

\-------------------------------------------------------------------------------- 

# 9\. The hardest correctness issue: SCAN and live Kafka writes overlap

This is the core distributed-systems problem in your story.

## 9.1 Stale backfill overwrite

Suppose the legacy Redis has:

```
device:101:state -&gt; OFFLINE, timestamp=100

```

During backfill:

1. SCAN finds the key and the utility reads the old value at timestamp 100.
2. A new device event arrives with `ONLINE`, timestamp 110.
3. Kafka consumer writes timestamp 110 into Redis 6.2.
4. The delayed backfill writes timestamp 100 into Redis 6.2.

Without a stale-write guard, the destination regresses to an older state.

```
SCAN backfill reads timestamp 100
              |
              | delayed write
              v
         Redis 6.2 &lt;---------------- Kafka consumer writes timestamp 110
              |
              v
    Potential stale overwrite if 100 writes last

```

Your described solution was timestamp-based conflict handling: a write is accepted only when its timestamp is not older than the value already present in the destination.

## 9.2 Atomicity question

A timestamp comparison must be considered together with the write. If the code performs:

```
GET current value
compare timestamps in Java
SET new value

```

another writer can interleave between GET and SET. That is a check-then-act race. Kafka ordering by device ID does not serialize the SCAN utility with Kafka consumers.

Because you said no Lua scripts were used, be ready to explain the actual atomicity mechanism. Possibilities in a single-key Redis Cluster slot include a `WATCH` / `MULTI` / `EXEC` retry loop, per-key serialization/locking, or another concurrency strategy. These are options, not claims about what you used.

**Do not say “the timestamp check was atomic” until you can explain how it was made atomic.**

## 9.3 Delete-versus-backfill race

A more subtle sequence:

1. SCAN fetches `device:101:state`.
2. A device deletion event reaches Kafka.
3. The consumer deletes the key from both Redis clusters.
4. The delayed SCAN batch writes the old value into Redis 6.2.

The key can be resurrected even though the delete consumer removed it.

A robust approach normally needs a deletion version/tombstone, a generation marker, ordering/coordination between delete and backfill, or a final reconciliation rule. Your answer says Kafka delete events remove the key from both clusters, but it does not yet describe how a delayed SCAN write is prevented from resurrecting it. Confirm the actual protection before giving a detailed answer.

## 9.4 Why one SCAN pass can still be sufficient — with safeguards

You ran one SCAN pass while Kafka dual writes remained active. That can be sufficient when:

* The scan covers all relevant source primaries.
* Concurrent live updates are applied to the target.
* Backfill writes cannot overwrite newer events.
* Deletes cannot be resurrected by delayed scan batches.
* Cursor checkpoints are reliable.
* A final validation/reconciliation confirms convergence.

“One SCAN pass” is not itself the consistency guarantee. The ordering and conflict-resolution rules are the guarantee.

\-------------------------------------------------------------------------------- 

# 10\. Shadow reads, validation and cutover

## 10.1 Shadow read model

The application continued to return the legacy Redis result while a percentage of traffic also queried Redis 6.2 asynchronously for comparison.

```
                   Incoming application read
                              |
                              v
                      Read-routing layer
                              |
              +---------------+---------------+
              |                               |
              v                               v
        Legacy Redis 5.0                 Redis 6.2
        authoritative result             shadow result
              |                               |
              v                               v
        Return to caller                 Compare values
                                              |
                                              v
                                      Record mismatch/latency

```

The shadow read must not change the response returned to the device/client during the validation phase. It also adds load, which is relevant to the Lettuce connection-exhaustion issue you remembered.

## 10.2 Validation signals

Your readiness criteria were:

* Zero data mismatches in shadow reads over 48 hours.
* Stable P99 read latency.
* Key-count comparison using `DBSIZE`, interpreted per shard and aggregated correctly.
* Application-level comparison of JSON payloads.
* Per-shard key counts and memory utilization to verify distribution across the new 8-primary cluster.

For Redis Cluster, do not casually describe one `DBSIZE` result as the total cluster count. Query each primary and aggregate the per-primary counts. The per-shard comparison also helps identify a skewed key distribution.

## 10.3 Gradual read cutover with LaunchDarkly

You used a dynamic LaunchDarkly flag to route reads without a new application deployment.

| Stage             | New Redis read share       | Goal                                                      |
| ----------------- | -------------------------- | --------------------------------------------------------- |
| Shadow validation | Sampled asynchronous reads | Compare payloads/latency without changing response source |
| Canary 1          | 1%                         | Small production exposure                                 |
| Canary 2          | 10%                        | Confirm behavior under more traffic                       |
| Canary 3          | 50%                        | Validate at significant scale                             |
| Final             | 100%                       | New Redis becomes read source                             |

The exact shadow sample percentage is not supplied; it is distinct from the 1%, 10%, 50%, 100% cutover stages.

## 10.4 The LaunchDarkly decision

The application read-routing layer evaluated the flag and chose the old or new Redis client/cluster. The flag controlled the destination dynamically. This decoupled read cutover from a code deployment.

Conceptual pseudocode:

```
if (redisV6ReadEnabledFor(requestContext)) {
    return redisV6Repository.getDeviceState(deviceId);
}
return legacyRedisRepository.getDeviceState(deviceId);

```

This is illustrative Java pseudocode, not the actual LaunchDarkly SDK integration.

## 10.5 Fourteen-day rollback window

After 100% read cutover:

* Kafka consumers continued dual-writing to both clusters for 14 days.
* Legacy Redis remained available and current for those 14 days.
* A rollback could be performed by changing the LaunchDarkly flag to direct reads back to legacy Redis.
* DevOps/IT handled actual legacy infrastructure teardown after the retention window and coordination.

This is a strong rollback story because the old cluster was not merely powered on; it continued receiving live changes.

\-------------------------------------------------------------------------------- 

# 11\. Observability with Datadog

You built a custom dashboard to compare the old and new Redis environments and track the migration.

## 11.1 Dashboard panels

| Panel                  | What it showed                   | Why it mattered                            |
| ---------------------- | -------------------------------- | ------------------------------------------ |
| Legacy Redis latency   | Old cluster operation latency    | Production baseline                        |
| Redis 6.2 latency      | New cluster operation latency    | Destination performance                    |
| Dual-write failures    | Failed old/new write operations  | Consistency and consumer health            |
| Kafka consumer lag     | Backlog per relevant group/topic | Whether event propagation was keeping up   |
| SCAN throughput        | Backfill progress/rate           | Migration completion visibility            |
| Redis memory by shard  | Per-primary memory               | Capacity and distribution                  |
| Key counts by shard    | Per-primary key count            | Detect uneven distribution or missing data |
| Application error rate | Service-level failures           | Device-facing impact                       |
| P95/P99 read latency   | Tail latency                     | Cutover readiness and regression detection |

## 11.2 Signals to watch together

A useful migration dashboard is not just a collection of Redis metrics. Correlate:

```
Kafka consumer lag rising
          |
          v
New Redis may be behind live source events

Redis 6 write errors rising
          |
          v
Dual-write consistency at risk

SCAN throughput falling + old Redis CPU &gt; 70%
          |
          v
Backfill is being throttled or source cluster is hot

Shadow mismatches &gt; 0
          |
          v
Do not increase read traffic to Redis 6

Redis 6 P99 rising after canary
          |
          v
Pause rollout / investigate / consider rollback

```

## 11.3 Reported result

The new Redis cluster delivered approximately 15% lower P99 read latency. In an interview, explain whether this means a relative reduction (for example, 100 ms to 85 ms) and identify the measurement window if you remember it. Do not invent baseline milliseconds.

\-------------------------------------------------------------------------------- 

# 12\. Scale and performance reasoning

## 12.1 Reported traffic

* OCF microservice ingress: approximately 10,000 requests/second.
* Redis operations: approximately 25,000–30,000 operations/second.
* A typical application request used around 2–3 Redis commands.
* Historical dataset: approximately 30 million device-related keys and 50 GB.

These are approximate system figures. They are not the SCAN utility's throughput.

## 12.2 Why Redis operations exceed request QPS

One incoming service request may perform multiple cache operations:

```
One OCF request
      |
      +----&gt; validate session        (Redis command 1)
      |
      +----&gt; read device state       (Redis command 2)
      |
      +----&gt; optional metadata read (Redis command 3)

```

At 10K requests/sec and roughly 2–3 commands per request, a rough expected range is 20K–30K Redis commands/sec, consistent with your 25K–30K estimate.

## 12.3 Backfill versus live traffic

The old cluster was serving live traffic while also acting as the backfill source. The SCAN utility was therefore:

* Run mainly during off-peak hours.
* Limited by a 70% legacy Redis CPU threshold.
* Bounded using pipelined batches rather than unbounded concurrency.
* Monitored through SCAN throughput and per-shard CPU/memory metrics.

A good interview explanation:

&gt; We did not let the backfill consume all available Redis capacity. We bounded the write batches and throttled the scan when legacy primary CPU crossed our threshold, because the source cluster was still serving production reads and receiving live writes.

## 12.4 Connection exhaustion during shadow reads

You remember that shadow reads initially caused Lettuce connection exhaustion and that you resolved it by adjusting reactive thread-pool sizing. Explain the symptom, the concurrency path and the actual configuration changed. Be precise: increasing or tuning a worker pool does not by itself guarantee more Redis connections. The interviewer may ask whether you also tuned maximum connections, in-flight concurrency, timeouts or pooling.

\-------------------------------------------------------------------------------- 

# 13\. Security and compatibility

## 13.1 Redis 6.2 security changes

* New cluster required TLS in transit.
* New cluster used separate ACL users/credentials rather than a shared default password.
* Application config was updated to use new endpoints and credentials.
* VPC peering/network access was coordinated with IT/DevOps.

## 13.2 Compatibility approach

The key naming scheme and JSON schema remained unchanged. The application required no domain-level data-model rewrite. The migration code mainly handled a second Redis client/cluster, dual writes, historical backfill, shadow reads and read routing.

The new security model did require connection configuration changes, and the Redis client initialization was changed to support dual-cluster connections.

## 13.3 Redis data structures

The migration focused on String and Hash keys. You did not use Lua scripts as part of the migration. RDB/AOF files were not copied. The database index was DB 0, as Redis Cluster supports only database 0.

\-------------------------------------------------------------------------------- 

# 14\. Failure modes and how to defend the design

| Failure                                              | Expected behavior / design response                      | Interview point                                |
| ---------------------------------------------------- | -------------------------------------------------------- | ---------------------------------------------- |
| Kafka consumer crashes before Redis writes           | Source offset remains uncommitted; record is reprocessed | At-least-once                                  |
| Consumer crashes after both writes but before commit | Record can be replayed                                   | Idempotency is required                        |
| Legacy write succeeds, Redis 6 fails                 | Fail processing; retry; do not commit                    | Old cluster may receive duplicate write        |
| Redis 6 is temporarily unavailable                   | Bounded exponential retry; lag rises; alert              | Consumer lag is a safety signal                |
| Consumer repeatedly receives poison pill             | DLQ after permanent-failure policy                       | Verify durable DLQ publish before commit       |
| SCAN utility crashes                                 | Resume from per-shard PostgreSQL cursor                  | Durable progress tracking                      |
| Legacy Redis CPU is high                             | Throttle/pause backfill                                  | Protect live traffic                           |
| Key expires during scan                              | PTTL check; skip missing/near-expiry entry               | TTL race mitigation                            |
| Event update races with SCAN                         | Timestamp conflict rule                                  | Must explain atomicity mechanism               |
| Delete event races with SCAN                         | Tombstone/version/coordination needed                    | Current exact safeguard not yet confirmed      |
| Shadow read mismatch                                 | Do not increase rollout; investigate                     | Zero mismatch over 48h was readiness condition |
| Redis 6 P99 regresses at canary                      | Stop rollout / route back to old cluster                 | Feature-flag rollback                          |
| Rollback after cutover                               | Old cluster still receives live dual writes for 14 days  | Old source remains warm                        |
| New cluster memory is uneven                         | Per-primary key/memory monitoring                        | 8-shard distribution                           |
| TLS/ACL auth fails                                   | Fix credentials, ACL permissions, TLS trust/config       | Infra coordination and app config              |

\-------------------------------------------------------------------------------- 

# 15\. Your personal contribution

You described yourself as the lead engineer for the application-side migration module, working with two other backend engineers.

## 15.1 Work you personally owned

* Designed and implemented the dual-cluster Redis client abstraction.
* Implemented asynchronous writes to legacy Redis and Redis 6.2 through the shared migration component in the Kafka consumer pipeline.
* Extended existing Redis-writing Kafka consumers; producers and event schemas remained unchanged.
* Implemented the Java-based SCAN backfill utility.
* Added per-primary scan progress/cursor persistence in PostgreSQL.
* Implemented String and Hash data copying, TTL checks and pipelined destination writes.
* Implemented the application read-path selection using LaunchDarkly.
* Built Datadog dashboards for old/new latency, dual-write failures and SCAN throughput.
* Coordinated with IT/DevOps for new cluster provisioning, VPC peering and cutover planning.
* Coordinated the legacy cluster decommissioning strategy; DevOps executed the teardown.

Only describe yourself as directly implementing a piece if you actually wrote or led that code. Team-level coordination and infrastructure ownership should be described separately.

## 15.2 Best answer to “What exactly did you do?”

&gt; I led the application-side migration with a team of three backend engineers. The infrastructure team provisioned and operated the new managed Redis 6.2 Cluster. I owned the application integration: the dual-cluster Redis abstraction, the shared component used by the existing Kafka consumers, the Java SCAN backfill utility, LaunchDarkly-based read routing, and the Datadog migration dashboard. I also coordinated with IT/DevOps on network access and the final cutover. The work was deliberately separated from Redis infrastructure provisioning; my responsibility was making the application move data and reads safely between the two clusters.

\-------------------------------------------------------------------------------- 

# 16\. Interview answers: likely deep dives

## Q: Why did you migrate from Redis 5.0 to Redis 6.2?

&gt; The old cluster was approaching end-of-support, and we wanted to move to the security and operational capabilities available in Redis 6.2\. The new environment also gave us a capacity increase: it moved from six primaries and six replicas to eight primaries and eight replicas, with about 30% more memory. IT provisioned the new cluster, and I handled the application-side migration.

## Q: Did you create a new Redis Docker image?

&gt; No. Redis was provided as an internally managed service. The infrastructure team provisioned the Redis 6.2 Cluster and handled the underlying operations. We did not build a Redis image. On the application side, I updated the Redis client configuration and added support for connecting to both clusters during migration.

## Q: What exactly did you migrate?

&gt; We migrated the active device-state and session keyspaces used by the OCF services. The data was mainly String and Hash entries with JSON values, and we preserved the key naming and JSON schema. We also preserved the remaining TTL for expiring keys. Stale telemetry keyspaces were intentionally excluded to avoid carrying old data into the larger cluster. I would separately clarify the treatment of API-response cache entries because that keyspace needs to be stated precisely.

## Q: Why not copy an RDB snapshot?

&gt; We used an application-driven migration because we needed to select the active domain keyspaces, preserve the application's data semantics and run the historical copy alongside live event propagation. A Java SCAN utility let us process each primary shard incrementally, inspect the key type and TTL, skip near-expiry keys, and track progress. We did not copy RDB/AOF files.

## Q: How did you avoid downtime?

&gt; We kept the legacy cluster as the read source while the new cluster was populated. Existing Kafka producers continued publishing the same events; the relevant consumers were extended to asynchronously update both clusters. In parallel, the SCAN utility copied historical active data. After shadow validation showed zero mismatches for 48 hours and P99 was stable, we switched reads gradually using LaunchDarkly. The old cluster continued receiving writes for 14 more days, which kept rollback simple.

## Q: How did the Kafka integration work?

&gt; The platform had multiple scenario-specific topics and consumer groups. We only modified the groups responsible for writing the relevant cache keyspaces. The producers and their JSON payloads did not change. A shared migration component in the Vert.x consumer pipeline wrote each event to both Redis clusters asynchronously. We manually committed offsets only after both writes succeeded, so the effective behavior was at-least-once. We used timestamp-based idempotency to make replay safe.

## Q: Why were there multiple consumer groups?

&gt; The topics represented different device scenarios, and a topic could have different logical subscribers. For example, one group could maintain Redis while another handled an audit workflow. Each consumer group maintained independent offsets and could scale independently. We changed only the Redis-writing groups for the migration.

## Q: How did SCAN work across Redis Cluster?

&gt; The utility connected using the legacy cluster configuration, discovered the topology and iterated each primary shard individually. It used SCAN with COUNT 1000, persisted a cursor per primary in PostgreSQL and resumed from that checkpoint. For each key it identified whether it was a String or Hash, fetched the value, checked PTTL, skipped entries with less than 60 seconds remaining, and pipelined a bounded batch of writes into Redis 6.2.

## Q: How did you avoid stale values overwriting newer Kafka updates?

&gt; The scan and live Kafka writes ran at the same time, so we used the timestamp included in the data to reject an older candidate when a newer value was already present in Redis 6.2\. That prevented a delayed backfill value from replacing newer device state. I would then explain the exact atomicity mechanism used around the timestamp check and write.

The final sentence must be completed with your real implementation detail. A non-atomic read/compare/write is not enough to prove the race is eliminated.

## Q: How did you handle TTL?

&gt; We queried PTTL on the old key and applied its remaining lifetime to the destination rather than resetting the full TTL. We also skipped keys with less than 60 seconds remaining because they were close to expiring and could create noisy mismatch results during the scan window.

## Q: What if one Redis write failed?

&gt; The consumer did not commit the offset unless both Redis writes completed successfully. A transient failure was retried with bounded exponential backoff. If processing still failed, the batch remained uncommitted and was retried; permanent poison-pill handling used a DLQ. Because the guarantee was at-least-once, timestamp-aware idempotency made repeated writes safe.

## Q: How did you verify that Redis 6.2 was correct?

&gt; We compared per-shard key counts and memory, and we ran asynchronous shadow reads that compared JSON payloads between the old and new clusters. Our readiness condition was zero mismatches for 48 hours together with stable P99 read latency. We tracked these signals, consumer lag, dual-write failures and SCAN throughput in a Datadog dashboard I built.

## Q: How did rollback work?

&gt; We kept both clusters receiving the relevant Kafka updates for 14 days after the 100% read cutover. That meant the legacy cluster remained current. If the new cluster showed a problem, we could change the LaunchDarkly flag and route reads back to legacy Redis without first rebuilding it.

## Q: What performance improvement did you achieve?

&gt; The new cluster was larger, with eight primaries instead of six and about 30% more memory. After the migration, we observed around a 15% reduction in P99 read latency. The service handled around 10K OCF requests per second, which translated to roughly 25K–30K Redis operations per second because each request typically performed two or three cache commands.

\-------------------------------------------------------------------------------- 

# 17\. Technical details an interviewer may challenge

This section is deliberately direct. These are the places where you should be able to explain the mechanism, not just repeat the project summary.

## 17.1 “Strong consistency” wording

You said the application read from Redis primaries to avoid replica lag. That is a reasonable operational choice for fresher reads. However, Redis Cluster uses asynchronous replication. Avoid claiming that primary-only reads provide strong consistency across the Redis cluster, Kafka consumers, two Redis deployments and the persistent database. Say instead:

&gt; We directed reads to primaries to avoid serving stale replica data. The migration consistency model itself was based on ordered per-device events, at-least-once processing, idempotent timestamp checks, validation and controlled cutover.

## 17.2 SCAN COUNT 1000

`COUNT 1000` does not guarantee exactly 1,000 keys on every iteration. It is a hint for how much work Redis should perform. Keep following the returned cursor until it returns to `0`. SCAN may return duplicates and the keyspace may change while iteration is in progress, so the migration must tolerate those conditions.

## 17.3 Pipelining is not a transaction

Pipelining reduces round trips by sending multiple commands without waiting for each reply individually. It does not make the batch atomic. If a batch partially fails, the utility needs to know which writes succeeded or safely replay the batch using idempotent writes.

## 17.4 `DBSIZE` in a cluster

Treat key count as a per-primary measurement and aggregate it over all primary shards. Do not assume a single node's `DBSIZE` is the whole cluster's key count.

## 17.5 Kafka ordering is not global

Partitioning by device ID preserves order within a given topic/partition. It does not create a global order across separate topics. Since your topics normally had separate keyspaces, that reduced contention, but explain the boundary accurately.

## 17.6 Timestamp comparison must be atomic or serialized

A Java `GET`, compare, then `SET` can race with another writer. If that is the exact method you used, it does not fully protect against interleaving. Explain the actual coordination mechanism, or describe it as a timestamp guard and acknowledge that the atomicity detail is being verified.

## 17.7 Delete events need special thought

A delete is not just “write no value.” If a delayed scan write can arrive after a delete event, the deleted key may be recreated. A tombstone/version or sequencing mechanism is normally needed. Be ready to describe yours.

## 17.8 Lettuce connection exhaustion

Explain whether the fix was:

* Maximum pool size / connection allocation.
* Bound on concurrent shadow reads.
* Reactive scheduler/worker sizing.
* Command timeout and pending-command limits.
* A combination.

Do not conflate worker thread count with the number of Redis connections.

## 17.9 Redis 6 I/O threading

Redis 6 added optional I/O threading. It does not mean all Redis command execution suddenly became multi-threaded, nor does it guarantee a performance increase by itself. Unless you know IT enabled and tuned the feature, say Redis 6.2 provided the capability rather than claiming it was the cause of your 15% latency improvement.

\-------------------------------------------------------------------------------- 

# 18\. Migration timeline — end to end

```
PHASE 0  Preparation
   |
   | Confirm keyspaces, TTLs, data types, source-of-truth mapping
   | Coordinate target topology, network, TLS and ACL with IT
   v
PHASE 1  Provision destination
   |
   | IT creates managed Redis 6.2 Cluster: 8 primaries + 8 replicas
   | Configure ~30% more memory, VPC peering, TLS, ACL users
   v
PHASE 2  Application dual-client support
   |
   | Add legacy + new cluster configuration
   | Extend shared reactive Redis abstraction
   | Keep application reads on legacy
   v
PHASE 3  Kafka dual-write enablement
   |
   | Extend existing Redis-writing consumer groups
   | Existing topics and producers/payloads remain unchanged
   | Write both clusters asynchronously; commit after both succeed
   v
PHASE 4  Historical backfill
   |
   | Java SCAN utility iterates each old primary
   | COUNT 1000, String/Hash copy, PTTL preservation
   | Pipeline writes, timestamp conflict guard, PostgreSQL checkpoints
   | Throttle if legacy Redis CPU &gt; 70%; skip TTL &lt; 60s
   v
PHASE 5  Shadow validation
   |
   | Continue returning legacy read result
   | Async shadow reads to Redis 6.2
   | Compare JSON values, key counts, shard memory, P99
   | Require 48h with zero mismatches and stable P99
   v
PHASE 6  Gradual read cutover
   |
   | LaunchDarkly: 1% -&gt; 10% -&gt; 50% -&gt; 100%
   | Watch P95/P99, errors, Redis latency and consumer lag
   v
PHASE 7  Rollback soak
   |
   | Keep both Redis clusters receiving Kafka changes for 14 days
   | Old cluster remains current and rollback-capable
   v
PHASE 8  Decommission
   |
   | Coordinate final checks with IT/DevOps
   | DevOps performs legacy cluster teardown
   v
COMPLETE

```

\-------------------------------------------------------------------------------- 

# 19\. Interview cheat sheet

## 19.1 Numbers to remember

| Number             | Meaning                                            |
| ------------------ | -------------------------------------------------- |
| Redis 5.0          | Legacy server version                              |
| Redis 6.2          | Destination server version                         |
| 6 + 6              | Old primaries + replicas                           |
| 8 + 8              | New primaries + replicas                           |
| \~30%              | Additional memory capacity                         |
| 8–10               | Relevant Kafka topics                              |
| 1000               | SCAN COUNT hint                                    |
| 60 seconds         | Skip keys with lower remaining TTL                 |
| 48 hours           | Zero-mismatch shadow-read readiness period         |
| 1%, 10%, 50%, 100% | Gradual read cutover stages                        |
| 14 days            | Dual-write/legacy rollback soak after 100% cutover |
| \~30 million       | Device-related keys/records migrated (approximate) |
| \~50 GB            | Approximate migrated data volume                   |
| \~10K/sec          | OCF request ingress                                |
| \~25K–30K/sec      | Redis operations                                   |
| 2–3                | Typical Redis commands per service request         |
| 70%                | Legacy Redis CPU threshold for throttling backfill |
| \~15%              | P99 read latency reduction                         |
| 3                  | Backend engineers; you led the migration module    |

## 19.2 Five pillars of the project

1. **Infrastructure separation:** IT provisioned and operated managed Redis; you owned application migration.
2. **Live event propagation:** Existing Kafka producers and topics continued; relevant consumers dual-wrote asynchronously.
3. **Historical data movement:** Java SCAN utility copied selected active keyspaces and preserved TTLs.
4. **Consistency and validation:** At-least-once processing, timestamp-based idempotency, shadow comparisons and 48-hour acceptance window.
5. **Safe cutover:** LaunchDarkly gradual rollout and 14-day dual-write rollback window.

## 19.3 Thirty-second architecture summary

```
Java + Vert.x OCF producers
             |
             v
    8–10 scenario Kafka topics
             |
             v
    Redis-writing consumer groups
             |
             v
    Shared migration component
          /       \
         v         v
    Redis 5.0   Redis 6.2
     Cluster     Cluster

Legacy -&gt; New historical backfill via Java SCAN utility
Application reads: Legacy during migration, then LaunchDarkly cutover to Redis 6.2

```

\-------------------------------------------------------------------------------- 

# 20\. Final items to verify from code, dashboards or memory

This is the short list to revisit before using the most detailed claims in an interview.

* [ ] Confirm exactly where Vert.x Redis Client was used and where Lettuce was used.
* [ ] Confirm how timestamp comparison and write were protected against concurrent SCAN/Kafka writes without Lua.
* [ ] Confirm how delete events prevented a delayed backfill batch from resurrecting a key.
* [ ] Confirm whether API-response cache entries were migrated, excluded, or repopulated on demand.
* [ ] Confirm exact Kafka topic-to-keyspace responsibilities and which consumer groups were modified.
* [ ] Confirm whether DLQ publishing was durable before committing the corresponding source offset.
* [ ] Confirm whether the 70% CPU throttle paused a dedicated worker rather than a Vert.x event loop.
* [ ] Confirm whether Lettuce connection exhaustion was fixed by pool sizing, bounded concurrency, worker sizing, or a combination.
* [ ] Confirm whether timestamp or version was the authoritative ordering field.
* [ ] Confirm whether SCAN cursor persistence was transactionally coordinated with completed pipelined writes.
* [ ] Confirm the exact method used to compare `DBSIZE` across every primary.
* [ ] Confirm the exact definition of “30M device keys” and whether the 50 GB figure is compressed, logical or approximate in-memory data.
* [ ] Confirm the time window and baseline used to calculate the 15% P99 reduction.
* [ ] Confirm the exact treatment of cache misses during and after cutover.

\-------------------------------------------------------------------------------- 

# 21\. Reference notes

## 21.1 SmartThings Platform Atlas

The supplied `07_SmartThings_Platform_Atlas.md` is compiled from public sources and labels claims as documented, reported or inferred. Useful contextual sections include:

* SmartThings product and device integration model.
* Core device/event pipeline and data stores.
* Event pipeline, consumer ordering and reactive processing.
* Infrastructure/technology summary.

Do not treat the Atlas as proof of your team's internal OCF service names, Redis keyspaces, Kafka topic names or migration implementation.

## 21.2 Technical documentation consulted for general behavior

These references explain the technologies, not your employer's private implementation:

* Redis SCAN: https://redis.io/docs/latest/commands/scan/
* Redis keyspace and incremental iteration: https://redis.io/docs/latest/develop/use/keyspace/
* Redis PTTL: https://redis.io/docs/latest/commands/pttl/
* Redis Cluster specification: https://redis.io/docs/latest/operate/oss\_and\_stack/reference/cluster-spec/
* Redis Cluster database 0 / SELECT: https://redis.io/docs/latest/commands/select/
* Redis SET and expiration options: https://redis.io/docs/latest/commands/set/
* Lettuce Java client: https://redis.io/docs/latest/develop/clients/lettuce/
* Lettuce reference guide: https://redis.github.io/lettuce/
* Kafka consumer offset behavior: https://kafka.apache.org/25/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html
* Kafka consumer groups and partition ordering: https://kafka.incubator.apache.org/0100/getting-started/introduction/
* Redis 6 ACL overview: https://redis.io/blog/getting-started-redis-6-access-control-lists-acls/

\-------------------------------------------------------------------------------- 

# Final reminder

The strongest way to present this project is not to memorize every Redis command. Understand the separation of responsibilities:

* **IT provisioned the infrastructure.**
* **Your Java/Vert.x application produced and consumed events.**
* **Kafka propagated live changes asynchronously.**
* **Your SCAN utility copied the historical active keyspaces.**
* **Timestamp/TTL logic protected data semantics.**
* **Shadow reads and Datadog validated the destination.**
* **LaunchDarkly controlled cutover and rollback.**

The story is compelling because it combines application architecture, distributed messaging, data migration, cache correctness, performance engineering and production rollout discipline. Be precise about the few unresolved race-handling and client-library details; those are the most likely places for a deep interviewer to probe.