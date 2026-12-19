# 🏛️ High-Level Design (HLD) & Distributed Systems Master Guide

A complete, production-grade handbook for cracking System Design interviews at top-tier tech companies (SDE-2, SDE-3, Staff, and Principal Engineer levels).

---

## 📑 Table of Contents

1. [Distributed Systems Fundamentals & Trade-Offs](#1-distributed-systems-fundamentals--trade-offs)
   - [CAP and PACELC Theorems](#11-cap-and-pacelc-theorems)
   - [Consistency Models & Quorum Tunings](#12-consistency-models--quorum-tunings)
   - [Availability, SLAs & Fault Tolerance](#13-availability-slas--fault-tolerance)
   - [Back-of-the-Envelope Estimation Framework (with Worked Example)](#14-back-of-the-envelope-estimation-framework)
   - [HLD Interview Framework & Scaling Decisions](#15-hld-interview-framework)
2. [Networking, APIs & Edge Infrastructure](#2-networking-apis--edge-infrastructure)
   - [Transport Protocols (TCP, UDP, HTTP/1.1, HTTP/2, HTTP/3 QUIC)](#21-transport-protocols)
   - [API Paradigms (REST, gRPC Protobuf, GraphQL)](#22-api-paradigms)
   - [Real-Time Communication (Polling, SSE, WebSockets, WebRTC)](#23-real-time-communication)
   - [Edge Routing & Load Balancing (Anycast DNS, CDNs, L4 vs L7, API Gateways)](#24-edge-routing--load-balancing)
   - [Security, Authentication & Authorization](#25-security-and-access-control)
3. [Data Storage, Internals & Database Scaling](#3-data-storage-internals--database-scaling)
   - [SQL vs. NoSQL Selection Matrix](#31-sql-vs-nosql-selection-matrix)
   - [Storage Engine Internals (B+ Trees vs. LSM Trees & SSTables)](#32-storage-engine-internals)
   - [Replication & Sharding Strategies (Mitigating Hot Keys)](#33-replication--sharding-strategies)
   - [Specialized Indexing (Elasticsearch, S3, Geospatial, Vector DBs)](#34-specialized-indexing)
4. [Caching, Consistent Hashing & Performance](#4-caching-consistent-hashing--performance)
   - [Caching Patterns (Cache-Aside, Read/Write-Through, Write-Behind)](#41-caching-patterns)
   - [Cache Failure Mitigation (Stampede, Penetration, Breakdown)](#42-cache-failure-mitigation)
   - [Eviction Policies & Consistent Hashing with Virtual Nodes](#43-eviction-policies--consistent-hashing)
5. [Asynchronous Messaging & Event Streaming](#5-asynchronous-messaging--event-streaming)
   - [Message Queues vs. Append-Only Log Streams](#51-message-queues-vs-append-only-log-streams)
   - [Delivery Semantics & Consumer Idempotency](#52-delivery-semantics--consumer-idempotency)
   - [Backpressure, DLQs & Exponential Backoff with Jitter](#53-backpressure-dlqs--fault-handling)
6. [Microservices Coordination, Resilience & Observability](#6-microservices-coordination-resilience--observability)
   - [Distributed Transactions (Saga Pattern, Outbox, CDC)](#61-distributed-transactions)
   - [Distributed Coordination & Unique IDs (Snowflake, Locks with Fencing)](#62-distributed-coordination--unique-ids)
   - [Resilience & Rate Limiting (Circuit Breaker, Bulkhead, Token Bucket)](#63-resilience--rate-limiting)
   - [Observability (Metrics, Tracing, Centralized Logging)](#64-observability)
7. [Must-Practice HLD System Archetypes (Detailed Solutions)](#7-must-practice-hld-system-archetypes)
   - [7.1 Social Feeds & Notifications (Twitter/Instagram & Notification Engine)](#71-social-feeds--notifications)
   - [7.2 Real-Time & Stateful Systems (WhatsApp/Slack, Collaborative Docs, Live Leaderboard)](#72-real-time--stateful-systems)
   - [7.3 Location & High-Contention Booking (Uber Ride-Sharing & BookMyShow/Airbnb)](#73-location--high-contention-booking)
   - [7.4 Media & Content Delivery (YouTube/Netflix Streaming & TinyURL/Pastebin)](#74-media--content-delivery)
   - [7.5 FinTech & Core Infrastructure (Payment Gateway, Web Crawler, Search Typeahead, Rate Limiter, Distributed Cache)](#75-fintech--core-infrastructure)
     - [Distributed Cache](#distributed-cache)

---

<a id="1-distributed-systems-fundamentals--trade-offs"></a>

# 1. Distributed Systems Fundamentals & Trade-Offs

<a id="11-cap-and-pacelc-theorems"></a>

### 1.1 CAP and PACELC Theorems

#### The CAP Theorem
In an asynchronous network prone to node or link failures, a distributed data store can guarantee at most **two out of three** properties:
- **Consistency (Linearizability):** Every read receives the most recent write or an error.
- **Availability:** Every non-failing node returns a non-error response for every request (without guarantee of containing the latest write).
- **Partition Tolerance:** The system continues operating despite dropped or delayed network packets between partitions.

> [!IMPORTANT]
> During a network partition, an operation cannot guarantee both linearizable consistency and a successful response from every non-failing node. A quorum-based operation may reject requests on the minority side; an availability-first operation may serve stale state or accept updates that need reconciliation.

```mermaid
flowchart TD
    subgraph CAP Theorem Trade-off
        P[Network Partition Occurs]
        P --> CP[CP: Consistency over Availability]
        P --> AP[AP: Availability over Consistency]
        CP --> CP_Desc["Reject requests or wait for sync<br>(e.g., ZooKeeper, HBase, etcd, Spanner)"]
        AP --> AP_Desc["Serve stale data & accept writes<br>(e.g., DynamoDB, Cassandra, CouchDB)"]
    end
```

#### PACELC Theorem
CAP only explains behavior **during a partition**. PACELC extends CAP to describe behavior **during normal operation**:
- **If Partition (`P`):** Trade-off between **Availability (`A`)** and **Consistency (`C`)**.
- **Else (`E`):** Trade-off between **Latency (`L`)** and **Consistency (`C`)**.

| System Classification | Description | Typical Examples |
|---|---|---|
| **PC/EC** | Consistent on partition; Consistent on normal operation (sacrifices latency for multi-replica sync). | Google Spanner, HBase, Bigtable |
| **PA/EL** | Available on partition; Prefers low latency on normal operation (asynchronous replication). | Apache Cassandra, Amazon DynamoDB, CouchDB |
| **PA/EC** | Available on partition; favors consistency when replicas can communicate. | A service that synchronously coordinates writes when healthy but queues local updates during partitions |
| **PC/EL** | Rejects operations that cannot be made safe during a partition; optimizes latency on other paths. | A quorum-backed primary that rejects unsafe writes but serves configured low-latency replica reads when healthy |

Classify the **operation and configuration**, not the product name alone. A database can reject a majority write on an isolated replica while still serving a stale local read. CAP availability is not an uptime percentage, and CAP consistency is not the “C” in ACID.

---

<a id="12-consistency-models--quorum-tunings"></a>

### 1.2 Consistency Models & Quorum Tunings

#### Spectrum of Consistency Models
1. **Linearizability:** Each operation appears to take effect at one instant between invocation and completion. A read started after a completed write returns that value or a later one. This differs from transaction isolation, which governs interactions between multi-operation transactions.
2. **Sequential Consistency:** All operations take effect in some sequential order that is seen identically by all processes, preserving per-process program order.
3. **Causal Consistency:** Operations that are causally related must be seen in the same order; concurrent independent operations can be observed in different orders.
4. **Eventual Consistency:** In the absence of new updates, replicas eventually converge; this alone gives no bound on staleness.
5. **Session Guarantees:** Read-your-writes lets a user see changes they just made; monotonic reads prevent their view from moving backward. Route the session to the primary or pass a minimum version and wait for a replica to catch up.

#### Quorum Configuration (`R + W > N`)
In leaderless systems (e.g., Cassandra, Amazon Dynamo), consistency is tuned via Quorum parameters:
- `N` = Total number of replicas storing the partition.
- `W` = Number of replicas that must acknowledge a write before success.
- `R` = Number of replicas that must respond to a read request.

```text
Read/Write Overlap Condition (Same Replica Set):
                 R + W > N

Example (N = 3):
- W = 2, R = 2: Overlap guaranteed (2 + 2 = 4 > 3).
- W = 3, R = 1: Fast reads, expensive slow writes (write fails if 1 node is down).
- W = 1, R = 1: Ultra-fast reads & writes, Eventual Consistency (1 + 1 = 2 < 3).
```

Overlap alone does **not** establish linearizability. The read and write sets must come from the same replicas, and the protocol must handle concurrent writes and partially completed writes. Sloppy quorums that accept writes on substitute replicas can break overlap.

#### Read Repair & Hinted Handoff
- **Read Repair:** When a read observes differing versions, the coordinator uses the store's conflict-resolution rule and may update stale replicas. Whether repair happens on the request path or asynchronously is implementation-specific.
- **Hinted Handoff:** If a replica node is unreachable during a write, the coordinator stores a temporary "hint" locally and delivers the write once the target node recovers.

---

<a id="13-availability-slas--fault-tolerance"></a>

### 1.3 Availability, SLAs & Fault Tolerance

#### Calculating Uptime ("Nines")
| Availability | Downtime per Year | Downtime per Month | Target Workload |
|---|---|---|---|
| **99% ("Two Nines")** | 3.65 days | 7.31 hours | Batch jobs, non-critical internal tools |
| **99.9% ("Three Nines")** | 8.77 hours | 43.8 minutes | Standard web APIs, e-commerce backends |
| **99.99% ("Four Nines")** | 52.6 minutes | 4.38 minutes | Financial transactions, cloud platform control planes |
| **99.999% ("Five Nines")** | 5.26 minutes | 26.3 seconds | Telecoms, critical healthcare, global DNS roots |

#### High Availability Topologies
- **Active-Passive (Failover):** Primary processes all traffic; Standby receives replication stream. On primary heartbeat failure, standby is promoted via automated virtual IP / DNS failover.
- **Active-Active (Multi-Master):** Both instances accept reads and writes concurrently. Requires conflict resolution strategies (Last-Write-Wins, Vector Clocks, or CRDTs).
- **Split-Brain Prevention:** A consensus protocol uses a strict majority (half the voters rounded down, plus one) for elections and commits so two disjoint groups cannot both make progress. Odd voter counts are efficient, not a correctness requirement. Fence former leaders if they can write to an external system.
- **SLI / SLO / SLA:** An SLI measures something users experience (e.g., successful requests divided by eligible requests); an SLO sets a target (99.9% over 30 days); an SLA defines contractual consequences. A 99.9% SLO allows 0.1% bad requests; use how quickly that budget is spent to guide paging and release decisions.
- **Disaster Recovery:** RPO is the maximum tolerable data loss measured in time; RTO is the maximum tolerable recovery time. Replicas help with node loss but can copy bad writes or deletions. Test point-in-time restores and region failover, including whether the surviving region has enough capacity.

---

<a id="14-back-of-the-envelope-estimation-framework"></a>

### 1.4 Back-of-the-Envelope Estimation Framework

In an interview, execute capacity estimations in **under 3 minutes** using standard rounding:

#### Quick Conversion Cheat Sheet
- One day is 86,400 seconds; round to 100,000 for quick estimates.
- 1 million requests/day is about 10 QPS with that rounding.
- 1 billion requests/day is about 10,000 QPS with that rounding.
- **Storage units:**
  - `1 KB = 10^3 bytes`
  - `1 MB = 10^6 bytes`
  - `1 GB = 10^9 bytes`
  - `1 TB = 10^12 bytes`
  - `1 PB = 10^15 bytes`

#### The 4-Step Formula
1. **Traffic (QPS):**
   - `Average QPS ≈ DAU × average daily requests per user / 100,000`
   - `Peak QPS = average QPS × traffic burst multiplier`. Use a stated assumption, then validate it against peak traffic.
2. **Bandwidth:**
   - `Ingress bandwidth = write QPS × payload size`
   - `Egress bandwidth = read QPS × response size`
3. **Storage (5 Years):**
   - `Daily storage = daily writes × record size`
   - `5-year storage ≈ daily storage × 2,000`, before replication, indexes, and compression.
4. **Memory / Cache RAM:**
   - Estimate distinct hot objects in the retention window, not total bytes read. Multiply by average cached size, then account for key overhead, replicas, and headroom. Validate the hit rate against a traffic sample.

#### 🎯 Worked Example: Photo Sharing Service (100M DAU)
- **Assumptions:** 100M DAU, each user views 20 photos/day, uploads 1 photo/day (average photo size = 200 KB, metadata = 500 bytes).
1. **Traffic:**
   - Write QPS: `100M × 1 / 100,000 ≈ 1,000 write QPS` (Peak = `2,000`).
   - Read QPS: `100M × 20 / 100,000 ≈ 20,000 read QPS` (Peak = `50,000`).
2. **Bandwidth:**
   - Ingress: `1,000 × 200 KB = 200 MB/s`.
   - Egress: `20,000 × 200 KB = 4 GB/s` (32 Gbps before CDN offload).
3. **Storage (5 Years):**
   - Daily Photos: `100M × 200 KB = 20 TB/day`.
   - 5-Year Photos: `20 TB × 2,000 = 40 PB` in object storage.
   - 5-Year Metadata: `100M × 500 B × 2,000 = 100 TB` in the database.
4. **Cache RAM:**
   - With a measured 95% CDN byte hit rate, the origin serves about 200 MB/s of the 4 GB/s average egress, before overhead. If the metadata cache holds 10M distinct hot entries at 500 bytes each, budget 5 GB of raw values per copy plus key and runtime overhead. Cache the photo bytes at the CDN rather than in the metadata cache.
   - **Concurrency:** 50,000 requests/s at 200 ms mean service time implies about 10,000 in-flight requests in steady state. Persistent connections need a separate estimate based on concurrent online users.

---

<a id="15-hld-interview-framework"></a>

### 1.5 HLD Interview Framework & Scaling Decisions

1. **Scope the system:** Clarify actors, top two or three use cases, read/write ratio, and what is out of scope. State invariants and targets: “never confirm two buyers for one seat”; “95% of availability reads complete within 200 ms.”
2. **Estimate what changes the design:** Size peak QPS, storage and retention, bandwidth, or concurrent sockets. State assumptions and identify which limit will be reached first.
3. **Define the API and data:** Sketch two or three endpoints, key access patterns, ownership of authoritative state, and where you need ordering or idempotency.
4. **Draw the simplest viable architecture:** Start with a service and database when they suffice. Trace a read and a write end to end before adding queues, cache, shards, or regions.
5. **Deep-dive on the bottleneck:** Walk through a timeout after commit, a dependency outage, and a hot key. Specify what users see and how operators detect and recover from the failure.

| Scaling lever | Use when | What to watch |
|---|---|---|
| **Vertical scaling** | A node needs more CPU, memory, or I/O and still has upgrade headroom | Cost, node limits, downtime during changes |
| **Horizontal application scaling** | Requests can run independently across replicas | Move sessions out of individual instances when possible; autoscale on demand or queue age and leave headroom for startup time |
| **Read replicas / cache** | Reads dominate and can tolerate some staleness | Replica lag, cache misses under failover, session guarantees |
| **Partitioning / asynchronous work** | A single writer is saturated or heavy work need not block the response | Hot partitions, cross-shard operations, queue delay, and a status API for asynchronous work |

---

<a id="2-networking-apis--edge-infrastructure"></a>

# 2. Networking, APIs & Edge Infrastructure

<a id="21-transport-protocols"></a>

### 2.1 Transport Protocols

```mermaid
flowchart LR
    subgraph Protocol Hierarchy
        L4[Layer 4 Transport] --> TCP[TCP: Connection-Oriented, Reliable, ACKs, Head-of-Line Blocking]
        L4 --> UDP[UDP: Connectionless, Fast, Low-Overhead, Packet Loss Tolerant]
        TCP --> H1[HTTP/1.1: Persistent TCP Connections]
        TCP --> H2[HTTP/2: Binary Framing, Streams Multiplexed over 1 TCP]
        UDP --> QUIC[QUIC: Transport over UDP, Independent Streams, 0-RTT Handshake]
        QUIC --> H3[HTTP/3: Multiplexing without TCP Head-of-Line Blocking]
    end
```

- **HTTP/1.1:** Persistent TCP connections with pipelining, but suffers from Head-of-Line (HoL) blocking at the HTTP request level.
- **HTTP/2:** Single TCP connection multiplexes multiple streams simultaneously using binary framing. However, if one packet drops at the TCP level, **all streams stall** (TCP-level HoL blocking).
- **HTTP/3 (QUIC):** Replaces TCP with QUIC over UDP. Loss delays streams whose data was in the lost packet rather than blocking unrelated streams at the transport layer. Congestion control still affects the connection. Use replay-safe operations for 0-RTT requests.

---

<a id="22-api-paradigms"></a>

### 2.2 API Paradigms

| Metric | REST (HTTP/JSON) | gRPC (HTTP/2 / Protobuf) | GraphQL |
|---|---|---|---|
| **Data Format** | JSON (Text) | Protocol Buffers (Compact Binary) | JSON (Text) |
| **Network Efficiency** | Moderate (verbose headers, strings) | Extremely High (binary serialization, compressed) | High (eliminates over/under-fetching) |
| **Streaming** | Request/Response (unidirectional) | Bi-directional streaming native | Subscriptions (over WebSockets) |
| **Typing** | Optional OpenAPI / Swagger | Strict Contract (`.proto` schema) | Strict Schema (SDL) |
| **Best Used For** | Public client-facing APIs, Web CRUD | Internal microservice-to-microservice RPC | Complex mobile frontends querying nested graphs |

- **Pagination:** On large or frequently changing lists, use an opaque cursor based on a stable sort key and unique tie-breaker (e.g., creation time and ID). Offset pagination is simple for small lists but may skip or repeat items when rows change.
- **Retry contract:** For operations such as creating a payment, scope the idempotency key to the caller and operation; store the request fingerprint and result atomically with the operation or its durable intent. Reuse with a different payload should fail. Define key retention and what to return while the first attempt is still running.
- **Evolution and cost:** Prefer additive changes; do not reuse Protobuf field numbers. Bound GraphQL query depth or cost and batch resolver lookups to avoid one database query per item.

---

<a id="23-real-time-communication"></a>

### 2.3 Real-Time Communication

```mermaid
flowchart TD
    subgraph Real-Time Protocols
        SP[Short Polling: Repeated HTTP requests at interval. High latency, wasted bandwidth.]
        LP[Long Polling: Client opens request; server holds open until event occurs or timeout.]
        SSE[Server-Sent Events: One-way HTTP text stream from server to client.]
        WS[WebSockets: Full-duplex bidirectional TCP socket; low header overhead.]
        RTC[WebRTC: Peer-to-peer audio, video, and datachannel streaming via UDP/SRTP.]
    end
```

- **Use SSE:** Stock tickers, live sports scores, flight arrival boards (one-way server-to-client updates).
- **Use WebSockets:** Chat messaging, multiplayer games, collaborative editing (two-way low-latency messaging).
- **Use WebRTC:** 1-on-1 video calls, voice chat, peer-to-peer file sharing.
- **Connection lifecycle:** SSE and WebSockets need reconnect, heartbeat, idle-timeout, and slow-consumer policies. Use a last-seen event ID or sequence number to replay missed events; send a fresh snapshot if the replay window has expired.

---

<a id="24-edge-routing--load-balancing"></a>

### 2.4 Edge Routing & Load Balancing

#### Layer 4 vs. Layer 7 Load Balancer
- **L4 Load Balancer (Transport Level - IP & Port):**
  - Examines TCP/UDP headers without decrypting or parsing payloads.
  - Lower per-request inspection overhead than L7; benchmark connection churn and TLS handling for the actual workload. Examples: AWS NLB, Linux Virtual Server (IPVS), HAProxy in TCP mode.
- **L7 Load Balancer (Application Level - HTTP/HTTPS):**
  - Terminates TLS, inspects HTTP paths, headers, cookies, and tokens.
  - Can route `/api/v1/checkout` to Service A and `/api/v1/feed` to Service B. Examples: Envoy, Nginx, AWS ALB.

#### Edge Architecture Flow
```text
Client ──> Anycast DNS ──> Cloudflare Edge / CDN (Static Assets & WAF)
                              │
                              ▼
                       L4 NLB (TCP Throttling & DDoS Absorption)
                              │
                              ▼
                       L7 Reverse Proxy / API Gateway (Envoy / Kong)
                       [Auth, Rate Limiting, Path Routing, SSL Offloading]
                              │
             ┌────────────────┼────────────────┐
             ▼                ▼                ▼
     [User Service]   [Order Service]   [Payment Service]
```

- **Routing policy:** Round robin works for similar backends and requests. Least connections can help when connection duration varies; consistent hashing can improve locality but concentrate hot tenants. Readiness checks and connection draining keep traffic off unready or retiring instances. DNS steering is coarse because resolvers cache answers.
- **CDN policy:** Give immutable, versioned assets long TTLs. Use explicit cache keys and shorter TTLs or purge for mutable content. Keep personalized or authenticated responses out of shared caches unless the cache policy correctly isolates viewers. An origin shield can reduce duplicate cache misses across edge locations.

---

<a id="25-security-and-access-control"></a>

### 2.5 Security, Authentication & Authorization

- **Authentication (Who are you?):** Use OpenID Connect for user sign-in and short-lived OAuth access tokens for delegated API access. Validate token signature, issuer, audience, and expiry. Use workload identity or mutual TLS between services; do not forward end-user credentials to every downstream service by default.
- **Authorization (What may you do?):** Apply least privilege and deny by default. RBAC assigns rights by role; attribute-based policies can enforce ownership or tenant boundaries. For `GET /orders/{id}`, validate the caller’s right to that specific order, not just their right to call the endpoint. Enforce this where the data is accessed, even behind a gateway.
- **Data protection:** Encrypt in transit and at rest, manage and rotate keys separately from application code, and define retention and deletion for sensitive fields. Redact secrets and personal data from logs and traces. Keep an access audit trail for sensitive actions.
- **Abuse and failure:** Limit request and payload sizes, apply per-tenant quotas, and audit denied requests. Fail closed for sensitive writes if policy cannot be verified; define explicitly whether public reads can continue.

---

<a id="3-data-storage-internals--database-scaling"></a>

# 3. Data Storage, Internals & Database Scaling

<a id="31-sql-vs-nosql-selection-matrix"></a>

### 3.1 SQL vs. NoSQL Selection Matrix

```mermaid
graph TD
    DataReq{What is the Primary Access Pattern?}
    DataReq -->|ACID, Complex Joins, Strict Schema| SQL[Relational SQL: PostgreSQL, MySQL]
    DataReq -->|High Write QPS, Append-Only, Time-Series| Col[Wide-Column: Apache Cassandra, ScyllaDB]
    DataReq -->|Ultra-Low Latency, Simple Lookup by Key| KV[Key-Value: Redis, AWS DynamoDB]
    DataReq -->|Dynamic Hierarchical Documents, Nested JSON| Doc[Document DB: MongoDB, Couchbase]
    DataReq -->|Graph Traversal, Relationships, Social Networks| Graph[Graph DB: Neo4j, Amazon Neptune]
```

- **Start with access patterns and invariants:** If checkout needs uniqueness, multi-row transactions, and flexible joins, start with a relational database. If nearly all access is by a known partition key at high volume, a key-value or wide-column model can scale well, but changing queries may require denormalized projections and backfills.
- **Secondary indexes:** Design them for queries you actually serve. An index on `(tenant_id, created_at, id)` supports a per-tenant ordered history and cursor pagination. Each additional index uses space and adds work to writes. Check query plans and measure selectivity before and after adding one.
- **Isolation:** Read committed prevents dirty reads but can observe changes across statements. Serializable protects invariants expressed across concurrent transactions, but applications must retry serialization failures. For a single-row invariant, a conditional write such as “decrement only if stock is positive” may be simpler.

---

<a id="32-storage-engine-internals"></a>

### 3.2 Storage Engine Internals

#### B+ Tree (Read-Optimized Engines - PostgreSQL, MySQL InnoDB)
- **Structure:** Balanced `M`-way search tree stored on disk in fixed-size blocks (pages, e.g., 16 KB).
- **Properties:** Leaf nodes are at the same depth and linked for ordered scans. Point lookups visit a logarithmic number of pages; high fan-out keeps the tree shallow.
- **Write Cost:** Updating a row requires finding its leaf page and performing an in-place write. May trigger disk page splits, making random writes heavy on disk I/O.

#### LSM Tree (Log-Structured Merge Tree - Write-Optimized Engines: Cassandra, RocksDB)
- **Structure:**
  1. **MemTable:** In-memory sorted write buffer (backed by a Red-Black tree or SkipList). All `INSERT` and `UPDATE` operations write here, along with an append-only Write-Ahead Log (WAL) on disk for durability.
  2. **SSTables (Sorted String Tables):** When MemTable fills, it is flushed to disk as an immutable SSTable file sorted by key.
  3. **Bloom Filters:** A negative result rules out a key in the indexed set; a positive result may be false and needs a lookup. Size the filter for the expected key count and target false-positive rate. For a changing dataset, keep the filter current before treating a negative as authoritative.
  4. **Compaction:** Background threads merge SSTables and discard obsolete values. Drop a tombstone only when doing so cannot expose an older value again.
- **Trade-off:** High write throughput without random disk I/O, at the cost of read amplification (must check MemTable + multiple SSTables) and write amplification during compaction.

---

<a id="33-replication--sharding-strategies"></a>

### 3.3 Replication & Sharding Strategies

#### Replication Models
1. **Single-Leader (Primary-Replica):** All writes go to Leader; Leader replicates to Read Replicas. Stale read risk if replication lag occurs.
2. **Multi-Leader (Active-Active):** Multiple regions accept writes. Requires conflict resolution (CRDTs or Last-Write-Wins).
3. **Leaderless (Dynamo-Style):** Any replica may coordinate reads and writes. The read and write acknowledgement counts are configurable; choose overlapping sets when the protocol requires overlap.

#### Sharding Techniques & Hot Key Mitigation
- **Range-Based Sharding:** Shard keys split by contiguous intervals. Easy range queries, but causes hot spots if data is sequentially incrementing.
- **Hash-Based Sharding:** `ShardID = hash(key) mod N`. Distributes traffic uniformly, but breaks range scans.
- **Hot Key Salt Mitigation:** For append-only events or mergeable counters, append a bucket to the key:
  `salted_key = userId + "_" + random(1, 20)`
  Writes spread across 20 logical buckets; readers query the buckets and aggregate. Use a stable event-to-bucket hash when retries must route to the same place. Salting is not a fix for a single record with a strict atomic invariant; consider serializing those writes or replicating/caching hot reads instead.
- **Replication vs. partitioning:** Replicas copy the same data for read scale and fault tolerance. Partitions split data and load. Synchronous cross-zone writes trade latency for a smaller failover loss window; asynchronous replicas may lag or lose acknowledged writes on promotion.
- **Resharding:** Backfill into the new partitions, stream changes until caught up, verify counts and versions, then switch a versioned routing map. Fence stale writers at cutover and define a rollback plan. Prefer a key that keeps frequent joins or transactions within one shard.

---

<a id="34-specialized-indexing"></a>

### 3.4 Specialized Indexing

| Index Type | Engine | Mechanism | Ideal Use Case |
|---|---|---|---|
| **Inverted Index** | Elasticsearch, Solr | Maps terms to a posting list of Document IDs | Full-text search, autocomplete, log analytics |
| **Geospatial (Geohash / H3 / QuadTree)** | Redis GEO, Google S2, PostGIS | Discretizes 2D coordinates into hierarchical spatial buckets | Uber driver lookup, nearby restaurant search |
| **Vector Index (HNSW / IVF)** | Milvus, Pinecone, pgvector | Graph traversal (HNSW) or clustered candidate lists (IVF) | Semantic search, recommendation engines |
| **Blob / Object Store** | AWS S3, Google Cloud Storage | Flat key-value namespace optimized for large binary immutable files | Video files, images, database backups |

- **Geospatial query:** Geohash/H3/S2 buckets narrow the candidate set; a quadtree subdivides space into four children per level. Search neighboring cells so candidates across boundaries are not missed, then apply the exact radius or travel-time filter. Dense areas may require smaller cells or subpartitions.

---

<a id="4-caching-consistent-hashing--performance"></a>

# 4. Caching, Consistent Hashing & Performance

<a id="41-caching-patterns"></a>

### 4.1 Caching Patterns

```mermaid
flowchart TD
    subgraph Cache Patterns
        subgraph Cache-Aside
            CA_App[Application] -->|1. Check Cache| CA_C[Cache]
            CA_App -->|2. On Miss: Read DB| CA_DB[(Database)]
            CA_App -->|3. Populate Cache| CA_C
        end
        subgraph Write-Through
            WT_App[Application] -->|1. Write| WT_C[Cache]
            WT_C -->|2. Synchronous Write| WT_DB[(Database)]
        end
        subgraph Write-Behind / Write-Back
            WB_App[Application] -->|1. Write| WB_C[Cache]
            WB_C -.->|2. Async Batched Write| WB_DB[(Database)]
        end
    end
```

- **Cache-Aside:** Application loads and fills the cache on misses. The database can serve during a cache outage only if protected by concurrency limits, load shedding, or a stale fallback.
- **Read-Through / Write-Through:** A read-through cache loads on misses; a write-through cache synchronously updates the backing store on writes. Neither prevents stale copies by itself: consider failures between writes and other processes that bypass the cache.
- **Write-Behind (Write-Back):** Application writes to cache; cache batches writes and updates database asynchronously. High write throughput, but risks data loss if cache crashes before flushing.

- **Invalidation:** Commit the database update before deleting the cached key. A concurrent reader can still refill an old snapshot after the delete; use versioned values or keys if stale refill matters. Publish invalidations durably via an outbox when multiple caches need to observe the change, and use a TTL as a backstop. Read authoritative state for decisions such as creating a seat booking.

---

<a id="42-cache-failure-mitigation"></a>

### 4.2 Cache Failure Mitigation

```text
┌─────────────────────────┬─────────────────────────────────────────────────┬────────────────────────────────────────────────────────┐
│ Vulnerability           │ Phenomenon                                      │ Architectural Mitigation                               │
├─────────────────────────┼─────────────────────────────────────────────────┼────────────────────────────────────────────────────────┤
│ Cache Stampede          │ High-traffic hot key expires; thousands of      │ 1. Mutex / Distributed Lock (single DB query).         │
│ (Thundering Herd)       │ concurrent requests hit DB simultaneously.       │ 2. Probabilistic early recomputation (XFetch).         │
│                         │                                                 │ 3. Add random jitter to key TTLs (e.g., TTL ± 10%).    │
├─────────────────────────┼─────────────────────────────────────────────────┼────────────────────────────────────────────────────────┤
│ Cache Penetration       │ Malicious queries for non-existent IDs bypass   │ 1. Bloom Filter placed in front of cache.              │
│                         │ cache and slam the database directly.            │ 2. Cache null values with short TTL (e.g., 30s).       │
├─────────────────────────┼─────────────────────────────────────────────────┼────────────────────────────────────────────────────────┤
│ Cache Breakdown         │ Hot spot key expires right as viral traffic hits│ Pre-warm cache; background daemon asynchronously       │
│                         │ the platform.                                   │ refreshes key before expiry.                           │
└─────────────────────────┴─────────────────────────────────────────────────┴────────────────────────────────────────────────────────┘
```

---

<a id="43-eviction-policies--consistent-hashing"></a>

### 4.3 Eviction Policies & Consistent Hashing

#### Eviction Policies
- **LRU:** Evicts the least recently used item. Good for temporal locality; one large scan can displace a hot working set.
- **LFU:** Favors items accessed frequently. Useful for stable hot keys; age counts so yesterday's popular data does not stay forever.
- **TTL vs. eviction:** TTL expires data based on age; eviction reclaims space under pressure and may remove still-fresh entries. Measure hit rate, eviction rate, and the resulting load on storage.

#### Consistent Hashing with Virtual Nodes
Standard modulo hashing (`node = hash(key) mod N`) forces remapping of nearly **all keys** when a node is added or removed.

**Consistent Hashing:** Maps both cache nodes and data keys onto a circular ring (`0` to `2^32-1`). A key is assigned to the first node encountered moving clockwise.
- **Node Join / Leave:** With balanced, equal-weight nodes, adding one to N nodes remaps about 1/(N+1) of keys; removing one remaps about 1/N. This describes primary ownership, not replica rebuild traffic.
- **Virtual Nodes:** Multiple tokens per physical node smooth ownership and can weight unequal capacities. They do not split one hot key; replicate or locally cache it. Route replicas to distinct physical nodes and, where applicable, distinct failure domains.

```text
          [Node A_v1] (Token: 0)
              │
    Key 1 ────┼────────┐ Clockwise Walk
              ▼        ▼
          [Node B_v1] (Token: 1,000,000)
                       │
             Key 2 ────┼────────┐
                       ▼        ▼
                   [Node C_v1] (Token: 2,500,000)
```

---

<a id="5-asynchronous-messaging--event-streaming"></a>

# 5. Asynchronous Messaging & Event Streaming

<a id="51-message-queues-vs-append-only-log-streams"></a>

### 5.1 Message Queues vs. Append-Only Log Streams

```mermaid
flowchart TD
    subgraph Message Queues
        MQ_P[Producers] --> MQ[Message Broker: RabbitMQ / AWS SQS]
        MQ -->|Task 1| MQ_W1[Worker 1]
        MQ -->|Task 2| MQ_W2[Worker 2]
        MQ_Desc["Message deleted once acknowledged.<br>Point-to-point task distribution."]
    end

    subgraph Distributed Append-Only Event Streams
        K_P[Producers] --> K[Partitioned Log: Apache Kafka / AWS Kinesis]
        K -->|Consumer Group A: Replay / Real-time Analytics| K_CG1[Analytics Service]
        K -->|Consumer Group B: Notification Dispatch| K_CG2[Email Service]
        K_Desc["Messages retained on disk based on time/size.<br>Multiple consumer groups read at independent offsets."]
    end
```

---

<a id="52-delivery-semantics--consumer-idempotency"></a>

### 5.2 Delivery Semantics & Consumer Idempotency

1. **At-Most-Once:** Message sent without retry. Lowest overhead, but messages may be lost.
2. **At-Least-Once:** An unacknowledged message can be redelivered, subject to retention and retry policy. A crash after completing the side effect but before acknowledging causes a duplicate.
3. **Exactly-Once Processing:** Kafka can atomically commit output records and input offsets within Kafka. It does not make an arbitrary database update or external charge exactly once; use an idempotent sink, a transactional inbox, or a provider idempotency key.

Streams generally order records **within a partition**, not across the topic. Partition by entity ID when its updates must stay ordered. Consumers in one group share partitions; adding workers beyond the partition count does not increase parallelism. Watch oldest-message age as well as lag, and validate that retention covers your replay window.

#### Achieving Safe At-Least-Once via Idempotency
Because true distributed systems rely on at-least-once delivery, consumers **must be designed to be idempotent**.

```sql
CREATE TABLE processed_events (
    idempotency_key VARCHAR(64) PRIMARY KEY,
    processed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- In consumer transaction:
BEGIN;
INSERT INTO processed_events (idempotency_key) VALUES (:eventId);
-- If duplicate -> Throws UniqueConstraintViolation -> Rollback and ignore
UPDATE user_balance SET balance = balance + :amount WHERE user_id = :userId;
COMMIT;
```

---

<a id="53-backpressure-dlqs--fault-handling"></a>

### 5.3 Backpressure, DLQs & Fault Handling

- **Backpressure:** Downstream consumers communicate saturation to upstream producers by blocking queue writes or signaling rate limits, preventing out-of-memory crashes.
- **Dead-Letter Queue (DLQ):** Messages that fail processing after `N` retry attempts (e.g., malformed JSON payload / poison pills) are routed to a DLQ for inspection without blocking valid messages.
- **Exponential Backoff with Full Jitter:**
  `delay = random(0, min(maxDelay, baseDelay × 2^attempt))`
  Adding random jitter prevents synchronized retry storms from hitting recovering backend systems.

---

<a id="6-microservices-coordination-resilience--observability"></a>

# 6. Microservices Coordination, Resilience & Observability

<a id="61-distributed-transactions"></a>

### 6.1 Distributed Transactions

#### Two-Phase Commit (2PC)
- **Prepare:** A coordinator asks each participant to durably promise that it can commit. Prepared participants may hold locks.
- **Decide:** If all vote yes, the coordinator durably records and sends commit; otherwise it sends abort. A prepared participant may have to wait for the outcome if the coordinator is unavailable.
- **When to use:** Favor one local transaction when possible. Use 2PC when participants support it and atomic commit outweighs coordination latency and reduced availability. 2PC is not itself a consensus protocol; consensus can replicate the coordinator’s decision log.

#### The Saga Pattern (Alternative to Blocking 2PC)
A Saga is a sequence of local transactions. If a step fails, **compensating transactions** can counteract earlier effects; they are not a database rollback and may be visible or fail themselves. Persist progress, retry idempotently, and define a manual resolution path for irreversible effects.

- **Choreography:** Services listen to events and decide next action autonomously. Simple, but hard to trace in complex workflows.
- **Orchestration:** A central Saga Orchestrator service coordinates workflow state and explicitly dispatches execution and compensation commands.

```mermaid
sequenceDiagram
    autonumber
    participant Orchestrator as Order Saga Orchestrator
    participant OrderSvc as Order Service
    participant PaymentSvc as Payment Service
    participant InventorySvc as Inventory Service

    Orchestrator->>OrderSvc: Create Pending Order
    OrderSvc-->>Orchestrator: Order Created
    Orchestrator->>PaymentSvc: Charge Customer ($100)
    PaymentSvc-->>Orchestrator: Payment Authorized
    Orchestrator->>InventorySvc: Reserve Stock
    alt Inventory Out of Stock
        InventorySvc-->>Orchestrator: Stock Reservation Failed
        Orchestrator->>PaymentSvc: Compensate: Refund Payment ($100)
        PaymentSvc-->>Orchestrator: Refund Confirmed
        Orchestrator->>OrderSvc: Compensate: Cancel Order
        OrderSvc-->>Orchestrator: Order Cancelled
    else Stock Available
        InventorySvc-->>Orchestrator: Stock Reserved
        Orchestrator->>OrderSvc: Mark Order Confirmed
    end
```

#### Transactional Outbox Pattern with CDC
Eliminates race conditions where a service writes to its database but crashes before publishing its event to Kafka:
1. Write business state and outgoing event into the **same local database transaction** (using an `outbox` table).
2. A Change Data Capture (CDC) tool like **Debezium** tails the database WAL and reliably streams outbox events to Kafka.
3. Use stable event IDs because CDC or a polling relay can publish more than once. Monitor relay lag and keep consumers idempotent; include entity versions if consumers need to reject old updates.

---

<a id="62-distributed-coordination--unique-ids"></a>

### 6.2 Distributed Coordination & Unique IDs

#### Consensus & Leader Election (Raft / Paxos)
- **Why:** Replicas agree on durable state despite crashes and partitions. Use consensus-backed stores for coordination metadata such as membership, leader ownership, or configuration; avoid building a protocol from heartbeats alone.
- **Raft:** Candidates seek majority votes in a numbered term after randomized election timeouts. An elected leader replicates log entries; entries from its current term can be committed once stored on a majority, which also commits preceding entries. Raft's election rules keep committed entries in future leaders' logs.
- **Paxos:** Basic Paxos reaches agreement on one value using proposals and intersecting quorums. Multi-Paxos uses a stable leader to agree on successive log entries. Raft exposes leader election and log replication as separate mechanisms for the same general replicated-log problem.
- **Example:** With five voters, three can elect a leader and commit; a minority of two cannot safely commit. A leader's heartbeat alone does not prove it still has a quorum. Linearizable reads need a read protocol that verifies leadership and applied state (e.g., Raft ReadIndex).

#### 64-bit K-Sorted ID Generator (Twitter Snowflake)
Generates 64-bit IDs without a network call per ID, provided worker IDs are assigned uniquely:

```text
 1 bit       41 bits                  10 bits            12 bits
┌─────┬──────────────────────────┬─────────────────┬──────────────────┐
│  0  │ Epoch Milliseconds (69y) │ Machine / DC ID │ Sequence Counter │
└─────┴──────────────────────────┴─────────────────┴──────────────────┘
```
- Fits into standard 64-bit integer (`BIGINT`).
- Naturally sortable by timestamp, ensuring indexed database lookups remain efficient.
- Order is approximate across workers, not a causal sequence. Handle clock rollback and sequence exhaustion explicitly. Use random IDs when opacity matters; use a database sequence when coordination within one database is acceptable.

#### Distributed Locks & Fencing Tokens
Never rely solely on lock expiration TTLs: a garbage collection pause or network delay can cause a client's lock to expire while it is still writing.
- **Fencing Token Solution:** The lock manager issues a higher token with each grant. The protected resource atomically records the highest token seen and rejects older ones. It can allow repeated operations with the current token and must enforce the check itself.

---

<a id="63-resilience--rate-limiting"></a>

### 6.3 Resilience & Rate Limiting

#### Circuit Breaker Pattern
Monitors outbound service calls and transitions across three states:
- **Closed:** Traffic flows normally. Failure counter increments on timeouts.
- **Open:** Failure threshold reached (e.g., `>50%` errors). Immediately fails fast with fallback response without hitting downstream.
- **Half-Open:** After timeout window, allows probe requests through. If successful, resets to Closed; if failure occurs, returns to Open.

#### Rate Limiting Algorithms
1. **Token Bucket:** Tokens added at fixed rate; bursts allowed up to capacity.
2. **Leaky Bucket:** Constant processing rate; drops requests when buffer overflows.
3. **Sliding Window Counter:** Hybrid algorithm tracking previous and current window counts to prevent boundary double-bursts.

#### Timeouts, Bulkheads & Load Shedding
- **Deadlines:** Pass a request deadline across services and set each attempt timeout from its remaining budget. Retry only transient, safe operations; cap attempts, add jitter, and retry at one layer to avoid multiplying work.
- **Bulkheads:** Use separate bounded pools or queues for critical traffic and best-effort work so a slow dependency or tenant cannot exhaust every worker.
- **Load shedding:** Reject early when queues or concurrency limits fill. Use HTTP `429` for quotas and `503` for overload; pass `Retry-After` when useful. Decide whether rate-limit storage failure should fail open (availability) or closed (protect a costly or sensitive dependency).

---

<a id="64-observability"></a>

### 6.4 Observability

- **Metrics (Prometheus):** Aggregated numerical data over time (counters, gauges, histograms) for system health, CPU, memory, and latency percentiles (P95, P99).
- **Distributed Tracing (OpenTelemetry, Jaeger):** Tracks requests across microservice boundaries using unique `TraceId` and `SpanId` headers passed via W3C Trace Context.
- **Centralized Logging (ELK / OpenSearch):** Structured JSON logs aggregated across containers with searchable tags and correlation IDs.
- **What to page on:** Track request rate, errors, and duration by operation, plus saturation signals such as queue age and connection pool usage. Page on sustained error-budget burn; use component signals to diagnose it. Keep high-cardinality IDs out of metric labels and use traces or structured logs for per-request details.

---

<a id="7-must-practice-hld-system-archetypes"></a>

# 7. Must-Practice HLD System Archetypes

---

<a id="71-social-feeds--notifications"></a>

### 7.1 Social Feeds & Notifications

#### 1. Twitter / Instagram News Feed
- **Problem Statement:** Design a scalable timeline feed supporting post creation, follower relationships, and home timeline generation for 500M users.
- **Architectural Bottleneck (Celebrity Problem):**
  - **Fan-Out on Write (Push):** Write the post ID into each follower's materialized timeline. Reading a page no longer needs to query every author, but a post to 100M followers can cause 100M timeline updates.
  - **Fan-Out on Read (Pull):** Fetch recent posts from followed authors and merge them when the reader opens the feed. Work grows with the number of authors and candidates; batch fetches to avoid a separate network call for every author.
- **Solution (Hybrid Architecture):**
  - **Regular Users:** Fan-out on write to active followers' timelines. Deduplicate by post ID when retrying a fan-out batch.
  - **High-Fan-Out Users:** Pull their posts when a reader opens the feed and merge with the cached timeline. Choose the push/pull threshold based on follower activity and fan-out cost, not a universal follower count. Recheck visibility and deletions at read time.
- **Architecture Diagram:**
```mermaid
flowchart TD
    User([User App]) -->|Post Tweet| API[API Gateway]
    API --> TweetSvc[Tweet Service]
    TweetSvc -->|Post and outbox in one transaction| DB[(PostgreSQL)]
    DB -->|CDC publishes outbox| Kafka[Kafka Event Bus]
    Kafka --> FanoutWorker[Fan-Out Workers]
    FanoutWorker -->|Normal User: Push| RedisCache[(Redis Timeline Cache)]
    User -->|Get Home Feed| FeedSvc[Feed Aggregator Service]
    FeedSvc -->|1. Fetch Cached Feed| RedisCache
    FeedSvc -->|2. Pull Followed Celebrities| DB
    FeedSvc -->|3. Merge & Rank| User
```

#### 2. Scalable Notification System
- **Problem Statement:** Dispatch real-time notifications across Push (APNs, FCM), SMS (Twilio), and Email (SendGrid) at 100M notifications/day.
- **Key Solution Points:**
  - **Priority Queuing:** Route OTPs and security alerts to a High-Priority Kafka partition with dedicated workers; route marketing blasts to Low-Priority queues.
  - **User Preference & Rate Limiting:** Enforce user notification settings (Do Not Disturb windows, frequency caps).
  - **Third-Party Provider Fallback:** Use isolated workers and circuit breakers for providers. After a timeout, delivery may already have happened; check provider status when possible before switching providers. Deduplicate internal sends by notification ID and channel, and record final status from provider callbacks.

---

<a id="72-real-time--stateful-systems"></a>

### 7.2 Real-Time & Stateful Systems

#### 1. WhatsApp / Slack Chat System
- **Problem Statement:** Real-time 1-on-1 and group messaging with delivery receipts (Sent, Delivered, Read), presence indicators, and offline sync.
- **Key Architectural Components:**
  - **WebSocket Gateway Pool:** Maintains persistent, bi-directional TCP connections with active mobile/desktop clients.
  - **Session Registry (Redis):** Maps a user and device to the gateway holding that socket. Treat expired or missing entries as offline; the message store is the source of truth for reconnect.
  - **Message Storage (Apache Cassandra):** Wide-column store partitioned by `chat_id`, clustered by `message_id` (Snowflake ID) for high write throughput and chronological range queries.
  - **Group Messaging:** Handled via Kafka partitioned by `groupId`; workers fan out messages to active member gateways.
```mermaid
sequenceDiagram
    autonumber
    actor Alice
    participant WS_A as Gateway A
    participant Session as Redis Session Store
    participant WS_B as Gateway B
    actor Bob
    participant DB as Cassandra DB

    Alice->>WS_A: Send Message(to: Bob, text: "Hello")
    WS_A->>DB: Save Message(chatId, msgId, "Hello")
    WS_A->>Session: Lookup Gateway for Bob
    Session-->>WS_A: Bob is on Gateway B
    WS_A->>WS_B: Forward Message via Internal RPC
    WS_B->>Bob: Deliver via WebSocket
    Bob-->>WS_B: Send ACK (Delivered)
    WS_B->>WS_A: Forward ACK
    WS_A-->>Alice: Update Delivery Receipt
```

- **Retries and offline sync:** Deduplicate retried sends by sender and client message ID. ACK “sent” after durable storage, “delivered” after device receipt, and “read” after an explicit client action. On reconnect, page from the last stored cursor. Use an explicit per-chat sequence if strict chat order is required; Snowflake IDs across workers are only approximately ordered.

#### 2. Collaborative Documents (Google Docs / Notion)
- **Problem Statement:** Multiple concurrent users editing the same rich text document in real time without conflicting overwrites.
- **Mechanisms:**
  - **Operational Transformation (OT):** Used by Google Docs. A central server acts as the single source of truth, transforming incoming insert/delete operation offsets against concurrent edits.
  - **Conflict-free Replicated Data Types (CRDTs):** Used by Figma and Notion. Mathematically guaranteed eventual convergence without a centralized ordering server. Characters assigned unique fractional positional identifiers.

#### 3. Real-Time Leaderboard
- **Problem Statement:** Real-time game ranking system tracking 10M players, handling 50,000 score updates/sec, displaying Top-100 and surrounding ranks.
- **Solution (Redis Sorted Sets):**
  - **Update Score:** `ZINCRBY leaderboard:global 50 "user_123"` ( `O(log N)` ).
  - **Get Top-100:** `ZREVRANGE leaderboard:global 0 99 WITHSCORES` ( `O(log N + K)` ).
  - **Get User Rank:** `ZREVRANK leaderboard:global "user_123"` ( `O(log N)` ).
  - **Partitioning for Scale:** Shard leaderboards by country or game mode; for global aggregation, maintain tiered buckets or read replicas.

---

<a id="73-location--high-contention-booking"></a>

### 7.3 Location & High-Contention Booking

#### 1. Uber / Lyft Ride-Sharing System
- **Problem Statement:** Real-time driver location tracking, spatial matching within radius `R`, surge pricing, and ETA calculation.
- **Key Solutions:**
  - **Geospatial Indexing:** Divide the globe into hierarchical spatial tiles using **Google S2** (Hilbert curve) or **Uber H3** (hexagonal grid).
  - **Location Ingestion:** Drivers stream GPS coordinates every 4 seconds over WebSockets. Ingestion workers update the driver's current H3 cell in Redis GEO / in-memory spatial caches.
  - **Driver Dispatch:** Given rider location, convert coordinates to H3 Cell ID, query adjacent ring cells, filter available drivers, and dispatch offers using Dijkstra road network ETA.
- **Failure path:** Drop stale GPS updates using sequence numbers or timestamps, and expire drivers who stop sending updates. A location match is only a candidate; accept the trip using an atomic conditional change from available to assigned so two riders cannot claim the same driver.
```mermaid
flowchart TD
    Driver["Driver App"] -->|"GPS Ping (every 4s)"| WS["WebSocket Gateway"]
    WS --> LocationSvc["Location Ingestion Service"]
    LocationSvc --> RedisGeo[("Redis In-Memory Spatial Index: H3/S2")]
    Rider["Rider App"] -->|"Request Ride"| DispatchSvc["Dispatch Matcher"]
    DispatchSvc -->|"Query Nearby H3 Hexagons"| RedisGeo
    DispatchSvc --> SurgeSvc["Surge Pricing Engine"]
    DispatchSvc -->|"Offer Trip"| Driver
```

#### 2. BookMyShow / Flash Sale Booking
- **Problem Statement:** Thousands of concurrent users attempting to book the exact same high-demand concert seats simultaneously. Prevent double-booking.
- **Solution: Authoritative reservation with TTL**
  1. **Hold seats:** In one database transaction, lock the selected seat rows in a stable order. If all are available or have expired holds, write a unique hold ID and expiry to each. Use Redis only for cached availability or admission control, not as the source of truth.
  2. **Authorize payment:** Call the provider outside the seat transaction with an idempotency key. A timeout means the outcome is unknown; reconcile before attempting another authorization.
  3. **Finalize the hold:** In a short transaction, validate the hold ID and expiry against authoritative database time and move the held seats to a payment-pending booking. Require all requested rows to update or roll back:
     ```sql
     UPDATE show_seats SET status = 'BOOKING_PENDING_PAYMENT'
     WHERE show_id = :showId AND seat_id IN (:seatIds)
       AND status = 'HELD' AND hold_id = :holdId
       AND hold_expires_at > clock_timestamp();
     ```
  4. **Capture and recover:** Record a capture intent in the same transaction and process it idempotently. Confirm the booking only after capture succeeds. If the hold expired before finalizing, void the authorization. Release a pending booking only after a definitive capture failure; reconcile unknown outcomes before releasing seats.

---

<a id="74-media--content-delivery"></a>

### 7.4 Media & Content Delivery

#### 1. YouTube / Netflix Video Streaming
- **Problem Statement:** Ingest high-definition video uploads, transcode into multiple resolutions, and deliver globally with minimal buffering.
- **Solution Architecture:**
  - **Upload Pipeline:** Client requests presigned S3 URL; performs chunked resumable upload.
  - **Transcoding Pipeline:** S3 upload triggers an event to Kafka. Distributed transcoding workers (using FFmpeg) execute a Directed Acyclic Graph (DAG) converting raw video into multiple bitrates (4K, 1080p, 720p, 480p) across **HLS** (`.m3u8` master manifest + `.ts` segments) and **MPEG-DASH** formats.
  - **Streaming Delivery:** Player dynamically switches streams based on client network bandwidth (**Adaptive Bitrate Streaming / ABR**). Media segments cached at regional ISP CDN edge points.
```mermaid
flowchart LR
    Creator([Video Creator]) -->|Resumable Chunked Upload| S3[(Raw S3 Bucket)]
    S3 -->|ObjectCreated Event| Kafka[Kafka Event Bus]
    Kafka --> Transcoder[Transcoding Worker DAG]
    Transcoder -->|HLS / DASH 4K, 1080p, 720p| TargetS3[(Processed S3 Bucket)]
    TargetS3 --> CDN[Global CDN Edge Points]
    CDN -->|Adaptive Bitrate Stream| Viewer([Video Viewer App])
```

- **Publish and recover:** Make transcode jobs idempotent by video, profile, and version. Publish a manifest only after its referenced segments are durable. Measure startup time and rebuffering; when an origin or CDN region degrades, prefer a lower rendition or another CDN if available.

#### 2. TinyURL / Pastebin (High-Read Services)
- **Problem Statement:** Shorten URLs and store long-form text pastes with configurable expiry. System is read-heavy (`100:1` read-to-write ratio).
- **Solution:**
  - **64-bit ID Generation:** Twitter Snowflake generates a unique 64-bit integer.
  - **Base62 Encoding:** Seven characters represent about 3.52 trillion values; a positive 63-bit Snowflake ID may need up to 11 characters. For fixed-length aliases, allocate within that smaller space or generate random aliases and retry on a uniqueness conflict. Encoding an incrementing ID does not make a private URL unguessable.
  - **Caching:** Cache top 20% most accessed URLs in Redis; on lookup, return HTTP `302 Found` (preserves analytics tracking) or `301 Moved Permanently` (browser caches redirect).
  - **Pastebin Storage:** Metadata in PostgreSQL/MongoDB; paste payload (`>1 MB`) stored as immutable blob in S3 with presigned read URLs.

---

<a id="75-fintech--core-infrastructure"></a>

### 7.5 FinTech & Core Infrastructure

#### 1. Payment Gateway & Digital Wallet
- **Problem Statement:** Process monetary transfers between user accounts with strict ACID guarantees, zero money loss, and auditability.
- **Key Solutions:**
  - **Double-Entry Bookkeeping:** Money is never created or destroyed. Every transaction consists of balanced debit and credit entries across ledger accounts:
    `total debits = total credits (per transaction, per currency)`
  - **Idempotency Key:** Claim the client key with a uniqueness constraint and persist the payment intent before calling the provider. Send a stable provider idempotency key on retries. If a timeout obscures the result, keep the state pending or unknown until a provider query, webhook, or settlement record resolves it.
  - **Reconciliation Engine:** Asynchronous nightly batch process compares internal ledger transactions against external bank settlement files to detect discrepancies.

```sql
-- Double-Entry Ledger Schema
CREATE TABLE ledger_entries (
    id VARCHAR(36) PRIMARY KEY,
    transaction_id VARCHAR(36) NOT NULL,
    account_id VARCHAR(36) NOT NULL,
    entry_type VARCHAR(10) NOT NULL, -- DEBIT or CREDIT
    amount DECIMAL(15, 2) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

#### 2. Distributed Web Crawler
- **Problem Statement:** Crawl 10 billion web pages, extract content, and feed the search indexer while respecting host politeness.
- **Key Components:**
  - **URL Frontier:** Dual-queue architecture:
    - **Priority Queues:** Rank URLs based on PageRank and update frequency.
    - **Politeness Queues:** Host-based queues enforcing delay between consecutive requests to the same domain (e.g., max 1 req/sec per host).
  - **Deduplication:** Normalize URLs and use a Bloom filter before a durable visited-set lookup. Verify positive hits if dropping uncrawled pages is unacceptable. Document SimHash/MinHash detects near-duplicate page content.
  - **Politeness and scope:** Respect robots.txt, back off on overload, and cap redirects and response size. Keep worker access to internal network destinations disabled for untrusted URLs.
  - **Storage:** Raw HTML saved to S3; parsed text and links pushed to Kafka for search indexing.

#### 3. Search Typeahead (Autocomplete)
- **Problem Statement:** Provide real-time top-5 search completions as the user types, with latency `<50 ms` at 50,000 QPS.
- **Solution:**
  - **Prefix Trie Structure:** Store search phrases in a Trie. To avoid traversing subtrees at runtime, pre-compute and store the **Top-K search phrases directly inside each node**:
    ```text
    Node ('c'): top = ["cars", "cat", "canvas"]
      └── Node ('a'): top = ["cars", "cat", "canvas"]
            └── Node ('r'): top = ["cars"]
    ```
  - **Offline Aggregation:** Log search queries to Kafka; a nightly Apache Spark/Flink job calculates query frequency and rebuilds the serialized Trie snapshots.
  - **Serving Layer:** In-memory Redis cache storing serialized Top-K results for hot prefixes (`prefix:ca -> ["cars", "cat"]`).
  - **Freshness and failures:** Swap versioned snapshots atomically and retain the last good version when a rebuild fails. For trending queries, merge a small streaming overlay. Filter sensitive or low-frequency suggestions and separate results by locale.

#### 4. Distributed Rate Limiter
- **Problem Statement:** Protect downstream services from abuse by limiting users to `N` requests per minute across a distributed cluster of microservices.
- **Solution (Redis Lua Script - Sliding Window Log):**
  The script counts and records requests atomically on one Redis 7+ primary. Use that node's time and a distinct member per admission attempt so multiple requests in one millisecond count separately. For high-cardinality or high-limit workloads, consider a token bucket or an approximate sliding-window counter to bound per-key memory.

```lua
-- Redis Lua Script for Sliding Window Rate Limiting
-- KEYS[1]: rate_limit:user_123
-- ARGV[1]: window_size_in_ms (60000)
-- ARGV[2]: max_requests (100)
-- ARGV[3]: unique admission attempt ID

local key = KEYS[1]
local time = redis.call('TIME')
local now = tonumber(time[1]) * 1000 + math.floor(tonumber(time[2]) / 1000)
local window = tonumber(ARGV[1])
local limit = tonumber(ARGV[2])
local clear_before = now - window

-- 1. Remove expired timestamps outside sliding window
redis.call('ZREMRANGEBYSCORE', key, '-inf', clear_before)

-- 2. Count requests in current window
local current_requests = redis.call('ZCARD', key)

if current_requests < limit then
    -- 3. Add current request timestamp
    redis.call('ZADD', key, now, ARGV[3])
    redis.call('PEXPIRE', key, window)
    return 1 -- Allowed
else
    return 0 -- Rejected (HTTP 429 Too Many Requests)
end
```

- **Regional limits:** One primary gives an authoritative per-key decision but costs a network trip. Distributing a quota budget across regions lowers latency and isolates failures but either leaves capacity stranded or admits some excess during budget reallocation. Redis failover can lose recent admissions if replication is asynchronous.

<a id="distributed-cache"></a>

#### 5. Distributed Cache
- **Problem Statement:** Serve 200,000 lookups/s for a read-heavy product catalog; tolerate brief staleness on browsing, not on checkout. With a 95% hit rate, the store sees about 10,000 lookups/s before retries. A cold cache could expose it to all 200,000.
- **Design:** Expose `Get(key)`, `Set(key, value, ttl)`, and `Delete(key)`. Store durable state in the database, use cache-aside for browsing, and route keys with a versioned consistent-hash ring. Add a small local cache for exceptionally hot, safe-to-stale keys.
- **Writes and membership:** Commit a catalog update to the database and publish a versioned invalidation. A node joining or leaving changes only some assignments; warm frequently used keys gradually rather than migrating all cached entries. If duplicating hot keys, apply the same invalidation/version rule to all copies.
- **Failure path:** Coalesce concurrent fills, cap concurrent database reads, and serve bounded stale values or shed traffic when the cache is unavailable. Monitor hit rate by keyspace, p99 latency, evictions, and origin QPS. Checkout always reads authoritative stock and price.
