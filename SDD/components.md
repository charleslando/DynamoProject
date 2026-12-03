# Dynamo Implementation: Components, Requirements, SLIs and SLOs

Scope: Step 1, items 1 through 2.c of the SDD assignment. The observability layer (OpenTelemetry, Prometheus, Grafana; item 3), the devil's-advocate review (item 4) and the final consolidated design (item 5) come later.

Source: DeCandia et al., *Dynamo: Amazon's Highly Available Key-value Store* (SOSP 2007).

Diagram (item 2.c): [`dynamo-architecture.drawio`](dynamo-architecture.drawio). Open it at https://app.diagrams.net/.

---

## 1. What we are building (summary of the paper)

Dynamo is a decentralized, always-writeable key-value store. Its design follows from these choices:

| Goal | How Dynamo achieves it |
|---|---|
| Accept writes even during failures and network partitions | AP over C: sloppy quorum and hinted handoff. Conflicts are resolved on read. |
| Incremental scalability | Consistent hashing with virtual nodes |
| No single point of failure, no master | Symmetric peers. Gossip-based membership. |
| Tunable durability, availability and latency | Per-instance (N, R, W). A typical setting is (3, 2, 2). |
| Eventual consistency with no lost updates | Vector clocks, multi-version values, client reconciliation |
| Repair of permanent divergence | Anti-entropy with Merkle trees, plus read repair |
| Predictable tail latency | The SLA is set at the 99.9th percentile, not on the mean. |

API:
- `get(key) -> (list<value>, context)` returns one value, or several conflicting ones, and an opaque context that holds the vector clock.
- `put(key, context, value)` writes the value. The context names the versions it supersedes.
- Keys are hashed with MD5 into a 128-bit ring. Values are opaque blobs, usually under 1 MB.

### Global, system-wide parameters (configured per Dynamo instance)

| Parameter | Meaning | Default |
|---|---|---|
| `N` | Replication factor | 3 |
| `R` | Minimum replicas that must answer a read | 2 |
| `W` | Minimum replicas that must acknowledge a write | 2 |
| `Q` | Fixed number of equal-sized ring partitions (paper strategy 3) | e.g. 1024 |
| `T` | Partitions (tokens) per node, scaled by node capacity | Q / S |
| Vector clock truncation threshold | Maximum (node, counter) entries kept | 10 |
| Gossip interval | How often a node gossips with one random peer | 1 s |

`R + W > N` gives overlapping quorums when there are no failures. Sloppy quorums give up that guarantee during failures, and the system says so in the API contract.

---

## 2. Component list

Every storage node runs components 3 through 13. No node is special. "Seed" nodes only help bootstrap gossip.

| # | Component | Where it runs |
|---|---|---|
| C1 | Client library / request router | Client process, or a generic load balancer |
| C2 | Request coordinator | Every storage node |
| C3 | Partitioning and placement (ring) | Every storage node |
| C4 | Replication and quorum manager (sloppy quorum) | Every storage node |
| C5 | Versioning and conflict reconciliation (vector clocks) | Every node and the client library |
| C6 | Hinted handoff | Every storage node |
| C7 | Read repair | Every storage node, run by the coordinator |
| C8 | Anti-entropy replica synchronization (Merkle trees) | Every storage node |
| C9 | Membership and gossip | Every storage node, plus seed nodes |
| C10 | Failure detection | Every storage node |
| C11 | Bootstrapping, rebalancing and data transfer | Every storage node |
| C12 | Local persistence engine | Every storage node |
| C13 | Admission control and background-task throttling | Every storage node |
| C14 | Messaging / transport layer | Every node and client |
| C15 | Configuration and administrative control plane | Admin service |
| C16 | Monitoring and control UI (operator console) | Admin service |

Sections C1 through C16 below use the same headings:
- **Responsibilities**
- **Replication & consistency**
- **Fault tolerance**
- **Other concerns**: scalability, concurrency, performance and security
- **SLIs / SLOs**

SLO targets follow the paper where it gives numbers, such as the 300 ms p99.9 SLA, and are reasonable targets otherwise. They are measured over a rolling 30-day window unless stated.

---

### C1. Client library / request router

**Responsibilities**
- Expose `get`/`put` (and `delete`, modeled as a put of a tombstone) to applications.
- Route a request in one of two ways:
  - (a) Partition-aware: the client downloads the ring membership, refreshed every ~10 s, and sends the request straight to a node in the key's preference list. This skips a forwarding hop.
  - (b) Through a generic load balancer to any node, which forwards the request if it is not in the preference list.
- Carry the opaque `context` from a `get` into the following `put`.
- Return multiple versions to the application and accept its semantic reconciliation, such as a shopping-cart merge.

**Replication & consistency**
- The client never sees replicas directly. It sees a list of concurrent versions.
- The library must hand back the context it received unchanged, so the coordinator can tell which versions a write supersedes.
- Session guarantees, such as read-your-writes, are *not* promised by default. The partition-aware client can approximate them by sticking to the coordinator that served its last read (C2).

**Fault tolerance**
- Timeouts and retries with exponential backoff and jitter.
- A retried `put` is safe: a duplicate creates at most one extra sibling version that collapses on reconciliation.
- If the cached ring is stale, a non-owner node simply forwards. The client refreshes its ring when it sees a "not owner" redirect or when a request fails.
- Avoids any single load balancer becoming a single point of failure, either by being partition-aware or by using several load balancers.

**Other concerns**
- Spreads load, so no hot coordinator.
- Pools connections.
- Authenticates to the cluster with mTLS or a token. The paper assumes a trusted environment; we do not.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Client-observed `get`/`put` latency, p99.9 | < 300 ms |
| Client-observed success rate (non-5xx, non-timeout) | ≥ 99.995 % |
| Ring-cache staleness, time since last refresh | p99 < 15 s |
| Share of requests needing a forward hop (partition-aware mode) | < 1 % |

---

### C2. Request coordinator

**Responsibilities**
- For each request, run a per-request state machine:
  - Find the preference list (C3).
  - Send to the N top healthy nodes (C4, C10).
  - Wait for R or W replies, or time out.
  - Gather versions and reconcile them syntactically (C5).
  - Reply to the client.
  - Start read repair (C7).
- On `put`, create the new vector clock: increment its own counter, then write locally and to the replicas.
- Optimization from the paper: any of the top N nodes may coordinate a write, preferably the node that answered the preceding read fastest. This spreads load and improves read-your-writes.

**Replication & consistency**
- Enforces the configured R and W.
- Returns every causally unrelated version, never silently dropping one, so there is no lost update.
- A read waits for R replies. If those disagree it may wait briefly for more, so that it returns a complete version set.

**Fault tolerance**
- The coordinator itself may fail mid-request. The client then times out and retries elsewhere. A write already applied to some replicas remains, and repair or reconciliation completes it.
- Per-replica timeouts. Slow replicas are skipped in favor of the next node in the extended preference list (C4).
- Idempotent, versioned writes make retries safe.

**Other concerns**
- Requests run concurrently through an event-driven (non-blocking) state machine rather than one thread per request.
- Thread and connection pools are bounded (C13).

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Coordinator-side latency for `get` and `put`, p99.9 | < 300 ms |
| Coordinator-side latency, p50 | < 15 ms |
| Successful responses / total (paper reports 99.9995 %) | ≥ 99.995 % |
| Requests that fail to reach R/W in time | < 0.01 % |
| Forwarded requests (the coordinator is not in the preference list) | < 5 % |

---

### C3. Partitioning and placement (ring)

**Responsibilities**
- Consistent hashing: MD5(key) gives a 128-bit position on the ring.
- Use the paper's strategy 3. The ring is split into `Q` fixed, equal-sized partitions. Each physical node owns `T` partitions (virtual nodes), proportional to its capacity.
- Build the preference list for a key: walk clockwise and take the first N *distinct physical* nodes, skipping vnodes of a node already chosen. Spread the list across racks and data centers.
- Keep the partition→node mapping, a small piece of state that is gossiped (C9).

**Replication & consistency**
- Defines *which* N nodes are authoritative for a key, and so defines what "quorum" means.
- All nodes must eventually agree on the mapping. Temporary disagreement only causes extra forwarding or a sloppy quorum, never data loss.

**Fault tolerance**
- Virtual nodes spread a failed node's load across many survivors instead of only its ring neighbor.
- Placement spans data centers, so the loss of one data center leaves replicas elsewhere.

**Other concerns**
- Load balance and heterogeneity: a node with more capacity gets more tokens.
- Fixed partitions make Merkle trees per partition, archiving and transfer simple.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Load imbalance: max node request rate / mean node request rate | < 1.15 (the paper's "out-of-balance" threshold) |
| Storage imbalance: max node bytes / mean node bytes | < 1.2 |
| Preference lists with ≥ 2 data centers (multi-DC deployments) | 100 % |
| Time for a new ring version to reach all nodes | p99 < 30 s (with C9) |

---

### C4. Replication and quorum manager (sloppy quorum)

**Responsibilities**
- Send each read and write to the first N *healthy* nodes of the key's **extended** preference list, which holds more than N nodes. If one of the top N is down or unreachable, use the next healthy node (the sloppy quorum).
- Count acknowledgments against R and W.
- Provide the "durable writer" option: one of the N writes goes straight to disk while the others may use an in-memory buffer (C12).

**Replication & consistency**
- Strict quorum is the case `R + W > N` with no failures. Sloppy quorum gives up strict intersection to stay available, so the result is eventual consistency.
- Tunable per instance:
  - (3, 2, 2) is the common setting.
  - (3, 1, 3) gives fast reads and slow writes.
  - (3, 3, 1) gives fast writes with weaker durability.
- Writes go to every one of the N targets, but the reply waits only for W.

**Fault tolerance**
- Survives N − W replica failures for writes and N − R for reads.
- With sloppy quorum, writes still succeed even when *all* N home replicas are unreachable, provided enough healthy fallback nodes exist.

**Other concerns**
- Latency is set by the R-th or W-th fastest reply, which hides one slow replica.
- Writes and reads go out to replicas in parallel.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Writes acknowledged by ≥ W *home* (non-fallback) replicas | ≥ 99.9 % |
| Writes that used a sloppy-quorum fallback node | < 0.5 % in steady state (alert, not page) |
| Reads served by a strict quorum of home replicas | ≥ 99.9 % |
| Replica fan-out latency, the W-th fastest replica, p99.9 | < 200 ms |

---

### C5. Versioning and conflict reconciliation (vector clocks)

**Responsibilities**
- Attach a vector clock, a list of `(nodeId, counter)` entries, to every version.
- Syntactic reconciliation: drop any version that an incoming or stored version descends from.
- Keep and return all concurrent siblings.
- Semantic reconciliation is done by the application through C1. Examples are a cart union, or a last-writer-wins policy that the instance's configuration selects.
- Clock truncation: each entry carries a timestamp. When the clock exceeds the threshold (10), drop the oldest entry.

**Replication & consistency**
- This is the core consistency mechanism. It gives eventual consistency with causality tracking and no lost updates.
- Deletes are tombstones with vector clocks, kept until anti-entropy confirms that every replica has them, so a stale replica cannot "resurrect" the value.
- Truncation can produce *false conflicts*. It never silently loses data, but it may return extra siblings.

**Fault tolerance**
- Divergence after partitions or failures is detected, not hidden.
- Conflicts survive any replica failing, because the context travels with the data.

**Other concerns**
- Version metadata overhead must stay bounded, which truncation does.
- Sibling explosion under heavy concurrent writes needs a cap and an alert.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Reads returning exactly one version (paper: 99.94 %) | ≥ 99.9 % |
| Reads returning ≥ 3 versions | < 0.01 % |
| Mean vector clock length | < 5 entries |
| Vector clock truncation events | < 0.001 % of writes |
| Tombstones older than the GC grace period | 0 |

---

### C6. Hinted handoff

**Responsibilities**
- When a fallback node accepts a write meant for an unreachable home node, it stores the replica in a separate local "hinted" store, tagged with the intended owner.
- When C10 reports that the owner is reachable again, it delivers the hinted replicas, then deletes them locally after the owner acknowledges.

**Replication & consistency**
- Restores the replica count to N on the correct nodes after a transient failure.
- Until delivery, the replica lives on the "wrong" node, so a strict read quorum on home nodes may miss it. Read repair and anti-entropy cover that gap.

**Fault tolerance**
- Handles *transient* failures and partitions.
- If the hint holder also fails before delivery, the hint is lost. Anti-entropy (C8) is the backstop.
- Hints are durable on disk and survive a restart of the hint holder.

**Other concerns**
- The hint store needs size limits and a TTL. A node that is down for a long time is treated as permanently failed, and its data is rebuilt through C11 and C8 instead.
- Delivery is throttled by C13, so a node that just recovered is not swamped.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Hint backlog: hints held cluster-wide | 0 in steady state; drained within 10 min of a node returning |
| Hint delivery latency after the owner recovers, p99 | < 5 min |
| Hints expired (TTL) without delivery | < 0.01 % |
| Hint store disk usage per node | < 10 % of disk |

---

### C7. Read repair

**Responsibilities**
- After a read, the coordinator compares the versions returned by each replica. It writes the reconciled latest version, or the merged sibling set, back to any replica that returned a stale version or none at all.
- This runs asynchronously after the client reply, and may also use replies that arrive after R.

**Replication & consistency**
- Opportunistic, low-cost convergence for keys that are actually read. Hot keys converge quickly.

**Fault tolerance**
- Repairs replicas that missed writes during a short outage, even when hinted handoff did not cover them.

**Other concerns**
- Must not add latency to the client path.
- Must be rate-limited (C13).

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Reads that triggered a repair | < 1 % in steady state |
| Read repair writes that succeed | ≥ 99.9 % |
| Added client latency from read repair | 0 ms (it runs off the critical path) |

---

### C8. Anti-entropy replica synchronization (Merkle trees)

**Responsibilities**
- Keep one Merkle tree per partition (key range) on each replica.
- Periodically exchange tree roots with the other replicas of each partition, descend only into differing subtrees, and transfer only the differing keys.
- Rebuild a tree when the partition's ownership changes.

**Replication & consistency**
- Handles *permanent* divergence:
  - lost hints
  - nodes down past the hint TTL
  - bit-rot
  - cold keys that read repair never touches
- Guarantees eventual convergence of all N replicas.

**Fault tolerance**
- Final backstop for every other repair path.
- Must tolerate a peer failing mid-sync: it resumes at partition granularity.
- Checksums detect disk corruption.

**Other concerns**
- Tree recomputation is expensive. Fixed partitions (C3, strategy 3) make trees stable across membership changes.
- Runs as a background task subject to C13.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Time since each partition's last successful full sync, p99 | < 24 h |
| Partitions whose replicas' roots differ at sync time | < 0.1 % |
| Keys repaired per day (trend; spikes signal trouble) | Alert on 10× the baseline |
| Time to full convergence after a node returns from a long outage | < 1 h per 100 GB |

---

### C9. Membership and gossip

**Responsibilities**
- An administrator explicitly adds or removes a node through the C15 command-line tool or C16 console. The change is written to the node's persistent store as a membership history.
- Each node gossips with a random peer every second, and they reconcile their membership and token maps.
- Seed nodes, found through static config or discovery, are known to every node. They prevent logically partitioned rings, where two nodes join without ever learning about each other.
- Spread the partition→node map (C3) and node metadata such as capacity and data center.

**Replication & consistency**
- The membership view is itself an eventually consistent, replicated data structure. Versioned entries merge deterministically.
- Explicit join/leave is kept separate from transient unreachability. A node that is down is *not* removed from the ring, which avoids needless rebalancing.

**Fault tolerance**
- No central membership server, so no single point of failure.
- Gossip converges in O(log n) rounds and tolerates message loss and node crashes.
- Seed nodes are replicated, and several are configured.

**Other concerns**
- Gossip payload grows with cluster size. Send deltas or digests.
- Authenticate gossip messages, so a rogue node cannot inject ring changes.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Membership convergence time after a join/leave, all nodes agree | p99 < 30 s |
| Nodes whose membership view disagrees with the majority view | 0 for > 60 s |
| Gossip round success rate | ≥ 99 % |
| Gossip bandwidth per node | < 1 % of NIC capacity |

---

### C10. Failure detection

**Responsibilities**
- Each node decides *locally* whether a peer is reachable, based on that peer's responses to real traffic: timeouts and failed requests.
- A node marks a peer down after unanswered requests, then probes it periodically to see whether it has recovered.
- Idle peers are checked by gossip heartbeats.
- Feeds C4 (the choice of healthy replicas) and C6 (when to deliver hints).

**Replication & consistency**
- Decides when the sloppy quorum is used.
- A false "down" verdict sends writes to fallback nodes needlessly, but does not violate the model.

**Fault tolerance**
- Must tell slow nodes from crashed nodes. Options include adaptive or φ-accrual style timeouts.
- Works around asymmetric partitions, because each node decides from its own point of view.
- No global consensus on failure is needed; this is deliberate.

**Other concerns**
- Detection timeout trades latency, because waiting on dead nodes is slow, against false positives, which cause churn.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Time to detect a crashed peer, by peers that talk to it | p99 < 5 s |
| False-positive "down" marks, where the peer was alive | < 1 per node per day |
| Time to detect recovery | p99 < 10 s |

---

### C11. Bootstrapping, rebalancing and data transfer

**Responsibilities**
- On an explicit join, the new node chooses or is assigned `T` partitions. Current owners then *stream* those partitions to it.
- On an explicit leave, ownership and data move in the reverse direction.
- Uses a confirmation round: the sender confirms the transfer before dropping its copy, which avoids duplicate transfers.
- With strategy 3, a whole partition is transferred as one file, which makes the copy efficient.

**Replication & consistency**
- During a transfer, both the old and new owners accept writes for the partition. The transfer reconciles with vector clocks.
- The replica count stays ≥ N throughout. A source never drops data before the destination has acknowledged it.

**Fault tolerance**
- A transfer interrupted by a failure resumes per partition.
- Permanent node failure also starts here: an admin removes the node, and its partitions are rebuilt on the remaining nodes from the surviving replicas.

**Other concerns**
- Transfer bandwidth is throttled (C13) so foreground latency SLOs hold.
- Large clusters add several nodes concurrently. The paper's strategy 3 limits how many owners each new node pulls from.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Time to bootstrap a new node, per 100 GB | < 1 h |
| Time to restore N replicas after a permanent node removal | < 4 h |
| Foreground p99.9 latency while a rebalance runs | Still < 300 ms |
| Data loss during a transfer | 0 keys |

---

### C12. Local persistence engine

**Responsibilities**
- Pluggable storage backend behind a narrow interface (get, put, delete, range scan, iterate by partition). The paper used BDB, MySQL, and an in-memory store.
- An optional in-memory write buffer, flushed periodically by a writer thread, for latency-sensitive instances. Reads check the buffer first.
- Store data, hints (C6) and Merkle trees (C8) separately.
- Back up and archive whole partitions.

**Replication & consistency**
- Writes must be atomic per key: the value and its vector clock are stored together.
- What "acknowledged" means depends on the durability mode: on disk, or in the buffer plus one durable replica (C4).

**Fault tolerance**
- Crash recovery: a write-ahead log, or a backend that guarantees durability for synced writes.
- A crash loses at most the buffered, not-yet-flushed writes on *that* node, and the durable writer covers them.
- Checksums detect corrupted values, which are then repaired from replicas (C8).

**Other concerns**
- Disk I/O is the main source of tail latency. Write buffering cut the paper's p99.9 latency by about 5×.
- Compaction and garbage collection of tombstones.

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
- Monitor foreground request latency, for example disk-operation latency and lock-wait times.
- Admit background tasks in time slices only when the foreground is healthy. Background tasks are anti-entropy, hint delivery, rebalancing, read repair and backups.
- Shed or queue load when the node is overloaded, rather than collapsing.

**Replication & consistency**
- Background tasks restore consistency. Throttling them too much lets divergence grow, so the controller must guarantee them a minimum share.

**Fault tolerance**
- Prevents cascading failure, where a recovering node is swamped by hints and rebalancing traffic.
- Rejects requests early with a "retry elsewhere" response, which helps the coordinator move on to another replica.

**Other concerns**
- A feedback controller sets the background slice from measured foreground latency.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Foreground p99.9 latency while background tasks run | < 300 ms |
| Minimum background-task share | ≥ 10 % of time slices whenever backlog > 0 |
| Requests shed by admission control | < 0.1 % |

---

### C14. Messaging / transport layer

**Responsibilities**
- Asynchronous, non-blocking request/response messaging between clients and nodes and between nodes. The paper used Java NIO channels.
- Message framing, serialization, connection pooling, per-request timeouts, and correlation IDs.

**Replication & consistency**
- Carries vector clocks and contexts intact.
- Does *not* assume ordered or exactly-once delivery. The layers above are idempotent.

**Fault tolerance**
- Retries are safe because writes are versioned.
- Detects and reports broken connections to C10.
- Survives partial network partitions.

**Other concerns**
- mTLS between nodes and from clients.
- Backpressure.
- Bounded buffers.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Inter-node round-trip time, same data center, p99 | < 5 ms |
| Message send failures, excluding peers marked down | < 0.01 % |
| Connection pool exhaustion events | 0 |

---

### C15. Configuration and administrative control plane

**Responsibilities**
- Holds the instance configuration:
  - N, R, W
  - durability mode
  - reconciliation policy
  - Q and T
  - timeouts
  - hint TTL
  - throttling limits
- Runs the explicit membership operations (add/remove node, decommission), along with backup/restore and rolling upgrades.
- Exposes an authenticated admin API. The monitoring and control UI (C16) calls it.
- Pushes configuration changes through gossip or a versioned config record, and checks them first (for example, warns if R + W ≤ N).

**Replication & consistency**
- Configuration is versioned and replicated. Every node must eventually run the same config version.
- Changing N needs a data migration, which C11 carries out.

**Fault tolerance**
- The control plane must not be on the data path. If it is down, reads and writes still work, but administrative changes wait.
- The admin service is replicated (stateless instances in front of a replicated store, or held in Dynamo itself).

**Other concerns**
- Role-based access control.
- An audit log of every administrative action.
- A dry-run mode for risky operations.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Admin API availability | ≥ 99.9 % (lower than the data plane, by design) |
| Time for a config change to reach all nodes | p99 < 60 s |
| Admin operations that fail validation and still apply | 0 |

---

### C16. Monitoring and control UI (operator console)

Item 3 will design the telemetry pipeline behind this console: OpenTelemetry, Prometheus and Grafana. This section only states what the console must offer.

**Responsibilities**
- **Cluster view**:
  - ring visualization with partition ownership and vnode distribution
  - node status: up, suspected down or decommissioned, as seen by each peer
  - data center and rack layout
- **Health and SLO view**, per instance and per node:
  - `get`/`put` latency percentiles (p50, p99, p99.9)
  - success rate
  - SLO error-budget burn
- **Consistency view**:
  - sloppy-quorum usage
  - hint backlog
  - read-repair rate
  - anti-entropy lag
  - sibling (divergent version) rate
- **Capacity view**: storage and request imbalance, disk usage, and growth forecast.
- **Control actions**, all through C15 and all audited:
  - add or remove a node
  - change T or capacity weight
  - tune N/R/W, with warnings
  - pause or throttle background tasks
  - trigger anti-entropy for a partition
  - drain a node for maintenance
- **Alerts**: SLO burn, membership disagreement, a hint backlog that is not draining, a disk near full, and a partition below N replicas.

**Replication & consistency**
- Shows the *divergence* between nodes' views, of membership and of each partition's Merkle roots, instead of assuming a single truth.

**Fault tolerance**
- Must work while the cluster is degraded. It reads from a separate monitoring store and fails gracefully on per-node data it cannot reach. Losing the console never affects the data plane.

**Other concerns**
- Authentication and role-based access: read-only operators versus administrators.
- Destructive actions require confirmation.

**SLIs / SLOs**

| SLI | SLO |
|---|---|
| Console availability | ≥ 99.9 % |
| Freshness of displayed metrics (age of newest sample) | p99 < 30 s |
| Time from an SLO breach to an alert firing | < 2 min |
| Control actions applied without an audit record | 0 |

---

## 3. End-to-end (system-level) SLOs

These are the SLOs a Dynamo *instance* promises to its client service. The per-component SLOs above budget for them.

| SLI | SLO | Notes |
|---|---|---|
| `get` latency, p99.9, at peak load (e.g. 500 req/s per client) | < 300 ms | The paper's SLA |
| `put` latency, p99.9 | < 300 ms | |
| Availability: successful requests / total | ≥ 99.995 % | The paper observed 99.9995 % |
| Durability: acknowledged writes later readable (allowing siblings) | ≥ 99.9999999 % | Requires losing ≥ W replicas before repair |
| Convergence: time for all N replicas to agree after a write, with no failures | p99 < 1 s | |
| Convergence after a failure heals | p99 < 1 h | |
| Single-version reads | ≥ 99.9 % | |
