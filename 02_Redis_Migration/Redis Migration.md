# Redis Migration V3 -> V6

## Need of Migration

### Performance & Resilience: Multithreaded I/O

* Redis 3 is strictly single-threaded for both command execution and network I/O. Redis 6 introduces parallel multithreaded network I/O while keeping command execution single threaded and atomic.
* By delegating socket reads and writes to parallel background threads in v6, Redis instantly parses the massive reads per second without blocking.

### Enterprise Security: Native TLS & ACLs

* Redis 3.x had no native TLS and only basic password authentication. Redis 6.0 introduces native TLS and granular Access Control Lists.
* With redis V6 ACLs, we implemented the principle of least privilege.
    1. The vert.x gateway is given an ACL user that can only execute ZADD and HSET.
    2. The spring boot cloud gets an ACL user that is stricly read-only for the connection registry.
    3. Native TLS ensures that session data and device UUIDs are fully encrypted in transit.

### Egress Acceleration: RESP3 and client side caching

* The redis V6 supports new RESP3 protocol, unlocking native client side caching.
* Spring boot router can hold the connection registry mappings in its JVM Mappings, redis v6 automatically send and invalidation message to spring boot app only if the device's IP actually changes in redis.
* The 2ms network call is not 0.1 ms local memory read, drastically accelarating the cloud router's outbound commands and reducing network bandwidth on the redis cluster.

## Steps of Migration

### Why standard tools failed

Initially we wanted to spinup the new v6 cluster, attach it as a replica of v3 using `SLAVEOF` or `REPLICAOF`, let it sync and promote it.

* Because they are command incompatible, so native replication commands wouldn't even work.
* Executing sync requires the primary node to perform `BGSAVE` fork. At 30-million keys and 10000 TPS, the fork would cause a massive memory spike and stall, risking a complete crash of live production cluster.

### Check and Set Race Condition

Our next plan was to deploy a dual write mechanism and run simple background script to copy the historical data over.

* During design, we caught a fatal race condition. The backfill script would literally overwrite brand new live data with stale data.
* To fix this we had to implement versioning and atomic safegaurds. We couldn't just blindly copy data.

### 4 Phase Roll Out

Because of the abover discussed problems, we arrived at our highly defensive 4-Phase strategy

#### Phase 0: Setup

* It establish the infrastructure, monitoring and routing controls dynamically before a single byte of live traffic is shifted, gauranteeing that if new cluster fails under load, the system can instantly abort the migration without impacting end-users.
* Deployed the empty, sharded v6 cluster, verified memory headroom and inject migration feature flags directly into application layer to control traffic flows dynamically.
* Before migrating 30 million active session keys, i gauranteed that new cluster will not hit an out of memory state during the Phase 2 backfill.
* The downstream spring boot microservices are stateless and designed to handle complex business logic. Injecting migration flags here allows application to control dual write routing safely. If the v6 cluster struggles, the Spring Boot application layer can handle the timeouts, drop the asynchronous write to v6, or flip the feature flag back to legacy routing without crashing the edge network.

#### Phase 1: Dual Write

* In this phase, the application routes all of its read queries to the legacy v3 cluster. To duplicate incoming writes without blocking the main application threads, we orchestrated the dual-write using Kafka.
* Incoming state changes were published to a single Kafka topic. We spun up two isolated Kafka Consumer Groups—one dedicated to writing to the legacy v3 cluster, and the second dedicated to writing to the new v6 cluster.
* Because these consumer groups were isolated, we achieved independent, guaranteed writes. If the new v6 cluster experienced latency, its specific consumer group simply engaged its retry backoff and utilized a DLQ, while the v3 consumer group continued processing normally.
* By executing the v6 write asynchronously via Kafka with separate error tracking, we completely isolated the blast radius. We could test the new cluster under real-time conditions without turning a failure in the new environment into a failure for the existing system.
* The data being migrated is ephemeral. Because IoT devices periodically send heartbeat pings to refresh their session state, the devices naturally heal any missing data in the cache over time.

#### Phase 2: Async Backfill with versioning

* This phase asynchronously copied existing historical keys from the legacy v3 cluster over to new redis v6 cluster.
* The data is transferred using an adjustable scan based migrator that processed keys in batches of 800-1000 keys at a time.
* Because live trafiic was simultaneously dual-writing to the new cluster, to gaurantee zero write loss, live writes attached a timestamp to their value. This explicit versioning prevented older backfilled data from overriding new live data.
* For keys that did not yet exist in the v6 cluster, the migrator used a pipelined `SETNX` command. Because active sessions were already dual-writing to v6, any key already present was guaranteed to be newer than the v3 snapshot.

#### Phase 3: The Read Switch and Canary Cutover

* In this phase, read traffic was transitioned from the legacy Redis v3 cluster to the new Redis v6 cluster.
* The read traffic was shifted incrementally in controlled stages (e.g., 10% → 25% → 50%) using dynamic feature flags rather than switching all traffic at once.
* During the canary stages, we placed the new v6 cluster under real-time test conditions. Both clusters received identical write traffic, but we only surfaced reads from the legacy v3 cluster to the user.
* Meanwhile, a background validation worker queried the new v6 cluster, and our Datadog pipeline tracked the responses to verify 100% data parity (checksums, TTL behavior) and compare p95 latency against the legacy cluster.
* Traffic was only shifted forward when Datadog confirmed the v6 cluster matched or beat the v3 cluster's performance without errors.
* If the new v6 cluster exhibited errors, memory anomalies, or unexpected latency, read traffic could be instantly redirected back to the old cluster without requiring another data migration.

#### Phase 4: Source of Truth Cutover

* Redis v6 officially becomes the absolute source of truth for the system.\
* Dual-writes to the legacy v3 cluster are maintained temporarily for 48 hours to provide an immediate rollback fallback.
* Once stability is proven under peak load, the v3 dual-write is deprecated and the legacy cluster is spun down.
