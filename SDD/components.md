# Amazon Dynamo: Implementation Design (Step 1)

Based on DeCandia et al., *Dynamo: Amazon's Highly Available Key-value Store* (SOSP 2007).

| Step 1 item | Section |
|---|---|
| 1. Read the paper | [1. Design basis](#1-design-basis) |
| 2. Components, issues (2.a), SLIs/SLOs (2.b), diagram (2.c) | [2. Components](#2-components) |
| 3. Observability layer | [3. Observability](#3-observability) |
| 4. Devil's advocate review | [4. Design review](#4-design-review) |
| 5. Design in markdown, diagram as JPG and XML | This file, [`dynamo-architecture.jpg`](dynamo-architecture.jpg), [`dynamo-architecture.xml`](dynamo-architecture.xml) (editable source: [`dynamo-architecture.drawio`](dynamo-architecture.drawio)) |

![Dynamo architecture](dynamo-architecture.jpg)

---

## 1. Design basis

Dynamo is a decentralized key-value store that stays writable during failures. It chooses availability over consistency.

| Goal | Mechanism |
|---|---|
| Always writable | Sloppy quorum and hinted handoff |
| Incremental scaling | Consistent hashing with virtual nodes |
| No master | Symmetric peers, gossip membership |
| Tunable trade-offs | Per-instance N, R, W (typically 3, 2, 2) |
| No lost updates | Vector clocks; conflicts returned to the client |
| Replica convergence | Read repair and Merkle-tree anti-entropy |
| Predictable latency | SLA at p99.9, not the mean |

**API:** `get(key) -> (versions, context)` and `put(key, context, value)`.

**Notation:** N = replicas per key, R / W = read / write quorum, Q = fixed ring partitions, T = partitions per node. SLOs are over a rolling 30 days.

---

## 2. Components

Every storage node runs C2–C14 identically. C15 and C16 run in a separate admin service.

| # | Component | Purpose |
|---|---|---|
| C1 | Client library / router | `get`/`put` API; routes to a coordinator |
| C2 | Request coordinator | Runs each request against the replicas |
| C3 | Partitioning (ring) | Consistent hashing; preference lists |
| C4 | Replication and quorum | Sends to N replicas, counts R/W, sloppy quorum |
| C5 | Versioning | Vector clocks and conflict reconciliation |
| C6 | Hinted handoff | Returns writes to a node that was briefly down |
| C7 | Read repair | Fixes stale replicas found during reads |
| C8 | Anti-entropy | Merkle-tree sync of replicas in the background |
| C9 | Membership and gossip | Spreads membership and ring state |
| C10 | Failure detection | Local view of which peers are reachable |
| C11 | Bootstrap and rebalance | Moves partitions on join and leave |
| C12 | Persistence engine | Durable local storage |
| C13 | Admission control | Protects foreground latency from background work |
| C14 | Transport | Async messaging between nodes and clients |
| C15 | Admin control plane | Configuration and membership operations |
| C16 | Monitoring and control UI | Operator console |

### C1. Client library / router
Exposes `get`, `put` and `delete` (a tombstone put). Routes directly to the key's preference list using a cached ring, or through a load balancer.
- **Replication & consistency:** Returns all concurrent versions to the application, which merges them. Passes the context back unchanged on `put`. Read-your-writes is not guaranteed.
- **Fault tolerance:** Timeouts and retries with backoff. Retries are safe because writes are versioned. A stale ring only causes a forward, after which the ring is refreshed.
- **Other:** Connection pooling. Authentication with mTLS.

| SLI | SLO |
|---|---|
| Client `get`/`put` latency, p99.9 | < 300 ms |
| Client success rate | ≥ 99.995 % |
| Ring-cache age, p99 | < 15 s |

### C2. Request coordinator
Per request: look up the preference list, send to N healthy replicas, wait for R or W replies, reconcile, reply, then trigger read repair. On `put`, it increments its own vector-clock entry.
- **Replication & consistency:** Enforces R and W. Never drops a concurrent version.
- **Fault tolerance:** If the coordinator dies, the client retries elsewhere. A slow replica is replaced by the next healthy node.
- **Other:** Event-driven and non-blocking, with bounded pools.

| SLI | SLO |
|---|---|
| Latency, p99.9 / p50 | < 300 ms / < 15 ms |
| Requests that miss R/W in time | < 0.01 % |

### C3. Partitioning (ring)
MD5 places keys on a ring with Q equal partitions. Each node owns T partitions in proportion to its capacity. A key's preference list is the next N distinct physical nodes, spread across racks and data centers.
- **Replication & consistency:** Defines which N nodes hold a key. Nodes may briefly disagree on the ring; this causes forwards or sloppy quorums, not data loss.
- **Fault tolerance:** Virtual nodes spread a failed node's load. Replicas span data centers.
- **Other:** Supports heterogeneous nodes and incremental scaling.

| SLI | SLO |
|---|---|
| Request imbalance (max / mean per node) | < 1.15 |
| Storage imbalance (max / mean per node) | < 1.2 |

### C4. Replication and quorum
Sends each request to the first N healthy nodes of an extended preference list. A healthy fallback node stands in for a down one (sloppy quorum).
- **Replication & consistency:** `R + W > N` gives overlapping quorums only when nothing fails. Under failure the result is eventual consistency.
- **Fault tolerance:** Writes survive N − W replica failures and reads survive N − R.
- **Other:** Latency is the W-th fastest reply, which hides one slow replica.

| SLI | SLO |
|---|---|
| Writes acknowledged by W home replicas | ≥ 99.9 % |
| Writes that used a fallback node | < 0.5 % |

### C5. Versioning (vector clocks)
Each version carries a vector clock. Versions that another version descends from are dropped; concurrent siblings are kept. Clocks are truncated past 10 entries.
- **Replication & consistency:** Tracks causality so no update is lost. Deletes are tombstones kept until every replica has them.
- **Fault tolerance:** Divergence caused by failures is detected and returned, not hidden.
- **Other:** Truncation bounds metadata but can create false conflicts.

| SLI | SLO |
|---|---|
| Reads that return a single version | ≥ 99.9 % |
| Mean vector clock length | < 5 entries |

### C6. Hinted handoff
A fallback node stores a write for a down node in a hint store and delivers it once the node recovers.
- **Replication & consistency:** Restores N replicas on the correct nodes.
- **Fault tolerance:** Hints are on disk. If the hint holder dies, anti-entropy (C8) recovers the data.
- **Other:** A TTL and size limit bound the hint store. Delivery is throttled by C13.

| SLI | SLO |
|---|---|
| Hint backlog drained after recovery | < 10 min |
| Hints expired undelivered | < 0.01 % |

### C7. Read repair
After a read, the coordinator writes the reconciled version back to replicas that returned stale data.
- **Replication & consistency:** Frequently read keys converge quickly.
- **Fault tolerance:** Fixes writes that short outages caused replicas to miss.
- **Other:** Asynchronous, so it adds no client latency. Rate-limited.

| SLI | SLO |
|---|---|
| Reads that trigger a repair | < 1 % |

### C8. Anti-entropy (Merkle trees)
Each replica keeps one Merkle tree per partition. Replicas compare trees and transfer only the keys that differ.
- **Replication & consistency:** Repairs permanent divergence: lost hints, long outages, rarely read keys.
- **Fault tolerance:** The final backstop for all other repair paths. Resumes per partition. Checksums catch disk corruption.
- **Other:** Expensive, so it runs as a throttled background task.

| SLI | SLO |
|---|---|
| Time since a partition's last full sync, p99 | < 24 h |
| Partitions out of sync at check time | < 0.1 % |

### C9. Membership and gossip
Admins add and remove nodes explicitly. Each node gossips with a random peer every second. Seed nodes prevent split rings.
- **Replication & consistency:** Membership is itself eventually consistent. A down node stays in the ring until an admin removes it.
- **Fault tolerance:** No central server. Gossip converges in O(log n) rounds.
- **Other:** Gossip messages are authenticated. Payloads are deltas.

| SLI | SLO |
|---|---|
| All nodes agree after a join/leave, p99 | < 30 s |

### C10. Failure detection
Each node decides locally, from timeouts on real traffic, whether a peer is up, and probes down peers until they recover.
- **Replication & consistency:** Decides when the sloppy quorum is used.
- **Fault tolerance:** Adaptive (φ-accrual) timeouts tell slow nodes from dead ones. No global agreement is needed.
- **Other:** The timeout trades latency against false positives.

| SLI | SLO |
|---|---|
| Time to detect a crashed peer, p99 | < 5 s |
| False "down" marks | < 1 per node per day |

### C11. Bootstrap and rebalance
On a join, existing owners stream partitions to the new node. A leave reverses this. The source keeps its copy until the destination confirms.
- **Replication & consistency:** Both owners accept writes during a transfer; vector clocks reconcile them. Never fewer than N copies.
- **Fault tolerance:** Interrupted transfers resume per partition. After a permanent failure, an admin removes the node and its partitions are rebuilt.
- **Other:** Bandwidth is throttled by C13.

| SLI | SLO |
|---|---|
| Bootstrap time | < 1 h per 100 GB |
| Keys lost during a transfer | 0 |

### C12. Persistence engine
A pluggable local store (get, put, delete, scan by partition) with separate stores for data, hints and Merkle trees.
- **Replication & consistency:** Each value and its vector clock are written atomically.
- **Fault tolerance:** A write-ahead log handles crash recovery. Checksums detect corruption, which C8 repairs.
- **Other:** Disk I/O drives tail latency. Compaction removes old tombstones.

| SLI | SLO |
|---|---|
| Local read / write latency, p99.9 | < 50 ms / < 100 ms |
| Acknowledged writes lost | 0 |

### C13. Admission control
Gives background tasks (C6, C7, C8, C11) time slices only while foreground latency is healthy, and sheds load when the node is overloaded.
- **Replication & consistency:** Background repair keeps a guaranteed minimum share so divergence cannot grow without bound.
- **Fault tolerance:** Prevents cascading overload, such as a recovering node flooded by hints.
- **Other:** A feedback controller driven by measured latency.

| SLI | SLO |
|---|---|
| Foreground p99.9 while background work runs | < 300 ms |
| Requests shed | < 0.1 % |

### C14. Transport
Asynchronous, non-blocking messaging with framing, timeouts and correlation IDs.
- **Replication & consistency:** Carries vector clocks intact. Assumes no ordering or exactly-once delivery.
- **Fault tolerance:** Reports broken connections to C10.
- **Other:** mTLS everywhere, with backpressure.

| SLI | SLO |
|---|---|
| Intra-data-center RTT, p99 | < 5 ms |

### C15. Admin control plane
Holds the configuration (N, R, W, Q, T, timeouts, TTLs, throttles) and runs join, leave and decommission. Validates changes, for example warning when R + W ≤ N.
- **Replication & consistency:** Configuration is versioned and gossiped to every node.
- **Fault tolerance:** Off the data path: if it is down, reads and writes continue.
- **Other:** Role-based access, an audit log, and dry runs.

| SLI | SLO |
|---|---|
| Admin API availability | ≥ 99.9 % |
| Config change reaches all nodes, p99 | < 60 s |

### C16. Monitoring and control UI
The operator console. Its data comes from the observability stack in section 3.
- **Views:**
  - Ring and node status as each peer sees it
  - Latency and SLO burn
  - Consistency: sloppy quorum use, hints, repairs, siblings, sync lag
  - Capacity
- **Control actions** (through C15, audited): add or remove a node, change T, tune N/R/W, throttle background work, trigger anti-entropy, drain a node.
- **Replication & consistency:** Shows where nodes' views disagree instead of assuming one truth.
- **Fault tolerance:** Reads from the separate monitoring stack, so it keeps working while the cluster is degraded. Its loss never affects the data plane.
- **Other:** Read-only and admin roles. Destructive actions require confirmation.

| SLI | SLO |
|---|---|
| Console availability | ≥ 99.9 % |
| Metric freshness, p99 | < 30 s |
| SLO breach to alert | < 2 min |

---

## 3. Observability

### Roles
- **OpenTelemetry (OTel)** instruments the code. It produces metrics, traces and logs in one format (OTLP) with shared context, such as trace IDs.
- **Prometheus** stores the metrics as time series, evaluates SLO rules, and sends alerts to Alertmanager.
- **Grafana** shows dashboards over Prometheus (metrics), Tempo (traces) and Loki (logs).

### Pipeline
```
Each node (OTel SDK) --OTLP--> OTel Collector --> Prometheus --> Alertmanager --> on-call / C16
                                             \--> Tempo (traces), Loki (logs)
Prometheus + Tempo + Loki --> Grafana --> embedded in C16
```
- Each node and client runs the OTel SDK and sends to a Collector agent on its host. The agent batches, adds labels (node, rack, data center, instance) and forwards to a gateway Collector.
- Prometheus runs as an HA pair, with long-term storage in Thanos or Mimir.
- The monitoring stack runs on separate machines from the cluster, so a cluster outage does not take out its own monitoring.

### What is instrumented
| Signal | Content |
|---|---|
| Metrics | Request rate, errors and latency histograms per operation (`dynamo_request_duration_seconds{op}`). One metric per component SLI: fallback writes, hint backlog, read repairs, versions per read, Merkle sync lag, gossip convergence, peer up/down as seen by each node, disk and imbalance. |
| Traces | One trace per `get`/`put`: client → coordinator → each replica → storage. Shows which replica caused tail latency. Sample all errors and slow requests, plus 1 % of the rest. |
| Logs | Structured JSON carrying the trace ID, so a slow trace links to its logs. Membership changes and admin actions are logged as events. |

No per-key labels are used: they would explode metric cardinality.

### SLOs and alerts
- Prometheus recording rules compute each SLI from section 2.
- Alerts use multi-window burn rates. A fast burn (1 h) pages; a slow burn (6 h) opens a ticket.
- Consistency alerts include a hint backlog that is not draining, a partition below N replicas, and nodes disagreeing on membership.

### Integration with the control console (C16)
- C16 embeds Grafana panels for its latency, consistency and capacity views, and queries Prometheus directly for its own tables, such as node status.
- Alertmanager sends alerts to C16, so the console shows the alert beside the control action that fixes it.
- From a slow request in C16, an operator can open its trace in Tempo and the matching logs in Loki.
- Each C16 control action is written to the audit log and to Grafana as an annotation, so its effect can be seen on the graphs.
- Data flow is one-way: monitoring only reads from the cluster. Every change goes through C15.

---

## 4. Design review

### What could break
| Risk | Why it breaks | Mitigation |
|---|---|---|
| Stale reads | A sloppy quorum may not overlap the previous write, so a client may miss its own write. | Document that reads are eventually consistent. Send the write to the node that served the read. |
| Lost updates under last-writer-wins | Last-writer-wins depends on clocks; skew silently drops writes. | Default to vector clocks with application merge. Monitor clock skew. |
| Deleted data returns | A node that was down past the tombstone grace period brings old values back. | Do not let a node rejoin after the grace period without a full anti-entropy sync. |
| Correlated failures | N copies in the same rack or zone fail together, and a hint holder can fail before delivery. | Spread replicas across racks and zones (C3). Alert when a partition has fewer than N copies. |
| Retry storms | A GC pause causes false "down" marks, which bring a burst of hints, overload and more false marks. | Adaptive timeouts. C13 throttling. Retry budgets in C1. |
| Hot key | One very popular key overloads its N nodes; hashing does not spread it. | Detect hot keys. Cache them in the client. Shed load on overloaded nodes. |
| Too many siblings | Many concurrent writers on one key, such as a shared cart, produce many versions. | Cap siblings and alert. Use merge-friendly data types (CRDTs). |
| Split ring | Misconfigured seed nodes lead to two rings that never meet. | At least two seeds per data center. Alert when nodes disagree on membership. |
| Rebalance hurts latency | Large partition transfers and Merkle rebuilds compete with client requests. | Fixed partitions. Throttling. Run during low traffic. |
| Cross-data-center latency | When a preference list spans data centers, W = 2 waits on the WAN. | Choose local replicas first for the quorum; replicate to the remote data center asynchronously. |
| Config mistakes | Lowering W, or a bad N change, reduces durability. | Validation, dry runs and audit (C15). |
| Monitoring overload | High-cardinality labels or a full trace pipeline slow the nodes. | No per-key labels. Sampling. A bounded Collector queue that drops data rather than block. |
| Bad or malicious node | The paper assumes a trusted environment, so a compromised node can corrupt the ring or data. | mTLS, authenticated gossip and checksums. Byzantine faults remain out of scope. |

### What we did not consider
- **Features Dynamo lacks:** transactions, range queries and secondary indexes. Applications must build these themselves.
- **Point-in-time backup and restore,** for example after an application bug writes bad data to every replica.
- **Compliance:** guaranteed deletion (GDPR), data residency and encryption at rest.
- **Multi-tenancy:** isolating noisy instances and allocating cost.
- **Upgrades:** rolling upgrades with changes to the wire format or vector-clock format.
- **Testing:** verifying correctness needs Jepsen-style fault injection (partitions, clock skew, disk faults), not just unit tests.
