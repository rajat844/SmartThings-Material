# Redis Migration — 45-Minute Interview Playbook

## How to present, what to draw, what they will ask, and how to steer — step by step

> **Companion to:** `RedisMigration_v4.md` (the full reference). This playbook is the *delivery* layer: a timed script, a whiteboard build-up, a question bank with model answers, and recovery moves. Section numbers like (v4 §9.1) point back to the full guide for depth.

> **Golden rule:** You are not reciting a document. You are walking an interviewer through **a problem, the options, the decision, the hard part, and the proof it worked**, while letting them steer. Talk ~60% of the time in the first 20 minutes, ~40% after that.

---

# 0. The 45-minute shape at a glance

| Block | Time | Goal | Board | You say (one line) |
| --- | --- | --- | --- | --- |
| **1. Hook** | 0:00–0:02 | Set the frame in 60–90 s | Nothing yet | "Zero-downtime move of a 30M-key, 50 GB cache from Redis 5.0 to a new 6.2 cluster, under live traffic." |
| **2. Context & problem** | 0:02–0:07 | Why it mattered, constraints | **Board 1**: system context | "Redis was a read-through cache in front of Postgres/Scylla, fed by Kafka." |
| **3. Options & decision** | 0:07–0:11 | Show judgment | Small options table in a corner | "We rejected replication, snapshot restore, and a cold switch." |
| **4. Architecture walk** | 0:11–0:22 | The design, layer by layer | **Board 2**: dual write → **Board 3**: backfill | "Two flows: live changes via Kafka, history via SCAN." |
| **5. The hard part** | 0:22–0:30 | Correctness under races | **Board 3** race inset | "The backfill could never overwrite. Live writes overwrite only if newer." |
| **6. Validation & cutover** | 0:30–0:36 | Prove it, ship it safely | **Board 4**: timeline | "Shadow reads → 48h zero mismatch → 1/10/50/100% → 14-day warm rollback." |
| **7. Results & learnings** | 0:36–0:39 | Impact + reflection | Circle numbers on board | "No device downtime, ~15% lower P99, one incident we learned from." |
| **8. Interviewer deep dives** | 0:39–0:44 | Their questions | Point at boards | (Section 4 of this playbook) |
| **9. Close** | 0:44–0:45 | Leave a crisp impression | — | "If I did it again, I'd…" |

> In reality the interviewer will interrupt during blocks 4–6. That is good. Answer, then use the **return line**: *"…and that's what made the next piece necessary — the backfill."* Keep a mental bookmark of where you are on the board.

---

# 1. Before you start talking (first 30 seconds)

Ask one calibration question. It tells you where to spend the 45 minutes.

> "Happy to walk through it. Would you like the end-to-end story first and then dig in, or is there a particular part — the data-consistency side, the Kafka side, or the rollout — you want me to focus on?"

| Their answer | Adjust |
| --- | --- |
| "End to end" | Follow the timed plan below |
| "Consistency / distributed systems" | Compress blocks 2–3 to 4 min total; spend 15 min on block 5 |
| "Kafka / streaming" | Expand v4 §6: offsets, retries, DLQ, repair topic, ordering |
| "Rollout / operations / SRE" | Expand block 6: gates, monitors, rollback drill, runbook phases |
| "Your role / leadership" | Lead with ownership, coordination with IT/DevOps, Go/No-Go decisions, incident |

Pick up the marker. Draw a light line splitting the board into **left 2/3 (architecture)** and **right 1/3 (numbers + timeline)**. Write the numbers column first while you talk — it anchors everything:

```
RIGHT COLUMN (write as you mention them)
-----------------------------------------
Redis 5.0  ->  6.2
6P+6R      ->  8P+8R  (~30% more mem)
~30M keys / ~50 GB
~10K req/s  ->  25–30K Redis ops/s
8–10 Kafka topics, key = deviceId
Team: 3 (I led app side)
```

---

# 2. The timed script

Each block has: **what to say** (speak naturally, don't memorize word-for-word), **what to draw**, **checkpoint question** to hand control back, and **likely interrupt**.

---

## Block 1 — Hook (0:00–0:02)

**Say:**

> "At Samsung SmartThings, our OCF device microservices — Java and Vert.x — used an internally managed Redis 5.0 cluster as a low-latency cache for device state, sessions and API responses. Postgres and ScyllaDB were the sources of truth. We had to move to a new, larger Redis 6.2 cluster — TLS, ACLs, 8 shards instead of 6 — with about 30 million keys, 50 GB, under roughly 10K requests a second, and with no device-facing downtime.
>
> IT owned the Redis infrastructure; I led the application-side migration with two other engineers. We did it with Kafka-driven dual writes, a custom SCAN backfill, shadow reads and a feature-flagged cutover. Result: no downtime, about 15% lower P99, and a 14-day warm rollback window. Let me draw how it fit together."

**Draw:** nothing yet; write the numbers column.

**Why this works:** the interviewer now knows scale, stakes, your role and outcome. Everything after is "how".

---

## Block 2 — Context & problem (0:02–0:07)

**Draw Board 1 (system context) — build it in this order, narrating each box:**

```
BOARD 1 — CONTEXT                      (draw left to right)

 [OCF devices] --CoAP/TLS--> [OCF Vert.x services] ----reads----> ( Redis 5.0 cluster )
                                    |                                6 primaries
                                    | publish JSON events            6 replicas
                                    v                                     ^
                          [ Kafka: 8–10 topics ]                          |
                          key = deviceId                                  |
                                    |                                     |
                                    v                                     |
                          [ Redis-writing consumer groups ] ---writes-----+
                          [ other groups: audit -> Scylla ]

                     cache miss --> [ Postgres / ScyllaDB ]  (source of truth)
```

**Say (while drawing):**

1. "Devices talk OCF to our Vert.x services." *(box 1, 2)*
2. "Reads hit Redis first — device state, session validation, metadata. 2–3 Redis commands per request, so ~25–30K ops/s." *(Redis box)*
3. "Writes come asynchronously: services publish events to Kafka, partitioned by device ID; some consumer groups maintain Redis, others do audit into Scylla." *(Kafka + consumers)*
4. "On a miss we read through from Postgres or Scylla. So Redis is a cache — rebuildable — which matters for the risk profile."

**Then state the problem and constraints (write 4 bullets under the board):**

```
CONSTRAINTS
 - no device-facing downtime
 - old cluster stays in production throughout
 - producers / payloads must not change
 - new cluster: different version, 8 shards, TLS + ACL
```

> "Why migrate: 5.0 was nearing end of support, we wanted Redis 6's TLS and ACL security model, and more capacity — 8 primaries, ~30% more memory."

**Checkpoint:** *"Does that context make sense before I get into how we approached it?"*

**Likely interrupt:** *"Why not just upgrade in place?"* → "It was a separately provisioned managed cluster with a new topology and security boundary — IT's model was a new cluster, not an in-place upgrade. And a new cluster gave us a clean rollback target."

---

## Block 3 — Options & decision (0:07–0:11)

**Draw:** a small table in the top-right corner.

```
OPTIONS                          VERDICT
1 REPLICAOF new -> old            X  diff versions/topology/TLS; BGSAVE fork on live 50GB
2 RDB snapshot restore            X  point-in-time; copies junk; needs downtime
3 Cold switch (empty cache)       X  thundering herd on Postgres/Scylla
4 Sync dual-write in request      X  couples device latency to new cluster
5 Kafka dual-write + SCAN         ✓  producers unchanged, isolated, resumable,
  backfill + shadow + flags          rollback = flag flip
```

**Say:**

> "We considered five approaches. Native replication was out — different versions, topology and TLS boundary, and a full sync forces a fork on a live 50 GB primary, which risks a memory spike. A snapshot is point-in-time and copies stale telemetry we wanted to drop. Switching to an empty cache would stampede the databases. Writing to both clusters synchronously in the request path couples device latency to a cluster that isn't serving anything yet.
>
> So we went application-driven: two flows. Live changes go through Kafka to both clusters; historical data is copied by a SCAN backfill; then we validate with shadow reads and cut over with feature flags."

**Checkpoint:** *"Shall I walk the architecture for those two flows?"*

**Signal you're doing well:** interviewer nods or says "go on". If they ask "why Kafka?" → "The writes already flowed through Kafka; the consumers were the one place we could add a second write without touching producers or the request path."

---

## Block 4 — Architecture walk (0:11–0:22)

### 4a. Live flow — Board 2 (0:11–0:16)

**Modify Board 1** (don't erase — add): draw the new cluster to the right of the old one, and a box inside the consumer.

```
BOARD 2 — LIVE DUAL WRITE

 [Kafka topics] --> [ Redis-writing consumers ]
                     +------------------------------+
                     |  Shared migration component  |
                     |  - write BOTH (async)        |
                     |  - timestamp CAS             |
                     |  - DLQ / repair topic        |
                     +------+---------------+-------+
                            |               |
                            v               v
                     ( Redis 5.0 )     ( Redis 6.2 )
                       PRIMARY           SECONDARY       <- write primacy flag
                       serves reads      no reads yet

 commit offset  <==  both writes OK  OR  failure durably recorded (DLQ/repair, acks=all)
```

**Say:**

1. "We only touched the Redis-writing consumer groups. Producers and payloads didn't change."
2. "Each consumer got a shared migration component that writes each event to both clusters asynchronously."
3. "Offsets are committed manually — only when both writes succeed. That's at-least-once, so writes must be idempotent: each cached value has a server-assigned timestamp, and we only apply an event if it's newer. Equal timestamp means a duplicate — skip."
4. "One subtlety: if the new cluster went down, 'commit only after both' would stall the consumer and make the *production* cache stale for a cluster nobody reads. So the writer knows which cluster is primary. Before cutover, a failure on the new cluster is retried, then written to a repair topic, then we commit. A replayer fixes those keys later. At 100% cutover we flip primacy."

**Checkpoint:** *"That handles everything that changes from now on. The remaining problem is the 30 million keys already sitting in the old cluster."*

### 4b. Historical flow — Board 3 (0:16–0:22)

**Draw** a SCAN arrow from old cluster to new cluster, with shard boxes and a Postgres checkpoint box.

```
BOARD 3 — BACKFILL

 ( Redis 5.0 )                                   ( Redis 6.2 )
  P1  P2  P3  P4  P5  P6                          P1 ... P8
  |   |   |   |   |   |
  one reactive pipeline per primary (Lettuce)
  |
  SCAN cursor COUNT 1000   (no MATCH; allowlist client-side)
  pipeline: TYPE, GET|HGETALL, PTTL
  skip: missing, TTL < 60s, excluded keyspaces
  write:  String -> SET key val NX PXAT <abs expiry>   ---------->
          Hash   -> WATCH / EXISTS / MULTI HSET PEXPIREAT EXEC  -->
  await acks  -->  save cursor  -->  [ Postgres: shard, cursor, status, counters ]

  throttle: shard CPU > 70% pause, < 55% resume
```

**Say:**

1. "SCAN is per node in Redis Cluster, so the utility ran one pipeline per legacy primary, each with its own cursor saved in Postgres — so a crash resumes, not restarts."
2. "COUNT 1000 is a hint. We didn't use MATCH — it filters after the work — we filtered against an allowlist of keyspaces: device state, sessions, metadata. Stale telemetry was intentionally left behind."
3. "For TTLs, we read PTTL with the value, turned it into an absolute deadline, and wrote it with Redis 6.2's PXAT — so pipeline delays can't stretch a key's life. Under 60 seconds left, we skipped it."
4. "We checkpoint only after every write in the batch is acknowledged. A crash replays at most one batch — harmless, for a reason I'll get to."
5. "The old cluster was still serving production, so each shard had a CPU controller: above 70% it stops requesting work, resumes below 55%. That ran on a dedicated scheduler, not on a Vert.x event loop."

**Pause here. This is the moment strong interviewers ask the race question.** If they don't, raise it yourself:

> "There's an obvious problem with running these two flows at the same time — want me to go into it?"

---

## Block 5 — The hard part: correctness (0:22–0:30)

**This is the block that wins the interview. Slow down. Draw the race.**

### 5a. Stale overwrite race (0:22–0:25)

**Draw** a small timeline inset on Board 3:

```
RACE 1 — stale overwrite

time ─────────────────────────────────────────►
SCAN reads  device:101  ts=100
                 Kafka event ts=110 → written to BOTH
                                       backfill writes ts=100 → Redis 6.2 ???

Without guard: 6.2 regresses to ts=100  ✗
With NX:       SET ... NX fails (key exists)  → ts=110 kept  ✓
```

**Say:**

> "The scan reads a value, a newer event lands in both clusters, then the delayed backfill writes the old value on top. Classic stale overwrite.
>
> The fix was making the backfill *unable* to overwrite anything. Dual writes were running before the scan began, so if a key already exists in Redis 6.2, a live event put it there — it's newer than our snapshot by definition. Strings: one atomic command, `SET NX PXAT`. Hashes: a single-key `WATCH`/`EXISTS`/`MULTI`/`EXEC`. No Lua needed.
>
> And the live side does a compare-and-set: `WATCH`, `GET`, compare timestamps, `MULTI SET EXEC`. If anything touched the key in between, `EXEC` aborts and we retry. So the backfill fills gaps only, and only a newer timestamp can replace a value."

**Write the invariant in a box — it's the line they'll remember:**

```
┌──────────────────────────────────────────────────────┐
│ ONLY a newer timestamp may replace a value.          │
│ Backfill & cache-miss populate = create-only (NX).   │
└──────────────────────────────────────────────────────┘
```

### 5b. Delete resurrection race (0:25–0:28)

```
RACE 2 — delete vs backfill

SCAN reads device:101 → delete event removes it → backfill writes it back  ✗ (zombie)

Fix: during backfill window, delete in 6.2 = SET key {tombstone, ts=120} PX 24h
     backfill SET NX → fails  ✓
     later re-onboard ts=200 > 120 → replaces tombstone  ✓
     late state event ts=110 < 120 → skipped  ✓
```

**Say:**

> "Same shape with deletes: scan reads, device is deleted, backfill resurrects it. While the backfill ran, a delete in the new cluster wrote a timestamped tombstone instead of a plain DEL. The key exists, so NX fails — no resurrection. Readers treat a tombstone as a miss. When all shards finished, we ran a reverse orphan check, turned tombstones off and waited out their 24-hour TTL before any read moved. It also fixed a latent cross-topic race — a late state event for a deleted device loses to the tombstone's timestamp."

### 5c. Why partition ordering isn't enough (0:28–0:30) — say only if asked or if time allows

> "Partitioning by device ID orders events *within a topic*, but a state event and a lifecycle delete for the same device are on different topics, and the backfill isn't in Kafka at all. That's why the guarantee comes from the write rules, not from Kafka ordering."

**Checkpoint:** *"That's the core correctness argument. Want me to go deeper on any interleaving, or move to how we validated and cut over?"*

---

## Block 6 — Validation & cutover (0:30–0:36)

**Draw Board 4 on the right column (timeline):**

```
BOARD 4 — ROLLOUT

dual-write ON (group by group)
   │
backfill + reconciliation
   │
SHADOW  1% → 10% sampled, async, bounded
   │    gate: 48h ZERO true mismatches, P99 stable
   │
READS → 6.2 via LaunchDarkly (sticky by deviceId)
   1%  (24h + rollback drill)
   10% (24h)
   50% (48h)
   100% + flip write primacy
   │
14-day SOAK: still dual-writing → legacy warm → rollback = flag flip
   │
DECOMMISSION (DevOps)
```

**Say:**

1. "Reads stayed on the old cluster. A sampled share of reads was also sent asynchronously to the new cluster and compared — normalized JSON, TTL within two seconds. Any difference was re-checked after a second so an in-flight event didn't count as corruption."
2. "We also compared counts per primary — `DBSIZE` is per node, so you sum primaries — plus per-prefix counts, since we deliberately left some keyspaces behind."
3. "Gate: 48 hours of zero true mismatches including two daily peaks, and stable P99."
4. "Then LaunchDarkly moved reads 1, 10, 50, 100 percent, bucketed by device ID so a device always reads the same cluster — no flicker. At 1% we rehearsed the rollback."
5. "Each stage had abort triggers — P99 more than 20% over legacy for 15 minutes, error rate up, any true mismatch."
6. "After 100% we kept dual-writing for 14 days. The old cluster stayed current, so rollback was flipping a flag — no data movement. Then DevOps decommissioned it."

**Checkpoint:** *"Want me to talk about what we monitored, or go to results?"*

---

## Block 7 — Results & learnings (0:36–0:39)

**Circle the numbers on the right column as you say them.**

> "Results: about 30 million keys, ~50 GB, no device-facing downtime, ~15% lower P99 read latency — measured client-side, a week before versus a week after, weekday-aligned. The 8-shard cluster with a fresh dataset and no stale telemetry carried the same load with less queueing per shard.
>
> One thing went wrong: when we first turned on shadow reads, the validation path had no bound on in-flight work, and at peak it exhausted its Redis client resources — latency on that path went to seconds. Production was fine because shadow was isolated. We fixed it by bounding concurrency and dropping excess shadow reads — it's best-effort — plus sizing the client threads and queues. The lesson: every 'extra' path in a migration needs its own load budget.
>
> What I'd do differently: build the shadow comparator's backpressure in from day one, and automate the Go/No-Go evidence collection — we gathered a lot of it by hand from dashboards."

---

## Block 8 — Interviewer deep dives (0:39–0:44)

Use Section 4's question bank. Point at the board when answering — it shows the design is coherent.

## Block 9 — Close (0:44–0:45)

> "To summarize: two flows — Kafka for live changes, SCAN for history; one invariant — only a newer timestamp may overwrite, everything else is create-only; and a gated, reversible rollout. Happy to go deeper on any of it."

---

# 3. The whiteboard — final picture and drawing tips

## 3.1 What the board should look like at minute 30

```
┌─────────────────────────────────────────────────────────────┬───────────────────────┐
│ [devices]→[OCF Vert.x svc]──reads──►(Redis 5.0)  (Redis 6.2)│ 5.0→6.2  6+6→8+8      │
│                 │                     ▲   │ SCAN     ▲      │ 30M keys / 50GB       │
│              [Kafka]                  │   └──NX──────┘      │ 10K req/s, 25–30K ops │
│                 │                     │                ▲    │ team 3, I led         │
│        [consumers + migration comp]───┴────────────────┘    │───────────────────────│
│         CAS · tombstone · DLQ/repair                        │ dual-write            │
│                                                             │ backfill              │
│  RACE: scan ts100 / event ts110 / NX rejects stale          │ shadow 48h            │
│  ┌────────────────────────────────────────────┐             │ 1→10→50→100%          │
│  │ only newer ts may overwrite; others = NX    │             │ 14d soak → decommission│
│  └────────────────────────────────────────────┘             │                       │
│  [Postgres: shard cursors]   [Postgres/Scylla: SoT]         │ ~15% lower P99        │
└─────────────────────────────────────────────────────────────┴───────────────────────┘
```

## 3.2 Drawing tips

* **Build incrementally.** Never draw the final picture up front. Each block adds 1–2 boxes. The interviewer follows the story through the drawing.
* **Old left, new right.** Keep the clusters side by side the whole time; every arrow then reads naturally.
* **Label arrows with the command**, not just "write": `SET NX PXAT`, `WATCH CAS`, `SCAN 1000`. That signals depth cheaply.
* **Two colors if available:** black for existing system, another color for everything you added. It makes "what I built" visually obvious.
* **Boxed invariant.** The one-line rule in a box is what they'll write in their notes.
* **Don't erase Board 1.** Extend it. Only the race inset and timeline are new areas.
* **Virtual whiteboard (Excalidraw/Miro):** pre-practice the shapes; use rectangles + arrows only; zoom so text is readable; narrate while drawing so there's no silence.

---

# 4. Question bank — what they will ask and how to answer

Answer format: **30-second answer first**, then offer depth: *"I can go into the interleavings if useful."* Questions are ordered by how likely they are.

## 4.1 Almost certain (prepare to answer without thinking)

| # | Question | 30-second answer | Depth (v4) |
| --- | --- | --- | --- |
| 1 | **How did you stop the backfill overwriting newer data?** | Backfill is create-only: `SET NX PXAT` for strings, `WATCH`-guarded `HSET` for hashes. Dual writes were on before the scan, so an existing key is always newer. Live writes use timestamp CAS. | §9.1–9.2 |
| 2 | **What if one of the two writes fails?** | Retry with backoff; offset not committed. Poison record → DLQ, commit after DLQ ack. Pre-cutover, a new-cluster failure → repair topic, then commit, so production isn't blocked. | §6.5, §7.4 |
| 3 | **How did you know the new cluster was correct?** | Per-primary + per-prefix counts, reconciliation in both directions, and shadow reads comparing JSON + TTL with a re-check; gate 48h zero true mismatches. | §10.2–10.3 |
| 4 | **How did rollback work?** | 14 days of continued dual writes kept legacy current; rollback = flip read-source and write-primary flags. Rehearsed at 1%. | §10.7 |
| 5 | **Why not Redis replication / a snapshot?** | Different versions/topology/TLS boundary; full sync forks a live 50 GB primary; snapshot is point-in-time and copies junk. | §7.0 |
| 6 | **What exactly was your role?** | Led app-side with 2 engineers: dual-cluster abstraction, consumer migration component, SCAN utility, flag routing, Datadog dashboard, runbook and Go/No-Go; coordinated IT/DevOps. | §16 |

## 4.2 Very likely (distributed systems depth)

| # | Question | Answer |
| --- | --- | --- |
| 7 | **Is `GET`-compare-`SET` atomic?** | No — that's why it's `WATCH` → `GET` → compare → `MULTI SET EXEC`. If the key changes after `WATCH`, `EXEC` returns null and we retry (up to 3). |
| 8 | **Why no Lua?** | ACL policy for app users didn't grant scripting; scripts would need versioning on two clusters; single-key `NX` and `WATCH` gave the same guarantees. Cost: 2 round trips per CAS, fine because writes are a minority of traffic. |
| 9 | **Doesn't Kafka partitioning by deviceId already order things?** | Only within one topic. State and delete events are on different topics, and the backfill isn't in Kafka. The guarantee comes from the write rules. |
| 10 | **How did you handle deletes?** | Tombstone at the key during the backfill window (24h TTL), so NX can't resurrect; reverse orphan check; tombstones off and expired before cutover. |
| 11 | **Delivery semantics?** | At-least-once: manual commit after writes. Replays are idempotent because equal/older timestamps are skipped. |
| 12 | **Timestamp or version — what about clock skew?** | Timestamp is server-assigned at ingestion, already in the cached JSON — no schema change. If it came from device clocks I'd use a monotonic per-device version. |
| 13 | **How does SCAN work in a cluster? Guarantees?** | Per node — one pipeline per primary. Returns every key present for the whole scan at least once; may duplicate; may miss keys added mid-scan — those come via dual writes. Duplicates are NX no-ops. |
| 14 | **What if the process crashes mid-backfill?** | Cursor saved in Postgres after each batch is acknowledged; resume from it; at most one batch replays — NX makes it a no-op. Leases prevent two instances on one shard. |
| 15 | **What if a legacy primary fails over mid-scan?** | A cursor is only valid on its instance — restart that shard from 0. Idempotent, costs only time. We also had IT freeze resharding during the backfill. |
| 16 | **How did you preserve TTL?** | PTTL read with the value → absolute deadline → `PXAT`/`PEXPIREAT`. No drift from delays. -1 stays persistent, -2 skipped, <60s skipped. |

## 4.3 Likely (performance and operations)

| # | Question | Answer |
| --- | --- | --- |
| 17 | **How did you protect the old cluster during backfill?** | Off-peak, bounded pipelines, per-shard CPU controller — pause >70%, resume <55%, on a dedicated scheduler; kill-switch flag. |
| 18 | **Why did ops/s exceed requests/s?** | 2–3 Redis commands per request — session, state, metadata. |
| 19 | **Where did the 15% P99 improvement come from?** | 8 vs 6 primaries → less per-shard load; fresh, less fragmented dataset without stale telemetry. Measured client-side, 7 days vs 7 days. I wouldn't credit io-threads without confirmation. |
| 20 | **What did you monitor?** | Old vs new P99, dual-write outcomes, consumer lag, DLQ/repair volume, SCAN progress + throttle state, per-shard memory/keys/evictions, shadow results, cache-miss → DB load. |
| 21 | **What were the canary abort criteria?** | P99 > legacy +20% for 15 min, error rate up, any true mismatch, DB miss load > 2×, shard CPU > 75%. |
| 22 | **Why bucket the canary by device ID?** | Sticky routing — one device never alternates clusters, so small propagation gaps don't show as flicker. |
| 23 | **What about cache misses after cutover?** | Read through from Postgres/Scylla and populate with `SET NX PX` — NX so a newer Kafka event isn't overwritten by a slower DB read. The ramp also warmed the API cache gradually. |
| 24 | **Did you migrate everything?** | No — allowlist: state, sessions, metadata. Excluded stale telemetry and the API-response cache (rebuilt on demand). |
| 25 | **How did Vert.x avoid blocking?** | Async Vert.x Redis client everywhere; CAS on a dedicated connection; heavy work off the event loop; the throttle lives in the standalone Lettuce utility. |

## 4.4 Possible curveballs

| # | Question | Answer |
| --- | --- | --- |
| 26 | **If the new cluster died during shadow phase, what happens?** | Secondary failures → repair topic, consumers keep committing, legacy unaffected; alert; replay when it returns. |
| 27 | **What if LaunchDarkly is down?** | SDK fallback default is LEGACY until the soak finishes. |
| 28 | **How would you do it with no Kafka?** | Dual write in the repository layer asynchronously with an outbox or CDC to guarantee delivery; same create-only backfill and shadow/canary. |
| 29 | **What if Redis were the source of truth, not a cache?** | Much stricter: stop-the-world cutover window or write freeze per key range, strong verification (checksums of every key), and no "rebuild from DB" fallback — I'd want a snapshot plus replay log. |
| 30 | **Could you have scanned replicas instead?** | Yes, to offload primaries; we chose primaries + throttle for simplicity since replica lag can feed deleted values. Fair trade-off either way. |
| 31 | **How else could you copy hashes atomically?** | `DUMP` + `RESTORE ... ABSTTL` without `REPLACE` — fails with BUSYKEY if present; both versions use RDB v9. We preferred inspectable values and per-type metrics. |
| 32 | **Hot keys / uneven shards?** | Checked per-primary keys and memory (within ±10%); hash-slot distribution with 2,048 slots per primary. |
| 33 | **Security changes?** | TLS in transit, ACL users per role — app RW, migrator, read-only validator — least privilege; credentials as secrets, rotated after. |
| 34 | **How long did it take?** | Answer honestly from memory; if unsure: "the gated phases set the pace — 48h shadow, roughly a week of canary stages, 14-day soak." |

## 4.5 Behavioral variants of the same story

| Prompt | Angle to use | Key beat |
| --- | --- | --- |
| "Tell me about a technically complex project" | Whole story, emphasize race + invariant | Block 5 |
| "A time something went wrong" | Shadow-read connection exhaustion | Isolation saved production; bounded concurrency; lesson: every extra path needs a load budget |
| "A trade-off you made" | Phase-aware write primacy vs strict commit-after-both | Strictness would let a non-serving cluster stall production |
| "Disagreement / influence" | Pushing for a reconciliation pass and rollback drill when "one SCAN pass" seemed enough | Evidence over confidence; cheap insurance |
| "Working across teams" | IT (provisioning, TLS/ACL, change freeze), DevOps (teardown) | Clear ownership boundary; Go/No-Go with evidence |
| "Ownership / leadership" | Runbook, gates, being accountable for Go/No-Go | Made decisions reversible and evidence-based |

Use **STAR** compression: Situation (1 sentence) → Task (1) → Action (3–4, with "I") → Result (numbers + lesson).

---

# 5. Steering and recovery moves

## 5.1 If you're running out of time

| Remaining | Cut to |
| --- | --- |
| 15 min total | Hook (1) → Board 2 + 3 together (5) → race + invariant (5) → rollout + result (3) → close (1) |
| 5 min | "Two flows, one invariant, gated reversible rollout" + numbers |
| 1 min | The one-minute answer in v4 §0.1 |

## 5.2 If they go deep on something you don't remember precisely

* **Separate fact from design:** "I don't remember the exact pool size, but the principle was bounding in-flight requests rather than growing the pool."
* **Reason live:** "Let me think through it — if the CAS aborts, we re-read…" Interviewers value visible reasoning.
* **Never invent numbers** (internal names, baseline milliseconds, node sizes). Say "approximately" or "I'd have to check."
* Before the interview, re-read the **[Established]** items in v4 §1.1 and make sure each matches what your code actually did; adjust wording where it didn't.

## 5.3 If they challenge your design

* Acknowledge first: "That's a fair concern."
* Name the trade-off: "We traded X for Y because Z."
* Offer the alternative: "If that mattered more, I'd use …" (Lua script, DUMP/RESTORE, separate consumer group, replica scanning).
* Don't get defensive; the goal is to show judgment, not that the design was perfect.

## 5.4 Phrases that signal seniority

* "The guarantee comes from the write rules, not from timing."
* "We made every step reversible and gated on evidence."
* "Kafka ordering is per partition, not global."
* "Pipelining reduces round trips; it isn't a transaction."
* "COUNT is a hint; you follow the cursor to zero."
* "Shadow traffic is best-effort, so it sheds load rather than queueing."
* "It converges; it isn't linearizable across systems — and it didn't need to be for a cache."

## 5.5 Things not to say

* "Strongly consistent" — Redis replication is async; say "converges".
* "We migrated everything" — you used an allowlist.
* "Kafka moved the data" — Kafka moved *changes*; SCAN moved history.
* "Redis 6 is multithreaded so it was faster" — I/O threads only, and only if enabled.
* "I built the Redis cluster" — IT did; you owned the application side.

---

# 6. Practice plan (do this 2–3 times before the interview)

1. **Timed run (45 min)** with a timer and a blank board or Excalidraw. Speak out loud. Note where you overrun — usually block 4.
2. **Board-only drill (10 min):** draw Boards 1→4 from memory without talking, in under 4 minutes.
3. **Rapid-fire (15 min):** have someone (or a card shuffle) fire questions 1–25 at you; answer each in ≤ 30 seconds.
4. **Race drill (5 min):** explain both races and the invariant to someone non-technical; if they get it, an interviewer will.
5. **Compression drill:** give the story in 5 minutes, then 1 minute.
6. **Record yourself once** — check for filler, speed and whether you hand control back at checkpoints.

---

# 7. One-page cue card (keep this in your head)

```
HOOK      Samsung SmartThings OCF · Java/Vert.x · Redis 5.0 → 6.2 · 6+6 → 8+8
          30M keys / 50GB · 10K req/s · zero device downtime · I led app side (team 3)

WHY       5.0 end of support · TLS + ACL · ~30% more memory

REJECTED  REPLICAOF (versions/TLS, fork on 50GB) · snapshot (point-in-time, junk)
          cold switch (DB stampede) · sync dual-write (couples latency)

FLOW 1    Kafka consumers write BOTH · producers unchanged
          commit after both OK or durable DLQ/repair · at-least-once
          timestamp CAS: WATCH→GET→compare→MULTI SET EXEC
          write primacy: legacy before cutover, 6.2 after

FLOW 2    SCAN per primary, COUNT 1000, no MATCH, allowlist
          TYPE/GET|HGETALL/PTTL → SET NX PXAT · WATCH-guarded HSET
          skip TTL<60s · checkpoint after acks (Postgres) · CPU 70%/55%

INVARIANT ONLY a newer timestamp may overwrite. Backfill + miss populate = NX.
DELETES   tombstone (ts, 24h) during backfill · orphan pass · off before cutover

VALIDATE  per-primary DBSIZE + per-prefix counts · reconciliation both ways
          shadow 1%→10%, recheck 1s, TTL ±2s · 48h ZERO true mismatches

CUTOVER   LaunchDarkly sticky by deviceId · 1% (drill) → 10% → 50% → 100%
          abort: P99 +20%/15m, errors, mismatch · 14-day dual-write soak

RESULT    no downtime · ~15% lower P99 (7d vs 7d) · decommission by DevOps
INCIDENT  shadow path exhausted client → bound concurrency + shed + size threads
LESSON    every extra path needs a load budget · automate Go/No-Go evidence
```
