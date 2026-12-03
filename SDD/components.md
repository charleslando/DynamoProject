# Dynamo Implementation: Components, Issues, SLIs and SLOs

This document answers **Step 1, item 2** of the project. It is based on DeCandia et al., *Dynamo: Amazon's Highly Available Key-value Store* (SOSP 2007).

| Item | What it asks | Where it is answered |
|---|---|---|
| 2 | The components of a complete, working implementation | [Component list](#component-list) |
| 2.a | What each component must address, especially replication & consistency and fault tolerance, plus a monitoring and control UI | The **Replication & consistency**, **Fault tolerance** and **Other issues** headings in each component. The UI is [C16](#c16-monitoring-and-control-ui-operator-console). |
| 2.b | The SLIs and SLOs of each component | The **SLIs / SLOs** table in each component |
| 2.c | System diagram (optional) | [`dynamo-architecture.drawio`](dynamo-architecture.drawio). Open it at https://app.diagrams.net/. |

**Notation.** `N` is the replication factor, `R` and `W` are the read and write quorum sizes (default 3, 2, 2), `Q` is the fixed number of ring partitions, and `T` is the number of partitions each node owns. SLOs are measured over a rolling 30-day window unless stated. Where the paper gives a number, such as the 300 ms p99.9 SLA, the SLO uses it.

---

## Component list

Every storage node runs C2 through C14. No node is special.

| # | Component | Purpose | Where it runs |
|---|---|---|---|
| C1 | Client library / request router | `get`/`put` API and routing to a coordinator | Client process or load balancer |
| C2 | Request coordinator | Runs each read/write against the replicas | Every storage node |
| C3 | Partitioning and placement (ring) | Consistent hashing with virtual nodes; preference lists | Every storage node |
| C4 | Replication and quorum manager | Sends to N replicas and counts R/W (sloppy quorum) | Every storage node |
| C5 | Versioning and conflict reconciliation | Vector clocks and sibling versions | Every node and the client library |
| C6 | Hinted handoff | Returns writes to a node that was briefly down | Every storage node |
| C7 | Read repair | Fixes stale replicas found during reads | Every storage node |
| C8 | Anti-entropy (Merkle trees) | Background repair of permanent divergence | Every storage node |
| C9 | Membership and gossip | Spreads membership and ring state | Every storage node and seed nodes |
| C10 | Failure detection | Local decision on whether a peer is reachable | Every storage node |
| C11 | Bootstrapping and rebalancing | Moves partitions when nodes join or leave | Every storage node |
| C12 | Local persistence engine | Durable storage of values and vector clocks | Every storage node |
| C13 | Admission control and throttling | Protects foreground latency from background work | Every storage node |
| C14 | Messaging / transport layer | Asynchronous messaging between clients and nodes | Every node and client |
| C15 | Configuration and admin control plane | N/R/W, membership operations, admin API | Admin service |
| C16 | Monitoring and control UI | Operator console for health, consistency and control | Admin service |

---

### C1. Client library / request router

**Responsibilities**
- Expose `get(key) -> (versions, context)`, `put(key, context, value)` and `delete` (a put of a tombstone).
- Route each request either straight to a node in the key's preference list (partition-aware, using a ring cached for ~10 s) or through a load balancer to any node.
- Pass the `context` from a `get` back unchanged in the following `put`, and let the application merge conflicting versions.

**Replication & consistency**
- The client sees a list of concurrent versions, never individual replicas.
- Returning the context unchanged lets the coordinator know which versions a write supersedes.
- Read-your-writes is not guaranteed. Sending the write to the node that served the last read approximates it.

**Fault tolerance**
- Timeouts and retries with exponential backoff and jitter.
- A retried `put` is safe: a duplicate creates at most one extra sibling, which reconciliation removes.
- A stale cached ring only causes a forward. The client refreshes the ring on a "not owner" reply or a failure.
- No single load balancer is a single point of failure.

**Other issues**
- Scalability: spreads load so no coordinator is hot.
- Performance: connection pooling.
- Security: authenticates with mTLS or a token.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Client-observed `get`/`put` latency, p99.9 | < 300 ms |
| Client-observed success rate (non-error, non-timeout) | ≥ 99.995 % |
| Ring-cache age | p99 < 15 s |
| Requests needing a forward hop (partition-aware mode) | < 1 % |

---

### C2. Request coordinator

**Responsibilities**
- Run a per-request state machine: find the preference list (C3), send to the top N healthy nodes (C4, C10), wait for R or W replies, reconcile versions (C5), reply, then start read repair (C7).
- On `put`, increment its own entry in the vector clock and write locally and to the replicas.
- Any of the top N nodes may coordinate a write, preferably the one that answered the preceding read fastest.

**Replication & consistency**
- Enforces R and W.
- Returns every causally unrelated version, so no update is lost.

**Fault tolerance**
- If the coordinator fails mid-request, the client times out and retries elsewhere. Replicas that already applied the write keep it, and repair completes it.
- Per-replica timeouts; a slow replica is replaced by the next node in the extended preference list (C4).
- Versioned writes make retries safe.

**Other issues**
- Concurrency: an event-driven, non-blocking state machine instead of one thread per request.
- Performance: bounded thread and connection pools (C13).

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Coordinator latency for `get`/`put`, p99.9 | < 300 ms |
| Coordinator latency, p50 | < 15 ms |
| Successful responses / total | ≥ 99.995 % |
| Requests that fail to reach R/W in time | < 0.01 % |
| Requests forwarded because the node is not in the preference list | < 5 % |

---

### C3. Partitioning and placement (ring)

**Responsibilities**
- Hash each key with MD5 onto a 128-bit ring.
- Split the ring into `Q` equal partitions; each node owns `T` of them in proportion to its capacity (the paper's strategy 3).
- Build a key's preference list: walk clockwise and take the first N distinct physical nodes, spread across racks and data centers.

**Replication & consistency**
- Defines which N nodes hold a key, and so what a quorum is.
- Nodes must eventually agree on the mapping. Temporary disagreement causes extra forwarding or a sloppy quorum, never data loss.

**Fault tolerance**
- Virtual nodes spread a failed node's load across many survivors.
- Replicas span data centers, so losing one data center leaves copies elsewhere.

**Other issues**
- Scalability: nodes can be added one at a time; larger nodes take more partitions.
- Fixed partitions keep Merkle trees and partition transfers simple.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Load imbalance: max node request rate / mean | < 1.15 |
| Storage imbalance: max node bytes / mean | < 1.2 |
| Preference lists spanning ≥ 2 data centers (multi-DC deployments) | 100 % |
| Time for a new ring version to reach all nodes | p99 < 30 s |

---

### C4. Replication and quorum manager (sloppy quorum)

**Responsibilities**
- Send each read and write to the first N healthy nodes of the key's extended preference list. If a home node is down, use the next healthy node.
- Count acknowledgments against R and W.
- Durable-writer option: one of the N writes goes straight to disk; the others may be buffered (C12).

**Replication & consistency**
- `R + W > N` gives overlapping quorums when there are no failures. Sloppy quorum gives that up during failures to stay available, so the result is eventual consistency.
- Tunable per instance: (3, 2, 2) is typical; (3, 1, 3) favors reads; (3, 3, 1) favors writes.
- Writes go to all N targets; the reply waits only for W.

**Fault tolerance**
- Survives N − W replica failures for writes and N − R for reads.
- Writes still succeed if all N home replicas are unreachable, as long as enough fallback nodes are healthy.

**Other issues**
- Performance: latency is set by the R-th or W-th fastest reply, hiding one slow replica. Requests to replicas go out in parallel.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Writes acknowledged by ≥ W home (non-fallback) replicas | ≥ 99.9 % |
| Writes that used a fallback node | < 0.5 % in steady state |
| Reads served by a strict quorum of home replicas | ≥ 99.9 % |
| Latency of the W-th fastest replica, p99.9 | < 200 ms |

---

### C5. Versioning and conflict reconciliation (vector clocks)

**Responsibilities**
- Attach a vector clock, a list of `(nodeId, counter)` entries, to every version.
- Drop any version that another version descends from; keep and return all concurrent siblings.
- Let the application (through C1) merge siblings, or apply a configured policy such as last-writer-wins.
- Truncate the clock by dropping its oldest entry once it exceeds 10 entries.

**Replication & consistency**
- The core consistency mechanism: eventual consistency with causality tracking and no lost updates.
- Deletes are tombstones kept until anti-entropy confirms every replica has them, so a stale replica cannot bring the value back.
- Truncation can create false conflicts (extra siblings) but never loses data.

**Fault tolerance**
- Divergence after a failure or partition is detected and returned, not hidden.

**Other issues**
- Scalability: truncation bounds version metadata.
- Concurrency: heavy concurrent writes to one key can multiply siblings; this is capped and alerted on.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Reads returning exactly one version | ≥ 99.9 % |
| Reads returning ≥ 3 versions | < 0.01 % |
| Mean vector clock length | < 5 entries |
| Vector clock truncations | < 0.001 % of writes |
| Tombstones older than the GC grace period | 0 |

---

### C6. Hinted handoff

**Responsibilities**
- A fallback node that accepts a write for an unreachable node stores it in a separate "hinted" store, tagged with the intended owner.
- When C10 reports the owner is back, it delivers the hints and deletes them once the owner acknowledges.

**Replication & consistency**
- Restores N replicas on the correct nodes after a transient failure.
- Until delivery, a strict quorum of home nodes may miss the write; read repair and anti-entropy cover the gap.

**Fault tolerance**
- Handles transient failures and partitions.
- Hints are stored on disk and survive a restart. If the hint holder fails permanently, anti-entropy (C8) recovers the data.

**Other issues**
- Scalability: the hint store has a size limit and a TTL. A node down past the TTL is treated as permanently failed and rebuilt by C11 and C8.
- Performance: delivery is throttled (C13) so a recovering node is not swamped.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Hints held cluster-wide | 0 in steady state; drained within 10 min of a node returning |
| Hint delivery after the owner recovers, p99 | < 5 min |
| Hints expired without delivery | < 0.01 % |
| Hint store disk usage per node | < 10 % of disk |

---

### C7. Read repair

**Responsibilities**
- After a read, write the reconciled version (or merged sibling set) back to any replica that returned a stale version or nothing.
- Run asynchronously after replying to the client, including on replies that arrive after R.

**Replication & consistency**
- Cheap convergence for keys that are read; hot keys converge quickly.

**Fault tolerance**
- Repairs replicas that missed writes during a short outage that hinted handoff did not cover.

**Other issues**
- Performance: off the client's critical path and rate-limited (C13).

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Reads that trigger a repair | < 1 % in steady state |
| Read repair writes that succeed | ≥ 99.9 % |
| Client latency added by read repair | 0 ms |

---

### C8. Anti-entropy replica synchronization (Merkle trees)

**Responsibilities**
- Keep one Merkle tree per partition on each replica.
- Periodically compare tree roots with the partition's other replicas, descend only into differing subtrees, and transfer only differing keys.
- Rebuild a tree when partition ownership changes.

**Replication & consistency**
- Repairs permanent divergence: lost hints, nodes down past the hint TTL, disk corruption, and cold keys read repair never sees.
- Guarantees all N replicas eventually converge.

**Fault tolerance**
- The final backstop for every other repair path.
- Resumes per partition if a peer fails mid-sync.
- Checksums detect disk corruption.

**Other issues**
- Performance: tree computation is expensive. Fixed partitions (C3) keep trees stable, and the work runs as a throttled background task (C13).

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Time since each partition's last full sync, p99 | < 24 h |
| Partitions whose replica roots differ at sync time | < 0.1 % |
| Keys repaired per day | Alert at 10× baseline |
| Time to converge after a node returns from a long outage | < 1 h per 100 GB |

---

### C9. Membership and gossip

**Responsibilities**
- An administrator explicitly adds or removes nodes (through C15/C16). The change is stored as a persistent membership history.
- Every second, each node gossips with a random peer and they merge membership and partition maps.
- Seed nodes, known to all nodes, prevent two separate rings from forming.

**Replication & consistency**
- The membership view is itself an eventually consistent replicated structure with deterministic merging.
- A node that is down stays in the ring. Only an explicit leave removes it, which avoids needless rebalancing.

**Fault tolerance**
- No central membership server.
- Gossip converges in O(log n) rounds and tolerates lost messages and crashed nodes.
- Several seed nodes are configured.

**Other issues**
- Scalability: gossip sends deltas or digests as the cluster grows.
- Security: gossip messages are authenticated so a rogue node cannot change the ring.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Time for all nodes to agree after a join/leave | p99 < 30 s |
| Nodes whose view disagrees with the majority | 0 for > 60 s |
| Gossip rounds that succeed | ≥ 99 % |
| Gossip bandwidth per node | < 1 % of NIC capacity |

---

### C10. Failure detection

**Responsibilities**
- Each node decides locally whether a peer is reachable, from timeouts and failures on real traffic, with gossip heartbeats for idle peers.
- Marks unresponsive peers down and probes them periodically for recovery.
- Feeds C4 (which replicas are healthy) and C6 (when to deliver hints).

**Replication & consistency**
- Decides when the sloppy quorum is used. A false "down" sends writes to fallback nodes but does not break consistency.

**Fault tolerance**
- Tells slow nodes from crashed ones with adaptive (φ-accrual style) timeouts.
- Handles asymmetric partitions because each node decides from its own view; no global agreement is needed.

**Other issues**
- Performance: the timeout trades waiting on dead nodes against false positives that cause churn.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Time to detect a crashed peer | p99 < 5 s |
| False "down" marks | < 1 per node per day |
| Time to detect recovery | p99 < 10 s |

---

### C11. Bootstrapping, rebalancing and data transfer

**Responsibilities**
- On an explicit join, assign the new node `T` partitions and stream them from their current owners. A leave moves them back out.
- The sender confirms each transfer before dropping its copy.
- Under strategy 3, each partition moves as a single file.

**Replication & consistency**
- During a transfer, old and new owners both accept writes; vector clocks reconcile them.
- The replica count never falls below N: a source keeps its data until the destination acknowledges.

**Fault tolerance**
- An interrupted transfer resumes per partition.
- After a permanent failure, an admin removes the node and its partitions are rebuilt from surviving replicas.

**Other issues**
- Scalability: several nodes can join at once, each pulling from a limited number of owners.
- Performance: transfer bandwidth is throttled (C13) so foreground SLOs hold.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Time to bootstrap a new node | < 1 h per 100 GB |
| Time to restore N replicas after a permanent node removal | < 4 h |
| Foreground p99.9 latency during a rebalance | < 300 ms |
| Keys lost during a transfer | 0 |

---

### C12. Local persistence engine

**Responsibilities**
- Pluggable storage backend behind a narrow interface: get, put, delete, and scan by partition.
- Optional in-memory write buffer flushed by a background writer; reads check the buffer first.
- Store data, hints (C6) and Merkle trees (C8) separately; back up whole partitions.

**Replication & consistency**
- Each value and its vector clock are written atomically.
- "Acknowledged" means on disk, or in the buffer with one durable replica (C4), depending on the durability mode.

**Fault tolerance**
- Crash recovery from a write-ahead log or a backend that syncs writes.
- A crash loses at most that node's unflushed buffer, which the durable writer covers.
- Checksums detect corrupted values, which C8 repairs from replicas.

**Other issues**
- Performance: disk I/O drives tail latency; write buffering cut the paper's p99.9 by about 5×.
- Compaction and tombstone garbage collection.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Local read latency, p99.9 | < 50 ms |
| Local write latency, p99.9 (durable mode) | < 100 ms |
| Write-buffer flush lag | p99 < 1 s |
| Acknowledged durable writes lost | 0 |
| Disk utilization | < 80 % (alert at 70 %) |

---

### C13. Admission control and background-task throttling

**Responsibilities**
- Monitor foreground latency, such as disk-operation latency and lock waits.
- Give background tasks (anti-entropy, hint delivery, rebalancing, read repair, backups) time slices only while the foreground is healthy.
- Shed or queue load when the node is overloaded.

**Replication & consistency**
- Background tasks restore consistency, so they are guaranteed a minimum share even under load.

**Fault tolerance**
- Prevents cascading failure, such as a recovering node swamped by hints and rebalancing.
- Rejects early with "retry elsewhere" so the coordinator moves on to another replica.

**Other issues**
- Performance: a feedback controller sets the background share from measured foreground latency.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Foreground p99.9 latency while background tasks run | < 300 ms |
| Background-task share when there is a backlog | ≥ 10 % of time slices |
| Requests shed | < 0.1 % |

---

### C14. Messaging / transport layer

**Responsibilities**
- Asynchronous, non-blocking request/response messaging between clients and nodes and between nodes.
- Framing, serialization, connection pooling, per-request timeouts and correlation IDs.

**Replication & consistency**
- Carries vector clocks and contexts intact.
- Does not assume ordered or exactly-once delivery; the layers above are idempotent.

**Fault tolerance**
- Retries are safe because writes are versioned.
- Reports broken connections to C10.

**Other issues**
- Security: mTLS between nodes and from clients.
- Performance: backpressure and bounded buffers.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Inter-node round-trip time, same data center, p99 | < 5 ms |
| Message send failures, excluding peers marked down | < 0.01 % |
| Connection pool exhaustion events | 0 |

---

### C15. Configuration and administrative control plane

**Responsibilities**
- Hold the instance configuration: N, R, W, durability mode, reconciliation policy, Q and T, timeouts, hint TTL and throttling limits.
- Run explicit membership operations (add, remove, decommission), backup/restore and rolling upgrades.
- Expose an authenticated admin API, which C16 calls. Validate changes first, for example warning when R + W ≤ N.

**Replication & consistency**
- Configuration is versioned and replicated; every node eventually runs the same version.
- Changing N requires a data migration, carried out by C11.

**Fault tolerance**
- Not on the data path: if it is down, reads and writes still work and only admin changes wait.
- The admin service itself is replicated.

**Other issues**
- Security: role-based access control and an audit log of every admin action.
- A dry-run mode for risky operations.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Admin API availability | ≥ 99.9 % |
| Time for a config change to reach all nodes | p99 < 60 s |
| Invalid admin operations that are applied | 0 |

---

### C16. Monitoring and control UI (operator console)

**Responsibilities**
- **Cluster view**: ring with partition ownership; node status (up, suspected down, decommissioned) as seen by each peer; data center and rack layout.
- **Health view**, per instance and per node: `get`/`put` latency (p50, p99, p99.9), success rate and SLO error-budget burn.
- **Consistency view**: sloppy-quorum usage, hint backlog, read-repair rate, anti-entropy lag and sibling rate.
- **Capacity view**: storage and request imbalance, disk usage and growth.
- **Control actions**, all through C15 and audited: add or remove a node, change T, tune N/R/W with warnings, pause or throttle background tasks, trigger anti-entropy for a partition, drain a node.
- **Alerts**: SLO burn, membership disagreement, a hint backlog that is not draining, a disk near full, and a partition below N replicas.

**Replication & consistency**
- Shows divergence between nodes' views, of membership and of each partition's Merkle roots, instead of assuming one truth.

**Fault tolerance**
- Reads from a separate monitoring store, so it keeps working while the cluster is degraded and shows unreachable nodes as such.
- Losing the console never affects the data plane.

**Other issues**
- Security: read-only operator and administrator roles; destructive actions need confirmation.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Console availability | ≥ 99.9 % |
| Age of the newest displayed metric | p99 < 30 s |
| Time from an SLO breach to an alert | < 2 min |
| Control actions without an audit record | 0 |
