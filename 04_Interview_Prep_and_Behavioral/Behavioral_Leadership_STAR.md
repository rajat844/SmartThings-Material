# Behavioral & Leadership Interview Playbook: SmartThings

Leadership-principle, behavioral and situation-based questions asked at FAANG-style companies (Amazon, Meta, Google, Apple, Netflix, Microsoft). Every answer is built from your SmartThings work: the Vert.x gateway, the Redis v3 -> v6 migration, Kafka, latency and observability. Each answer is in STAR form, followed by **what to say** and **how to handle the follow-ups**.

Sources: `Project Related Questions.md`, `Samsung IoT Architecture Modules.md`, `Redis Migration.md`, `Datadog_Observability.md`, and `Architecture.excalidraw` for component names and step numbers (C1-C6, E0-E10, W, SC, MQ, HB, EV). Each story is pinned to that diagram, so you can point at where it happened.

---

## 0. How to use this document

### 0.1 The STAR format, and how long each part should be

| Part | What it covers | Share of a ~2-minute answer |
|---|---|---|
| **S**ituation | Where, what system, why it mattered (one or two numbers) | ~15% |
| **T**ask | What **you** owned; the goal and the constraint | ~10% |
| **A**ction | What **you** did, step by step, and why. Interviewers score this part most | ~60% |
| **R**esult | Numbers, then what you learned or what changed afterwards | ~15% |

Rules that FAANG interviewers grade on:
1. **Say "I" for what you did and "we" for what the team did.** If you say "we" all the time, the interviewer will ask "what did *you* do?". Your notes already say "I" for three things: the Vert.x serialization fix, the Datadog dashboard, and the v6 memory-headroom check. Say "I" confidently for those.
2. **Lead with the headline, then go into detail.** Start with one sentence ("I led a zero-downtime migration of 20 million Redis keys at 15,000 RPS"), then tell the STAR.
3. **Use numbers.** You have good ones: 20M keys, 15K RPS, p95 350 -> <150 ms, MTTR -35%, +25% throughput, -30% GC pauses, 100K+ sockets per pod, 250M events/hour.
4. **End with what you learned** or what you changed for the team. Amazon "bar raisers" listen for this.
5. **Stop at about 2 minutes.** Let them pull the detail out with follow-ups; the follow-up sections below prepare you for that.

### 0.2 Tags used in this document

| Tag | Meaning |
|---|---|
| **[Project]** | A fact from your notes. Say it as is. |
| **[fill: ...]** | A detail only you know (team size, dates, names, what the manager said). Fill it in before the interview. |
| **[Adapt]** | A plausible human framing of a real technical event, such as a disagreement or a cross-team negotiation. Use it **only if something like it really happened**, and change the details to match. Never tell a story you can't defend under three follow-ups. |
| **[Proposal]** | An industry-standard answer you can offer as "what I would do / did next". |

### 0.3 Fill these in once (they appear in many answers)

| Item | Your answer |
|---|---|
| Your title and level | **[fill]** |
| Team name and size | **[fill: e.g. "device connectivity / onboarding, 6 engineers"]** |
| Your role in the Redis migration (lead? designer? one of N?) | **[fill]** |
| Migration duration (design -> v3 shutdown) | **[fill: e.g. "about 3 months"]** |
| Who approved the plan (manager, principal, design review) | **[fill]** |
| Other teams involved (mobile app, firmware, SRE, security) | **[fill]** |
| The Redis pool-exhaustion incident: date, your role (on-call?), mitigation, follow-up fix | **[fill]** |
| How long the Vert.x refactor took; how you found the problem (profiler?) | **[fill]** |
| How the onboarding team relates to the gateway work | **[fill]**. Suggested link: device sign-up, sign-in and resource registration (`/oic/res` batch interface) all arrive through the same Vert.x gateway, reconnect-storm defences and Redis registry. |

---

## 1. Fix these mismatches in your notes first

An interviewer who hears "20 million" in one answer and "30 million" in the next will start probing. Your three files disagree in five places. Pick the true version and use it everywhere.

| # | Topic | `Project Related Questions.md` / `Modules.md` | `Redis Migration.md` | Suggested way to reconcile (only if true) |
|---|---|---|---|---|
| 1 | Number of keys | "~20 million keys" | "30-million keys", "30 million active session keys" | One number. If it grew during the project: "about 20M when we planned it, close to 30M at cutover" |
| 2 | Load | "15,000 peak RPS" | "10000 TPS" (in the fork-risk paragraph) | "~10K steady, 15K at peak" |
| 3 | How the dual write worked | "fire-and-forget async callback to the new cluster" | "Kafka topic with two isolated consumer groups (v3 and v6), retry + DLQ on the v6 group" | Pick one. The Kafka version is the stronger story (it isolates the blast radius) |
| 4 | Parity gate | "until the validation worker reported 99.99% consistency" | "verify 100% data parity" | "Target 100%. We gated at 99.99% because ephemeral keys expire in the middle of a comparison" |
| 5 | What cut p95 from 350 to <150 ms | `Modules.md`: "real-time synchronization, idempotency and event sequencing" | n/a | Know which fixes were **yours**. Interviewers always ask "which change gave the biggest win?" **[fill]** |

---

## 2. Story bank: 13 stories that answer about 60 questions

Learn these stories well. Every question in sections 4-6 points back to one of them, with a different emphasis.

### 2.0 Where each story sits on `Architecture.excalidraw`

Every story below is anchored to a box and a step number on your architecture diagram. That helps in two ways:
1. **In a behavioral round** you can say *where* in the system the story happened in one sentence ("this was in the OCF gateway, between the device's TLS handshake and the Kafka publish"). That sounds like real ownership.
2. **In a system-design round** your stories become proof for your design choices ("we chose sliding window here; I can tell you why").

![Story map on the architecture](Behavioral_Leadership_STAR_diagrams/01_story_map.png)

| Story | Box on the diagram | Steps | One-line anchor to say aloud |
|---|---|---|---|
| S1 Redis v3 -> v6 | **Redis · Memcached** (4 responsibilities), **Cloud Router** (RESP3 caching), **OCF cloud gateway** (writes) | E3, C3 | "Redis holds the registry, rate limiter, idempotency keys and Pub/Sub. Everything at E3 and C3 depends on it." |
| S2 Plan flaws | Same Redis box | E3 | "The backfill would race with the live E3 writes." |
| S3 Dashboard, MTTR -35% | **RUNTIME & OPS -> Datadog · Sumo Logic**, **Zipkin · OpenTelemetry** | E0 -> E10 | "The three golden signals map to three boxes: the gateway, Redis and Kafka." |
| S4 Pool exhaustion | OCF cloud gateway -> Redis | E3 | "Connections spiked at E2/E3, Kafka lag at E6 was zero, Redis p99 was 2 s." |
| S5 GC / +25% | **OCF cloud gateway (Vert.x)** | E3 -> E4, C5 | "CoAP/CBOR decoding inside the gateway: 100K+ sockets per pod." |
| S6 p95 < 150 ms | The full green event path | E0 -> E10 | "From the gateway NIC (E2) to the WebSocket push (E10)." |
| S7 Reconnect storm | **Cloud Load Balancer (OCF, L4 NLB)** -> gateway | E2, E3 | "When a pod dies, the NLB re-hashes 5,000 devices onto the survivors." |
| S8 Poison pill / DLQ | **Kafka Spring Boot Consumer**, **Event pipeline -> DLQ topic** | E6 | "Malformed CBOR at E6 goes to the DLQ; the partition keeps moving." |
| S9 ACL + TLS | Redis box, gateway, Router | E3, C3 | "The gateway's Redis user can only write; the Router's is read-only." |
| S10 Backpressure | OCF gateway -> Kafka | E4 | "If Kafka is slow at E4: `socket.pause()`, so the TCP window goes to 0 back to the device." |
| S11 Never-hang app | **Cloud Router** (C4 UNAVAILABLE), **WebSocket gateway** (W5 re-GET) | C4, W5 | "A stale registry entry heals itself at C4; a dropped socket re-GETs at W5." |
| S12 Account deletion | **Aurora MySQL**, **Cassandra**, **DynamoDB** | (E7 stores) | "One user, three stores, one CDC saga." |
| S13 Onboarding / registration flood | **"The 3 core OCF API flows" -> 1. Device boot**, Great Gate MQ3 | E0, E1, MQ1-MQ3 | "Sign-up, sign-in, then `/oic/rd` with ALL resource links in ONE payload, so a reconnect storm isn't multiplied by the resource count." |

> **Provenance warning.** `Architecture.excalidraw` mixes **Documented / Reported / Inferred** platform facts (see its legend) with your own design notes. Use it to show *where* a story happened. Never treat a box as proof that *you* built it. Only the work in your notes counts as yours.

### S13. Device onboarding / registration under a reconnect storm (onboarding-team story)

| | |
|---|---|
| **Situation** | Your team is onboarding. On the diagram, an OCF device boots, does mTLS (E0/E1), then `POST /oic/sec/account` (sign-up), `/oic/sec/session` (sign-in), then `/oic/rd` to publish its resources. A device has up to 10 components and up to 20 capabilities each. If it registers each resource in its own packet, a pod crash (5,000 reconnects) becomes **5,000 x (number of resources)** packets. **[Project: the batch interface and the data-model limits are in your notes; the multiplication is arithmetic]** |
| **Task** | Make re-registration after a reconnect cheap and safe. **[fill: your exact part]** |
| **Action** | - Use one batched payload (`/oic/rd` with all links / the batch interface `/oic/res?if=oic.if.b`) instead of one packet per resource. **[Project]**<br>- Register in `conn:{uuid}` and emit `device.lifecycle.v1` only after sign-in succeeds. **[Project, diagram]**<br>- Rate-limit and backoff-with-jitter on the device side. **[Project]**<br>- **[Adapt: any metric / alert you added for sign-in failures, e.g. TLS handshake failures by device_model; see `Datadog_Observability.md` section 6]** |
| **Result** | **[fill]**. If you don't have a number, say what it prevented: "a pod failure no longer turned into a registration flood". |
| **Use for** | Customer Obsession (devices come back online quickly after an outage), Invent and Simplify, Think Big, and "tell me about your team's work" questions. |



### S1. Redis v3 -> v6 zero-downtime migration (your flagship story)

| | |
|---|---|
| **Situation** | Redis held the gateway's hot state: the connection registry (`device -> gateway pod`), the sliding-window rate limiter, idempotency keys and sessions. About **20M keys at 15K peak RPS**. Redis 3 was single-threaded for network I/O, had **no native TLS** and only password auth, and could not do client-side caching. **[Project]** |
| **Task** | Move to Redis 6 with **zero downtime and zero write loss**, with an instant rollback at every step. My role: **[fill]**. |
| **Action** | 1. **Rejected the obvious path.** `REPLICAOF` from v3 to v6 would not work because the versions are command-incompatible. Even the sync would force a `BGSAVE` fork on a 30M-key primary at about 10K TPS: a memory spike and a stall that could crash production. **[Project]**<br>2. **Caught a race in the naive plan.** "Dual-write plus a copy script" would let the backfill overwrite new live data with stale data. **[Project]**<br>3. **Designed a 4-phase rollout.** **[Project]**<br>&nbsp;&nbsp;&nbsp;**Phase 0:** an empty sharded v6 cluster. **I verified memory headroom** so the backfill could not cause an out-of-memory failure. Feature flags went into the stateless Spring Boot layer.<br>&nbsp;&nbsp;&nbsp;**Phase 1:** dual write through Kafka, with two isolated consumer groups. The v6 group had its own retry and DLQ, so a v6 failure could never become a user-facing failure.<br>&nbsp;&nbsp;&nbsp;**Phase 2:** a scan-based backfill in adjustable batches of 800-1000 keys. Live writes carry a timestamp version, and the backfill uses pipelined `SETNX`, so it never overwrites newer data.<br>&nbsp;&nbsp;&nbsp;**Phase 3:** canary reads 10% -> 25% -> 50% using LaunchDarkly flags. A validation worker compared checksums and TTL behaviour, and Datadog compared v6 and v3 p95 latency. We moved forward only when v6 matched or beat v3.<br>&nbsp;&nbsp;&nbsp;**Phase 4:** v6 became the source of truth. We kept dual writes to v3 for 48 hours as a rollback, then shut v3 down.<br>4. **Used the new features.** ACL least privilege: the gateway user can only `ZADD`/`HSET` and the router user is read-only. Native TLS. RESP3 client-side caching in the router. **[Project]** |
| **Result** | Zero downtime and **[fill: zero write loss / no rollback needed?]**. Router registry lookups went from about **2 ms over the network to about 0.1 ms from local memory**, with less Redis bandwidth. Least privilege and encryption in transit for device UUIDs. **[Project]** |
| **Learning** | "Design for reversibility. Every phase had a one-flag rollback. And know your data: these keys were ephemeral, so device heartbeats healed any gaps, which made the risk smaller than it looked." |
| **Numbers to have ready** | 20M (or 30M) keys · 15K RPS · 800-1000 keys per batch · 10/25/50% canary · 48 h rollback · 2 ms -> 0.1 ms |

### S2. Spotting the flaws in the plan (from inside S1)

| | |
|---|---|
| **Situation** | Early in the migration, the default plan was `REPLICAOF` plus promote. The second plan was dual-write plus a simple copy script. **[Project]** |
| **Task** | Make sure the plan could not take down production or lose data. **[Adapt: say whether you raised it in a design review, or whether you were asked to own the plan]** |
| **Action** | Showed that the versions are command-incompatible, and estimated the fork cost of `BGSAVE` at this size. Walked through the exact timeline in which the backfill reads a key at T1, a live write lands at T2, and the backfill writes the stale value at T3. Proposed timestamp versioning plus `SETNX` for missing keys. **[Project]** |
| **Result** | The team adopted the safer design before anything reached production. **[fill: how long it added]** |
| **Use for** | Dive Deep, Are Right A Lot, Have Backbone, "a time you prevented a problem", "a time you were wrong" (if the first plan was partly yours) |

### S3. Building the observability dashboard (MTTR -35%)

| | |
|---|---|
| **Situation** | During reconnect storms the only symptom was "the mobile app is unresponsive". Engineers grepped raw logs to guess whether it was Kafka lag, a database lock or the network. **[Project]** |
| **Task** | Cut the time to find the cause. **[Adapt: was it assigned to you, or did you take it on?]** |
| **Action** | **I built a unified dashboard** on three signals chosen from our own architecture's choke points: Kafka consumer lag, Redis command latency p99, and Vert.x active TCP connections. I added boundary-to-boundary tracing: a timestamp plus Zipkin/Brave context in the Kafka headers, from the gateway NIC to the WebSocket push, aggregated in Datadog. I also tracked throughput, errors, queue depth and p95/p99. **[Project]** |
| **Result** | **MTTR -35%.** In the next incident we found the cause at a glance (story S4). **[Project]** |
| **Learning** | "Monitor the choke points of *your* architecture, not generic CPU graphs." |

### S4. The Redis connection-pool exhaustion incident

| | |
|---|---|
| **Situation** | During an incident, gateway TCP connections spiked and the app became unresponsive. **[Project]** |
| **Task** | **[fill: your role, e.g. on-call / incident commander / responder]** |
| **Action** | Read the three signals together. Connections up, Kafka lag zero, Redis p99 at **2 s**: so it was **Redis connection-pool exhaustion**, not the databases. **[Project]** Mitigation: **[fill: e.g. resized the pool, shed load via the L1 blocklist, restarted or scaled pods]**. Follow-up: **[fill]**. If you need an industry-standard follow-up: alert on pool-wait time, client timeouts plus a circuit breaker, and size pools with Little's law (in-flight = rate x latency). **[Proposal]** |
| **Result** | Fast diagnosis, and the MTTR story. **[fill: minutes to mitigate, customer impact]** |
| **Use for** | Bias for Action, Dive Deep, working under pressure, incident questions |

### S5. Vert.x gateway refactor (+25% throughput, -30% GC pauses)

| | |
|---|---|
| **Situation** | The gateway holds **100K+ persistent TCP sockets per pod**. When about 5,000 devices reconnected at once, throughput dropped and stop-the-world GC pauses appeared. **[Project]** |
| **Task** | Make the gateway stable at peak. **[fill: e.g. "without adding pods"]** |
| **Action** | Found two causes. **[fill: how — e.g. JFR / async-profiler, GC logs]**<br>1. Event-loop blocking: some Redis calls were not fully async.<br>2. Allocation churn: JSON-to-CBOR serialization built temporary intermediate Strings that filled the young generation.<br>**I rewrote the serialization to write directly into Netty ByteBuffers** and made every Redis call async (`vertx-redis-client` with callbacks). **[Project]** |
| **Result** | **+25% peak throughput, -30% GC pauses.** **[Project]** |
| **Learning** | "On an event loop, one blocking call blocks every one of the 100K sockets on that thread. I turned 'never block the event loop' into a review rule." **[Adapt]** |

### S6. Cutting p95 state-propagation latency from 350 ms to under 150 ms

| | |
|---|---|
| **Situation** | Device state changes took about **350 ms at p95** to reach the user's app. You notice that delay when you tap a switch. **[Project]** |
| **Task** | Cut it below 150 ms, and measure it in a way that could be trusted. |
| **Action** | 1. **Measured first.** Phone clocks skew, so I measured boundary to boundary on our own servers: from the gateway NIC to the WebSocket push, with trace context in the Kafka headers, aggregated in Datadog. **[Project]**<br>2. **Fixed the path.** **[Project, but mark which were yours: [fill]]**<br>&nbsp;&nbsp;&nbsp;- Idempotency at the edge (`SET NX EX`, 250 s TTL), so CoAP retries never reach Kafka.<br>&nbsp;&nbsp;&nbsp;- `device_uuid` as the Kafka key for ordering.<br>&nbsp;&nbsp;&nbsp;- Rate limiting before Kafka, so there are no hot partitions.<br>&nbsp;&nbsp;&nbsp;- Micro-batched DynamoDB writes.<br>&nbsp;&nbsp;&nbsp;- Write to the database before publishing.<br>&nbsp;&nbsp;&nbsp;- **Sharded Redis Pub/Sub** by `account_id`, so an event reaches a few WebFlux pods instead of all 200. |
| **Result** | **p95 < 150 ms.** **[Project]** |
| **Learning** | "Define the measurement before you optimise. The number has to be one nobody can argue with." |

### S7. Defending against reconnect storms (rate limiting)

| | |
|---|---|
| **Situation** | When a gateway pod dies, its ~5,000 devices reconnect within the same millisecond. That is 5,000 TLS handshakes landing on the surviving pods, a cascading-failure risk. A compromised-device botnet looks similar. **[Project]** |
| **Action** | 1. Chose a **Redis ZSET sliding-window** limiter over fixed window (double burst at the boundary) and token bucket (it *allows* bursts, which is exactly what kills you in a storm).<br>2. Exponential backoff with **jitter** on the device side.<br>3. CoAP `4.29` rejects at the edge.<br>4. A **Caffeine L1 blocklist** (30 s) so a DDoS doesn't also flood Redis.<br>**[Project]** |
| **Result** | **[fill: e.g. "a pod crash no longer cascades"; any incident numbers]** |
| **Use for** | Are Right A Lot (trade-off decision), Think Big, Invent and Simplify |

### S8. Poison-pill handling (DLQ error taxonomy)

At 250M events/hour, a malformed payload that passes the gateway and throws an NPE in the consumer must not block the partition. **[Project]**

**What we did:** split errors into two kinds.
- **Retryable errors** (DB timeout) get exponential backoff.
- **Non-retryable errors** (parse failure) go to a **DLQ** with the payload and failure metadata, then the consumer ACKs and moves on. **[Project]**

**Use for:** Insist on the Highest Standards, "a time you prevented an outage".

### S9. Security with Redis 6 (ACLs + TLS)

The gateway's ACL user can only run `ZADD`/`HSET`, the router's user is read-only, and native TLS encrypts device UUIDs and session data in transit. **[Project]**

**Use for:** Earn Trust, Success and Scale Bring Broad Responsibility, security questions.

### S10. TCP backpressure from Kafka to the device

When Kafka slows down, the gateway calls `socket.pause()`. The OS buffer fills, the TCP window shrinks to 0, and the device stops sending. When Kafka recovers, `resume()`. **[Project]**

**Result:** no out-of-memory failures, and no new component needed.

**Use for:** Invent and Simplify, Frugality.

### S11. The user's app should never hang (self-healing + reconcile)

- **Stale registry entry:** the router gets gRPC `UNAVAILABLE`, deletes the stale pod IP from Redis and retries with backoff while the device reconnects. **[Project]**
- **Missed Pub/Sub event during a 4G handover:** the app does an `HTTP GET` the moment the WebSocket reconnects. **[Project]**

**Use for:** Customer Obsession. It is also an influence story if the mobile team had to implement the GET. **[Adapt]**

### S12. Account deletion across 3 databases (CDC saga)

Delete the user in Aurora, Debezium streams `UserDeleted` to Kafka, and consumers tombstone the data in Cassandra and DynamoDB with retries. The result is eventual consistency without distributed transactions. **[Project]** Whether you built this part: **[fill]**.

**Use for:** Success and Scale Bring Broad Responsibility (privacy), Earn Trust.

---

## 3. Question -> story map

| Question theme | First choice | Backup |
|---|---|---|
| Most challenging / most proud project | S1 | S6 |
| Deep technical problem / Dive Deep | S5 | S6 measurement |
| Conflict or disagreement | S2 **[Adapt]** | S7 decision |
| Failure / mistake | S2 (near miss) | template in 5.3 |
| Ambiguity | S6 ("what is latency?") | S1 Phase 0 |
| Customer focus | S6 | S11, S13 |
| Ownership beyond your scope | S3 | S4 follow-through |
| Fast decision / calculated risk | S4 | S1 canary |
| High standards / quality bar | S1 Phase 3 gate | S8 |
| Simplify / innovate | S10 | S7 L1 blocklist, S13 batching |
| Frugality | S5 | micro-batching, RESP3 |
| Influence without authority | S11 **[Adapt]** | S13 (firmware team) **[Adapt]**, S2 |
| Learn something new fast | S1 (Redis 6 internals) | CoAP over TCP |
| Mentoring | S5 learning **[Adapt]** | S3 runbooks |
| Security / privacy / responsibility | S9 | S12 |
| Delivering under pressure / deadline | S1 | S4 |
| "Tell me about your team / onboarding" | S13 | S7 |
| Situational "what if" | section 6 (built from the diagram) | |

---
## 4. Amazon's 16 Leadership Principles: question, STAR, script, follow-ups

Amazon asks the most structured version of these questions. Google, Meta and Microsoft ask the same themes in other words (section 5 maps them), so preparing this section prepares most of the loop.

For each principle you get:
- **Questions they ask**: the common wordings.
- **Story**: which story from section 2 to use, and what to emphasise.
- **STAR**: the answer, shaped for this principle.
- **What to say**: a spoken script of about 2 minutes. Read it aloud and put it in your own words; don't memorise it word for word.
- **Follow-ups**: the questions that usually come next, with answers.

---

### LP1. Customer Obsession

**Questions they ask**
- Tell me about a time you went above and beyond for a customer.
- Tell me about a time you used customer feedback or data to change something.
- Tell me about a decision that was hard for the team but right for the customer.
- Who were your customers, and how did you know what they needed?

**Story:** S6 (p95 350 -> <150 ms). Backup: S11 (the app never hangs).

**On the diagram:** Trace the green event path E2 -> E10 with your finger: OCF gateway -> Kafka -> Consumer -> DynamoDB -> Redis Pub/Sub -> WebSocket gateway -> app.

**STAR**
- **S:** A SmartThings user taps "turn on light" and waits for the app to show the new state. At p95 that took about 350 ms, enough to feel laggy, and some users tapped again, which sent duplicate commands. **[Project; the "tapped again" detail is [Adapt]]**
- **T:** Get the state change to the user's phone in under 150 ms at p95, and measure it in a way that reflected what the user felt.
- **A:**
  - Defined the metric from the customer's side: boundary to boundary, from the moment the device's packet reaches our gateway to the WebSocket push to their phone, with Zipkin/Brave context carried in the Kafka headers.
  - Removed waste from the path. Idempotency at the edge, so retries never became duplicate events. Rate limiting before Kafka, so one noisy device couldn't create a hot partition that delays everyone else. Sharded Pub/Sub, so the event goes only to the few WebFlux pods holding that account's sockets.
  - Made sure the app never shows a wrong state: write to the database before publishing, and an HTTP GET reconcile after a reconnect.
- **R:** p95 under 150 ms. **[Project]** **[fill: any support-ticket or app-rating change, if you know it; otherwise leave it out]**

**What to say**
> "Our customers were people at home tapping a light switch in the SmartThings app. They don't care about Kafka. They care that the light icon changes the moment they tap it. Our p95 for a device state change to reach the phone was around 350 milliseconds, which you can feel.
>
> I wanted to fix it from the customer's point of view, so the first thing I did was define the measurement properly. We couldn't trust phone clocks, so we measured on our own servers from the moment the device's packet hit our gateway to the moment we pushed it on the user's WebSocket. We carried trace context in the Kafka headers so we could see each hop in Datadog.
>
> That showed where the time went, and we removed it step by step. We deduplicated retries at the edge using Redis `SET NX` with a short TTL, so a retried packet never became a duplicate event. We rate-limited before Kafka so one chatty device couldn't create a hot partition and slow everyone else. And we sharded Redis Pub/Sub by account, so an update went only to the few pods that actually held that user's connection instead of being broadcast to all of them.
>
> I also cared about correctness, not just speed. We always write to the database before publishing. And if the phone's WebSocket drops, say during a 4G handover, the app does a quick GET on reconnect, so the user never sees a stale state.
>
> We got p95 under 150 milliseconds. What I took from it is to measure what the customer actually experiences, not what's convenient for us to measure."

**Follow-ups**
| They ask | You answer |
|---|---|
| "How did you know 350 ms was a problem? Was there customer feedback?" | **[fill: tickets / product request / SLO]**. If there was none: "It was an internal SLO. Under roughly 100-200 ms an action feels instant, and we were above that at the tail, which is exactly where users notice." |
| "Which single change gave the biggest win?" | **[fill]**. Be ready with a number. If you don't know exactly: "The traces showed the biggest share was [hop]. Fixing that gave most of the gain; the rest were smaller." Never make up a number. |
| "Why p95 and not average?" | "Averages hide the tail. A user taps many times a day, so they *will* hit the p95 and the p99 regularly. We tracked p99 too." |
| "What trade-off did you make for the customer?" | "Write-to-DB-before-publish adds a few ms. We chose correctness: a fast but wrong UI is worse than one that is slightly slower and right." |
| "What would you do next?" | "Push a p95 SLO with an error-budget alert, and add client-side timing from the app as a second signal, accepting the clock skew, to catch last-mile issues we can't see from the server." **[Proposal]** |

---

### LP2. Ownership

**Questions they ask**
- Tell me about a time you took on something outside your area of responsibility.
- Tell me about a time you saw a problem and fixed it without being asked.
- Tell me about a time you had to make a long-term decision at the cost of short-term results.
- Have you ever left a project before it was done? What did you hand over?

**Story:** S3 (the dashboard that cut MTTR 35%). Backup: S4 follow-through, S1 Phase 0.

**On the diagram:** RUNTIME & OPS -> Datadog · Sumo Logic box (three golden signals) + Zipkin · OpenTelemetry box; the signals sit on the OCF gateway, Redis and Kafka boxes.

**STAR**
- **S:** During reconnect storms the only symptom was "the app is unresponsive". Engineers lost time grepping logs and guessing between Kafka lag, database locks and network issues. **[Project]**
- **T:** Nobody owned "can we diagnose this quickly". **[Adapt: confirm that it wasn't assigned to you; if it was, say "I was asked to, and I went further by..."]**
- **A:**
  - Picked the three choke points of our own architecture: Kafka consumer lag, Redis p99 latency and Vert.x active TCP connections.
  - Built one dashboard that showed them side by side, plus boundary-to-boundary tracing.
  - **[fill/Adapt: wrote a runbook that says "if A and B, it's X"; walked the on-call rotation through it]**
- **R:** MTTR -35%. In the next incident, the Redis pool exhaustion, the dashboard pointed straight at the cause. **[Project]**

**What to say**
> "In our gateway, when a reconnect storm hit, the symptom was always the same: the mobile app felt unresponsive. The cause could be one of three things: Kafka backing up, Redis being slow, or the gateway itself being overloaded. Every incident started with people grepping raw logs and guessing. Diagnosing it wasn't really anybody's job.
>
> I decided to own it. I looked at the architecture and asked which three numbers would tell me where the bottleneck is. Kafka consumer lag tells you if downstream is slow. Redis p99 tells you if the state layer is slow. Vert.x active TCP connections tell you if the edge is being flooded. I built a single Datadog dashboard with those three side by side, and added boundary-to-boundary tracing so we could see each hop.
>
> [fill: I also wrote a short runbook and walked the on-call team through it.]
>
> Mean time to resolution dropped by about 35%. The best proof came in the next incident: TCP connections spiked, Kafka lag was zero, and Redis p99 was at 2 seconds. Within minutes we knew it was Redis connection-pool exhaustion, not the database or the network.
>
> For me, ownership means that if something is slowing the team down and nobody owns it, I treat it as mine."

**Follow-ups**
| They ask | You answer |
|---|---|
| "Did anyone ask you to do this?" | Answer truthfully. If not: "No. I raised it with my manager and said I'd do it alongside my sprint work." If yes: "My manager raised the pain; I chose the approach and the signals." |
| "How did you measure the 35%?" | **[fill: e.g. incident tracker timestamps, before vs after over N incidents]**. Know the baseline: "from about X min to about Y min". |
| "What did you deprioritise to do it?" | **[fill]**. Show that you negotiated it and didn't just quietly overrun. |
| "Why those three signals?" | "They are the three choke points between device and phone: the edge (connections), the state layer (Redis) and the queue (Kafka). Generic CPU graphs would have looked fine." |
| "How did you make sure it stayed useful after you?" | "Dashboard as code, linked from the alert, in the runbook, owned by the team." If you didn't do that, say it's what you'd do. **[Proposal]** |

---

### LP3. Invent and Simplify

**Questions they ask**
- Tell me about a time you found a simple solution to a complex problem.
- Tell me about something you invented or improved.
- Tell me about a time you removed complexity from a system.

**Story:** S10 (TCP backpressure). Backup: S7 (Caffeine L1 blocklist), the S1 Kafka dual write.

**On the diagram:** OCF cloud gateway (Vert.x), step E4: "If Kafka slows: socket.pause() -> TCP window 0".

**STAR**
- **S:** When Kafka slowed down, the gateway kept accepting device messages into memory. With 100K+ sockets per pod, that risked an out-of-memory failure. **[Project]**
- **T:** Protect the gateway without adding a new buffering component.
- **A:** Used what TCP already provides. When the Kafka producer is backed up, call `socket.pause()` on the Vert.x socket. We stop reading, the OS receive buffer fills up, and TCP advertises a window of 0, so the device itself stops sending. When Kafka recovers, `resume()`. **[Project]**
- **R:** No out-of-memory failures under Kafka slowdowns, and zero new infrastructure. **[Project]**

**What to say**
> "Our gateway holds over a hundred thousand device connections per pod and publishes their messages to Kafka. The danger was a Kafka slowdown. The gateway would keep reading from sockets and buffering in memory, and that's how you get an out-of-memory crash, which then causes 5,000 devices to reconnect at once.
>
> The obvious fix was to add a buffer: a local queue, or spill to disk. That's more code, more failure modes and more state.
>
> Instead we used the protocol we already had. TCP has flow control built in. When the Kafka producer signals backpressure, we call `pause()` on the socket. We stop reading, the operating system's receive buffer fills, and TCP advertises a zero window to the device. The device's own TCP stack stops sending. No message is lost; it just waits on the device. When Kafka recovers, we call `resume()`.
>
> The result was no OOM crashes during Kafka slowdowns, with essentially a few lines of code and no new components. For me, simplifying often means using a guarantee the system already gives you instead of building a new one."

**Follow-ups**
| They ask | You answer |
|---|---|
| "Doesn't the device time out?" | "CoAP over TCP keeps the connection; the device's TCP stack just waits. Our heartbeat window is longer than a typical Kafka hiccup. If the pause is too long, the device reconnects with backoff and jitter, which is the designed fallback." |
| "What if Kafka is down for minutes?" | "Then backpressure alone isn't enough. We'd shed load with CoAP 5.03 (Service Unavailable) and a retry-after so devices back off. Telemetry is replaceable; commands have their own path." **[Proposal if not done]** |
| "Was this your idea?" | **[fill]**. If it was the team's: "It came out of a design discussion; I implemented and load-tested it." |
| "Other simplifications?" | The Caffeine L1 blocklist: "a 30-second in-memory blocklist in the gateway, so a DDoS from blocked devices doesn't also flood Redis." |

---

### LP4. Are Right, A Lot

**Questions they ask**
- Tell me about a time you made a decision with incomplete data.
- Tell me about a time you had to choose between several technical options.
- Tell me about a time you were wrong. How did you find out?

**Story:** S7 (choosing a sliding window over a token bucket). Backup: S2 (`REPLICAOF` rejection).

**On the diagram:** Cloud Load Balancer (OCF path) E2 -> OCF cloud gateway E3 ("Rate limiter: async Redis ZSET sliding-window Lua script ... Caffeine blocklist 30 s").

**STAR**
- **S:** When a gateway pod dies, about 5,000 devices reconnect at the same time. We needed a rate limiter. **[Project]**
- **T:** Pick an algorithm that is correct for *our* failure mode.
- **A:** Compared three options against the reconnect storm:
  - **Fixed window:** allows double the limit at the window boundary.
  - **Token bucket:** designed to allow bursts. That's good for normal APIs, but a reconnect storm is a burst, so it lets in the exact traffic that kills you.
  - **Sliding window on a Redis ZSET:** smooth and exact, at the cost of more memory per key.
  
  Chose the sliding window, plus device-side backoff with jitter, plus a Caffeine L1 blocklist to protect Redis. **[Project]**
- **R:** **[fill: outcome; e.g. pod failures stopped cascading]**

**What to say**
> "The interesting decision I remember was our rate limiter at the IoT gateway. The scenario we designed for was a pod crash. When one pod dies, about 5,000 devices try to reconnect in the same instant, and the surviving pods get hit with 5,000 TLS handshakes.
>
> The default many teams reach for is a token bucket. I argued against it for this case. A token bucket is designed to allow bursts, which is great for a normal API. But our failure mode *is* a burst, so a token bucket would let in exactly the traffic that causes the cascade. A fixed window was also wrong, because at the window boundary you can get double the limit.
>
> So we went with a sliding window on a Redis sorted set. It costs more memory per device, but it's smooth and exact. We combined it with exponential backoff with jitter on the device side, so reconnects spread out over time, and an in-memory blocklist in the gateway so a flood of rejected devices didn't also overload Redis.
>
> [fill: result]. What I learned is that 'best practice' depends on the failure mode. You should pick the algorithm by asking what traffic you are trying to stop."

**Follow-ups**
| They ask | You answer |
|---|---|
| "What's the downside of a sliding window?" | "Memory: one ZSET entry per request in the window. And it's more Redis operations per check. We bounded it with short windows and TTLs; for millions of devices, a sliding-window *counter* is the cheaper approximation." |
| "How did you choose the limit values?" | **[fill]**. Industry way: "from load tests of how many handshakes per second a pod sustains, with headroom." |
| "Tell me about a time you were wrong." | Use 5.3 below. Don't say "I'm rarely wrong". |
| "What did you do when the data was incomplete?" | "We reasoned from the worst case: the size of a pod's connection set, and how fast they reconnect. We designed for that, then validated it with a load test." |

---

### LP5. Learn and Be Curious

**Questions they ask**
- Tell me about a time you had to learn a new technology quickly.
- What's something you learned recently that you applied at work?
- Tell me about a time curiosity led you to a better solution.

**Story:** Learning Redis 6 internals for the migration (S1). Backup: learning CoAP/OCF and NAT/LB behaviour.

**On the diagram:** Redis · Memcached box (4 responsibilities) and Cloud Router box ("Redis 6 + RESP3 client-side caching"), step C3.

**STAR**
- **S:** The migration needed a deep understanding of Redis behaviour we had never had to think about. **[Project]**
- **T:** Learn enough to avoid a production outage and to use the new features properly. **[fill: how much you knew beforehand]**
- **A:** Learned the following:
  - Why `REPLICAOF` across major versions fails, and why `BGSAVE` forks (copy-on-write memory spike).
  - Redis 6 multithreaded I/O.
  - The ACL model.
  - RESP3 client-side caching with server-assisted invalidation.
  
  **[fill: how — docs, source, a test cluster?]** Then applied it. **[Project]**
- **R:** Avoided the fork risk, used ACL least privilege, and cut registry lookups from 2 ms to 0.1 ms with client-side caching. **[Project]**

**What to say**
> "For the Redis 6 migration I had to go much deeper into Redis than I had before. Two things I dug into made a real difference.
>
> First, why the 'easy' migration was dangerous. I learned how replication starts: the primary runs a background save that forks the process. On a busy primary with tens of millions of keys, copy-on-write can nearly double memory during the fork. On our production instance that could have caused an out-of-memory crash or a latency stall. Combined with command incompatibilities across major versions, that's why we built a dual-write migration instead.
>
> Second, what Redis 6 gave us that we weren't using. I read up on RESP3 client-side caching, where the server tracks which keys a client has cached and sends invalidations when they change. For our router, which looks up 'which pod holds this device' on every command, that took a 2-millisecond network call down to about 0.1 milliseconds from local memory. I also used the ACL system so each service could only run the commands it needed.
>
> [fill: how you learned — e.g. I set up a test cluster and tried the fork behaviour under load.] The habit I keep is to understand *why* a tool behaves the way it does before betting production on it."

**Follow-ups**
| They ask | You answer |
|---|---|
| "How does client-side caching invalidation work?" | "In RESP3 the client enables `CLIENT TRACKING`. The server remembers which keys that client read, and on change it pushes an invalidation message on the same connection. The client drops its local copy. Broadcast mode tracks by key prefix instead." |
| "What if an invalidation is lost?" | "If the connection drops, the client must flush its whole local cache, because it can't know what it missed. We also kept a short TTL on local entries as a safety net." **[Proposal if not done]** |
| "How do you keep learning?" | **[fill: real habits]**. Keep it honest and specific. |

---

### LP6. Hire and Develop the Best

**Questions they ask**
- Tell me about a time you mentored someone.
- Tell me about a time you helped a teammate improve their performance.
- Tell me about a time you raised the bar in hiring or onboarding.

**Story:** **[Adapt]**. Your notes have no mentoring story, so you must use a real one. A natural fit: onboarding a new engineer to the gateway using the dashboard and runbook (S3), or teaching "never block the event loop" after S5.

**On the diagram:** Point at the whole diagram: the new engineer learns it path by path (C1-C6, then E0-E10).

**STAR template**
- **S:** A new or junior engineer **[fill: name role, not person]** joined the gateway team, which is hard to learn: event loops, CoAP, Kafka ordering.
- **T:** Get them productive and confident on call.
- **A:**
  - Walked them through the request path, using the HLD diagram.
  - Gave them a scoped first task **[fill: e.g. an alert, a small async-Redis refactor]**.
  - Reviewed their PRs with the "why" (for example, why a blocking call on the event loop stalls all sockets on that thread).
  - Paired with them on their first on-call shift using the three-signal dashboard.
- **R:** **[fill: e.g. they handled an incident on their own after N weeks; they later owned X]**

**What to say (fill the brackets with real details)**
> "When [a new engineer] joined our gateway team, I knew the learning curve was steep: Vert.x event loops, CoAP over TCP, Kafka ordering. People usually learn it by breaking something in production.
>
> I did three things. I walked them end to end through the path a device message takes, using our architecture diagram, so they had a mental map. I gave them a first task that was small but real, [fill], so they touched the code that matters without high risk. And in code review I explained the 'why'. For example, a blocking call on a Vert.x event loop doesn't slow down one request: it stalls every socket on that thread, which can be tens of thousands of devices.
>
> Before their first on-call shift we went through the three-signal dashboard together and practised reading a past incident.
>
> [fill result: e.g. within about N weeks they handled an incident on their own.] I measure mentoring by how soon someone stops needing me."

**Follow-ups**
| They ask | You answer |
|---|---|
| "What if the person wasn't improving?" | "First find out why: skill, clarity or motivation. Make the expectations concrete, give smaller and clearer tasks, check in more often, and involve the manager early if it isn't working." |
| "Have you been involved in hiring?" | **[fill]**. If not: "Not formally yet, but I contribute to onboarding and I'd like to." |

---

### LP7. Insist on the Highest Standards

**Questions they ask**
- Tell me about a time you refused to compromise on quality.
- Tell me about a time you raised the bar for your team.
- Tell me about a time you weren't satisfied with something that was "good enough".

**Story:** S1 Phase 3, the parity gate. Backup: S8 (DLQ taxonomy).

**On the diagram:** Redis box + Cloud Router (C3 reads from v6 during the canary); RUNTIME & OPS -> LaunchDarkly in the EKS + EC2 box.

**STAR**
- **S:** After the backfill, v6 looked healthy. There was pressure to cut over. **[Adapt: was there? If not, say "the easy option was to cut over"]**
- **T:** Prove that v6 was correct and at least as fast as v3 before customers depended on it.
- **A:**
  - Canary reads at 10/25/50% using LaunchDarkly.
  - A validation worker compared data checksums and TTL behaviour.
  - A Datadog side-by-side of v6 vs v3 p95.
  - The rule was that we moved to the next step only if v6 matched or beat v3; a single flag flip routed reads back to v3.
  - Gated at **[fill: 100% / 99.99%]** parity. **[Project]**
- **R:** Cutover with no customer impact **[fill]**, then 48 h of dual writes kept as insurance. **[Project]**

**What to say**
> "At the end of the Redis migration's backfill phase, the new cluster looked fine. The easy option would have been to switch traffic over and watch.
>
> I didn't think 'looks fine' was good enough for something every device command depends on. So we put a hard gate in place. We moved reads in stages, 10%, then 25%, then 50%, using LaunchDarkly flags. At each stage, a validation worker compared the data between v3 and v6, both the values and that TTLs were behaving the same, because a key that never expires is a slow memory leak. In Datadog we compared p95 latency of v6 against v3 side by side. The rule was simple: we only moved to the next stage if v6 matched or beat v3, and any problem meant one flag flip to send reads back to v3.
>
> [fill: did any stage fail or reveal something? That's a great detail if true.]
>
> We cut over with no customer impact, and we still kept writing to v3 for 48 hours afterwards in case we needed to roll back. High standards for me means defining 'done' as proven with data, not assumed."

**Follow-ups**
| They ask | You answer |
|---|---|
| "Didn't the gates slow you down?" | "A bit, [fill: days]. But a failed cutover of the device registry means commands can't find devices, which is a full outage. The trade was a few days against that risk." |
| "Why 99.99% and not 100%?" | "The keys are ephemeral. Some expire in the middle of a comparison, so a strict 100% gives false failures. We investigated anything beyond that tolerance." (Use only if your gate was 99.99%. See section 1.) |
| "How do you raise standards on your team in general?" | "Make the bar concrete: checklists in PR templates (no blocking calls on the event loop, every Kafka consumer has a DLQ), and gates in CI and canary instead of relying on people remembering." |

---

### LP8. Think Big

**Questions they ask**
- Tell me about a time you proposed a bold idea.
- Tell me about a time you looked beyond the immediate problem.
- What's the most ambitious thing you've worked on?

**Story:** S1, reframed. Not "upgrade Redis" but "use the upgrade to change the platform's security and latency posture". Backup: sharded Pub/Sub scaling to millions of users.

**On the diagram:** Redis box (ACL + TLS), Cloud Router (RESP3, C3), WebSocket gateway (sharded user_events:shard_N, E9).

**STAR**
- **S:** Redis v3 worked. A narrow upgrade would have been "same thing, newer version". **[Project]**
- **T:** Use the migration to fix things v3 forced on us.
- **A:** Planned the migration around three wins instead of a version bump:
  - **Security:** native TLS for device UUIDs in transit, and per-service ACL least privilege.
  - **Latency:** RESP3 client-side caching in the router.
  - **Throughput:** multithreaded I/O.
  
  **[Project]**
- **R:** The 2 ms -> 0.1 ms lookups, encryption in transit, and a smaller blast radius if any one service is compromised. **[Project]**

**What to say**
> "Our Redis migration could have been a version bump. I pushed to treat it as a chance to change three things our old Redis forced on us.
>
> Security: Redis 3 had no native TLS and just one password, so any service with the password could run any command, including `FLUSHALL`. With Redis 6 we encrypted device and session data in transit, and gave each service its own ACL user. The gateway can only write rate-limit and registry entries; the router is read-only.
>
> Latency: the router looks up 'which pod holds this device' for every command. With RESP3 client-side caching, that became a local memory read, about 0.1 milliseconds instead of 2.
>
> Throughput: multithreaded I/O meant one Redis node could handle more connections without sharding further.
>
> So the migration delivered a security improvement and a latency improvement, not just a newer version. Thinking big for me usually means asking: since we're paying the cost of a change anyway, what else can it buy us?"

**Follow-ups**
| They ask | You answer |
|---|---|
| "Was that your idea or the team's?" | **[fill]**. Be precise. |
| "How did you get buy-in?" | **[fill/Adapt]**: "I framed it in terms of the risks the security team cared about and the latency numbers product cared about, and showed it didn't add much time because we were touching every client anyway." |
| "What's a bigger vision you'd pursue next?" | "Multi-region active-active for the registry, so a regional outage doesn't strand devices. That needs conflict resolution for connection ownership." **[Proposal]** |

---

### LP9. Bias for Action

**Questions they ask**
- Tell me about a time you made a decision quickly without all the information.
- Tell me about a calculated risk you took.
- Tell me about a time you acted during an incident.

**Story:** S4 (Redis pool-exhaustion incident). Backup: the S1 canary (move fast, because rollback is cheap).

**On the diagram:** OCF cloud gateway -> Redis (E3) while Kafka (E6) was healthy; Datadog box for the three signals.

**STAR**
- **S:** Production incident. The app was unresponsive, and gateway TCP connections were spiking. **[Project]**
- **T:** **[fill: your role]** Restore service fast.
- **A:**
  - Read the dashboard: Kafka lag 0 and Redis p99 2 s, which ruled out the databases and the queue. The cause was Redis connection-pool exhaustion. **[Project]**
  - Mitigated with **[fill]**, instead of waiting for a full root cause. **[Adapt]**
  - Did the deeper fix afterwards. **[fill]**
- **R:** **[fill: time to mitigate]**. It was part of the MTTR -35% trend.

**What to say**
> "During one incident, our mobile app suddenly became unresponsive. On the dashboard, active TCP connections on the gateway were spiking. The question was where to act.
>
> The dashboard answered it quickly. Kafka consumer lag was zero, so the queue and databases were fine. Redis p99 latency was at 2 seconds, so the gateway threads were stuck waiting for Redis connections: connection-pool exhaustion.
>
> I didn't wait for a full root cause before acting. [fill: what you did, e.g. we increased the pool size and restarted the affected pods / shed load with the blocklist]. That was reversible and low risk, so it made sense to do it immediately. Once service was back, we did the deeper analysis: [fill].
>
> The lesson for me: in an incident, separate mitigation from root cause. Take the reversible action that restores customers quickly, then take your time on the real fix."

**Follow-ups**
| They ask | You answer |
|---|---|
| "What was the root cause of the pool exhaustion?" | **[fill]**. If unknown, give the likely class honestly: "slow commands or a reconnect burst holding connections longer, so in-flight requests exceeded the pool. By Little's law, in-flight = rate x latency, so a latency rise exhausts a fixed pool." |
| "What if your quick action made it worse?" | "That's why I pick reversible actions and watch one signal after each change. If it worsens, revert in a minute." |
| "When is it NOT right to act fast?" | "One-way doors: deleting data, schema changes, anything irreversible. For the Redis migration I deliberately went slowly, with gates." Pairing these two shows judgement. |

---

### LP10. Frugality

**Questions they ask**
- Tell me about a time you saved money or resources.
- Tell me about a time you accomplished more with less.
- Tell me about a time you had to work within tight constraints.

**Story:** S5 (+25% throughput without more pods). Backup: micro-batching DynamoDB writes, sharded Pub/Sub, TCP backpressure with no new infrastructure.

**On the diagram:** OCF cloud gateway ("CoAP / CBOR decoding", E3/E4) and Kafka Spring Boot Consumer ("Micro-batching max.poll.records = 500", E7).

**STAR**
- **S:** At peak reconnects the gateway struggled. The easy answer was to scale out pods. **[Project + Adapt]**
- **T:** Get more capacity out of the same hardware.
- **A:** Fixed allocation churn by serializing directly into Netty ByteBuffers, and made every Redis call async. **[Project]** Also micro-batched DynamoDB writes: `max.poll.records=500`, dedupe by device, `BatchWriteItem`. **[Project]**
- **R:** +25% throughput, -30% GC pauses on the same pods. **[fill: cost saved / pods avoided, if known]**. Fewer DynamoDB write units **[fill]**.

**What to say**
> "When our IoT gateway struggled during reconnect storms, the obvious move was to add more pods. That costs money, and every extra pod is one more failure point that causes reconnects when it dies.
>
> I looked at why each pod was struggling instead. Two things. Some Redis calls weren't fully asynchronous, which blocked the event loop. And our JSON-to-CBOR serialization created lots of temporary strings, which filled the young generation and caused stop-the-world GC pauses. I rewrote the serialization to write directly into Netty byte buffers and made all Redis calls async.
>
> We got about 25% more throughput and 30% fewer GC pauses on the same pods.
>
> A similar example on the database side: rather than writing each device update to DynamoDB individually, we batched 500 messages per poll, kept only the latest state per device, and used batch writes, which cut both latency and write cost.
>
> Frugality to me is fixing efficiency before buying capacity."

**Follow-ups**
| They ask | You answer |
|---|---|
| "How did you find the allocation problem?" | **[fill: profiler / GC logs / JFR]**. Describe what you saw: "young-gen collections spiking with reconnect bursts; the allocation profile pointed at the String building in the serializer." |
| "How much money did it save?" | **[fill]** or "I don't have a dollar figure. In capacity terms, 25% more per pod means roughly a fifth fewer pods for the same load." (1/1.25 = 0.8, about 20% fewer.) |
| "Any risk in the batching?" | "Dedupe by device keeps only the latest state. That's correct for 'current state' but would be wrong for an event history, which goes to Cassandra separately." |

---

### LP11. Earn Trust

**Questions they ask**
- Tell me about a time you had to deliver bad news.
- Tell me about a time you admitted a mistake.
- Tell me about a time you built trust with another team.
- Tell me about a time you received critical feedback.

**Story:** S2 (raising the race condition, maybe in a plan you contributed to). Backup: S9 security, S12 privacy. For feedback: **[Adapt]**.

**On the diagram:** Redis box: the backfill races with live E3 writes from the OCF gateway.

**STAR**
- **S:** The migration plan was agreed: dual-write plus a copy script. **[Project]**
- **T:** I found a flaw that would delay things. I had to raise it without blaming anyone and without making the team lose confidence. **[Adapt]**
- **A:** Wrote up the exact interleaving (backfill reads at T1, live write at T2, backfill overwrites at T3) and brought a fix with it: timestamp versioning plus `SETNX`. Was open about the cost to the timeline. **[Project + Adapt]**
- **R:** The plan was updated before any code ran in production. **[fill: stakeholder reaction]**

**What to say**
> "During the Redis migration planning, the agreed approach was dual-writing new data and running a script to copy the old data. While working through it I realised there was a race. If the copy script read a device's state, then a live update came in, then the script wrote its old copy, we'd silently overwrite fresh data with stale data. In a device registry that means commands routed to the wrong pod.
>
> It meant reopening a plan people had already agreed on, so I wanted to do it in a way that kept trust. I didn't say 'this plan is wrong'. I wrote out the exact timeline of the three steps so anyone could see it for themselves, and I came with a fix: version every write with a timestamp, and have the backfill use `SETNX`, so it only fills keys that don't exist yet and never overwrites newer data.
>
> I was also upfront that it would add [fill] to the timeline.
>
> The team adopted it before anything ran in production. I think trust comes from bringing problems early, with evidence and a solution, and being honest about the cost."

**Follow-ups**
| They ask | You answer |
|---|---|
| "Tell me about critical feedback you received." | **[Adapt: real one]**. Structure: feedback, my first reaction, what I changed, evidence it stuck. Common honest ones: "over-explaining in reviews", "not escalating early enough", "taking too much on myself". |
| "Tell me about a time you made a mistake that affected others." | See 5.3 below. |
| "How do you build trust with a team you depend on?" | "Make their life easier first: clear contracts, docs, and early warnings when something of mine will affect them. Example: the mobile team needed to know that after a WebSocket reconnect they must do a GET to reconcile." **[Adapt]** |

---

### LP12. Dive Deep

**Questions they ask**
- Tell me about a time you had to dig into the details to solve a problem.
- Tell me about a time metrics or data told you something was wrong.
- Tell me about the hardest bug you've fixed.

**Story:** S5 (GC/throughput). Backup: S4 diagnosis, S6 measurement.

**On the diagram:** OCF cloud gateway (Vert.x): "never blocks the event loop (async Redis client). 100K+ persistent TCP connections per pod".

**STAR**
- **S:** Under reconnect bursts, gateway throughput dropped and latency spiked. CPU wasn't maxed. **[Project + fill]**
- **T:** Find the real cause rather than adding pods.
- **A:**
  - **[fill: tool]** showed young-gen GC pauses lining up with the bursts.
  - The allocation profile pointed to JSON-to-CBOR serialization building intermediate Strings, and to some Redis calls that blocked the event loop.
  - Fixed both: serialize directly into Netty ByteBuffers, and make Redis strictly async. **[Project]**
- **R:** +25% throughput, -30% GC pauses. **[Project]**

**What to say**
> "Our Vert.x gateway holds over 100,000 device connections per pod. During reconnect bursts, about 5,000 devices at once, throughput would drop and latencies would spike, even though CPU wasn't maxed. That told me it wasn't simply capacity.
>
> [fill: tool — e.g. using GC logs and a profiler], I saw young-generation garbage collection pauses lining up exactly with the bursts. Stop-the-world pauses on an event-loop server are painful, because every socket on the loop freezes.
>
> The allocation profile showed where the garbage came from: our JSON-to-CBOR serialization was creating temporary String objects for every message. Thousands of messages per second meant constant churn. Separately, I found some Redis calls that weren't fully async, so they blocked the event loop.
>
> I rewrote the serializer to write directly into Netty byte buffers with no intermediate Strings, and made every Redis call non-blocking with the async client.
>
> Throughput went up about 25% and GC pauses dropped about 30%. The lesson was: when CPU isn't the bottleneck, look at allocation and blocking, because on an event loop those are what really hurt."

**Follow-ups**
| They ask | You answer |
|---|---|
| "Which GC were you using? Did you tune it?" | **[fill]**. If you didn't tune: "We fixed the allocation rate instead of tuning flags. Less garbage helps any collector." |
| "How did you prove the fix worked?" | "Load test replaying a reconnect burst before and after, then production metrics: GC pause time, throughput, p99." **[fill specifics]** |
| "What's the event-loop rule in Vert.x?" | "Never block an event-loop thread. Blocking work goes to `executeBlocking` or a worker verticle; I/O uses async clients. Vert.x even logs a 'blocked thread' warning past a threshold." |
| "Why did intermediate Strings matter so much?" | "Each one is a short-lived heap object. At high message rates the young generation fills fast, so minor GCs run more often, and each is a stop-the-world pause." |

---

### LP13. Have Backbone; Disagree and Commit

**Questions they ask**
- Tell me about a time you disagreed with your manager or a senior engineer.
- Tell me about a time you pushed back on a decision.
- Tell me about a time you committed to a decision you disagreed with.

**Story:** S2 (pushing back on `REPLICAOF`). **[Adapt: who proposed it, and how you raised it]** For the "commit" half you need a real example where *you* lost the argument. Template below.

**On the diagram:** Redis box: the REPLICAOF / BGSAVE fork would hit the primary that serves E3 and C3.

**STAR (backbone)**
- **S:** The proposed approach was `REPLICAOF` from v3 to v6, then promote. It's the standard, fast way. **[Project; the fact that it was "proposed" is [Adapt]]**
- **T:** I believed it would risk a production outage.
- **A:** Disagreed with data, not opinion:
  - Command incompatibility across major versions.
  - The `BGSAVE` fork: copy-on-write memory spike and latency stall on a 30M-key primary at about 10K TPS.
  
  Proposed the dual-write alternative and acknowledged its cost (more work, longer timeline). **[Project]**
- **R:** The team chose the dual-write plan. **[fill]**

**STAR (disagree and commit). Fill with a real case, for example:**
- I preferred **[option A]**, the team chose **[option B]** for **[reason]**. I said my concern once, clearly, with data. Once decided, I implemented B fully, added a metric to watch my concern, and **[result]**.

**What to say**
> "During our Redis migration planning, the suggested approach was the standard one: make the new Redis 6 cluster a replica of the old v3 primary, let it sync, then promote it. It's fast and well known, and [fill: a senior engineer / my lead] favoured it.
>
> I disagreed, but I wanted to do it with facts, not opinion. Two reasons. Replication across major versions wasn't reliably compatible for us. And more importantly, starting replication makes the primary run a background save, which forks the process. On a primary with around 20 to 30 million keys taking around 10,000 writes a second, copy-on-write can nearly double memory during the fork. That risked an out-of-memory crash of the very instance every device command depended on.
>
> I wrote this up, proposed the dual-write alternative, and was honest that it was more work and would take longer.
>
> [fill: the outcome, e.g. after the discussion we agreed on dual-write.]
>
> I try to disagree early, with data, and then commit fully either way. In another case [fill: brief example where you lost], the team went the other way, and I put my full effort into making their choice work."

**Follow-ups**
| They ask | You answer |
|---|---|
| "What if they had overruled you?" | "I'd have committed and asked for mitigations: run the sync off-peak, verify memory headroom first, and have a tested rollback. Committing doesn't mean staying quiet about the risk; it means helping the decision succeed." |
| "Was there tension? How did you handle it?" | **[Adapt]**. "I kept it about the system, not the person: 'here's the timeline of what happens during the fork'. Asking 'what am I missing?' helped too." |
| "Have you ever been wrong when you pushed back?" | Have a real one ready. It shows self-awareness. **[fill]** |

---

### LP14. Deliver Results

**Questions they ask**
- Tell me about your most significant accomplishment.
- Tell me about a time you delivered under a tight deadline.
- Tell me about a time you overcame significant obstacles to deliver.

**Story:** S1 (the full migration). Use the full version with numbers.

**On the diagram:** Redis box, then walk the phases across the gateway (writes, E3), Kafka (dual-write consumer groups), Router (canary reads, C3).

**What to say**
> "The project I'm proudest of is migrating our IoT gateway's Redis from version 3 to 6 with zero downtime. Redis held the device connection registry, rate limits, idempotency keys and sessions: about 20 million keys at around 15,000 requests per second. If Redis is wrong, commands can't find devices.
>
> [fill: my role — e.g. I designed the migration and drove it end to end with N engineers.]
>
> We hit two obstacles early. The standard replication path would have forked the production primary and risked an out-of-memory crash. And a naive dual-write plan had a race where the backfill could overwrite fresh data. We solved both with a phased design.
>
> Phase 0, we provisioned the Redis 6 cluster, and I verified memory headroom. Phase 1, dual writes through Kafka with two isolated consumer groups, so a failure on the new side could never hurt users. Phase 2, a backfill in batches of about a thousand keys using `SETNX` and timestamp versioning, so it never overwrote newer data. Phase 3, canary reads at 10, 25 and 50 percent with feature flags, with a validation worker and Datadog latency comparison as the gate. Phase 4, cutover, with 48 hours of dual writes kept as a rollback.
>
> Results: zero downtime, [fill: zero data loss / no rollback]. Router lookups dropped from 2 ms to 0.1 ms with client-side caching, and we gained encryption in transit and least-privilege access. [fill: delivered in N weeks / on schedule].
>
> What made it work was making every step reversible, so we could move fast without betting the platform."

**Follow-ups**
| They ask | You answer |
|---|---|
| "What was the hardest part?" | "The correctness of the backfill against live writes, the race condition. Speed was easy; being sure we never wrote stale data was hard." |
| "What would you do differently?" | "Build the validation worker in Phase 0, not later, so we had parity data from day one. And automate the canary gates so a flag advances only if Datadog checks pass." **[Proposal]** |
| "What happens to dual writes if Kafka is down?" | "The primary write to v3 still happens. The v6 consumer group just falls behind and catches up, because Kafka retains the messages. That's the benefit of isolating the groups." |
| "Did anything go wrong?" | **[fill truthfully]**. A small real hiccup handled well is better than "nothing went wrong". |
| "How did you handle TTLs during the backfill?" | "Read the remaining TTL with `PTTL` and set it on write, so expiry stays the same. A missed TTL would mean keys that never expire." Use only if true; otherwise **[Proposal]**. |

---

### LP15. Strive to be Earth's Best Employer

**Questions they ask**
- Tell me about a time you improved your team's working environment.
- Tell me about a time you supported a teammate who was struggling.
- How do you make sure your team is not burning out?

**Story:** S3 reframed around on-call health. **[Adapt]**

**On the diagram:** RUNTIME & OPS -> Datadog box: on-call reads the three golden signals instead of grepping Sumo Logic logs.

**What to say**
> "One thing I cared about was our on-call experience. Before the dashboard, incidents meant someone sitting at 2 a.m. grepping logs and guessing. That's stressful, and it's how people burn out.
>
> When I built the three-signal dashboard and [fill: runbook], the goal was partly faster resolution, which we got, about 35% lower MTTR, but also making on-call less frightening, especially for newer engineers. A newer person could look at three graphs and know where to start.
>
> [fill: any other real example, e.g. reducing noisy alerts, rotating on-call fairly, pairing on first shifts.]"

**Follow-ups:** "How did you know it helped?" -> **[fill: feedback, fewer escalations, fewer pages]**.

---

### LP16. Success and Scale Bring Broad Responsibility

**Questions they ask**
- Tell me about a time you considered the wider impact of your work.
- Tell me about a decision you made for security, privacy or user safety.

**Story:** S9 (ACL + TLS). Backup: S12 (account deletion saga).

**On the diagram:** Redis box (TLS + ACL) and the three stores, Aurora MySQL / Cassandra / DynamoDB, for the deletion saga.

**What to say**
> "SmartThings devices are inside people's homes: locks, cameras, sensors. At our scale, a leak of device identifiers or a compromised service is a real privacy problem.
>
> With Redis 3 we had no encryption in transit and one shared password, so any service could run any command. When we migrated to Redis 6, I made sure we didn't just upgrade but closed that gap. We turned on native TLS, so device UUIDs and session data are encrypted between services. And we created ACL users per service: the gateway can only write rate-limit and registry entries, and the router can only read. If one service is compromised, the blast radius is small.
>
> Another example is account deletion. [fill: your involvement]. A user's data lived in three databases. We delete in the primary database, Debezium change-data-capture publishes a deletion event to Kafka, and consumers delete the data in Cassandra and DynamoDB with retries, so deletion is guaranteed to complete even if one store is temporarily down.
>
> At scale, security and privacy can't be left as an afterthought. They have to be part of the design."

**Follow-ups**
| They ask | You answer |
|---|---|
| "How do you verify deletion completed everywhere?" | "Each consumer emits a completion event; a reconciler alerts if a deletion isn't confirmed within an SLA. Failed events go to a DLQ, not silently dropped." **[Proposal if not built]** |
| "Did TLS cost latency?" | "A little on the handshake, but connections are long-lived and pooled, so the per-command cost is tiny. Client-side caching more than paid it back." |

---
## 5. The same questions at Google, Meta, Microsoft, Apple and Netflix

The questions are mostly the same; each company scores a different trait. Reuse the story from section 4 and change the **emphasis**.

| Company | What they score | How to tilt the same story |
|---|---|---|
| **Google** ("Googleyness and leadership") | Comfort with ambiguity, collaboration, intellectual humility, doing the right thing for the user, leading without a title | S6: "nobody had defined how to measure latency, so I proposed a definition". S2: say "I might have been missing something, so I wrote it up and asked for holes". |
| **Meta** (Move fast, Focus on impact, Be direct, Build awesome things) | Impact in numbers, speed, directness, conflict handled head-on | Lead with the number: "+25% throughput". Say plainly what you said in the disagreement (S2). Explain how you shipped in increments (S1 canary). |
| **Microsoft** (growth mindset, customer obsessed, One Microsoft) | Learning from failure, cross-team work | 5.3 failure story; S11 and S13 cross-team (gateway <-> mobile app <-> firmware). |
| **Apple** | Craft and attention to detail, privacy, ownership of the product end to end | S5 (allocation-level detail), S9/S12 (privacy), S6 ("the spinner in the app"). |
| **Netflix** (freedom and responsibility, context not control) | Judgement, candour, making decisions with context and no approvals | S4 (you acted without waiting), S1 (you designed the guard-rails instead of asking for permission at every step). |

### 5.1 Google-style: "Tell me about a time you faced ambiguity"

**Story:** S6. The ambiguity: what does "latency" even mean when the phone's clock is unreliable?

**What to say**
> "We had a goal: 'make the app feel faster'. That was all. Nobody had defined what 'fast' meant or how to measure it. The first instinct was to use timestamps from the phone, but phone clocks drift, so the numbers were noisy and arguable.
>
> I made the ambiguity smaller by proposing a precise definition we controlled: from the moment the device's packet reaches our gateway to the moment we push it on the user's WebSocket. Both ends are our servers, on synchronised clocks. We carried trace context in the Kafka headers so every hop in between was visible in Datadog.
>
> Once that was agreed, the problem became concrete: p95 was 350 ms, with a target under 150. Each optimisation could be measured against the same number. We got there.
>
> My approach to ambiguity is to turn it into a definition people can agree on, even an imperfect one, and then iterate."

**Follow-ups**
- *"What did you give up with that definition?"* -> "The last mile: the phone's network and render time. We acknowledged that and treated it as a separate signal."
- *"What if stakeholders disagreed with the definition?"* -> "I'd show both numbers side by side for a week, so the choice is visible, and let the owner of the user experience choose."

### 5.2 Meta-style: "Tell me about your most impactful project", or "what would you do with 2x the time?"

Use the LP14 script (S1), with the numbers in the **first sentence**. For "2x the time": automate the canary gates; move the validation worker to Phase 0; run a chaos test killing a gateway pod at peak to prove the reconnect-storm defences. **[Proposal]**

### 5.3 Every company: "Tell me about a failure / mistake"

You need a **real** failure. Your notes don't contain one, so here is the structure and two candidates to check against your memory.

**Structure (STAR + L):**
1. **S/T:** the context, in one line.
2. **A (the mistake):** what *you* did wrong. Own it in one sentence; no blaming.
3. **A (the recovery):** how you found out and what you did right away.
4. **R:** the impact, honestly stated.
5. **L (the most important part):** what you changed *permanently*: a process, a check, a habit. Show the evidence that it stuck.

**Candidate A: the backfill plan.** Use this only if the original naive plan was partly yours. **[Adapt]**
> "In the first version of the Redis migration plan, I [fill: proposed / accepted] a simple 'dual-write plus copy script' approach. I hadn't thought through the race between the copy script and live writes. When I walked through the timeline in detail, I saw that the backfill could overwrite fresher data. It was caught in design, so no customer impact. But it changed how I review migrations: I now write out the interleavings for any 'copy while live' plan, and I added a 'concurrent-write race' line to our design-review checklist [fill if true]."

**Candidate B: a non-async Redis call that blocked the event loop.** Use this only if you wrote or reviewed one. **[Adapt]**
> "I [fill: merged / approved] code that made a Redis call in a way that wasn't fully async on the Vert.x event loop. Under normal load it was invisible. Under a reconnect burst it stalled every socket on that thread. [fill: how it showed up]. I fixed it and was part of the larger refactor (S5). Afterwards I [fill: added Vert.x blocked-thread warnings to alerts / added a review rule]."

**Follow-ups for failure questions**
| They ask | You answer |
|---|---|
| "What would you do differently?" | One concrete thing, said early: "I'd have done the timeline analysis before agreeing to the plan, not after." |
| "How did your manager react?" | **[fill]**. Show that you told them yourself, early. |
| "Has it happened again?" | "No, because [the check]." Or honestly: "A similar thing happened once, and the check caught it in review." |

### 5.4 Every company: "Tell me about a conflict with a colleague"

**Story:** S2 (technical disagreement), or a real people-conflict **[Adapt]**.

**Scoring rubric they use** (hit every point):
1. You understood the other person's *goal*: speed, simplicity, their deadline.
2. You used data, not authority.
3. You talked directly and privately before escalating.
4. A decision was made, and the relationship was fine afterwards.

**What to say** (S2 version)
> "[A senior engineer] wanted to use Redis replication for the migration because it's the fastest and most standard path. Their goal was reasonable: don't over-engineer and don't delay. I thought it risked a fork-induced outage on our production primary.
>
> I didn't argue in the big meeting. I asked to go through it together, and I brought the numbers: tens of millions of keys, around 10K writes a second, and what copy-on-write does to memory during the fork. I also acknowledged their point: my alternative was more work.
>
> We agreed on the dual-write approach, and I made sure their concern about delay was addressed by [fill: making the phases independently shippable]. We still work well together, and they later [fill, if true]."

### 5.5 Every company: "Tell me about a tight deadline" / "you had to cut scope"

**Template** (fill it with real deadline details): **[Adapt]**
- **S:** **[fill: deadline, e.g. a Redis v3 end-of-support date / a security audit requiring TLS]**.
- **A:**
  - Ranked by risk: kept the safety features (dual write, canary gate, rollback flag).
  - Cut or deferred the nice-to-haves **[fill: e.g. automating gates, client-side caching on every consumer]**.
  - Explained the trade-off to the stakeholders in writing.
- **R:** Met **[fill]** with no reduction in safety.

**Key line:** "I never cut what makes it reversible. I cut what makes it convenient."

### 5.6 Every company: "Tell me about a time you influenced without authority"

**Story:** S11 (the mobile app must re-GET after a reconnect), or S13 (firmware batching resource registration). Use whichever really happened. **[Adapt]**

> "The backend alone couldn't guarantee the app never showed stale state, because Redis Pub/Sub is fire-and-forget. If a phone switched from Wi-Fi to 4G, the socket dropped and any event during that gap was lost. The fix needed the mobile team to do a GET of current state every time the WebSocket reconnected.
>
> I didn't own the app. So I [fill: showed them the gap with a trace / reproduced it on a phone / wrote a one-page doc showing the exact sequence], explained it in terms of their users' complaints about stale state, and offered to make the GET endpoint cheap for them. They added it in [fill]."

**Follow-up:** *"What if they had said no?"* -> "I'd look for a fix I could own: for example, a short server-side replay buffer per account, keyed by a sequence number, at the cost of extra Redis memory. And I'd escalate the trade-off, not the person."

### 5.7 Every company: "How do you prioritise?" / "two urgent things at once"

> "I rank by customer impact first, then by reversibility. A live incident beats a feature. Within project work I ask 'what blocks other people?' first. For example, during the migration, a production alert on Redis latency would always come before the backfill tuning, because the backfill could pause safely: it was batched and resumable by design."

---

## 6. Situation-based ("what would you do if...?") questions, built from your architecture

These are **hypothetical**. They test judgement, not memory. Every scenario below comes from a real weak point on `Architecture.excalidraw`, so you can answer with the system's real names.

### 6.0 The answer framework (use it for every situational question)

![Situational answer framework](Behavioral_Leadership_STAR_diagrams/02_situational_framework.png)

**C-C-D-F-P-C**:
1. **Clarify**: "Is it all users or one region? Since when? What changed?"
2. **Contain**: stop the customer pain with a reversible action.
3. **Diagnose**: read the signals.
4. **Fix**: the root cause.
5. **Prevent**: an alert, a test, a design change.
6. **Communicate**: status updates and a postmortem, all the way through.

Say the framework out loud in one line at the start ("First I'd contain it, then diagnose..."), then walk through it.

---

### Q1. "A gateway pod crashes at peak, and 5,000 devices reconnect at once. Walk me through what happens and what you do."

**Where on the diagram:** Cloud Load Balancer (OCF NLB), E2 -> OCF cloud gateway, E3 -> Redis.

| Step | Answer |
|---|---|
| Clarify | "One pod or several? Is the crash ongoing (bad deploy) or one-off?" |
| Contain | The NLB health check removes the dead pod. Devices re-hash to survivors. Defences already in place: sliding-window limiter (4.29), Caffeine L1 blocklist, device backoff with jitter. If the survivors are saturating: let HPA scale out, or **pause the rollout** if a deploy caused it (Spinnaker). |
| Diagnose | Dashboard: TCP connections (spike expected), Redis p99 (is the registry write surge hurting it?), handshake error rate. |
| Fix | The cause of the crash: an OOM? (check allocation, S5). A bad deploy? (roll back). |
| Prevent | Chaos test: kill a pod at peak in staging. Alert on reconnect rate per pod. |
| Communicate | Status page if users see devices offline more than **[fill: SLO]** s. |

**What to say**
> "First, the load balancer's health check drops the dead pod, and its 5,000 devices re-hash onto the survivors. That's exactly the storm we designed for. The sliding-window limiter at the gateway rejects the excess with CoAP 4.29, the local blocklist keeps rejected devices from also hammering Redis, and devices back off with jitter, so reconnects spread over seconds instead of hitting in one millisecond. Re-registration is one batched payload per device, not one per resource.
>
> My job is to watch three things: are surviving pods' connection counts and GC pauses stable, is Redis p99 holding under the registry write burst, and is the handshake error rate dropping. If a deploy caused the crash, I roll it back immediately. Afterwards I'd want a chaos test that kills a pod at peak, so we know the defences work before the next real crash."

**Follow-ups**
- *"What if the survivors also start crashing (a cascading failure)?"* -> "Shed load harder: lower the rate limit via a feature flag, and keep the devices that are already connected healthy rather than accepting new ones. Prioritise sign-ins of already-known devices over new onboarding." **[Proposal]**
- *"Why not just over-provision?"* -> "You can't over-provision for N x 5,000 at once cheaply. Admission control is the scalable answer."

---

### Q2. "Users say the app shows a light as OFF, but it's actually ON."

**Where on the diagram:** E8 -> E10 (Pub/Sub -> WebFlux -> WebSocket), W5.

**What to say**
> "I'd first check whether it's a stale display or wrong stored state. If a GET of the device state returns ON, the stored state is right and the problem is delivery. Redis Pub/Sub is fire-and-forget, so if the phone's WebSocket dropped during a cellular handover, the push was lost. Our design handles that: on reconnect the app does a GET. So I'd check whether the app version these users run actually does the re-GET, and whether the WebFlux pod that owns their shard was healthy.
>
> If the stored state is wrong, I look upstream: did the event reach Kafka (E4)? Was it rejected at schema validation (E6) or sent to the DLQ? Did an out-of-order write happen? Ordering is per device by key, so I'd check for a device publishing on two connections.
>
> To prevent it: a metric for re-GETs after reconnect, and a periodic light reconciliation in the app when it's in the foreground."

**Follow-ups**
- *"Why not use Kafka for the push instead of Pub/Sub?"* -> "Pub/Sub is low-latency and cheap for a UI hint. The database is the source of truth, so a lost push costs a re-GET, not data. Kafka per user connection would be heavy."
- *"How do you find out how often this happens?"* -> "Compare pushed state versions against GET results in the app and log mismatches as a client metric."

---

### Q3. "The Cloud Router sends a command, but the device never receives it."

**Where on the diagram:** C3 (Redis registry) -> C4 (gRPC) -> C5.

**What to say**
> "The Router looks up the pod holding the device in Redis, `HGET conn:{uuid}`, then calls that pod over gRPC. Three things can go wrong.
> 1. The registry is stale: the device moved pods. If the pod is gone we get UNAVAILABLE, and the Router deletes the stale entry and retries with backoff until the device re-registers.
> 2. The pod is alive but the device isn't on it any more. Then the gateway must answer 5.03 (not connected), so the Router treats it the same way.
> 3. With client-side caching, a missed invalidation could keep a stale pod IP in the Router's JVM. On reconnect of the Redis connection, the cache must be flushed.
>
> The app got ACCEPTED immediately (C6). The real confirmation is the state event, so the app's spinner times out if nothing comes back. I'd check the correlation id in the traces to see where the command stopped."

**Follow-ups**
- *"What if the device registers on two pods at once?"* -> "The latest sign-in wins: `connected_at` in the HSET. The old pod's socket is closed when its heartbeat fails. Commands go to the latest entry."
- *"Should the Router retry forever?"* -> "No. Bounded retries within the command's TTL, then report failure with the correlation id. Retrying a 'turn on oven' command late is dangerous. Commands should have an expiry."

---

### Q4. "Kafka consumer lag is climbing fast on `device.telemetry.v1`."

**Where on the diagram:** E6 (Consumer), DLQ, E7 stores.

**What to say**
> "Lag means the consumers can't keep up. I'd check, in order:
> 1. Is it every partition or one? One partition means a hot key or a poison message stuck in retries. Rate limiting before publish should prevent hot keys, so I'd suspect a poison pill. Our taxonomy sends non-retryable errors to the DLQ and moves on, so I'd confirm the consumer isn't treating a permanent error as retryable.
> 2. Every partition: the downstream is slow. Check DynamoDB throttling and Cassandra latency, because micro-batching hides small slowdowns until they add up.
> 3. Did we deploy the consumer recently? Roll back.
>
> The gateway has backpressure, so devices won't OOM it. But the app's state will be delayed, so I'd watch p95 end to end. Scaling consumers only helps up to the partition count."

**Follow-ups**
- *"Can you just add consumers?"* -> "Only up to the partition count. Beyond that you need more partitions, which re-shuffles keys and needs care for ordering."
- *"What is in your DLQ handling runbook?"* -> "Alert on DLQ rate. Inspect payloads (they're stored with failure metadata). Fix the bug, then replay the DLQ in order per device."

---

### Q5. "us-east-1 has an outage. What happens to SmartThings, and what would you do?"

**Where on the diagram:** RUNTIME & OPS -> AWS regions. The diagram notes community reports tying disruptions to us-east-1 (Jun 2023, Oct 2025); it is labelled **Reported**, and there is no official postmortem.

**What to say**
> "From what's public, North American traffic is served from us-east-1 and us-east-2, so a us-east-1 outage is a big failure domain. In the moment, my job is to contain: shift what can be shifted (DNS steering for the API edge, if the other region has capacity), communicate clearly, and protect the recovery. When the region comes back, every device and hub reconnects at once. That's our reconnect storm times millions, so the rate limits and backoff matter even more on the way back up.
>
> Longer term, I'd push for a multi-region design for the device registry and gateway tier, and regular region-evacuation drills. It's a big investment, so I'd frame it with the incident data."

**Follow-ups**
- *"What's hard about active-active for this system?"* -> "Connection ownership: a device is connected to one pod in one region. The registry would need region-aware entries, and commands would have to be routed across regions. Plus state conflicts on DynamoDB global tables (last-writer-wins)."
- *"How would you prioritise when everything comes back?"* -> "Hubs and already-registered devices first: their recovery restores the most users. New onboarding last."

---

### Q6. "A partner's Schema connector (cloud-to-cloud) is timing out, and users of that brand complain."

**Where on the diagram:** Schema gateway, SC4 -> SC5 (direct to the partner, about 5 s to answer, app gives up after 25 s).

**What to say**
> "This is a dependency we don't control. First, contain: our Schema gateway must not let one slow partner tie up threads for every partner. A circuit breaker per partner (resilience4j is in the stack), plus bulkheads per partner, and fail fast so the app shows a clear error instead of a 25-second spinner.
>
> Then communicate with the partner with evidence: latency histograms and correlation ids. Tell affected users it's a partner issue, without blaming publicly.
>
> To prevent it: per-partner SLO dashboards and alerts, and a stated contract, about 5 seconds to answer."

**Follow-up:** *"Your manager wants to disable the partner entirely."* -> "Disabling breaks every user of that brand. I'd propose a degraded mode instead (read cached state, block only commands) and present the trade-off. Disagree, then commit if they still want it off."

---

### Q7. "After a firmware update, many STDK devices are stuck in an onboarding loop."

**Where on the diagram:** Direct-connected devices -> Great Gate LB (MQ1/MQ2) -> Great Gate -> Device Identity (MQ3). The diagram notes: if there is no `deviceId <-> locationId` mapping on reconnect, the device wipes its provisioning data and onboards again. **(Your team's area.)**

**What to say**
> "For onboarding this is high severity: users see 'device not set up' and have to redo onboarding by hand. First, clarify the scope: which firmware version, which models, since when. Contain: halt the firmware rollout. Since the loop starts on reconnect, I'd check the identity path: is Device Identity rejecting the new firmware's JWT (clock, key, audience `mqtts://greatgate.smartthings.com`)? Or is the location mapping lookup failing, which makes the device wipe and re-onboard?
>
> Dashboards I'd want: MQTT CONNECT failures by reason code, `/v2/identity/permission` error rate by firmware version, and re-onboarding count by model. Fix: depends on the cause; if it's the cloud side, fix and redeploy; if it's the firmware, roll back with the firmware team.
>
> Prevent: staged firmware rollouts gated on the onboarding success rate, a canary cohort, and a test that a device reconnecting after an update keeps its mapping."

**Follow-up:** *"How would you know before users tell you?"* -> "An alert on onboarding success rate by firmware version; this is the onboarding funnel from the Datadog document, section 6."

---

### Q8. "Product wants a feature live in two weeks, but you think the design is unsafe."

**What to say**
> "I'd start by understanding the deadline. Is it a launch event or an internal target? Then I'd split the feature into what's safe to ship now and what's risky, and propose shipping the safe part behind a LaunchDarkly flag on the date, with the risky part following after a canary. I'd write down the specific risk in customer terms, for example 'a bug here takes down command routing for all users', not 'it's not clean'. If they still want the full scope, I'd escalate the trade-off to whoever owns the risk and, once it's decided, commit and add extra monitoring."

**Follow-up:** *"Give me an example."* -> S1: the phased migration meant something shipped every phase without risking the registry.

---

### Q9. "You join a new team and the on-call is painful: lots of noisy alerts."

**What to say**
> "Week one, measure: which alerts fire, how often, and whether anyone acts on them. I'd delete or downgrade alerts nobody acts on, and move to symptom-based alerts on golden signals, like I did with Kafka lag, Redis p99 and gateway connections. Every alert gets a runbook link. Then I'd track pages per week as a team metric. In my last team, the three-signal dashboard cut MTTR about 35%."

---

### Q10. "Security finds that every service shares one Redis password."

**Where on the diagram:** Redis box; this is exactly the v3 state before your migration.

**What to say**
> "That was literally our situation on Redis 3. Any service could run `FLUSHALL`. On Redis 6 we gave each service an ACL user with only the commands and key patterns it needs: the gateway writes the registry and rate-limit keys, the Router can only read. We turned on TLS so device identifiers are encrypted in transit. We rolled it out with the client changes behind flags, so we could revert a service whose permissions were too tight. I'd do the same again, plus credential rotation through a secrets manager."

---

### Q11. "A teammate keeps merging code that blocks the event loop."

**What to say**
> "I'd talk to them privately first, assuming they don't know why it matters. On Vert.x, one blocking call doesn't slow one request: it stalls every socket on that thread, tens of thousands of devices. I'd pair with them on fixing one example with the async client. Then I'd make it systemic, so it's not about one person: a review checklist item, the Vert.x blocked-thread warning wired to an alert, and a load test in CI that would expose it."

---

### Q12. "Your manager asks you to cut corners on the migration to finish this quarter."

**What to say**
> "I'd ask what's driving the quarter end. Then I'd show which steps are safety (dual-write isolation, the parity gate, the rollback flag) and which are convenience (automation, extra dashboards). I'd offer to cut convenience and keep safety, and quantify the risk of cutting safety: 'if the backfill overwrites live data, commands can't find devices'. If the decision is still to cut, I'd record the risk and commit, with extra monitoring during cutover."

---

## 7. Hard follow-ups and curveballs (they apply to any story)

| They ask | How to answer |
|---|---|
| "What exactly was **your** role vs the team's?" | Have a one-line split ready for every story: "I designed X and built Y; [N] teammates built Z." The section 0.3 table forces you to prepare this. |
| "How did you measure that?" | Name the tool (Datadog, Zipkin), the metric (p95 / MTTR / GC pause time), the baseline, and the time window. |
| "What would you do differently?" | One concrete improvement, not "nothing". Good ones are in each LP's follow-ups. |
| "What was the hardest part?" | A technical *and* a human answer: "Technically, the race. Organisationally, convincing people the slower plan was faster overall." |
| "Who disagreed with you?" | Only real people and positions. If nobody did, say so and pick another story. |
| "What if it had failed?" | Describe the rollback that existed: flags, the 48 h dual write, the DLQ replay. |
| "Why didn't you just use [managed service X]?" | Trade-offs: cost at 250M req/hour, latency, control, the team's existing skills. Don't trash the alternative. |
| "Tell me something that went wrong in that project." | Have one real small hiccup per story **[fill]**. "Nothing went wrong" sounds like a script. |
| "You keep saying 'we'..." | Switch to "I" for your actions. Practise saying "I" in front of a mirror; it feels odd but scores well. |
| "That number is impressive. How sure are you?" | "It's what our dashboards showed over [window]. Other changes landed in the same period, so I'd attribute most of it, not all, to this change." This honesty earns trust. |
| "What did you learn about yourself?" | A real trait: "I tend to over-design; the phased plan taught me to ship the first phase in a week." **[fill]** |

---

## 8. Questions to ask them at the end (pick two)

1. "What does a great first six months look like for this role?"
2. "What's the hardest scaling or reliability problem the team is facing right now?"
3. "How does the team decide between building something and buying it? Is there a recent example?"
4. "How is on-call structured, and how do you keep it healthy?"
5. "What's something the team changed after a recent incident?"

---

## 9. Night-before cheat sheet

**Numbers**: 20M (or 30M) keys · 15K RPS · 100K+ sockets per pod · 5,000 reconnects per pod crash · 250M events/hour · p95 350 -> <150 ms · MTTR -35% · +25% throughput · -30% GC pauses · 2 ms -> 0.1 ms · 800-1000 keys per batch · 10/25/50% canary · 48 h rollback · `max.poll.records=500` · idempotency TTL 250 s

**One line per story**
| # | Say this |
|---|---|
| S1 | "Zero-downtime Redis v3 -> v6, 20M keys at 15K RPS, four reversible phases." |
| S2 | "I caught a fork risk and a backfill race before production." |
| S3 | "Three golden signals cut MTTR 35%." |
| S4 | "Kafka lag zero plus Redis p99 at 2 s means connection-pool exhaustion." |
| S5 | "Zero-copy serialization plus async Redis: +25% throughput, -30% GC." |
| S6 | "Measured gateway -> WebSocket, then cut p95 from 350 to under 150 ms." |
| S7 | "Sliding window, not token bucket, because the storm *is* the burst." |
| S8 | "Retryable or not: retry with backoff, or DLQ and move on." |
| S9 | "ACL least privilege plus TLS: the gateway can't `FLUSHALL`." |
| S10 | "`socket.pause()`: TCP flow control as backpressure." |
| S11 | "UNAVAILABLE -> delete the stale entry and retry; reconnect -> re-GET." |
| S12 | "Delete in Aurora -> Debezium -> tombstone Cassandra and DynamoDB." |
| S13 | "One batched registration per device, so a storm isn't multiplied by resources." |

**Delivery rules**: headline first · "I" for your actions · about 2 minutes · numbers · end with what you learned · stop and let them ask.

**Before the interview, check:**
- [ ] Filled every **[fill]** in sections 0.3 and 2.
- [ ] Resolved the 5 mismatches in section 1.
- [ ] Prepared one real failure story (5.3).
- [ ] Prepared one real "disagree and commit" where you lost (LP13).
- [ ] Prepared one real mentoring story (LP6).
- [ ] Said each S1-S13 headline out loud, under 2 minutes each.
- [ ] Can point at each story on `Architecture.excalidraw` (section 2.0).
