# Redis 3 → Redis 6 Migration — 45-Minute Interview Playbook

## How to present, what to draw, what they will ask, and how to steer — step by step

> **Companion to:** `RedisMigration_v3_to_v6.md` (the full reference). This playbook is the delivery layer: a timed script, a whiteboard build-up, a question bank with model answers, and recovery moves. References like (§9.2) point to the full guide.

> **⚠ One story per interview.** These numbers belong to the 3 → 6 story only: **~20M keys, ~15K peak RPS, two isolated consumer groups, batches of 800–1000, canary 10/25/50/100%, 48 h fallback**. Never mix them with the 5.0 → 6.2 story (30M keys / 50 GB, 10K RPS, 14 days).

> **Golden rule:** walk the interviewer through **problem → options → decision → hard part → proof → result**, and let them steer. Talk about 60% of the time in the first 20 minutes and about 40% after that.

---

# 0. The 45 minutes at a glance

| Block | Time | Goal | Board | Anchor line |
| --- | --- | --- | --- | --- |
| **1. Opener** | 0:00–0:02 | Frame scale, stakes, outcome | Numbers column | "Zero-downtime move of ~20M Redis keys, from Redis 3 to Redis 6, at ~15K RPS, across three major versions." |
| **2. Context & why** | 0:02–0:07 | What Redis did; why Redis 6 | **Board 1**: gateway → Kafka → Spring → Redis | "Redis was the hot, ephemeral working set: connection registry, sessions, rate limits, idempotency, Pub/Sub." |
| **3. Options** | 0:07–0:10 | Show judgment | Options box | "Replication was out: no cross-cluster replication, plus a fork on a live primary." |
| **4. Phases 0–1** | 0:10–0:18 | Setup + isolated dual write | **Board 2**: two consumer groups + edge mirror | "A separate consumer group for Redis 6 isolated the blast radius." |
| **5. Phase 2 + the hard part** | 0:18–0:28 | Backfill and race correctness | **Board 3**: SCAN + race inset | "The backfill could only create keys: `SET NX PXAT`, never `SETNX` then `EXPIRE`." |
| **6. Phases 3–4** | 0:28–0:35 | Validation, canary, cutover | **Board 4**: rollout timeline | "99.99% raw, 100% after re-check; 10/25/50/100%; 48 h warm fallback." |
| **7. Results & lessons** | 0:35–0:38 | Impact + reflection | Circle numbers | "Zero downtime, 20M keys; afterwards RESP3 client caching." |
| **8. Deep dives** | 0:38–0:44 | Their questions | Point at boards | Section 4 |
| **9. Close** | 0:44–0:45 | Crisp summary | — | "Three write paths, one rule." |

> Interruptions will come during blocks 4–6. Answer, then return with a bridge: *"…and that's why the next phase was needed."*

---

# 1. The first 30 seconds

**Calibrate:**

> "Happy to. Would you like the end-to-end story and then deep dives, or should I focus on a specific part — data correctness, the Kafka design, the gateway hot path, or the rollout?"

| Their focus | Adjust |
| --- | --- |
| End to end | Follow the timed plan |
| Distributed systems / correctness | Compress 2–3 to 4 min; 15 min on block 5 (races, independent groups, tombstones) |
| Kafka / streaming | Expand §6: two groups, start offset T0, Spring Kafka error handler, DLT, at-least-once |
| Gateway / low latency | Expand §6.3: fire-and-forget mirror, bounded in-flight, heartbeat healing, idempotency 250 s, rate-limit decision |
| Operations / SRE | Expand block 6: gates, monitors, rollback drill, 48 h window, Go/No-Go |
| Leadership | Lead with the 4-phase plan, the no-OOM guarantee, Go/No-Go ownership |

**Split the board:** left 2/3 architecture, right 1/3 numbers and timeline. Write the numbers as you mention them:

```
RIGHT COLUMN
------------------------------
Redis 3.x  ->  Redis 6
~20M keys
~15K peak RPS
100K+ device sockets / ~20 gw pods
Kafka key = device_uuid
DynamoDB · Cassandra · Aurora = SoT
```

---

# 2. The timed script

## Block 1 — Opener (0:00–0:02)

**Say:**

> "In the SmartThings IoT backend, a Vert.x gateway held 100K-plus persistent device connections and fed Kafka; stateless Spring Boot services did the business logic. Behind all of it sat an old Redis 3 cluster — the connection registry that tells the cloud router which gateway pod owns a device, around 20 million session and state keys, plus rate limiting, CoAP idempotency keys and Pub/Sub fan-out to WebSockets.
>
> We moved all of that to Redis 6 — for multithreaded I/O, TLS and ACLs, and RESP3 — with zero downtime at about 15K requests per second. We did it in four phases: setup, an isolated dual write, a versioned backfill, and a staged read switch, with a 48-hour warm fallback. I'll draw how it fit together."

## Block 2 — Context and why (0:02–0:07)

**Draw Board 1 in this order, narrating:**

```
BOARD 1 — CONTEXT

[devices] --CoAP/TCP--> [LB] --> [Vert.x gateway pods]
                                   | rate limit (ZSET + Lua)
                                   | idempotency (SET NX EX 250)
                                   | registry conn:{uuid} -> pod_ip
                                   v                         \
                             [Kafka key=device_uuid]          \
                                   |                           v
                                   v                      ( Redis 3 )
                         [Spring Boot consumers] ------------>  ^   ^
                           |            |                       |   |
                       DynamoDB     Cassandra         PUBLISH   |   | HGET pod_ip
                                                   [WebFlux]----+   |
                                                   [Cloud router]---+--gRPC--> exact gw pod
```

1. "Devices hold persistent CoAP-over-TCP tunnels to Vert.x gateway pods."
2. "The gateway uses Redis for sliding-window rate limits, idempotency keys for CoAP retries, and the connection registry."
3. "Events go to Kafka keyed by device UUID; Spring Boot consumers write DynamoDB and Cassandra, and update session and state in Redis."
4. "WebFlux pods get real-time updates via Redis Pub/Sub; the cloud router looks up the registry to send a command to the exact pod."
5. "So Redis is the hot, ephemeral tier — DynamoDB, Cassandra and Aurora are the systems of record."

**Why Redis 6 (write three words next to the board: I/O · TLS/ACL · RESP3):**

> "Redis 3 does all network I/O on a single thread — in reconnect storms socket handling was the bottleneck; Redis 6's I/O threads parallelize that while commands stay atomic. Redis 3 had no TLS and one shared password; Redis 6 gave us TLS and per-service ACLs. And RESP3 enables client-side caching for the router later. Plus Redis 3 was long out of support."

**Constraints (write under the board):**

```
- zero downtime, devices must not notice
- gateway hot path must never wait on the new cluster
- old cluster stays authoritative until proven
- 3 major versions apart (RESP2 vs RESP3, Lua, ACL)
```

**Checkpoint:** *"Does the context make sense before I get into the approach?"*

## Block 3 — Options (0:07–0:10)

```
OPTIONS                                VERDICT
REPLICAOF Redis6 -> Redis3, promote     X  cluster can't replicate external master;
                                           3->6 mixed cluster unsupported; BGSAVE fork
RDB restore                             X  point-in-time; downtime; copies junk
Dual write + naive copy script          X  backfill overwrites newer live data
Cold switch                             X  mass re-auth = self-made reconnect storm
4-phase: setup / isolated dual write /  ✓  isolated, resumable, reversible
versioned backfill / staged switch
```

**Say:**

> "Our first idea was to attach Redis 6 as a replica and promote it. But a cluster-mode node can't replicate an external master, mixing 3 and 6 in one cluster wasn't supported, and a full sync forks the live primary for a BGSAVE — at 20 million keys and 15K RPS that memory spike could take the cluster down. Then we designed a dual write plus a copy script, and caught a race in design review: the copy could overwrite fresh live data with stale data. That's what shaped the four-phase plan."

## Block 4 — Phases 0 and 1 (0:10–0:18)

### Phase 0 — Setup (0:10–0:12)

> "Phase 0 was about being able to abort at any time. We stood up an empty, sharded Redis 6 cluster with TLS and ACLs, load-tested it, and put migration feature flags in the application layer. I owned the capacity guarantee: Redis 3 has no MEMORY USAGE, so I took an RDB from a replica — never the primary, to avoid the fork — analyzed it offline per keyspace, and we sized Redis 6 so peak usage stays under 70% of maxmemory. An eviction mid-backfill would silently drop sessions."

### Phase 1 — Dual write (0:12–0:18)

**Draw Board 2** (extend Board 1: Redis 6 next to Redis 3, a second consumer group, a dotted mirror arrow from the gateway):

```
BOARD 2 — PHASE 1 DUAL WRITE

                     Kafka (key = device_uuid)
                      /                    \
        group redis3-writer           group redis6-writer   (NEW)
        (existing)                    Lua CAS · tombstones · retry · DLT
              |                              |
              v                              v
         ( Redis 3 )  - - - - - - - - - - ( Redis 6 )
         AUTHORITATIVE   gateway mirror    SECONDARY
              ^          fire-and-forget       ^
              |          (conn, idem)          |
        [Vert.x gateway] --------------------- +
        reads: Redis 3 only                 WebFlux: subscribed to BOTH
```

**Say:**

1. "Reads stayed on Redis 3."
2. "State changes are on one Kafka topic. We added a second, isolated consumer group that writes only Redis 6, with its own offsets, retries and dead-letter topic. If Redis 6 was slow or down, only that group lagged — Redis 3 and users were untouched. That's blast-radius isolation."
3. "We set its starting offset to just before Phase 1 and had it caught up before any backfill, so no change could fall through a gap."
4. "Gateway-owned keys don't go through Kafka, so the gateway mirrored registry and idempotency writes to Redis 6 fire-and-forget — never awaited, bounded, dropped under pressure. Heartbeats re-assert the registry entry, so a dropped write heals within one heartbeat."
5. "Ephemeral keys need no backfill: idempotency keys live 250 seconds, so after 250 seconds of mirroring Redis 6 had all of them. Rate-limit windows we didn't mirror at all — worst case one window of leniency per device at cutover, covered by the gateway's local blocklist, instead of doubling hot-path writes."
6. "Pub/Sub has no data, so WebFlux subscribed to both clusters and deduplicated by event ID; later we flipped publishers."

**Checkpoint:** *"That handles everything that changes from now on. The remaining problem is the 20 million keys already in Redis 3."*

## Block 5 — Phase 2 and the hard part (0:18–0:28)

### 5a. The backfill (0:18–0:21)

**Draw Board 3:**

```
BOARD 3 — PHASE 2 BACKFILL

( Redis 3 )  P1 P2 ... PN       one reactive pipeline per primary
     |  SCAN cursor, batch 800–1000 (adjustable), allowlist: session:*, state:*
     |  TYPE · GET|HGETALL · PTTL       skip missing, TTL < 60s
     v
  String -> SET key val NX PXAT <readTime + pttl>      -----> ( Redis 6 )
  Hash   -> Lua: if not EXISTS then HSET + PEXPIREAT   ----->
     |
  await acks -> checkpoint cursor (Aurora table)  ·  throttle CPU >70% pause, <55% resume
```

**Say:**

> "SCAN is per node, so the migrator ran one pipeline per Redis 3 primary in adjustable batches of 800 to 1000, filtering to the session and state keyspaces. It read the value and PTTL, skipped anything missing or about to expire, and wrote to Redis 6. It saved the cursor only after every write in the batch was acknowledged, so a crash resumes. And it throttled per shard on CPU — Redis 3 is single-threaded and was still serving production."

### 5b. The race (0:21–0:25) — slow down, this wins the interview

**Draw the inset:**

```
RACE 1 — stale overwrite
backfill reads session:abc ts=100
          event ts=110 -> redis6-writer writes Redis 6
                    backfill writes ts=100 -> ???
WITHOUT guard: Redis 6 regresses ✗
WITH  SET NX:  key exists -> rejected -> ts=110 kept ✓
```

**Say:**

> "The race we caught: the scan reads a value, a newer event lands in Redis 6, then the delayed backfill writes the old value on top. The fix was making the backfill create-only. The new consumer group was running before the scan began, so if a key already existed in Redis 6 it came from a live event and was newer than our snapshot.
>
> Strings: `SET key value NX PXAT expiry` — one atomic command. Importantly *not* SETNX followed by EXPIRE: if SETNX fails because live data is there, the EXPIRE would overwrite the live key's TTL with the stale one. Hashes: a tiny Lua create-if-absent script.
>
> On the live side, events carry a timestamp, and the Redis 6 group writes through a Lua compare-and-set: only apply if newer. Equal timestamps are duplicates, which makes at-least-once replay safe."

**Box the rule:**

```
┌───────────────────────────────────────────────────┐
│ ONLY a newer timestamp may overwrite.             │
│ Backfill & cache population may only CREATE (NX). │
└───────────────────────────────────────────────────┘
```

### 5c. The independent-groups twist (0:25–0:26)

> "Because the two consumer groups are independent, Redis 3 can be ahead of or behind Redis 6. If Redis 3 is ahead, the backfill may copy a newer value into Redis 6 first — then the Redis 6 group replays older events and the compare-and-set skips them. If Redis 3 is behind, the NX just fails. Both orders converge."

### 5d. Deletes (0:26–0:28)

```
RACE 2 — delete vs backfill
backfill reads key -> delete event -> backfill writes it back ✗ (zombie)
fix: Redis 6 delete = SET key {tombstone, ts=120} PX 24h during backfill
     backfill NX fails ✓ · re-register ts=200 replaces ✓ · late ts=110 skipped ✓
```

> "Same shape with deletes. While the backfill ran, a delete in Redis 6 wrote a timestamped tombstone instead of a plain DEL, so the backfill's NX failed and nothing was resurrected. After the backfill we ran a reconciliation pass in both directions, turned tombstones off and let them expire before any read moved."

**Checkpoint:** *"That's the core correctness argument — want me to go deeper on any interleaving, or move on to validation and the switch?"*

## Block 6 — Phases 3 and 4 (0:28–0:35)

**Draw Board 4 in the right column:**

```
BOARD 4 — PHASES 3–4

3a SHADOW (reads still from Redis 3)
   10% -> 25% -> 50% mirrored & compared
   checksum + TTL, re-check 1s
   99.99% raw -> 100% true ; 48h zero defects
3b LIVE CANARY (sticky by device_uuid, LaunchDarkly)
   10% (+ rollback drill) -> 25% -> 50% -> 100%
   publisher switch -> Redis 6
4  CUTOVER
   Redis 6 authoritative
   48h: old group + reverse mirror keep Redis 3 warm
   spin down Redis 3
```

**Say:**

1. "A background validation worker compared both clusters — a checksum of the normalized value plus the TTL — on sampled live reads and random keys."
2. "Raw match was 99.99%. Every difference got re-checked a second later; that 0.01% was all events still in flight to the new group or keys expiring between the two reads. True defects: zero. Gate: zero defects for 48 hours, two peaks."
3. "First a shadow stage: 10, 25, 50% of reads mirrored, users still served from Redis 3. Then the live canary: 10, 25, 50, 100% of devices served from Redis 6, sticky per device UUID so nobody flips between clusters. We only advanced when Datadog showed Redis 6 matching or beating Redis 3, and we rehearsed the rollback at 10%."
4. "Phase 4: Redis 6 became the authoritative cache cluster. For 48 hours the old consumer group kept writing Redis 3 and the gateway mirrored back, so rollback stayed a flag flip. Then we spun Redis 3 down."

**Checkpoint:** *"Want me to talk about monitoring, or go to results?"*

## Block 7 — Results and lessons (0:35–0:38)

> "We moved about 20 million keys at roughly 15K peak RPS with zero downtime and zero true data defects. Afterwards we enabled RESP3 client-side caching for the router's registry lookups — a couple of milliseconds of network turned into a local memory read.
>
> Lessons: first, classify your keys by lifetime — ephemeral keys don't need a backfill if you mirror them longer than their TTL, which removed most of the risk on the hot path. Second, write down who's allowed to overwrite what; once 'only newer timestamps overwrite, everything else only creates' was explicit, every race had an obvious answer. Third, across three major versions the subtle work is compatibility — RESP2-only clients for Redis 3, Lua replication and ACL behavior inside scripts.
>
> If I did it again, I'd automate the Go/No-Go evidence and run the reconciliation pass continuously rather than once."

## Block 8 — Deep dives (0:38–0:44)

Use Section 4. Point at the boards while answering.

## Block 9 — Close (0:44–0:45)

> "Three write paths — Kafka with an isolated group, a non-blocking edge mirror, and Pub/Sub dual-subscribe; one rule — only newer timestamps overwrite, everything else only creates; and a staged, reversible switch. Happy to go deeper anywhere."

---

# 3. Whiteboard — final picture and tips

## 3.1 The board at minute 30

```
┌─────────────────────────────────────────────────────────────┬────────────────────────┐
│ [gw pods]──►(Redis 3) - - mirror - -►(Redis 6)               │ Redis 3 → 6            │
│     │           ▲    \__SCAN: SET NX PXAT__/  ▲              │ ~20M keys · 15K RPS    │
│  [Kafka]        │                             │              │ 100K+ sockets          │
│   /     \       │                             │              │────────────────────────│
│ redis3-writer───┘          redis6-writer──────┘              │ P0 setup / no-OOM      │
│                            Lua CAS · tombstone · DLT         │ P1 dual write          │
│                                                              │ P2 backfill 800–1000   │
│ RACE: scan ts100 / event ts110 / NX rejects                  │ P3a shadow 10/25/50    │
│ ┌───────────────────────────────────────────┐               │ P3b canary 10/25/50/100│
│ │ only newer ts overwrites; others create    │               │ 99.99% → 100%          │
│ └───────────────────────────────────────────┘               │ P4 48h → spin down     │
│ WebFlux: subscribed to both, dedupe event_id                 │ 0 downtime             │
└─────────────────────────────────────────────────────────────┴────────────────────────┘
```

## 3.2 Tips

* **Build incrementally.** Board 1 → add Redis 6 + second group (Board 2) → add SCAN arrow + race inset (Board 3) → timeline (Board 4).
* **Old on the left, new on the right**, all the way through.
* **Label arrows with commands:** `SET NX PXAT`, `Lua CAS`, `fire-and-forget`, `SCAN 800–1000`.
* **Two colors:** existing system in black, everything you added in another color.
* **Box the rule.** It is the line they'll write down.
* **Virtual board:** rehearse in Excalidraw; rectangles and arrows only; narrate while drawing.

---

# 4. Question bank

Answer in about 30 seconds, then offer depth: *"I can walk through the interleavings if useful."*

## 4.1 Almost certain

| # | Question | 30-second answer | Ref |
| --- | --- | --- | --- |
| 1 | **How did you stop the backfill overwriting newer data?** | Create-only: `SET NX PXAT` for strings, a Lua create-if-absent for hashes. The new group ran before the scan, so an existing key is always newer. Live writes go through a Lua timestamp CAS | §9.1–9.2 |
| 2 | **Why not `SETNX`?** | No expiry argument. `SETNX` then `EXPIRE` is two steps, and if `SETNX` fails, `EXPIRE` rewrites the live key's TTL. `SET NX PXAT` is atomic and touches nothing if the key exists | §9.4 |
| 3 | **Why two consumer groups?** | Isolation: separate offsets, retries, DLT; Redis 6 trouble only lags its own group. Cost: independent progress, so lag ≈ 0 is a read gate and the write rules must handle both orders | §6.1 |
| 4 | **How did you validate? What about the 0.01%?** | Checksum + TTL comparison with a 1 s re-check; the 0.01% was in-flight events or keys expiring between reads; true defects 0; 48 h zero-defect gate | §10.2 |
| 5 | **Why not replication?** | No cross-cluster replication in cluster mode; mixed 3/6 unsupported; a full sync forks the live primary (`BGSAVE`) | §7.0 |
| 6 | **How did rollback work?** | Flags per stage; in Phase 4 the old group plus the reverse mirror kept Redis 3 current for 48 h; rehearsed at 10% | §10.8 |
| 7 | **Your role?** | 4-phase design, no-OOM capacity analysis, backfill migrator, validation + Datadog, LaunchDarkly switch, Go/No-Go; coordinated infra | §16 |

## 4.2 Very likely

| # | Question | Answer |
| --- | --- | --- |
| 8 | **Is the timestamp check atomic?** | Yes: a single-key Lua script compares and writes in one execution. Without Lua: `WATCH`/`MULTI`/`EXEC` with retry |
| 9 | **Groups at different offsets — still correct?** | Yes. Redis 3 ahead → backfill copies the newer value, older replays skipped by CAS. Redis 3 behind → `NX` fails |
| 10 | **Deletes?** | Timestamped tombstone in Redis 6 during the backfill (24 h TTL); `NX` fails on it; newer re-registration replaces it; reverse orphan pass |
| 11 | **Gateway hot keys?** | Fire-and-forget mirror, bounded, drop-on-pressure; heartbeat re-asserts registry; idempotency converges in 250 s; rate limits intentionally not mirrored |
| 12 | **Pub/Sub?** | Dual-subscribe + dedupe by `event_id`, flip publishers, drop old subscriptions; app re-fetches on reconnect |
| 13 | **Where did the new group start reading?** | Offsets reset to a timestamp just before Phase 1, caught up before the backfill started |
| 14 | **Delivery semantics?** | At-least-once per group; replays idempotent because equal/older timestamps are skipped |
| 15 | **SCAN in a cluster?** | Per node; one pipeline per primary; at-least-once for stable keys; duplicates harmless with `NX` |
| 16 | **Backfill crash or failover?** | Cursor checkpointed after acks → resume; failover → restart that shard from 0 (idempotent); leases; resharding freeze |
| 17 | **TTL?** | `PTTL` → absolute deadline → `PXAT`/`PEXPIREAT`; skip < 60 s; −2 skip; −1 persistent. (Redis 6.0: `PX` computed at send time) |
| 18 | **How did you guarantee no OOM?** | Replica RDB analyzed offline (no `MEMORY USAGE` on 3.x) + `INFO memory`; peak ≤ 70% `maxmemory`; eviction alerts |

## 4.3 Likely (ops, performance, versions)

| # | Question | Answer |
| --- | --- | --- |
| 19 | **Is Redis 6 multithreaded?** | Only network I/O when `io-threads` is enabled; command execution is single-threaded and atomic |
| 20 | **Protecting Redis 3 during the backfill?** | Per-shard throttle (CPU > 70% pause, < 55% resume, p99 guard), off-peak, kill switch |
| 21 | **3 → 6 compatibility gotchas?** | RESP2-only Redis 3 (protocol negotiation off), `HMSET` vs multi-field `HSET`, Lua effects replication (5+), ACL checks inside scripts, renamed configs |
| 22 | **ACLs?** | Per service: gateway edge commands incl. those its Lua calls; router read-mostly with compare-and-delete; consumers write + publish; WebFlux subscribe-only; default user off |
| 23 | **Why sticky by device?** | So a device never alternates clusters and sees inconsistent copies |
| 24 | **What did you monitor?** | Redis 3 vs 6 p95/p99, consumer lag per group, gateway TCP connections, DLT, mirror drops, backfill progress/throttle, validator results, memory/evictions, read share |
| 25 | **Abort criteria?** | p99 > Redis 3 × 1.2 for 15 min, error rate up, any validation defect, shard CPU > 75% |
| 26 | **Why only 48 h of fallback?** | Ephemeral, heartbeat-refreshed data; two peaks were the real risk; later recovery = rebuild from DynamoDB + heartbeats |
| 27 | **Cache misses after the switch?** | Read DynamoDB, populate the serving cluster with `SET NX PX`, so a newer event value wins |

## 4.4 Curveballs

| # | Question | Answer |
| --- | --- | --- |
| 28 | Redis 6 dies during Phase 1? | Only `redis6-writer` lags/retries/DLTs; mirror drops; users unaffected; catch up from Kafka (retention ≥ tolerated outage) |
| 29 | Old gateway pod deletes a new registration? | Compare-and-delete script: `DEL` only if `pod_ip` still matches |
| 30 | `NOSCRIPT` after failover? | Clients fall back from `EVALSHA` to `EVAL`; scripts loaded on every primary at deploy |
| 31 | Could you have used `DUMP`/`RESTORE`? | Yes: `RESTORE … ABSTTL` without `REPLACE` is atomic create-if-absent and Redis 6 reads older RDB payloads; rejected for opacity (no inspection, metrics, allowlist) |
| 32 | Why not one consumer writing both? | Valid alternative (keeps clusters in lockstep), but a Redis 6 failure would stall Redis 3 writes unless you add a repair path; isolation was simpler to reason about |
| 33 | What would you do with Redis 7 now? | Sharded Pub/Sub (`SPUBLISH`) to stop cluster-wide broadcast; functions instead of ad-hoc scripts |
| 34 | 20M or 30M keys? | "About 20 million at migration time." Say one number only |
| 35 | How long did it take? | Answer from memory; otherwise: "the gates set the pace — a 48-hour zero-defect window, about a day per canary stage, 48 hours of fallback" |

## 4.5 Behavioral angles

| Prompt | Angle | Key beat |
| --- | --- | --- |
| Complex technical project | Whole story; races + independent groups | The rule |
| A design flaw you caught | The check-and-set race found in design review | Caught before code; redesigned to create-only + versioning |
| Trade-off | Not mirroring rate-limit windows; two groups vs one | Cost vs risk, made explicit |
| Risk management | Phase 0 no-OOM guarantee, kill switches, rollback drill | Every step abortable |
| Cross-team | Infra (provisioning, TLS/ACL, spin-down), gateway owners, SRE | Clear ownership, evidence-based Go/No-Go |
| Ownership | "I guaranteed the cluster wouldn't OOM" | Measured on a replica, sized to 70%, monitored evictions |

Use STAR: Situation (1 sentence), Task (1), Action (3–4 "I" sentences), Result (numbers + lesson).

---

# 5. Steering and recovery

## 5.1 Short on time

| Remaining | Cut to |
| --- | --- |
| 15 min | Opener (1) → Boards 2+3 (5) → race + rule (5) → switch + result (3) → close (1) |
| 5 min | "Four phases, isolated dual write, create-only backfill, staged switch" + numbers |
| 1 min | §0.1 one-minute answer |

## 5.2 You don't remember a detail

* "I don't recall the exact shard count, but we sized from the replica-RDB analysis to stay under 70% memory."
* Reason out loud through the mechanism. Never invent numbers or internal names.
* Before the interview, fill in §1.2 of the full guide (topology, team, Redis 6 minor version, durations).

## 5.3 They challenge the design

Acknowledge ("fair point"), name the trade-off, offer the alternative (single consumer + repair topic, `DUMP`/`RESTORE`, `WATCH` instead of Lua, mirroring rate limits). Stay curious, not defensive.

## 5.4 Phrases that signal seniority

* "The guarantee comes from who's allowed to overwrite, not from timing."
* "Ephemeral keys don't need a backfill if you mirror them longer than their TTL."
* "Isolated consumer groups give you blast-radius isolation at the cost of independent progress."
* "`SET NX PXAT` is one atomic command; `SETNX` plus `EXPIRE` isn't."
* "I/O threads, not multithreaded execution."
* "Authoritative cache cluster — DynamoDB stayed the system of record."

## 5.5 Don't say

* "Redis 6 can't read Redis 3 data" (it can load older RDB formats).
* "We used SETNX" without the expiry caveat.
* "Strongly consistent." Say "converges".
* "Redis 6 became the source of truth" without "for the cache tier".
* Numbers from the 5.0 → 6.2 story.
* The 350 → 150 ms, 35% MTTR or 25% throughput bullets as migration results. They are separate achievements.

---

# 6. Practice plan

1. **Timed 45-minute run**, out loud, on a blank board. Note overruns (usually block 4).
2. **Board drill:** Boards 1 → 4 from memory in under 4 minutes.
3. **Rapid fire:** questions 1–27 at ≤ 30 s each.
4. **Race drill:** explain stale overwrite, independent groups and tombstones in 3 minutes.
5. **Compression:** 5-minute version, then 1-minute version.
6. **Record once** and check pace, filler words, and that you hand control back at the checkpoints.

---

# 7. One-page cue card

```
OPENER    SmartThings IoT · Vert.x gateway (100K+ sockets) + Spring Boot · Kafka (device_uuid)
          Redis 3 -> Redis 6 · ~20M keys · ~15K peak RPS · zero downtime

REDIS DID registry conn:{uuid}->pod_ip · sessions/state · rate limit ZSET+Lua
          idempotency SET NX EX 250 · Pub/Sub fan-out    (SoT: DynamoDB/Cassandra/Aurora)

WHY 6     I/O threads (reconnect storms) · TLS + per-service ACL · RESP3 client caching · EOL

REJECTED  REPLICAOF (no cross-cluster, mixed 3/6 unsupported, BGSAVE fork)
          RDB restore · naive copy (race!) · cold switch (re-auth storm)

P0 SETUP  empty sharded Redis 6 · flags · monitoring · NO-OOM: replica RDB analysis, ≤70% maxmemory

P1 DUAL   topic -> redis3-writer (existing) + redis6-writer (NEW: Lua CAS, retry, DLT)
          start offset T0, caught up before backfill · gateway mirror fire&forget (conn, idem)
          heartbeat heals · rate limits not mirrored · WebFlux dual-subscribe

P2 FILL   SCAN per primary, 800–1000 · allowlist · PTTL -> PXAT · skip <60s
          SET NX PXAT (never SETNX+EXPIRE) · Lua create-if-absent for hashes
          checkpoint after acks · throttle 70/55

RULE      only a newer timestamp overwrites; backfill/populate only create
TWIST     independent groups: either order converges (CAS skips, NX fails)
DELETES   tombstone {ts} 24h during backfill · reconciliation · off before reads move

P3 SWITCH validator: checksum + TTL, recheck 1s · 99.99% raw -> 100% true · 48h zero defects
          shadow 10/25/50 -> canary 10/25/50/100 sticky by device · publisher switch

P4 CUT    Redis 6 authoritative cache · 48h old group + reverse mirror · spin down
AFTER     RESP3 client caching for router (~2ms -> ~0.1ms)
LESSONS   classify by lifetime · write down overwrite rights · 3-version compat details
```
