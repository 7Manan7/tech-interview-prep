# 🏛️ High-Level Design (HLD) & Distributed Systems Master Guide

A complete, production-grade handbook for cracking System Design interviews at top-tier tech companies (SDE-2, SDE-3, Staff, and Principal Engineer levels).

---

## 📑 Table of Contents

- [Technical glossary](#glossary)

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

<a id="glossary"></a>

## Technical glossary

[Interfaces, measurements, and identifiers](#glossary-1) · [Storage and correctness](#glossary-2) · [Traffic and messaging](#glossary-3) · [Media, location, and crawling](#glossary-4) · [Guide-specific terms](#glossary-5)

<a id="glossary-1"></a>

### Interfaces, measurements, and identifiers

<a id="term-api"></a>

**API and endpoint.** An application programming interface (API) defines how software asks another component to do work. An endpoint is one operation, such as GET /orders/123.

<a id="term-http"></a>

**HTTP, HTTPS, and status codes.** HTTP carries requests and responses. HTTPS protects that traffic in transit. Here 201 means created, 202 accepted for later work, 302 temporary redirect, 404 not found, 409 conflict, 410 gone, 429 rate limited, and 503 temporarily unavailable; 301 is a permanent redirect and 304 means a cached copy is still valid.

<a id="term-url"></a>

**URL, alias, and redirect.** A URL is a resource address. An alias is a second name for that address, and a redirect tells a client where to go using a Location header.

<a id="term-json"></a>

**JSON and schema.** JSON represents objects and values as text. A schema describes names, types, and rules those values must follow.

<a id="term-authentication"></a>

**Authentication and authorization.** Authentication establishes who is asking. Authorization decides whether that identity can perform this operation on this resource.

<a id="term-cursor"></a>

**Cursor, pagination, snapshot, and replay.** A cursor marks a point in a list or event history. Pagination returns it in chunks, a snapshot captures current state, and replay reads later events again.

<a id="term-latency"></a>

**Latency, throughput, p99, QPS, and SLO.** Latency is time per operation; throughput is operations per unit of time, such as queries per second (QPS). If p99 latency is 50 ms, about 99% complete in 50 ms or less. A service-level objective (SLO) sets a measurable target rather than a guarantee for every request.

<a id="term-capacity"></a>

**Peak load, headroom, ingress, and egress.** Peak load is demand during a busy interval; headroom is extra capacity for spikes and failures. Ingress means incoming traffic and egress means outgoing traffic. MB counts bytes; Mb counts bits (one byte is eight bits).

<a id="term-hot-path"></a>

**Hot path, bottleneck, and backpressure.** A hot path runs often or must finish quickly. A bottleneck limits overall capacity; backpressure tells upstream callers to slow down instead of letting work pile up.

<a id="term-base62"></a>

**Base62.** Base62 writes a number using 62 symbols: digits, lowercase letters, and uppercase letters. It shortens the written form of a number but does not hide it.

<a id="term-snowflake"></a>

**Snowflake ID, epoch, timestamp, and sequence.** A Snowflake ID packs elapsed milliseconds since a chosen start time (the epoch), a worker number, and a per-millisecond counter into an integer. It sorts roughly by creation time, not necessarily by the order events happened.

<a id="term-bits"></a>

**Bit layout, int64, and IEEE-754.** A bit layout assigns positions in a binary number to fields. A signed int64 has 64 bits; browser JSON numbers usually become IEEE-754 doubles, which cannot represent all 64-bit integers exactly.

<a id="term-uuid"></a>

**UUIDv7, database sequence, and block allocation.** UUIDv7 is a 128-bit identifier with a time prefix and usually random material. A database sequence hands out increasing values, and block allocation reserves several at once so a caller can issue them locally.

<a id="term-clock"></a>

**Clock rollback, monotonic time, and high-water mark.** A wall clock can move backward after a correction; a monotonic clock measures elapsed time without going backward. A high-water mark records the largest value or range boundary already used or reserved.

<a id="glossary-2"></a>

### Storage and correctness

<a id="term-databases"></a>

**RDBMS, SQL, NoSQL, and key-value store.** A relational database management system (RDBMS) organizes rows into tables and typically exposes SQL. NoSQL groups nonrelational designs; a key-value store finds a value by its key, like a locker by its number.

<a id="term-index"></a>

**Primary key, unique index, and B-tree.** A primary key identifies a record. A unique index prevents duplicate indexed values; a B-tree keeps keys ordered so the database can find a key or scan a range without reading every row.

<a id="term-cassandra"></a>

**Cassandra, HBase, and wide rows.** Cassandra and HBase are distributed databases commonly used for high-volume writes and ordered scans. A wide row or partition holds many related entries under one key; segment large conversations so one group of entries does not grow without bound.

<a id="term-transaction"></a>

**Transaction, commit, rollback, and atomicity.** A transaction groups changes. Committing makes them official, rolling back discards uncommitted changes, and atomicity means the group takes effect all at once or not at all.

<a id="term-authority"></a>

**Source of truth and consistency.** The source of truth is the system whose answer settles a decision. Stronger consistency rules restrict what a reader may see; eventual consistency allows temporary differences but expects copies to converge if updates stop.

<a id="term-read-your-writes"></a>

**Read-your-writes, staleness, and version.** Read-your-writes means you can see an update you just made. A stale result is older than the intended state; a version labels the state so a client or service can reject an older copy.

<a id="term-replication"></a>

**Replication, primary, replica lag, and failover.** Replication copies data to other machines. The primary typically accepts writes, lag measures how far a copy is behind, and failover switches service to a surviving machine or region.

<a id="term-quorum"></a>

**Quorum.** A quorum is the minimum set of replicas needed by a protocol to make a decision. A majority in a five-voter group is three; quorum overlap alone does not guarantee the newest value is returned.

<a id="term-sharding"></a>

**Sharding, partition key, and hot key.** Sharding splits data across groups. The partition key chooses the group; a hot key gets enough traffic to overload its group even if others are idle.

<a id="term-hashing"></a>

**Hash, content hash, and consistent hashing.** A hash maps input to a number or fingerprint; a content hash helps compare bytes without keeping a second copy. Consistent hashing reduces how many keys move when servers join or leave.

<a id="term-cache"></a>

**Cache, hit rate, Redis, and invalidation.** A cache holds a copy for faster access. A hit finds a usable copy, a miss needs the original source, and invalidation marks or removes an old copy. Redis is an in-memory data server often used for shared caches and fast counters.

<a id="term-ttl"></a>

**TTL (time to live).** TTL says how long a value or record remains usable before expiry. A 30-second TTL on availability is like a dated sign: after 30 seconds, check again before trusting it.

<a id="term-idempotency"></a>

**Idempotency and deduplication.** An idempotent operation has the same effect when retried for the same intended action. Deduplication spots repeat IDs; an idempotency key lets the server return the prior outcome instead of applying the effect twice.

<a id="term-locking"></a>

**Optimistic and pessimistic locking.** Optimistic locking updates only if the version you read still matches. Pessimistic locking holds a lock while deciding and writing, so competing writers wait rather than racing and retrying.

<a id="term-leases"></a>

**Lease, distributed lock, and fencing token.** A lease grants temporary permission. A distributed lock coordinates holders across machines; a fencing token is an increasing grant number that the protected system checks to reject older holders.

<a id="term-outbox"></a>

**Transactional outbox and webhook.** An outbox saves an event or work request in the same transaction as a business change, so a later worker can send it even after a crash. A webhook is an HTTP callback another service sends when something changes.

<a id="term-payments"></a>

**Authorization, capture, void, and reconciliation.** A payment authorization reserves funds, capture collects them, and a void cancels an uncaptured authorization. Reconciliation compares local records with the provider's confirmed results when the two may disagree.

<a id="term-two-phase-commit"></a>

**Two-phase commit (2PC) and saga.** 2PC has participants prepare, then follow one commit or abort decision; they may have to wait if that decision is unavailable. A saga uses separate changes and compensating actions, such as refunds; intermediate states can be visible.

<a id="glossary-3"></a>

### Traffic and messaging

<a id="term-token-bucket"></a>

**Token bucket, quota, and burst.** A quota is an allowance. A token bucket adds tokens at a set rate; each request spends one, and the bucket capacity limits the burst it can admit at once.

<a id="term-rate-windows"></a>

**Fixed window, sliding window, and leaky bucket.** A fixed window counts in separate time blocks; a sliding window counts only recent requests regardless of boundaries. A leaky bucket releases buffered work at a set pace.

<a id="term-lua"></a>

**Lua script, Redis INCR, and Redis hash.** Redis can run a Lua script without interleaving other clients' commands on the same server. INCR adds one to a number; a Redis hash stores named fields under a single key.

<a id="term-redis-cluster"></a>

**Redis Cluster and hash slot.** Redis Cluster splits keys among primary nodes using hash slots. A hash tag, the text inside braces in a key, can place related keys in the same slot for one multi-key operation.

<a id="term-failure-policy"></a>

**Fail open, fail closed, retry, and backoff.** Fail open allows an operation when a check is unavailable; fail closed denies it. A retry tries again, and backoff increases the delay to avoid overwhelming a struggling dependency.

<a id="term-websocket"></a>

**WebSocket, SSE, and long polling.** A WebSocket stays open so client and server can both send messages. Server-sent events (SSE) stream in one direction; long polling holds an HTTP request open until an update or timeout.

<a id="term-presence"></a>

**Presence, session, heartbeat, and ACK.** Presence estimates whether a user has an active connection or session. A heartbeat keeps that estimate fresh. An ACK is an acknowledgment of a specific step, such as durable acceptance or device receipt.

<a id="term-streams"></a>

**Kafka, partition, offset, retention, and consumer.** Kafka is a durable event log. Each partition has its own order and offsets (positions); consumers read events, and retention controls how long those events can be replayed.

<a id="term-pubsub"></a>

**Pub/Sub, fan-out, and bounded buffers.** Publish/subscribe sends events to listeners of a channel. Fan-out is sending the same event to multiple recipients; a bounded buffer limits waiting data so a slow recipient cannot consume unlimited memory.

<a id="term-encryption"></a>

**End-to-end encryption (E2EE) and key rotation.** With E2EE, participating devices decrypt messages and the relay server does not. Key rotation replaces keys when policy or membership calls for it; use an established protocol and library.

<a id="glossary-4"></a>

### Media, location, and crawling

<a id="term-s3"></a>

**S3, object storage, multipart upload, and presigned URL.** Object storage saves byte payloads under keys; S3 is an example. Multipart upload sends parts independently for retry, and a presigned URL grants temporary access to a specific operation without giving away account credentials.

<a id="term-cdn"></a>

**CDN, edge, origin, and origin shield.** A content delivery network (CDN) serves copies near users at edge sites. The origin is the source server; an origin shield is a shared cache layer that absorbs repeated misses before they reach it.

<a id="term-video"></a>

**Codec, transcoding, bitrate, rendition, and keyframe.** A codec compresses and decodes media. Transcoding makes another encoded copy or rendition; bitrate measures bits per second, and a keyframe can be decoded without earlier frames.

<a id="term-dag"></a>

**DAG, worker, and autoscaling.** A directed acyclic graph (DAG) connects tasks to their prerequisites without loops. Workers run tasks; autoscaling changes worker count to match demand.

<a id="term-streaming"></a>

**HLS, DASH, CMAF, manifest, and segment.** HLS and DASH describe how to fetch video in short segments using a manifest; DASH calls its manifest an MPD. CMAF is a media packaging format that can let both use the same segments.

<a id="term-abr"></a>

**Adaptive bitrate (ABR), buffer, and rebuffering.** ABR changes video quality based on connection and playback conditions. The buffer holds media already downloaded; rebuffering is a playback pause when that supply runs out.

<a id="term-drm"></a>

**Digital rights management (DRM) and entitlement.** DRM uses supported clients and license services to control access to protected media. Entitlement is the application's decision that a viewer may play that content.

<a id="term-geo"></a>

**Geospatial index, Geohash, S2, H3, and Redis GEO.** A geospatial index finds nearby coordinates without scanning every point. Geohash encodes locations into rectangular cells, S2 uses hierarchical cells on a sphere, H3 uses mostly hexagonal cells, and Redis GEO performs nearby lookups.

<a id="term-dispatch"></a>

**Dispatch, road ETA, and surge pricing.** Dispatch assigns a driver to a rider. Road ETA estimates travel time on actual routes; surge pricing changes prices in response to local demand and available supply.

<a id="term-gps"></a>

**GPS and PostGIS.** GPS estimates a device's coordinates using satellite signals. PostGIS adds geographic data types and spatial queries to PostgreSQL.

<a id="term-watermark"></a>

**Stream watermark and ordering epoch.** Here a watermark is the latest position the server knows is durably processed. An ordering epoch is a numbered period in which one writer or partition owns the ordering, so a new owner can continue without reusing old positions.

<a id="term-operations"></a>

**Load shedding, saturation, and guardrail.** Load shedding rejects some work to keep the rest running. Saturation means a resource is near its limit; a guardrail defines when to stop or change a rollout or experiment.

<a id="term-state-machine"></a>

**State machine and conditional update.** A state machine lists valid changes, such as held → pending payment → confirmed. A conditional update checks a rule such as “version is still 14” as part of the write rather than checking and writing separately.

<a id="term-partitions"></a>

**Network partition and region.** A region is an infrastructure location with its own failure and latency characteristics. A network partition means previously connected groups cannot reliably communicate; it is not the same as a data shard.

<a id="term-control-plane"></a>

**Control plane and critical section.** A control plane configures or grants access to resources; it does not need to run on every request. A critical section is a block only one thread may execute at a time for the same shared state.

<a id="term-testing"></a>

**Load test and matched comparison.** A load test sends realistic traffic to measure capacity and latency under stress. A matched comparison measures outcomes in similar groups to reduce, though not remove, differences unrelated to the change.

<a id="term-admission"></a>

**Admission control and FIFO.** Admission control limits the work allowed into a system, like letting a few people at a time past a door. FIFO means first in, first out, within the queue or partition that promises it.

<a id="term-crawler"></a>

**Crawler, URL frontier, priority queue, and host queue.** A crawler discovers and fetches pages. Its frontier is the work left to do; priority queues rank tasks, and host queues keep requests to one site under a shared schedule.

<a id="term-robots"></a>

**robots.txt and crawl politeness.** A site can publish crawl rules in robots.txt. Politeness also includes pacing requests and backing off when the site is overloaded.

<a id="term-canonical"></a>

**Canonicalization and content deduplication.** Canonicalization normalizes addresses using rules that preserve meaning. Content deduplication recognizes matching content even if it came from different addresses.

<a id="term-bloom"></a>

**Bloom filter and false positive.** A Bloom filter is a compact membership test. A negative means the item is absent from the represented set; a false positive means it says “maybe” for an absent item, so verify positives when coverage matters.

<a id="term-conditional-http"></a>

**ETag and conditional request.** An ETag labels a version of a response. A conditional request asks whether that version changed, allowing a 304 without downloading the body again.

<a id="glossary-5"></a>

### Guide-specific terms

<a id="term-cap"></a>

**CAP, PACELC, and linearizability.** CAP describes the choice between linearizable behavior and successful responses everywhere during a network split. PACELC also asks what latency you trade for consistency when the network works. Linearizability means an operation appears to occur at one instant between its start and finish.

<a id="term-consistency-models"></a>

**Sequential, causal, and eventual consistency.** Sequential consistency preserves each client's operation order in one shared order. Causal consistency preserves cause before effect, while eventual consistency only promises convergence when updates stop.

<a id="term-repair"></a>

**Read repair, hinted handoff, and CRDT.** Read repair updates a stale copy discovered during a read. Hinted handoff temporarily keeps work for an unavailable replica. A conflict-free replicated data type (CRDT) merges concurrent changes under defined rules.

<a id="term-reliability"></a>

**SLI, SLA, error budget, RPO, and RTO.** An SLI is a measured signal and an SLA is a contractual commitment. The error budget is the failures an SLO permits. RPO is tolerable data loss measured in time; RTO is tolerable time to recover.

<a id="term-network"></a>

**TCP, UDP, QUIC, multiplexing, and head-of-line blocking.** TCP delivers an ordered byte stream; UDP sends separate packets without promising arrival or order. QUIC provides independently ordered streams over UDP; multiplexing shares a connection, while head-of-line blocking delays later data behind missing earlier data.

<a id="term-application-protocols"></a>

**REST, gRPC, Protobuf, GraphQL, and OpenAPI.** REST commonly exposes resources over HTTP. gRPC calls named methods using a contract often written in Protocol Buffers, while GraphQL lets clients select fields from a schema. OpenAPI describes an HTTP API so people and tools can use it.

<a id="term-edge"></a>

**DNS, Anycast, L4/L7 load balancing, API gateway, and WAF.** DNS resolves names; Anycast advertises the same address from multiple locations. L4 routes connections, L7 routes requests by application details, and an API gateway applies API rules. A web application firewall (WAF) filters risky HTTP traffic.

<a id="term-identity"></a>

**TLS, mTLS, OAuth, OpenID Connect, and RBAC.** TLS protects traffic in transit; mutual TLS checks both parties' certificates. OAuth delegates access and OpenID Connect adds sign-in identity. Role-based access control (RBAC) grants permission through roles.

<a id="term-storage-engines"></a>

**B+ tree, LSM tree, WAL, SSTable, and compaction.** A B+ tree uses ordered pages; an LSM tree batches writes in memory and flushes sorted immutable files called SSTables. A write-ahead log (WAL) helps recovery. Compaction merges files and discards obsolete records when safe.

<a id="term-indexes"></a>

**Inverted, spatial, and vector indexes.** An inverted index maps search terms to documents. A spatial index speeds up searches for nearby locations, while a vector index finds nearby points in an embedding space that represents characteristics or meaning.

<a id="term-isolation"></a>

**ACID, isolation, and serializable transactions.** ACID refers to atomicity, consistency, isolation, and durability. Isolation governs how transactions see each other; serializable means their result matches some one-at-a-time order, even if transactions really ran concurrently.

<a id="term-eviction"></a>

**LRU, LFU, eviction, and cache stampede.** Eviction removes entries to free space. Least recently used (LRU) favors recent access; least frequently used (LFU) favors repeated access. A stampede happens when many callers miss and all try to refill at once.

<a id="term-delivery"></a>

**At-most-once, at-least-once, and exactly-once processing.** At-most-once may lose work; at-least-once may repeat it. Exactly-once processing must name the boundary within which the effect happens once, such as one database transaction.

<a id="term-dlq"></a>

**Dead-letter queue (DLQ), poison message, and jitter.** A DLQ holds work that cannot be handled normally. A poison message keeps failing for a lasting reason; jitter adds random variation to retry timing so callers do not all return together.

<a id="term-cdc"></a>

**Change data capture (CDC).** CDC reads committed database changes and sends them to other systems. An outbox can use CDC to publish durable events; consumers still need to handle repeats.

<a id="term-consensus"></a>

**Consensus, Raft, Paxos, and leader election.** Consensus lets replicas agree on decisions despite some failures. Raft and Paxos are established protocols for agreement; leader election chooses who may coordinate work under the protocol.

<a id="term-resilience"></a>

**Circuit breaker, bulkhead, and retry budget.** A circuit breaker temporarily stops calls to a failing dependency. A bulkhead isolates resources so one failure does not use everything. A retry budget limits how much additional load retries may create.

<a id="term-telemetry"></a>

**Metrics, logs, traces, spans, and cardinality.** Metrics summarize numbers, logs describe events, and traces connect steps of a request across services. A span measures one step; cardinality is the number of distinct label combinations and can make metrics expensive.

<a id="term-collaboration"></a>

**Operational transformation (OT) and CRDT in editing.** OT adjusts an edit against concurrent edits, such as shifting its position after another insertion. A CRDT uses operation or state merge rules so copies converge after receiving the same changes.

<a id="term-ranking"></a>

**Sorted set, rank, trie, and top-K.** A sorted set orders unique members by score; rank is a member's position. A trie shares the start of words across branches. Top-K means the best K results under a chosen ranking rule.

<a id="term-ledger"></a>

**Double-entry ledger, settlement, and reversal.** A double-entry ledger records balanced debit and credit entries per currency. Settlement is final movement of funds at a provider; a reversal adds entries that undo the economic effect without deleting history.

<a id="term-many"></a>

**WebRTC, APNs, FCM, and SMS.** WebRTC carries interactive audio, video, or data. APNs and FCM deliver push messages to supported devices; SMS is text delivery over mobile networks.

<a id="term-geo-extensions"></a>

**Quadtree, H3, S2, and Dijkstra's algorithm.** A quadtree recursively splits a map into four parts; H3 and S2 organize geographic cells. Dijkstra's algorithm finds shortest routes on a graph with nonnegative costs.

<a id="term-search-analytics"></a>

**PageRank, SimHash, MinHash, Spark, and Flink.** PageRank estimates importance from links; SimHash and MinHash help estimate similarity under different models. Spark and Flink process data across workers; the exact choice depends on batch and streaming needs.

<a id="term-vendor-examples"></a>

**Named tools in this guide.** PostgreSQL and MySQL are relational stores; DynamoDB and Redis can serve key-based access. Elasticsearch and Solr serve search, Kafka and Kinesis retain streams, and RabbitMQ and SQS distribute queued work. Prometheus, OpenTelemetry, Jaeger, and OpenSearch are examples for metrics, instrumentation, tracing, and searchable logs.

<a id="term-transport-details"></a>

**ACK, 0-RTT, HTTP versions, and connection draining.** An ACK confirms receipt or processing at a named layer; it need not mean a business action succeeded. 0-RTT lets a returning connection send early data under replay restrictions. HTTP versions change transport and framing; draining stops sending new work to a retiring backend.

<a id="term-setup"></a>

**HLD, functional requirements, non-functional requirements, and invariant.** High-level design (HLD) describes components, interactions, and guarantees rather than implementation details. Functional requirements say what users can do; non-functional requirements say how well it must work. An invariant is a rule that must stay true, such as one buyer per seat.

<a id="term-network-routing"></a>

**Region, availability zone, routing, and health check.** A region groups nearby hosting locations; a zone is a location designed to fail independently. Routing selects a destination, and a health check helps decide whether that destination should get traffic.

<a id="term-split-brain"></a>

**Network partition, split brain, vector clock, and last-write-wins.** A network partition divides nodes that cannot communicate. Split brain happens when separated nodes both act as the authority. Vector clocks track relative versions across writers; last-write-wins selects one version by an agreed order and may discard another write.

<a id="term-capacity-model"></a>

**DAU, concurrency, and Little's law.** Daily active users (DAU) counts distinct users active each day. Concurrency counts work active at once. In steady state, the average number active equals arrival rate times average time in the system.

<a id="term-http-contract"></a>

**ETag, HTTP headers, cookies, and 301 versus 302.** Headers carry request or response metadata; cookies are state a browser sends under matching rules. An ETag labels a representation so a client can check whether its copy changed. A 301 signals a permanent redirect; 302 signals a temporary one, and caching still depends on policy.

<a id="term-access-policy"></a>

**Least privilege, tenant isolation, token claims, and audit log.** Least privilege grants only needed actions. Tenant isolation keeps one customer's data invisible to others. Token claims describe facts such as issuer and audience; an audit log records security-relevant actions.

<a id="term-lb-policy"></a>

**Round robin, least connections, and sticky session.** Round robin rotates through destinations. Least connections favors destinations with fewer open connections, which may not match active work. A sticky session sends related requests to the same destination.

<a id="term-memtable"></a>

**MemTable, skip list, and red-black tree.** A MemTable keeps writes in a sorted in-memory structure before they reach disk files. A skip list uses layered shortcuts for lookup. A red-black tree uses balancing rules to keep its paths short.

<a id="term-amplification"></a>

**Read, write, and space amplification.** Amplification measures how much extra work or space the engine uses beyond the logical request. For example, writing one record can cause several disk writes during compaction.

<a id="term-vector-methods"></a>

**HNSW, IVF, and embedding.** An embedding represents an item as numbers so nearby representations may have similar meaning. HNSW searches through connected graph layers. An inverted file index (IVF) narrows the search to selected clusters.

<a id="term-data-views"></a>

**Secondary index, materialized view, and projection.** A secondary index finds rows by an alternate key. A materialized view stores a prepared result. A projection is a read-friendly representation computed from source data or events.

<a id="term-cache-patterns"></a>

**Cache-aside, read-through, write-through, and write-behind.** With cache-aside the application loads misses; with read-through the cache handles loading. Write-through updates backing storage during the write path; write-behind buffers that work for later and needs explicit durability.

<a id="term-cache-failures"></a>

**Cache penetration, breakdown, negative caching, and request coalescing.** Penetration is repeated storage work for missing keys; breakdown is a burst when a hot entry expires. Negative caching briefly remembers missing values. Coalescing lets multiple callers share one refill.

<a id="term-queue-terms"></a>

**Visibility timeout, consumer lag, and retention.** A visibility timeout temporarily hides an in-progress queue item before another worker may retry it. Consumer lag measures how far processing trails input; retention is how long the broker keeps events.

<a id="term-latency-controls"></a>

**Deadline, timeout, exponential backoff, and load shedding.** A deadline is the latest time a caller can wait; a timeout is a limit on an individual wait. Exponential backoff grows the retry delay between attempts. Load shedding refuses work so admitted work can still complete.

<a id="term-coordination-terms"></a>

**Term, prepared transaction, and compensation.** A consensus term labels a leadership period. A prepared transaction has promised that it can commit if instructed, but it cannot yet publish the change. Compensation is a new action that offsets an earlier business action.

<a id="term-queues-and-push"></a>

**Fan-out, notification intent, and OTP.** Fan-out sends one event to many destinations. A notification intent records why a message should be sent and to whom. A one-time password (OTP) is valid for a short time or one use.

<a id="term-media-pipeline"></a>

**FFmpeg, manifest, segment, rendition, and bitrate.** FFmpeg is a tool for processing media. A rendition is one encoded version; a segment is a small part listed in a manifest. Bitrate is how many bits are needed per second.

<a id="term-locality"></a>

**Graph, road ETA, and surge pricing.** A graph connects nodes with edges, such as road junctions and segments. ETA estimates arrival time. Surge pricing adjusts the quote in response to demand and available drivers.

<a id="term-observability-tools"></a>

**Trace context, structured logging, and saturation.** Trace context carries request identifiers from one service to the next. Structured logs keep named fields that a tool can search. Saturation measures how much a resource is at its limit, including waiting work.

<a id="term-operations-more"></a>

**Batch job, streaming overlay, immutable version, and tombstone.** A batch job processes a collected input together; an overlay adds newer results to a stable base. An immutable version is not edited in place. A tombstone marks something deleted so an older copy does not bring it back.

<a id="term-redis-commands"></a>

**Redis GEO and sorted-set commands.** Redis GEO stores coordinates and retrieves nearby members. ZINCRBY adds to a score; ZREVRANGE returns entries in descending order, and ZREVRANK reports a member's position in that order.

<a id="term-formats"></a>

**ASCII, UTF-8, decimal units, and GiB.** ASCII is a small character set; UTF-8 can encode the wider Unicode character set. Decimal GB is one billion bytes, while GiB is 1,073,741,824 bytes.

<a id="term-release"></a>

**Cold start, warmup, canary, and cutover.** A cold start begins without useful cached state; warmup builds that state before full load. A canary serves a small share first to test a change. Cutover switches the active route or owner.

---

<a id="1-distributed-systems-fundamentals--trade-offs"></a>

# 1. Distributed Systems Fundamentals & Trade-Offs

<a id="11-cap-and-pacelc-theorems"></a>

### 1.1 CAP and PACELC Theorems

#### The CAP Theorem
In an asynchronous network prone to node or link failures, a distributed data store can guarantee at most **two out of three** properties:
- **Consistency ([Linearizability](#term-cap)):** Every read receives the most recent write or an error.
- **Availability:** Every non-failing node returns a non-error response for every request (without guarantee of containing the latest write).
- **Partition Tolerance:** The system continues operating despite dropped or delayed network packets between partitions.

> [!IMPORTANT]
> During a [network partition](#term-partitions), an operation cannot guarantee both linearizable consistency and a successful response from every non-failing node. A [quorum](#term-quorum)-based operation may reject requests on the minority side; an availability-first operation may serve stale state or accept updates that need [reconciliation](#term-payments).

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
[CAP](#term-cap) only explains behavior **during a partition**. [PACELC](#term-cap) extends CAP to describe behavior **during normal operation**:
- **If Partition (`P`):** Trade-off between **Availability (`A`)** and **Consistency (`C`)**.
- **Else (`E`):** Trade-off between **[Latency](#term-latency) (`L`)** and **Consistency (`C`)**.

| System Classification | Description | Typical Examples |
|---|---|---|
| **PC/EC** | Consistent on partition; Consistent on normal operation (sacrifices latency for multi-replica sync). | Google Spanner, [HBase](#term-cassandra), Bigtable |
| **PA/EL** | Available on partition; Prefers low latency on normal operation (asynchronous [replication](#term-replication)). | Apache [Cassandra](#term-cassandra), Amazon DynamoDB, CouchDB |
| **PA/EC** | Available on partition; favors consistency when replicas can communicate. | A service that synchronously coordinates writes when healthy but queues local updates during partitions |
| **PC/EL** | Rejects operations that cannot be made safe during a partition; optimizes latency on other paths. | A quorum-backed primary that rejects unsafe writes but serves configured low-latency replica reads when healthy |

Classify the **operation and configuration**, not the product name alone. A database can reject a majority write on an isolated replica while still serving a stale local read. CAP availability is not an uptime percentage, and CAP consistency is not the “C” in [ACID](#term-isolation).

**Why this approach.** Keep the [invariant](#term-setup) where it is enforced; choose partition behavior per operation.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Majority-controlled booking | Avoids duplicate seat ownership | Minority cannot confirm | Irreversible writes |
| Local feed reads | Remain useful during splits | May miss updates | Derived data |

**Walk-through.** Split five voters into three and two. Try a write on each side, then heal the split. The minority must not acknowledge a conflicting booking.

---

<a id="12-consistency-models--quorum-tunings"></a>

### 1.2 Consistency Models & Quorum Tunings

#### Spectrum of Consistency Models
1. **Linearizability:** Each operation appears to take effect at one instant between invocation and completion. A read started after a completed write returns that value or a later one. This differs from [transaction](#term-transaction) isolation, which governs interactions between multi-operation transactions.
2. **[Sequential Consistency](#term-consistency-models):** All operations take effect in some sequential order that is seen identically by all processes, preserving per-process program order.
3. **Causal Consistency:** Operations that are causally related must be seen in the same order; concurrent independent operations can be observed in different orders.
4. **Eventual Consistency:** In the absence of new updates, replicas eventually converge; this alone gives no bound on staleness.
5. **Session Guarantees:** [Read-your-writes](#term-read-your-writes) lets a user see changes they just made; monotonic reads prevent their view from moving backward. Route the session to the primary or pass a minimum version and wait for a replica to catch up.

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
- **[Read Repair](#term-repair):** When a read observes differing versions, the coordinator uses the store's conflict-resolution rule and may update stale replicas. Whether repair happens on the request path or asynchronously is implementation-specific.
- **[Hinted Handoff](#term-repair):** If a replica node is unreachable during a write, the coordinator stores a temporary "hint" locally and delivers the write once the target node recovers.

**Why this approach.** Use the weakest read guarantee that still meets the user's expectation.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Leader or verified quorum read | Can enforce current-state reads with the right protocol | Coordination increases latency | Balances and claims |
| Session version | Preserves read-your-writes for one client | Other clients may see older data | Profile edits |

**Walk-through.** With N=3, R=2 and W=2 overlap by at least one. Verify conflict and incomplete-write rules before calling this linearizable.

---

<a id="13-availability-slas--fault-tolerance"></a>

### 1.3 Availability, SLAs & Fault Tolerance

#### Calculating Uptime ("Nines")
| Availability | Downtime per Year | Downtime per Month | Target Workload |
|---|---|---|---|
| **99% ("Two Nines")** | 3.65 days | 7.30 hours | Batch jobs, non-critical internal tools |
| **99.9% ("Three Nines")** | 8.76 hours | 43.8 minutes | Standard web APIs, e-commerce backends |
| **99.99% ("Four Nines")** | 52.6 minutes | 4.38 minutes | Financial transactions, cloud platform control planes |
| **99.999% ("Five Nines")** | 5.26 minutes | 26.3 seconds | Telecoms, critical healthcare, global [DNS](#term-edge) roots |

The monthly column uses one-twelfth of a 365-day year.

#### High Availability Topologies
- **Active-Passive ([Failover](#term-replication)):** Primary processes all traffic; Standby receives replication stream. On primary [heartbeat](#term-presence) failure, standby is promoted via automated virtual IP / DNS failover.
- **Active-Active (Multi-Master):** Both instances accept reads and writes concurrently. Requires conflict resolution strategies ([Last-Write-Wins](#term-split-brain), [Vector Clocks](#term-split-brain), or CRDTs).
- **Split-Brain Prevention:** A [consensus](#term-consensus) protocol uses a strict majority (half the voters rounded down, plus one) for elections and commits so two disjoint groups cannot both make progress. Odd voter counts are efficient, not a correctness requirement. Fence former leaders if they can write to an external system.
- **[SLI](#term-reliability) / [SLO](#term-latency) / [SLA](#term-reliability):** An SLI measures something users experience (e.g., successful requests divided by eligible requests); an SLO sets a target (99.9% over 30 days); an SLA defines contractual consequences. A 99.9% SLO allows 0.1% bad requests; use how quickly that budget is spent to guide paging and release decisions.
- **Disaster Recovery:** [RPO](#term-reliability) is the maximum tolerable data loss measured in time; [RTO](#term-reliability) is the maximum tolerable recovery time. Replicas help with node loss but can copy bad writes or deletions. Test point-in-time restores and region failover, including whether the surviving region has enough capacity.

**Why this approach.** Set targets from visible failures, then design recovery separately from replication.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Standby with tested promotion | Simple ownership | Recovery time and potential replication loss | Critical writes |
| Active-active serving | Fast local routing | Conflicts and higher operating cost | Read-heavy or mergeable state |

**Walk-through.** A 99.9% request SLO allows 1,000 failures per million. Test restoring a backup as well as promoting a replica; they solve different problems.

---

<a id="14-back-of-the-envelope-estimation-framework"></a>

### 1.4 Back-of-the-Envelope Estimation Framework

In an interview, execute capacity estimations in **under 3 minutes** using standard rounding:

#### Quick Conversion Cheat Sheet
- One day is 86,400 seconds; round to 100,000 for quick estimates.
- 1 million requests/day is about 10 [QPS](#term-latency) with that rounding.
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
4. **Memory / [Cache](#term-cache) RAM:**
   - Estimate distinct hot objects in the [retention](#term-queue-terms) window, not total bytes read. Multiply by average cached size, then account for key overhead, replicas, and [headroom](#term-capacity). Validate the hit rate against a traffic sample.

#### 🎯 Worked Example: Photo Sharing Service (100M DAU)
- **Assumptions:** 100M [DAU](#term-capacity-model), each user views 20 photos/day, uploads 1 photo/day (average photo size = 200 KB, metadata = 500 bytes).
1. **Traffic:**
   - Write QPS: `100M × 1 / 100,000 ≈ 1,000 write QPS` (Peak = `2,000`).
   - Read QPS: `100M × 20 / 100,000 ≈ 20,000 read QPS` (Peak = `50,000`).
2. **Bandwidth:**
   - [Ingress](#term-capacity): `1,000 × 200 KB = 200 MB/s`.
   - [Egress](#term-capacity): `20,000 × 200 KB = 4 GB/s` (32 Gbps before [CDN](#term-cdn) offload).
3. **Storage (5 Years):**
   - Daily Photos: `100M × 200 KB = 20 TB/day`.
   - 5-Year Photos: `20 TB × 2,000 = 40 PB` in [object storage](#term-s3).
   - 5-Year Metadata: `100M × 500 B × 2,000 = 100 TB` in the database.
4. **Cache RAM:**
   - With a measured 95% CDN byte hit rate, the origin serves about 200 MB/s of the 4 GB/s average egress, before overhead. If the metadata cache holds 10M distinct hot entries at 500 bytes each, budget 5 GB of raw values per copy plus key and runtime overhead. Cache the photo bytes at the CDN rather than in the metadata cache.
   - **[Concurrency](#term-capacity-model):** 50,000 requests/s at 200 ms mean service time implies about 10,000 in-flight requests in steady state. Persistent connections need a separate estimate based on concurrent online users.

**Why this approach.** Estimate with units and pick the [bottleneck](#term-hot-path) the estimate exposes.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Peak traffic estimate | Sizes the [hot path](#term-hot-path) | Assumed peak multiplier can be wrong | Serving capacity |
| Working-set estimate | Sizes a cache from distinct objects | Needs access data | Memory budgeting |

**Walk-through.** At 2,000 requests/s and 150 ms average service time, expect 300 in flight in steady state. Confirm capacity with a [load test](#term-testing).

---

<a id="15-hld-interview-framework"></a>

### 1.5 HLD Interview Framework & Scaling Decisions

1. **Scope the system:** Clarify actors, top two or three use cases, read/write ratio, and what is out of scope. State invariants and targets: “never confirm two buyers for one seat”; “95% of availability reads complete within 200 ms.”
2. **Estimate what changes the design:** Size peak QPS, storage and retention, bandwidth, or concurrent sockets. State assumptions and identify which limit will be reached first.
3. **Define the [API](#term-api) and data:** Sketch two or three endpoints, key access patterns, ownership of authoritative state, and where you need ordering or [idempotency](#term-idempotency).
4. **Draw the simplest viable architecture:** Start with a service and database when they suffice. Trace a read and a write end to end before adding queues, cache, shards, or regions.
5. **Deep-dive on the bottleneck:** Walk through a [timeout](#term-latency-controls) after commit, a dependency outage, and a [hot key](#term-sharding). Specify what users see and how operators detect and recover from the failure.

| Scaling lever | Use when | What to watch |
|---|---|---|
| **Vertical scaling** | A node needs more CPU, memory, or I/O and still has upgrade headroom | Cost, node limits, downtime during changes |
| **Horizontal application scaling** | Requests can run independently across replicas | Move sessions out of individual instances when possible; autoscale on demand or queue age and leave headroom for startup time |
| **Read replicas / cache** | Reads dominate and can tolerate some staleness | [Replica lag](#term-replication), cache misses under failover, session guarantees |
| **Partitioning / asynchronous work** | A single writer is saturated or heavy work need not block the response | Hot partitions, cross-shard operations, queue delay, and a status API for asynchronous work |

**Why this approach.** Start with the simplest design that satisfies the requirements, then add capacity at measured limits.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Scale up | Few moving parts | One host has a ceiling | Early or moderate load |
| Scale out | Handles more independent work | Coordination and skew | Parallel requests |

**Walk-through.** Trace one read and one write; then remove a node and identify the first resource that stops meeting its target.

**Section interview follow-ups**

1. **Can a minority serve anything?** Yes, it can serve stale or immutable information if the API says so. It should not confirm a write requiring majority agreement.
2. **Can read-your-writes survive switching regions?** Carry a version with the session. Wait for that version in the new region or route the request to a copy that has it.
3. **Does quorum overlap stop stale reads?** Not by itself. The protocol must also order writes, handle partial successes, and decide which version a read returns.
4. **What if the SLO looks healthy during a partial outage?** Break it down by operation and region. Aggregate success can hide a complete outage for a smaller group.
5. **Is replication a backup?** No. Replicas may copy an accidental deletion. Keep recoverable versions and exercise a restore.
6. **What number should I estimate first?** Start with the number that changes the design. For media it may be bandwidth; for chat it may be simultaneous connections.
7. **Can I size from average traffic alone?** No. Estimate peak arrival, [fan-out](#term-queues-and-push), and capacity during a failure; state uncertain assumptions and measure.
8. **When should I shard on day one?** Only if a plausible workload exceeds what a simpler design can handle. A premature shard key is hard to unwind.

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

- **[HTTP](#term-http)/1.1:** Persistent [TCP](#term-network) connections with pipelining, but suffers from Head-of-Line (HoL) blocking at the HTTP request level.
- **HTTP/2:** Single TCP connection multiplexes multiple streams simultaneously using binary framing. However, if one packet drops at the TCP level, **all streams stall** (TCP-level HoL blocking).
- **HTTP/3 ([QUIC](#term-network)):** Replaces TCP with QUIC over [UDP](#term-network). Loss delays streams whose data was in the lost packet rather than blocking unrelated streams at the transport layer. Congestion control still affects the connection. Use replay-safe operations for [0-RTT](#term-transport-details) requests.

**Why this approach.** Pick transport based on concurrent streams, client support, and network conditions.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| HTTP/2 over TCP | Broad support and [multiplexing](#term-network) | Loss can delay many streams | Internal RPC or stable links |
| HTTP/3 over QUIC | Independent stream recovery | UDP reachability and operational overhead | Mobile or lossy client links |

**Walk-through.** Compare protocol results under packet loss as well as a clean network. Keep fallback when clients cannot reach UDP.

---

<a id="22-api-paradigms"></a>

### 2.2 API Paradigms

| Metric | [REST](#term-application-protocols) (HTTP/JSON) | [gRPC](#term-application-protocols) (HTTP/2 / [Protobuf](#term-application-protocols)) | [GraphQL](#term-application-protocols) |
|---|---|---|---|
| **Data Format** | [JSON](#term-json) (Text) | Protocol Buffers (Compact Binary) | JSON (Text) |
| **Network Efficiency** | Moderate (verbose [headers](#term-http-contract), strings) | Extremely High (binary serialization, compressed) | High (eliminates over/under-fetching) |
| **Streaming** | Request/Response (unidirectional) | Bi-directional streaming native | Subscriptions (over [WebSockets](#term-websocket)) |
| **Typing** | Optional [OpenAPI](#term-application-protocols) / Swagger | Strict Contract (`.proto` [schema](#term-json)) | Strict Schema (SDL) |
| **Best Used For** | Public client-facing APIs, Web CRUD | Internal microservice-to-microservice RPC | Complex mobile frontends querying nested graphs |

- **[Pagination](#term-cursor):** On large or frequently changing lists, use an opaque [cursor](#term-cursor) based on a stable sort key and unique tie-breaker (e.g., creation time and ID). Offset pagination is simple for small lists but may skip or repeat items when rows change.
- **Retry contract:** For operations such as creating a payment, scope the idempotency key to the caller and operation; store the request fingerprint and result atomically with the operation or its durable intent. Reuse with a different payload should fail. Define key retention and what to return while the first attempt is still running.
- **Evolution and cost:** Prefer additive changes; do not reuse Protobuf field numbers. Bound GraphQL query depth or cost and batch resolver lookups to avoid one database query per item.

**Why this approach.** Use resource APIs by default and introduce alternatives for a concrete access pattern.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| REST | Easy client tooling and HTTP caching | Several calls may assemble a screen | Public resource APIs |
| gRPC or GraphQL | Typed internal calls or flexible client field selection | More contract or query-cost management | Internal RPC or varied clients |

**Walk-through.** For a retryable create, store the result and request identity together. The same key with a different payload should conflict.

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

- **Use [SSE](#term-websocket):** Stock tickers, live sports scores, flight arrival boards (one-way server-to-client updates).
- **Use WebSockets:** Chat messaging, multiplayer games, collaborative editing (two-way low-latency messaging).
- **Use [WebRTC](#term-many):** 1-on-1 video calls, voice chat, peer-to-peer file sharing.
- **Connection lifecycle:** SSE and WebSockets need reconnect, heartbeat, idle-timeout, and slow-consumer policies. Use a last-seen event ID or [sequence](#term-snowflake) number to [replay](#term-cursor) missed events; send a fresh [snapshot](#term-cursor) if the replay window has expired.

**Why this approach.** Use a persistent connection only when update frequency or interactive latency justifies it.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| SSE | Simple one-way updates and [resumable](#term-operations) IDs | Writes need another request path | Progress feeds |
| [WebSocket](#term-websocket) | Two-way flow over one connection | Requires socket state and slow-client policy | Chat and collaboration |

**Walk-through.** Disconnect a client during updates. Resume from its last saved event; if retention expired, send a snapshot.

---

<a id="24-edge-routing--load-balancing"></a>

### 2.4 Edge Routing & Load Balancing

#### Layer 4 vs. Layer 7 Load Balancer
- **[L4](#term-edge) Load Balancer (Transport Level - IP & Port):**
  - Examines TCP/UDP headers without decrypting or parsing payloads.
  - Lower per-request inspection overhead than [L7](#term-edge); benchmark connection churn and [TLS](#term-identity) handling for the actual workload. Examples: AWS NLB, Linux Virtual Server (IPVS), HAProxy in TCP mode.
- **L7 Load Balancer (Application Level - HTTP/HTTPS):**
  - Terminates TLS, inspects HTTP paths, headers, [cookies](#term-http-contract), and tokens.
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

- **Routing policy:** [Round robin](#term-lb-policy) works for similar backends and requests. [Least connections](#term-lb-policy) can help when connection duration varies; [consistent hashing](#term-hashing) can improve locality but concentrate hot tenants. Readiness checks and [connection draining](#term-transport-details) keep traffic off unready or retiring instances. DNS steering is coarse because resolvers cache answers.
- **CDN policy:** Give immutable, versioned assets long TTLs. Use explicit cache keys and shorter TTLs or purge for mutable content. Keep personalized or authenticated responses out of shared caches unless the cache policy correctly isolates viewers. An origin shield can reduce duplicate cache misses across edge locations.

**Why this approach.** Separate edge routing, caching, and application [authorization](#term-authentication) so their failures are understandable.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| L4 routing | Low inspection overhead | Cannot route by HTTP path | Connection forwarding |
| L7 routing with CDN | Request rules and cacheable edge responses | Extra policy and TLS handling | Public HTTP APIs and media |

**Walk-through.** Warm a CDN, fail one origin, and check that only safe cached resources remain accessible. Private responses must still pass authorization.

---

<a id="25-security-and-access-control"></a>

### 2.5 Security, Authentication & Authorization

- **[Authentication](#term-authentication) (Who are you?):** Use [OpenID Connect](#term-identity) for user sign-in and short-lived [OAuth](#term-identity) access tokens for delegated API access. Validate token signature, issuer, audience, and expiry. Use workload identity or mutual TLS between services; do not forward end-user credentials to every downstream service by default.
- **Authorization (What may you do?):** Apply [least privilege](#term-access-policy) and deny by default. [RBAC](#term-identity) assigns rights by role; attribute-based policies can enforce ownership or tenant boundaries. For `GET /orders/{id}`, validate the caller’s right to that specific order, not just their right to call the [endpoint](#term-api). Enforce this where the data is accessed, even behind a gateway.
- **Data protection:** Encrypt in transit and at rest, manage and rotate keys separately from application code, and define retention and deletion for sensitive fields. Redact secrets and personal data from logs and traces. Keep an access audit trail for sensitive actions.
- **Abuse and failure:** Limit request and payload sizes, apply per-tenant quotas, and audit denied requests. Fail closed for sensitive writes if policy cannot be verified; define explicitly whether public reads can continue.

**Why this approach.** Use a standard sign-in flow and check rights at the resource boundary.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| OIDC plus scoped tokens | Standard sign-in and delegated access | Token lifetime and validation need care | User-facing APIs |
| Server-side session | Easy immediate revocation | Requires session storage and lookup | First-party applications |

**Walk-through.** Test two authenticated tenants requesting the same object ID. The service checks object ownership, not merely whether both have valid tokens.

**Section interview follow-ups**

1. **Why keep HTTP fallback?** Some client networks block UDP. Fall back to an available HTTP transport and monitor the effect on latency, rather than excluding those clients.
2. **Does HTTP retry make POST safe?** No. A timeout could hide a successful create. Use a client operation ID and persist its result atomically.
3. **How do you paginate mutable results?** Use an ordered cursor with a unique tie-breaker. If the product needs a stable snapshot, carry a snapshot identifier instead of pretending ordinary paging is stable.
4. **When is polling enough?** When delays of one poll interval are acceptable and clients are few. Back off idle clients and use conditional reads to avoid sending unchanged bodies.
5. **What if a socket cannot keep up?** Bound its queue. Coalesce replaceable updates; disconnect and resume from a saved position for durable events.
6. **May a CDN cache an authenticated response?** Only with an explicit safe policy. Private responses normally bypass shared caches because a missing identity dimension can reveal another user's data.
7. **Why not authenticate only at the gateway?** The gateway knows identity, but the service knows object ownership. Enforce resource permissions in the service as well.
8. **How do you rotate signing keys without downtime?** Publish the new verification key before use and keep the old one until issued tokens expire. Test refresh when a verifier sees an unknown key ID.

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

- **Start with access patterns and invariants:** If checkout needs uniqueness, multi-row transactions, and flexible joins, start with a relational database. If nearly all access is by a known [partition key](#term-sharding) at high volume, a [key-value](#term-databases) or wide-column model can scale well, but changing queries may require denormalized projections and backfills.
- **Secondary indexes:** Design them for queries you actually serve. An index on `(tenant_id, created_at, id)` supports a per-tenant ordered history and cursor pagination. Each additional index uses space and adds work to writes. Check query plans and measure selectivity before and after adding one.
- **Isolation:** Read committed prevents dirty reads but can observe changes across statements. [Serializable](#term-isolation) protects invariants expressed across concurrent transactions, but applications must retry serialization failures. For a single-row invariant, a conditional write such as “decrement only if stock is positive” may be simpler.

**Why this approach.** Choose storage from query shape and invariants, not approximate user count.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| [SQL](#term-databases) with transactions | Relations and constraints close to the data | Cross-node growth can take work | Orders and accounting |
| Partitioned key-value | Predictable key lookup scaling | New query shapes may require new data copies | High-volume key access |

**Walk-through.** For tenant history, design an index on tenant and ordered [timestamp](#term-snowflake) with an ID tie-breaker. Confirm the actual query uses it.

---

<a id="32-storage-engine-internals"></a>

### 3.2 Storage Engine Internals

#### B+ Tree (Read-Optimized Engines - PostgreSQL, MySQL InnoDB)
- **Structure:** Balanced `M`-way search tree stored on disk in fixed-size blocks (pages, e.g., 16 KB).
- **Properties:** Leaf nodes are at the same depth and linked for ordered scans. Point lookups visit a logarithmic number of pages; high fan-out keeps the tree shallow.
- **Write Cost:** Updating a row requires finding its leaf page and performing an in-place write. May trigger disk page splits, making random writes heavy on disk I/O.

#### LSM Tree (Log-Structured Merge Tree - Write-Optimized Engines: Cassandra, RocksDB)
- **Structure:**
  1. **[MemTable](#term-memtable):** In-memory sorted write buffer (backed by a [Red-Black tree](#term-memtable) or [SkipList](#term-memtable)). All `INSERT` and `UPDATE` operations write here, along with an append-only Write-Ahead Log ([WAL](#term-storage-engines)) on disk for durability.
  2. **SSTables (Sorted String Tables):** When MemTable fills, it is flushed to disk as an immutable [SSTable](#term-storage-engines) file sorted by key.
  3. **[Bloom Filters](#term-bloom):** A negative result rules out a key in the indexed set; a positive result may be false and needs a lookup. Size the filter for the expected key count and target false-positive rate. For a changing dataset, keep the filter current before treating a negative as authoritative.
  4. **[Compaction](#term-storage-engines):** Background threads merge SSTables and discard obsolete values. Drop a [tombstone](#term-operations-more) only when doing so cannot expose an older value again.
- **Trade-off:** High write [throughput](#term-latency) without random disk I/O, at the cost of [read amplification](#term-amplification) (must check MemTable + multiple SSTables) and [write amplification](#term-amplification) during compaction.

**Why this approach.** Pick an engine around its read, write, and maintenance costs.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| B+ tree | Efficient point lookups and sorted ranges | Page splits and random writes | Mixed read workloads |
| LSM tree | Batched sequential writes | Compaction and read amplification | Write-heavy ingestion |

**Walk-through.** Test while compaction runs, not just after it ends. A fast average can hide a saturated disk and high [p99](#term-latency).

---

<a id="33-replication--sharding-strategies"></a>

### 3.3 Replication & Sharding Strategies

#### Replication Models
1. **Single-Leader (Primary-Replica):** All writes go to Leader; Leader replicates to Read Replicas. Stale read risk if replication lag occurs.
2. **Multi-Leader (Active-Active):** Multiple regions accept writes. Requires conflict resolution (CRDTs or Last-Write-Wins).
3. **Leaderless (Dynamo-Style):** Any replica may coordinate reads and writes. The read and write acknowledgement counts are configurable; choose overlapping sets when the protocol requires overlap.

#### Sharding Techniques & Hot Key Mitigation
- **Range-Based [Sharding](#term-sharding):** Shard keys split by contiguous intervals. Easy range queries, but causes hot spots if data is sequentially incrementing.
- **Hash-Based Sharding:** `ShardID = hash(key) mod N`. Distributes traffic uniformly, but breaks range scans.
- **Hot Key Salt Mitigation:** For append-only events or mergeable counters, append a bucket to the key:
  `salted_key = userId + "_" + random(1, 20)`
  Writes spread across 20 logical buckets; readers query the buckets and aggregate. Use a stable event-to-bucket hash when retries must route to the same place. Salting is not a fix for a single record with a strict atomic invariant; consider serializing those writes or replicating/caching hot reads instead.
- **Replication vs. partitioning:** Replicas copy the same data for read scale and fault tolerance. Partitions split data and load. Synchronous cross-zone writes trade latency for a smaller failover loss window; asynchronous replicas may lag or lose acknowledged writes on promotion.
- **Resharding:** Backfill into the new partitions, stream changes until caught up, verify counts and versions, then switch a versioned routing map. Fence stale writers at [cutover](#term-release) and define a [rollback](#term-transaction) plan. Prefer a key that keeps frequent joins or transactions within one shard.

**Why this approach.** Replicate for copies; shard to divide work. They solve different problems.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Hash partitioning | Spreads different keys | Range scans [span](#term-telemetry) shards; one hot key stays hot | Uniform point queries |
| Range partitioning | Efficient range reads | Sequential writes can concentrate | Time-range scans with balancing |

**Walk-through.** Copy old rows to new shards, apply intervening changes, then switch routing only after comparing versions. Fence old writers at cutover.

---

<a id="34-specialized-indexing"></a>

### 3.4 Specialized Indexing

| Index Type | Engine | Mechanism | Ideal Use Case |
|---|---|---|---|
| **[Inverted Index](#term-indexes)** | Elasticsearch, Solr | Maps terms to a posting list of Document IDs | Full-text search, autocomplete, log analytics |
| **[Geospatial](#term-geo) ([Geohash](#term-geo) / [H3](#term-geo-extensions) / [QuadTree](#term-geo-extensions))** | [Redis GEO](#term-redis-commands), Google [S2](#term-geo-extensions), PostGIS | Discretizes 2D coordinates into hierarchical spatial buckets | Uber driver lookup, nearby restaurant search |
| **[Vector Index](#term-indexes) ([HNSW](#term-vector-methods) / [IVF](#term-vector-methods))** | Milvus, Pinecone, pgvector | Graph traversal (HNSW) or clustered candidate lists (IVF) | Semantic search, recommendation engines |
| **Blob / Object Store** | AWS [S3](#term-s3), Google Cloud Storage | Flat key-value namespace optimized for large binary immutable files | Video files, images, database backups |

- **Geospatial query:** Geohash/H3/S2 buckets narrow the candidate set; a quadtree subdivides space into four children per level. Search neighboring cells so candidates across boundaries are not missed, then apply the exact radius or travel-time filter. Dense areas may require smaller cells or subpartitions.

**Why this approach.** Treat specialized indexes as candidate generators unless they are the authority.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Inverted index | Fast term matching | Index lag and extra storage | Text search |
| Spatial or vector index | Efficient nearby candidates in the appropriate domain | Needs boundary checks or relevance validation | Geo matches or similarity |

**Walk-through.** For nearby drivers, include neighboring cells, then apply actual distance and recent-presence checks before offering a trip.

**Section interview follow-ups**

1. **What if a new query does not match the partition key?** A global scan is expensive. Build a secondary read model if needed and disclose how far it may lag.
2. **Why not index every column?** Indexes consume space and make writes more expensive. Create ones justified by query plans and production traffic.
3. **Can adding shards fix one popular key?** No. That key still maps to one owner; replicate reads or split mergeable writes across subkeys.
4. **How do you move a shard without losing writes?** Copy a known snapshot, catch up changes, fence old writes, and switch clients. Compare row versions at cutover.
5. **How do replicas affect read-after-write?** A follower may lag. Read from the writer or wait for a reported minimum version for that session.
6. **When does compaction hurt?** When background merges compete with foreground reads and writes. Track disk [saturation](#term-observability-tools), write stalls, and tail latency together.
7. **Why verify spatial candidates?** A cell can overlap the radius while an item in it lies outside. Expand to neighboring cells then check exact distance.
8. **Can a vector index be the [source of truth](#term-authority)?** Usually not. Use it to propose matches, then retrieve records and enforce current permissions or deletion state.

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

- **[Cache-Aside](#term-cache):** Application loads and fills the cache on misses. The database can serve during a cache outage only if protected by concurrency limits, [load shedding](#term-latency-controls), or a stale fallback.
- **[Read-Through](#term-cache-patterns) / [Write-Through](#term-cache-patterns):** A read-through cache loads on misses; a write-through cache synchronously updates the backing store on writes. Neither prevents stale copies by itself: consider failures between writes and other processes that bypass the cache.
- **[Write-Behind](#term-cache-patterns) (Write-Back):** Application writes to cache; cache batches writes and updates database asynchronously. High write throughput, but risks data loss if cache crashes before flushing.

- **Invalidation:** Commit the database update before deleting the cached key. A concurrent reader can still refill an old snapshot after the delete; use versioned values or keys if stale refill matters. Publish invalidations durably via an [outbox](#term-outbox) when multiple caches need to observe the change, and use a [TTL](#term-ttl) as a backstop. Read authoritative state for decisions such as creating a seat booking.

**Why this approach.** Keep durable writes authoritative and make cached data expendable.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Cache-aside | Simple independent cache | Old fills and cold-cache load | Read-heavy derived views |
| Write-through | Can refresh a cache during writes | Extra latency and still needs failure handling | Read-after-write-heavy views |

**Walk-through.** Commit first, invalidate, then reject older refill versions when needed. If 95% of 20,000 requests/s hit, storage sees about 1,000 lookups/s before retries.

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

**Why this approach.** Protect storage before optimizing how individual entries are refilled.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Single refill per key | Suppresses duplicate loads | Does not protect against many different misses | One viral item |
| Serve bounded stale | Keeps reads flowing in an outage | Users can see old values | Noncritical views |

**Walk-through.** Flush the cache under test. Cap total origin concurrency even when every miss has a different key; [negative caching](#term-cache-failures) must not hide newly created items.

---

<a id="43-eviction-policies--consistent-hashing"></a>

### 4.3 Eviction Policies & Consistent Hashing

#### Eviction Policies
- **[LRU](#term-eviction):** Evicts the least recently used item. Good for temporal locality; one large scan can displace a hot working set.
- **[LFU](#term-eviction):** Favors items accessed frequently. Useful for stable hot keys; age counts so yesterday's popular data does not stay forever.
- **TTL vs. eviction:** TTL expires data based on age; eviction reclaims space under pressure and may remove still-fresh entries. Measure hit rate, eviction rate, and the resulting load on storage.

#### Consistent Hashing with Virtual Nodes
Standard modulo [hashing](#term-hashing) (`node = hash(key) mod N`) forces remapping of nearly **all keys** when a node is added or removed.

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

**Why this approach.** Separate eviction decisions from how keys are assigned to servers.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| LRU | Simple for recent reuse | Large scans can evict popular data | Short-lived locality |
| LFU with aged counts | Preserves frequent items | Old popularity needs decay | Stable hot sets |

**Walk-through.** With nine balanced nodes, adding one changes primary ownership for about one-tenth of keys. Warm gradually and do not assume this fixes a single hot key.

**Section interview follow-ups**

1. **Which data is safe to serve stale?** Catalog images often are; a seat claim is not. Choose a staleness bound by data type.
2. **Can a short TTL replace invalidation?** Only if stale answers within that window are acceptable. Explicit invalidation handles important changes sooner.
3. **Why can a cache become slower than the database?** An extra hop and serialization can dominate when requests miss or keys are small. Compare end-to-end p99, not just hit rate.
4. **How do you avoid missing a newly created row?** Clear any negative entry on create or give it a short TTL. Keep negative caching separate from durable existence checks.
5. **What happens after a full cache restart?** Throttle origin fills, warm popular keys first, and serve safe stale data if available. Otherwise fail cheaply before swamping storage.
6. **Can an eviction policy fix an oversized value?** Not by itself. Cap per-value size or store a pointer elsewhere so one item cannot evict the working set.
7. **How do virtual nodes help?** They split each server's ownership into many ranges. Moving several smaller ranges typically balances better than moving one large range.
8. **How do you prove the cache helps?** Compare origin traffic and end-to-end latency at the same user load, including a rollout and a cold-start test.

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

**Why this approach.** Choose a queue for single-purpose work and a log when multiple readers need history.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Work queue | Simple acknowledgment and redelivery | Consumed work usually cannot be replayed later | Sending email |
| Append-only stream | Independent offsets and replay | Retention and partition capacity need planning | Multiple consumers |

**Walk-through.** Produce one business event and let two groups consume it separately. Pause one group and verify the other is unaffected.

---

<a id="52-delivery-semantics--consumer-idempotency"></a>

### 5.2 Delivery Semantics & Consumer Idempotency

1. **[At-Most-Once](#term-delivery):** Message sent without retry. Lowest overhead, but messages may be lost.
2. **[At-Least-Once](#term-delivery):** An unacknowledged message can be redelivered, subject to retention and retry policy. A crash after completing the side effect but before acknowledging causes a duplicate.
3. **[Exactly-Once](#term-delivery) Processing:** [Kafka](#term-streams) can atomically commit output records and input offsets within Kafka. It does not make an arbitrary database update or external charge exactly once; use an idempotent sink, a transactional inbox, or a provider idempotency key.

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

**Why this approach.** Define exactly which side effect is safe to repeat.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| At-least-once plus dedupe | Recovers after worker crashes | Requires durable operation IDs | Database writes and jobs |
| Transactional stream processing | Atomically updates outputs and offsets within the broker | Does not cover unrelated external effects | Kafka-to-Kafka pipelines |

**Walk-through.** Crash after committing a database update but before acknowledgment. Retry should find the operation ID and avoid a second mutation.

---

<a id="53-backpressure-dlqs--fault-handling"></a>

### 5.3 Backpressure, DLQs & Fault Handling

- **[Backpressure](#term-hot-path):** Downstream consumers communicate saturation to upstream producers by blocking queue writes or signaling rate limits, preventing out-of-memory crashes.
- **[Dead-Letter Queue](#term-dlq) ([DLQ](#term-dlq)):** Messages that fail processing after `N` retry attempts (e.g., malformed JSON payload / poison pills) are routed to a DLQ for inspection without blocking valid messages.
- **[Exponential Backoff](#term-latency-controls) with Full [Jitter](#term-dlq):**
  `delay = random(0, min(maxDelay, baseDelay × 2^attempt))`
  Adding random jitter prevents synchronized retry storms from hitting recovering backend systems.

**Why this approach.** Bound retries and queue size so failures do not multiply work.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Backoff with jitter | Spreads transient retries | Adds delay and cannot fix invalid input | Temporary overload |
| DLQ and review | Isolates persistent failures | Requires alerts and safe replay | Poison messages |

**Walk-through.** Classify a timeout separately from malformed input. Retry the timeout within a budget; report permanent failure without filling the queue with repeated work.

**Section interview follow-ups**

1. **What if strict global ordering is requested?** Ask which effects need it. Order per account or conversation when possible; total order usually reduces parallel writes.
2. **Does a producer acknowledgment prove processing?** No. It normally means the broker accepted the message according to its durability rules. Track the business outcome separately.
3. **Can two consumer groups see the same event?** Yes, on a retained log they can advance independent positions. In a single work-queue group workers normally compete for one message.
4. **What if a slow consumer falls past retention?** Replay from an archive or rebuild a snapshot, then resume at a known position. Alert well before the retention boundary.
5. **When do I acknowledge a message?** After its durable business change, or after reliably staging that change. A crash between the two can cause a repeat.
6. **How long should dedupe IDs live?** At least as long as legitimate retries and replays. For money movement, the ledger operation ID may need permanent uniqueness.
7. **Does a DLQ preserve ordering?** Not automatically. Skipping a failed item can let later effects run first; stall or quarantine that entity if order matters.
8. **Can more workers always drain lag?** No. You may hit a partition or downstream capacity limit. Check saturation and lag distribution before adding workers.

---

<a id="6-microservices-coordination-resilience--observability"></a>

# 6. Microservices Coordination, Resilience & Observability

<a id="61-distributed-transactions"></a>

### 6.1 Distributed Transactions

#### Two-Phase Commit (2PC)
- **Prepare:** A coordinator asks each participant to durably promise that it can commit. Prepared participants may hold locks.
- **Decide:** If all vote yes, the coordinator durably records and sends commit; otherwise it sends abort. A prepared participant may have to wait for the outcome if the coordinator is unavailable.
- **When to use:** Favor one local transaction when possible. Use [2PC](#term-two-phase-commit) when participants support it and atomic commit outweighs coordination latency and reduced availability. 2PC is not itself a consensus protocol; consensus can replicate the coordinator’s decision log.

#### The Saga Pattern (Alternative to Blocking 2PC)
A [Saga](#term-two-phase-commit) is a sequence of local transactions. If a step fails, **compensating transactions** can counteract earlier effects; they are not a database rollback and may be visible or fail themselves. Persist progress, retry idempotently, and define a manual resolution path for irreversible effects.

- **Choreography:** Services listen to events and decide next action autonomously. Simple, but hard to trace in complex workflows.
- **Orchestration:** A central Saga Orchestrator service coordinates workflow state and explicitly dispatches execution and [compensation](#term-coordination-terms) commands.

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
2. A Change Data [Capture](#term-payments) ([CDC](#term-cdc)) tool like **Debezium** tails the database WAL and reliably streams outbox events to Kafka.
3. Use stable event IDs because CDC or a polling relay can publish more than once. Monitor relay lag and keep consumers idempotent; include entity versions if consumers need to reject old updates.

**Why this approach.** Prefer one local transaction; coordinate only across boundaries that genuinely need it.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| 2PC | One atomic decision across prepared participants | May block and holds resources | Supported stores with strict [atomicity](#term-transaction) |
| Saga plus outbox | Works across service boundaries and retries | Intermediate state visible; compensation may fail | Business workflows |

**Walk-through.** Persist the step before sending it; if payment is uncertain, query its prior result rather than charging again. Compensation is a new action, not rollback.

---

<a id="62-distributed-coordination--unique-ids"></a>

### 6.2 Distributed Coordination & Unique IDs

#### Consensus & Leader Election (Raft / Paxos)
- **Why:** Replicas agree on durable state despite crashes and partitions. Use consensus-backed stores for coordination metadata such as membership, leader ownership, or configuration; avoid building a protocol from heartbeats alone.
- **[Raft](#term-consensus):** Candidates seek majority votes in a numbered term after randomized election timeouts. An elected leader replicates log entries; entries from its current term can be committed once stored on a majority, which also commits preceding entries. Raft's election rules keep committed entries in future leaders' logs.
- **[Paxos](#term-consensus):** Basic Paxos reaches agreement on one value using proposals and intersecting quorums. Multi-Paxos uses a stable leader to agree on successive log entries. Raft exposes [leader election](#term-consensus) and log replication as separate mechanisms for the same general replicated-log problem.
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
- Order is approximate across workers, not a causal sequence. Handle [clock rollback](#term-clock) and sequence exhaustion explicitly. Use random IDs when opacity matters; use a [database sequence](#term-uuid) when coordination within one database is acceptable.

#### Distributed Locks & Fencing Tokens
Never rely solely on lock expiration TTLs: a garbage collection pause or network delay can cause a client's lock to expire while it is still writing.
- **[Fencing Token](#term-leases) Solution:** The lock manager issues a higher token with each grant. The protected resource atomically records the highest token seen and rejects older ones. It can allow repeated operations with the current token and must enforce the check itself.

**Why this approach.** Use a proven agreement service for ownership and keep the data path local where possible.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Consensus-backed coordination | Reliable ownership and durable decisions | Requires a majority and adds round trips | Leader or configuration state |
| Reserved worker slots with local IDs | No shared call per ID | Clock and restart constraints | High-rate ID generation |

**Walk-through.** In a five-voter group, stop the leader and one follower. Three can still elect under a healthy network; validate that external storage rejects older [fencing tokens](#term-leases).

---

<a id="63-resilience--rate-limiting"></a>

### 6.3 Resilience & Rate Limiting

#### Circuit Breaker Pattern
Monitors outbound service calls and transitions across three states:
- **Closed:** Traffic flows normally. Failure counter increments on timeouts.
- **Open:** Failure threshold reached (e.g., `>50%` errors). Immediately fails fast with fallback response without hitting downstream.
- **Half-Open:** After timeout window, allows probe requests through. If successful, resets to Closed; if failure occurs, returns to Open.

#### Rate Limiting Algorithms
1. **[Token Bucket](#term-token-bucket):** Tokens added at fixed rate; bursts allowed up to capacity.
2. **Leaky Bucket:** Constant processing rate; drops requests when buffer overflows.
3. **Sliding Window Counter:** Hybrid algorithm tracking previous and current window counts to prevent boundary double-bursts.

#### Timeouts, Bulkheads & Load Shedding
- **Deadlines:** Pass a request [deadline](#term-latency-controls) across services and set each attempt timeout from its remaining budget. Retry only transient, safe operations; cap attempts, add jitter, and retry at one layer to avoid multiplying work.
- **Bulkheads:** Use separate bounded pools or queues for critical traffic and best-effort work so a slow dependency or tenant cannot exhaust every worker.
- **Load shedding:** Reject early when queues or concurrency limits fill. Use HTTP `429` for quotas and `503` for overload; pass `Retry-After` when useful. Decide whether rate-limit storage failure should fail open (availability) or closed (protect a costly or sensitive dependency).

**Why this approach.** Keep timeouts, [admission](#term-admission), and isolation separate so one control does not do all the work.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Token bucket | Controls bursts with fixed state | Shared authority can be hot | Quota enforcement |
| [Bulkhead](#term-resilience) and breaker | Protect pools and avoid known-bad calls | Can reject useful work if tuned poorly | Dependency isolation |

**Walk-through.** Give callers a deadline; retry only when enough time remains. Exercise a slow dependency and confirm unrelated routes retain capacity.

---

<a id="64-observability"></a>

### 6.4 Observability

- **[Metrics](#term-telemetry) (Prometheus):** Aggregated numerical data over time (counters, gauges, histograms) for system health, CPU, memory, and latency percentiles (P95, P99).
- **Distributed [Tracing](#term-telemetry) (OpenTelemetry, Jaeger):** Tracks requests across microservice boundaries using unique `TraceId` and `SpanId` headers passed via [W3C Trace Context](#term-observability-tools).
- **Centralized Logging (ELK / OpenSearch):** Structured JSON logs aggregated across containers with searchable tags and correlation IDs.
- **What to page on:** Track request rate, errors, and duration by operation, plus saturation signals such as queue age and connection pool usage. Page on sustained error-budget burn; use component signals to diagnose it. Keep high-cardinality IDs out of metric labels and use traces or [structured logs](#term-observability-tools) for per-request details.

**Why this approach.** Use signals together: metrics warn, traces locate, logs explain.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Metrics and SLO alerts | Cheap trends and actionable paging | Cannot reconstruct every request | User-facing health |
| Sampled traces and structured logs | Show request context and slow hops | Sampling may miss rare events; storage costs | Debugging |

**Walk-through.** Start with elevated request latency, inspect trace spans for the slow dependency, and confirm with its saturation metrics before declaring a cause.

**Section interview follow-ups**

1. **Why not use a distributed transaction for everything?** Cross-service coordination adds failure modes and cost. Start with one local invariant and use durable messages between independent owners.
2. **Can saga compensation always undo a step?** No. A delivered email cannot be unsent. Choose reversible holds before irreversible actions and define a recovery workflow.
3. **Why do we need fencing with a lease?** An old owner may pause and resume after its lease expires. The resource rejects its older number even if the process still believes it owns the lease.
4. **Does consensus make reads immediately current?** Not every read path. Use the protocol's leader or quorum read mechanism and reject stale followers for strict reads.
5. **What if a worker's clock goes backward?** Avoid minting an ID that could repeat. Pause or fail closed and recover using the generator's durable restart rules.
6. **What goes wrong with retries at every layer?** Attempts multiply and overload a failing service. Put retries at a known layer and cap them with a budget.
7. **What should trigger an incident page?** A fast user-facing error-budget burn generally requires urgent action. An isolated CPU spike without user impact is usually a diagnostic signal.
8. **Why avoid account IDs on metric labels?** Each distinct value increases time series count. Keep aggregate dimensions for metrics and use access-controlled traces or logs for specific requests.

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

**Why this approach.** Push regular authors and pull high-fan-out authors. This keeps routine reads cheap without making a viral author's writes proportional to the entire follower list.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Push only | Fast pages | Large fan-out spikes | Bounded follower counts |
| Pull only | Cheap publication | Expensive merge on every read | Small following lists |

**Walk-through.** Commit the post and outbox. Workers batch insertion of post IDs into active followers' timelines. On read, merge those IDs with newly fetched celebrity posts, check visibility, then rank. At 2,000 active followers per post and 50 posts/s, full push adds 100,000 timeline entries/s before retries.

**Interview follow-ups**

1. **How do you choose the push cutoff?** Compare delivery cost against likely reads while the post is fresh. Use recent follower activity and cap the maximum work per post.
2. **How do you handle deleted posts?** Keep the post store authoritative for visibility. Suppress deleted IDs on reads immediately and remove obsolete timeline entries asynchronously.
3. **Can a retry show the same post twice?** Not if each timeline insertion uses a unique recipient and post ID. Deduplicate the merge too because a post can arrive from both paths.
4. **What if workers fall minutes behind?** Monitor oldest event age, not just queue depth. Display eligible recent posts from a bounded pull path and prioritize active readers while recovering.
5. **Does pagination survive ranking changes?** Use a stable tie-breaker and carry a feed snapshot or ranking version when stability matters. A mutable live rank can cause skips and repeats.
6. **How do you handle unfollows?** Stop new fan-out after the graph change. Check the current relationship on reads for private or blocked content so old timeline entries do not bypass access.
7. **How do inactive readers catch up?** Do not push indefinitely to dormant timelines. Build a recent timeline on return and resume ordinary push only while the reader is active.
8. **What if ranking is unavailable?** Use a chronological fallback from already authorized candidates. Track the degraded behavior and keep ranking off the critical publish path.

**Failure drill.** Stop workers halfway through a batch. Replaying it must not duplicate any recipient/post pair. Use a bounded pull path for recent posts so recovery does not overload every author's store.

#### 2. Scalable Notification System
- **Problem Statement:** [Dispatch](#term-dispatch) real-time notifications across Push ([APNs](#term-many), [FCM](#term-many)), [SMS](#term-many) (Twilio), and Email (SendGrid) at 100M notifications/day.
- **Key Solution Points:**
  - **Priority Queuing:** Route OTPs and security alerts to a High-Priority Kafka partition with dedicated workers; route marketing blasts to Low-Priority queues.
  - **User Preference & Rate Limiting:** Enforce user notification settings (Do Not Disturb windows, frequency caps).
  - **Third-Party Provider Fallback:** Use isolated workers and circuit breakers for providers. After a timeout, delivery may already have happened; check provider status when possible before switching providers. Deduplicate internal sends by notification ID and channel, and record final status from provider callbacks.

**Why this approach.** Separate priority lanes and provider pools. A bulk marketing backlog must not consume the resources reserved for security alerts.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Separate queues | Clear capacity isolation | More dispatch policies | Distinct urgency and capacity classes |
| One priority queue | Fewer components | Bulk work may still monopolize workers | Small homogeneous workloads |

**Walk-through.** Persist [notification intent](#term-queues-and-push) with a unique ID. Evaluate preferences, select channel and queue, attempt delivery, then ingest provider callbacks. At 100M notifications/day the average is about 1,157/s; a 5× peak is about 5,787/s before channel fan-out.

**Failure drill.** Lose a response after the provider accepted an SMS. Keep it in an unknown state so fallback does not send blindly. Verify that an [OTP](#term-queues-and-push) still wins reserved capacity over a stalled campaign.

**Interview follow-ups**

1. **How do you avoid duplicate SMS after a timeout?** Keep the provider attempt in an unknown state and query its status if possible. Retry with the same supported provider key before deciding whether to switch.
2. **Which preference version wins?** Check the latest opt-out before dispatch. Record the evaluated version for auditing and treat a legally required opt-out as stronger than a queued campaign.
3. **What if users need local quiet hours?** Store a time zone and evaluate send time in that zone. Define daylight-saving behavior and whether security notices may override the rule.
4. **Does accepted mean delivered?** No. Track intent, provider acceptance, and device delivery as separate states. Not every channel can reliably report the last state.
5. **How do you expire one-time codes?** Put an expiry on the intent and check it just before dispatch. Do not deliver a stale code after a queue delay.
6. **How do you handle provider throttling?** Throttle per provider and channel, honor retry guidance, and keep urgent traffic on reserved capacity. Expired bulk jobs should be dropped rather than retried.
7. **How do you avoid sending an alert on every device?** Choose policy by alert type: fan out device push when useful, but use one account-level intent for SMS. Deduplicate independently at each intended destination.
8. **How do you replay a bad batch?** Identify unaffected, known failed intents first. Preserve original IDs and exclude successful or unknown attempts until reconciled.

---

<a id="72-real-time--stateful-systems"></a>

### 7.2 Real-Time & Stateful Systems

#### 1. WhatsApp / Slack Chat System
- **Problem Statement:** Real-time 1-on-1 and group messaging with delivery receipts (Sent, Delivered, Read), [presence](#term-presence) indicators, and offline sync.
- **Key Architectural Components:**
  - **WebSocket Gateway Pool:** Maintains persistent, bi-directional TCP connections with active mobile/desktop clients.
  - **Session Registry (Redis):** Maps a user and device to the gateway holding that socket. Treat expired or missing entries as offline; the message store is the source of truth for reconnect.
  - **Message Storage (Apache Cassandra):** Wide-column store partitioned by `chat_id`, clustered by `message_id` ([Snowflake](#term-snowflake) ID) for high write throughput and chronological range queries.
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

- **Retries and offline sync:** Deduplicate retried sends by sender and client message ID. [ACK](#term-transport-details) “sent” after durable storage, “delivered” after device receipt, and “read” after an explicit client action. On reconnect, page from the last stored cursor. Use an explicit per-chat sequence if strict chat order is required; Snowflake IDs across workers are only approximately ordered.

**Why this approach.** Use sockets for prompt delivery, but let durable conversation history recover what sockets miss.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| WebSocket plus durable store | Interactive writes and recovery | Gateway state and reconnect work | Active chat clients |
| SSE plus HTTP sends | Simple server stream | Separate write channel | Mostly one-way messaging |

**Walk-through.** Check membership, store the message under a client dedupe key, then acknowledge the send. Deliver to active devices and sync history on reconnect. At 100,000 active sockets across 20 evenly loaded gateways, plan for 5,000 each before failover headroom.

**Failure drill.** Drop the sender connection after persistence but before acknowledgment. The retry must return the existing message ID. Confirm a recipient who comes back later can get the same message from history.

**Interview follow-ups**

1. **How do you order messages?** Pick a durable conversation order when strict order matters. Time-sortable IDs alone do not guarantee causal or acceptance order across writers.
2. **How does a device recover after disconnecting?** Request messages after its last durable cursor. Continue paging until caught up, then merge any live messages using message IDs.
3. **What do read receipts mean with multiple devices?** Persist a per-user progress marker that advances monotonically when a device reads. Decide whether to expose per-device delivery separately.
4. **How do you scale a massive group?** Store each message once and push lightweight notifications to active members. Others pull history; cap pending data per socket.
5. **How do you show presence accurately?** Expire heartbeats and represent uncertain presence as unknown or recently active. Absence of a heartbeat is not proof the user signed out.
6. **What changes with [end-to-end encryption](#term-encryption)?** Servers store and route ciphertext but cannot index plaintext. Devices manage keys via an established protocol; group membership changes affect future key distribution.
7. **How do you send media without overloading gateways?** Upload blobs separately with scoped access and put only a reference in chat. Check current permissions when retrieving attachments.
8. **What if fan-out fails after the send acknowledgment?** The send is still durable. Retry delivery from durable work and let clients sync history so missed live pushes do not become lost messages.

#### 2. Collaborative Documents (Google Docs / Notion)
- **Problem Statement:** Multiple concurrent users editing the same rich text document in real time without conflicting overwrites.
- **Mechanisms:**
  - **[Operational Transformation](#term-collaboration) (OT):** Used by Google Docs. A central server acts as the single source of truth, transforming incoming insert/delete operation offsets against concurrent edits.
  - **Conflict-free Replicated Data Types (CRDTs):** Used by Figma and Notion. Mathematically guaranteed eventual convergence without a centralized ordering server. Characters assigned unique fractional positional identifiers.

**Why this approach.** For connected sessions, ordered operations simplify history. Choose a [CRDT](#term-repair) when offline peers must merge without one real-time order.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Server-ordered OT | Central revision simplifies tracking | Transformation logic is tricky | Mostly online clients |
| CRDT | Concurrent offline edits can merge | Metadata growth and data-model complexity | Offline-first editing |

**Walk-through.** Send an edit and its base revision. Rebase against intervening edits or apply the CRDT merge. Persist before broadcasting; reconnect from a snapshot plus later operations. Processing 20 editors at 2 edits/s yields 40 incoming edits/s for one document before broadcasts.

**Failure drill.** Disconnect an editor at revision 18, then delete text in revision 19. Reconnect with an insertion based on revision 18 and verify both editors converge after the rebase or merge.

**Interview follow-ups**

1. **What if two people insert at the same position?** Use a deterministic tie-breaker or ordered server revision and apply the same rule everywhere. Each insertion must remain visible unless intentionally deleted.
2. **How does undo work when others are editing?** Undo the user's prior intent as a new operation against the current state. Restoring an old whole-document copy could erase someone else's work.
3. **What if a client has been offline for weeks?** Download a newer snapshot and reconcile retained local operations. If too much history expired, surface unresolved edits instead of silently discarding them.
4. **When can tombstones be removed?** Only once the protocol knows no supported replica will refer to them. A snapshot and explicit replica-retirement policy can establish that boundary.
5. **What if a user loses permission while offline?** Authorize on reconnect before accepting edits. Reject unauthorized changes and let the client retain a private copy only as product policy allows.
6. **How do you handle duplicate uploads of edits?** Assign stable operation IDs and ignore repeats after persisting them. Send the same outcome when a client retries after a lost acknowledgment.
7. **How do you scale popular documents?** A single active document can be hot. Batch broadcasts and isolate it; split independent document blocks only if cross-block editing rules allow it.
8. **Does convergence imply good editing behavior?** No. A deterministic merge can still surprise users. Test selection, formatting, and undo semantics with realistic concurrent changes.

#### 3. Real-Time Leaderboard
- **Problem Statement:** Real-time game ranking system tracking 10M players, handling 50,000 score updates/sec, displaying Top-100 and surrounding ranks.
- **Solution ([Redis Sorted Sets](#term-ranking)):**
  - **Update Score:** `ZINCRBY leaderboard:global 50 "user_123"` ( `O(log N)` ).
  - **Get Top-100:** `ZREVRANGE leaderboard:global 0 99 WITHSCORES` ( `O(log N + K)` ).
  - **Get User Rank:** `ZREVRANK leaderboard:global "user_123"` ( `O(log N)` ).
  - **Partitioning for Scale:** Shard leaderboards by country or game mode; for global aggregation, maintain tiered buckets or read replicas.

**Why this approach.** A [sorted set](#term-ranking) supports immediate top lists and nearby ranks while one leaderboard fits a primary's capacity.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Sorted set | Fast exact rank queries | Global writes can saturate one owner | A leaderboard fits one node |
| Partitioned score store | Independent updates scale out | Exact global rank is expensive | Approximate or periodic global views |

**Walk-through.** Deduplicate a game event before applying its score. Update the ranking view, then query by rank or fetch neighbors. A 50,000/s update rate split evenly across 10 independent modes means 5,000/s per mode; a globally shared board does not get this benefit.

**Failure drill.** Kill a worker after the durable score change but before acknowledgment. Replay must not add points twice; rebuild the ranking view from authoritative scores if needed.

**Interview follow-ups**

1. **How are ties handled?** Define whether tied players share a rank or get a stable order. Store a deterministic tie-breaker if order matters.
2. **Can we merge local top-100 lists?** For disjoint single-board shards storing final per-player scores, yes. An item outside its shard's top 100 cannot be in the global top 100 under the same ordering.
3. **Can we merge exact rank the same way?** No. Rank needs the count of players ahead across all shards, not just local top lists. Query those counts or accept a delayed approximation.
4. **How do you rebuild after losing Redis?** Replay durable score events or load a snapshot plus later changes. Redis ranking is a derived view unless explicitly used as durable authority.
5. **How do you prevent duplicate points?** Use a stable match event ID and atomically record it with the authoritative score change. Retried increments must not accumulate.
6. **How do you reset for a new season?** Use a new season namespace. Move reads to it explicitly and keep the old board read-only for the history window.
7. **How do you handle score corrections?** Add a verified adjustment in history and recompute rank. Do not simply mutate an unexplained cache score.
8. **How do you protect the service from scraping?** Cap repeated queries and cache public top pages briefly. Keep private or personalized views behind the appropriate access checks.

---

<a id="73-location--high-contention-booking"></a>

### 7.3 Location & High-Contention Booking

#### 1. Uber / Lyft Ride-Sharing System
- **Problem Statement:** Real-time driver location tracking, spatial matching within radius `R`, [surge pricing](#term-locality), and [ETA](#term-locality) calculation.
- **Key Solutions:**
  - **Geospatial Indexing:** Divide the globe into hierarchical spatial tiles using **Google S2** (Hilbert curve) or **Uber H3** (hexagonal grid).
  - **Location Ingestion:** Drivers stream [GPS](#term-gps) coordinates every 4 seconds over WebSockets. Ingestion workers update the driver's current H3 cell in Redis GEO / in-memory spatial caches.
  - **Driver Dispatch:** Given rider location, convert coordinates to H3 Cell ID, query adjacent ring cells, filter available drivers, and dispatch offers using [Dijkstra](#term-geo-extensions) road network ETA.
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

**Why this approach.** A [spatial index](#term-indexes) speeds candidate search; a durable assignment check prevents two riders getting the same driver.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Grid cells plus exact filter | Fast bounded candidate search | Needs neighbor expansion | High update rates |
| Database spatial index | Flexible distance queries | Frequent writes can saturate one store | Moderate fleet size |

**Walk-through.** Ingest and version driver updates, then look in nearby cells and reject stale candidates. Offer the trip; accept only through a conditional assignment. At 80,000 drivers sending once every four seconds, ingest about 20,000 updates/s.

**Failure drill.** Delay an old GPS update and then submit two requests for the same remaining driver. The old update must not revive stale presence, and only one assignment may succeed.

**Interview follow-ups**

1. **What if two workers offer the same driver?** Offers alone are not assignments. Make the final transition conditional on the driver still being unassigned and release the losing request.
2. **What if the nearest driver is across a river?** Use exact distance only to narrow candidates. Rank survivors with road travel time and handle routing service failure with an explicitly degraded estimate.
3. **How do you handle GPS points arriving out of order?** Compare device session and sequence before changing a location. Expire stale presence so a disconnected phone is not dispatched.
4. **What if a cell is crowded after a concert?** Split or shard busy cells and cap the candidates scored per request. Expand search only within a latency and distance budget.
5. **How do you avoid unstable surge pricing?** Smooth demand and supply over time and cap rate of change. Attach expiry and pricing version to an accepted quote.
6. **What if a driver crosses a city boundary?** Query adjacent cells across boundaries where permitted. Keep trip ownership stable so location moves do not move the assignment transaction.
7. **What if no driver accepts?** Expire offers and broaden the next candidate set within limits. Report no availability instead of retrying forever.
8. **What if location updates are very sensitive?** Limit retention and read access, and use coarse views when precise coordinates are not needed. Audit access to detailed histories.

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

**Why this approach.** Use the database to enforce ownership. A waiting room can reduce load but cannot guarantee that a seat sells once.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Transactional row lock | Clear multi-seat all-or-nothing rule | Contended rows wait | Named seats and small groups |
| Conditional inventory decrement | Simple for interchangeable stock | Does not assign exact seats | General-admission inventory |

**Walk-through.** Admit shoppers at a manageable rate, reserve seats, authorize payment, and finalize against the hold ID and database time. If 30,000 people arrive over 30 seconds, average arrivals are 1,000/s; admission at 200/s needs a wait or rejection policy.

**Failure drill.** Delay a successful capture response until after checkout times out. A retry must look up the pending booking rather than buy again; only a reconciled result can confirm or release the seats.

**Interview follow-ups**

1. **What if two buyers want an overlapping group?** Lock the chosen rows in the same order and either hold all the rows or roll back. Do not return a partial group unnoticed.
2. **Can Redis availability decide checkout?** No. It can show a hint or govern admission, but the booking transaction rechecks every requested seat.
3. **What if [payment authorization](#term-payments) outlives the hold?** Do not finalize an expired hold. Void the authorization or reconcile it according to the provider outcome.
4. **Why not hold the database transaction during payment?** Network calls can run for seconds or time out. Commit a bounded hold and do payment outside the lock.
5. **How do you release a pending seat after a capture timeout?** First determine whether money settled. Keep the seat pending until the outcome is known or a controlled reconciliation fixes both sides.
6. **How do you make a waiting room fair?** Issue durable ordered admission tickets and make reconnect recover existing position. Define how expired tickets and multiple sessions are treated.
7. **How do you stop abandoned holds hurting availability?** Enforce a hold deadline using database time and let new transactions reclaim safely. Cleanup makes browsing fresher but is not required for correctness.
8. **What if a whole payment provider is down?** Pause new payment attempts and show a clear queued or unavailable state. Keep reconciliation capacity for attempts already submitted.

---

<a id="74-media--content-delivery"></a>

### 7.4 Media & Content Delivery

#### 1. YouTube / Netflix Video Streaming
- **Problem Statement:** Ingest high-definition video uploads, transcode into multiple resolutions, and deliver globally with minimal buffering.
- **Solution Architecture:**
  - **Upload Pipeline:** Client requests [presigned](#term-s3) S3 [URL](#term-url); performs chunked resumable upload.
  - **[Transcoding](#term-video) Pipeline:** S3 upload triggers an event to Kafka. Distributed transcoding workers (using [FFmpeg](#term-media-pipeline)) execute a Directed Acyclic Graph ([DAG](#term-dag)) converting raw video into multiple bitrates (4K, 1080p, 720p, 480p) across **[HLS](#term-streaming)** (`.m3u8` master [manifest](#term-media-pipeline) + `.ts` segments) and **MPEG-DASH** formats.
  - **Streaming Delivery:** Player dynamically switches streams based on client network bandwidth (**[Adaptive Bitrate](#term-abr) Streaming / [ABR](#term-abr)**). Media segments cached at regional ISP CDN edge points.
```mermaid
flowchart LR
    Creator([Video Creator]) -->|Resumable Chunked Upload| S3[(Raw S3 Bucket)]
    S3 -->|ObjectCreated Event| Kafka[Kafka Event Bus]
    Kafka --> Transcoder[Transcoding Worker DAG]
    Transcoder -->|HLS / DASH 4K, 1080p, 720p| TargetS3[(Processed S3 Bucket)]
    TargetS3 --> CDN[Global CDN Edge Points]
    CDN -->|Adaptive Bitrate Stream| Viewer([Video Viewer App])
```

- **Publish and recover:** Make transcode jobs idempotent by video, profile, and version. Publish a manifest only after its referenced segments are durable. Measure startup time and rebuffering; when an origin or CDN region degrades, prefer a lower [rendition](#term-media-pipeline) or another CDN if available.

**Why this approach.** Use object storage for durable media and edge caching for repeated [segment](#term-media-pipeline) reads. Adaptive playback allows one manifest to serve multiple connection speeds.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| CDN and segmented video | Scales popular delivery; adaptive quality | Packaging and cache invalidation overhead | Large public or entitled audiences |
| Progressive file download | Simple implementation | Limited quality switching | Small clips and modest traffic |

**Walk-through.** Resume upload by part. Validate the assembled object, produce renditions, and publish a manifest only when its segments are available. At 20,000 viewers averaging 3 Mb/s, delivery is about 60 Gb/s, mostly from the edge when cached.

**Failure drill.** Fail one rendition and repeat the upload event. Do not restart every task. Publish only a manifest whose segments exist, and retain old segments long enough for current players.

**Interview follow-ups**

1. **Why not proxy uploads through application servers?** Large bodies consume gateway connections and bandwidth. Use scoped upload URLs and verify size, ownership, and completion before scheduling work.
2. **What if one rendition fails?** Retry just that job. Publish a valid smaller ladder if allowed, then publish a new manifest version after the missing output is ready.
3. **How do you handle a viral release?** Warm selected edges and use an origin shield to combine misses. Monitor origin bytes as well as CDN hit rate.
4. **How does a player choose quality?** Estimate throughput and consider buffer occupancy. Drop quickly when the buffer is low, then increase cautiously to avoid oscillation.
5. **What if CDN bytes are corrupted or missing?** Use immutable segment versions and verify the publication checks. Retry another eligible server or rendition without changing the content version.
6. **How do you remove a video quickly?** Revoke access before relying on cache expiry. Purge or deny edge requests and use short-lived playback authorization for entitled content.
7. **What changes for live streams?** Segments are produced continuously and manifests have a moving window. Smaller chunks can cut delay at the cost of more requests and less buffer margin.
8. **How do you measure viewing quality?** Collect startup delay, time spent buffering, errors, and rendition shifts. Compare by device and network so global averages do not hide a bad cohort.

#### 2. TinyURL / Pastebin (High-Read Services)
- **Problem Statement:** Shorten URLs and store long-form text pastes with configurable expiry. System is read-heavy (`100:1` read-to-write ratio).
- **Solution:**
  - **64-bit ID Generation:** Twitter Snowflake generates a unique 64-bit integer.
  - **[Base62](#term-base62) Encoding:** Seven characters represent about 3.52 trillion values; a positive 63-bit Snowflake ID may need up to 11 characters. For fixed-length aliases, allocate within that smaller space or generate random aliases and retry on a uniqueness conflict. Encoding an incrementing ID does not make a private URL unguessable.
  - **Caching:** Cache top 20% most accessed URLs in Redis; on lookup, return HTTP `302 Found` (preserves analytics tracking) or `301 Moved Permanently` (browser caches [redirect](#term-url)).
  - **Pastebin Storage:** Metadata in PostgreSQL/MongoDB; paste payload (`>1 MB`) stored as immutable blob in S3 with presigned read URLs.

**Why this approach.** Use cache-aside for redirects and a durable unique [alias](#term-url) map. Keep large paste bodies separate so the metadata lookup remains small.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Allocated Base62 alias | Compact and collision-free within its allocated range | Sequential allocation can reveal creation order | Managed short links |
| Random alias plus unique insert | No central sequence on every write | Collisions need retries | Independent writers |

**Walk-through.** Validate the destination and create a mapping under a unique alias. A redirect reads the cache or store and checks expiry; publish analytics off the response path. At a 100:1 ratio and 80 creates/s, expect 8,000 redirects/s.

**Failure drill.** Delete a mapping after warming two edges. Simulate a missed purge. A short shared-cache lifetime bounds staleness there; a browser-cached permanent redirect may bypass the service entirely.

**Interview follow-ups**

1. **How do custom aliases work?** Reserve the requested normalized alias with a unique insert. Keep a list of reserved names and return a conflict if another mapping owns it.
2. **When should the link expire?** Check the stored deadline at request time, not when cleanup eventually runs. Set the cache lifetime no longer than the remaining lease on the mapping.
3. **Can deleted aliases be reused?** Usually not immediately. Old bookmarks and cached redirects could send someone to a different destination. Retain a tombstone or never reuse public aliases.
4. **How accurate are click counts?** Application redirects count requests that reach the service, not unique humans. Label metrics clearly and deduplicate event retries separately from bot classification.
5. **What if one link becomes hot?** Keep it in local or edge caches and coalesce fills. Do not let analytics writes block redirects or make every click update one counter synchronously.
6. **How do you handle harmful destinations?** Apply creation limits and destination review, allow reporting, and enforce blocks on the read path. Expire or invalidate cached allow decisions when policy changes.
7. **How do regions coordinate custom alias creation?** Assign the namespace one write authority or a strongly consistent conditional write. Allow edge reads with a declared staleness budget.
8. **What about a private paste?** Check access before issuing a short-lived read URL. Never share a private response through a public cache key.

---

<a id="75-fintech--core-infrastructure"></a>

### 7.5 FinTech & Core Infrastructure

#### 1. Payment Gateway & Digital Wallet
- **Problem Statement:** Process monetary transfers between user accounts with strict ACID guarantees, zero money loss, and auditability.
- **Key Solutions:**
  - **[Double-Entry Bookkeeping](#term-ledger):** Money is never created or destroyed. Every transaction consists of balanced debit and credit entries across ledger accounts:
    `total debits = total credits (per transaction, per currency)`
  - **Idempotency Key:** Claim the client key with a uniqueness constraint and persist the payment intent before calling the provider. Send a stable provider idempotency key on retries. If a timeout obscures the result, keep the state pending or unknown until a provider query, webhook, or [settlement](#term-payments) record resolves it.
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

**Why this approach.** Use the ledger as the money authority and reconcile provider outcomes separately. API success, settlement, and accounting are distinct events.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Transactional double-entry ledger | Strong balance and history invariants | Contended accounts need care | Wallet and transfers |
| Provider-only balance view | Less accounting infrastructure | Limited control and reconciliation visibility | Simple provider-hosted checkout |

**Walk-through.** Validate currency and funds, claim the operation ID, and book balanced entries in one transaction. For a $25 transfer with a $1 fee charged to the sender, reduce the sender by $26, credit the recipient $25, and record $1 in the appropriate fee account.

**Failure drill.** Replay a provider callback after posting the ledger entry. The stable provider reference must prevent reposting. A conflicting final status creates a reconciliation exception, not an unexplained balance edit.

**Interview follow-ups**

1. **What if the client retries a transfer?** Retrieve its saved outcome under the same client key. Reject a key reused with different financial details.
2. **Can transfers make a balance negative?** Only if the product explicitly allows it. Otherwise use a transaction or conditional update that checks available funds when it changes the balance.
3. **What if the processor times out?** Record unknown, not failed. Query by its stable key or wait for a reliable callback before deciding on another action.
4. **How do you reverse a transfer?** Create a new linked posting with opposite economic effect. Do not edit historical entries or assume a provider reversal is instantaneous.
5. **How do you keep balances fast to read?** Maintain a [projection](#term-data-views) tied to ledger versions or update a balance row with the posting. Rebuild it from the ledger and compare periodically.
6. **How do you handle duplicates in settlement files?** Use provider, settlement date, and stable reference identifiers as appropriate. Keep raw files to audit and reconcile changes.
7. **How do you handle multiple currencies?** Balance each currency separately using appropriate precision. Store the exchange rate and linked trade postings, not just a converted total.
8. **What should alert an operator?** Alert on aged pending payments, unmatched settlement, and any ledger imbalance. Separate suspicious data from automated recovery until verified.

#### 2. Distributed Web Crawler
- **Problem Statement:** Crawl 10 billion web pages, extract content, and feed the search indexer while respecting host politeness.
- **Key Components:**
  - **URL Frontier:** Dual-queue architecture:
    - **Priority Queues:** Rank URLs based on [PageRank](#term-search-analytics) and update frequency.
    - **Politeness Queues:** Host-based queues enforcing delay between consecutive requests to the same domain (e.g., max 1 req/sec per host).
  - **Deduplication:** Normalize URLs and use a [Bloom filter](#term-bloom) before a durable visited-set lookup. Verify positive hits if dropping uncrawled pages is unacceptable. Document [SimHash](#term-search-analytics)/MinHash detects near-duplicate page content.
  - **Politeness and scope:** Respect [robots.txt](#term-robots), back off on overload, and cap redirects and response size. Keep worker access to internal network destinations disabled for untrusted URLs.
  - **Storage:** Raw HTML saved to S3; parsed text and links pushed to Kafka for search indexing.

**Why this approach.** Schedule work by host so increasing worker count does not increase the permitted request rate to a single host.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Host-owned frontier | Enforces policy centrally per host | Skew and host handoff complexity | Large repeated crawls |
| Single priority queue | Simple overall ranking | No inherent per-host delay | Small trusted corpus with separate host gates |

**Walk-through.** Normalize a discovered URL, check scope and visited state, and enqueue it by host. Fetch when the host is eligible, store content, then emit links. At one request/second per usable host, 5,000 simultaneously eligible hosts permit up to 5,000 fetches/s before worker or network limits.

**Failure drill.** Crash after storing a page but before acknowledging its frontier job. A replacement must respect the host's next allowed time and avoid adding the same discovered links again.

**Interview follow-ups**

1. **Can a Bloom filter decide what to skip?** Only if missing some new pages is acceptable. Otherwise check positive results against a durable visited set.
2. **How do you respect robots rules?** Evaluate them before page fetches and refresh according to policy. Apply a conservative fallback when the rules cannot be confirmed.
3. **How do you handle redirect loops?** Limit the redirect chain and recheck scope and host eligibility on each hop. Save the final outcome for troubleshooting.
4. **What if a host returns 429 or 503?** Honor retry guidance and back off at host level. Keep other hosts moving while the overloaded one waits.
5. **How do you recover a worker crash?** Lease frontier work and give it back on expiry. Deduplicate persisted fetch results by URL and crawl version.
6. **How do you choose recrawl dates?** Use observed change rate, importance, and a host budget. Conditional requests can skip downloading an unchanged body.
7. **Do identical URLs imply identical content over time?** No. Keep URL identity distinct from content versions and near-duplicate grouping. Caption or language changes may matter to search.
8. **How do you keep an endless site from consuming resources?** Bound URL depth, per-host discoveries, and query-pattern expansion. Apply limits and manually review valuable sites that hit them.

#### 3. Search Typeahead (Autocomplete)
- **Problem Statement:** Provide real-time top-5 search completions as the user types, with latency `<50 ms` at 50,000 QPS.
- **Solution:**
  - **Prefix [Trie](#term-ranking) Structure:** Store search phrases in a Trie. To avoid traversing subtrees at runtime, pre-compute and store the **[Top-K](#term-ranking) search phrases directly inside each node**:
    ```text
    Node ('c'): top = ["cars", "cat", "canvas"]
      └── Node ('a'): top = ["cars", "cat", "canvas"]
            └── Node ('r'): top = ["cars"]
    ```
  - **Offline Aggregation:** Log search queries to Kafka; a nightly Apache [Spark](#term-search-analytics)/Flink job calculates query frequency and rebuilds the serialized Trie snapshots.
  - **Serving Layer:** In-memory Redis cache storing serialized Top-K results for hot prefixes (`prefix:ca -> ["cars", "cat"]`).
  - **Freshness and failures:** Swap versioned snapshots atomically and retain the last good version when a rebuild fails. For trending queries, merge a small [streaming overlay](#term-operations-more). Filter sensitive or low-frequency suggestions and separate results by locale.

**Why this approach.** Precompute the likely completions so serving work depends mainly on prefix length rather than corpus size.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Trie with cached top results | Predictable fast lookup | Memory and snapshot build cost | Stable global suggestions |
| Search index query at request time | Flexible ranking and filters | Higher variable cost | Small corpus or complex personalization |

**Walk-through.** Aggregate normalized queries, build a versioned snapshot, and load it before switching reads. Look up the prefix and optionally merge a fresh overlay. At 50,000 requests/s with 90% local hits, the next lookup layer sees about 5,000 requests/s.

**Failure drill.** Build an unexpectedly empty snapshot. Keep the last known good snapshot live until validation and loading finish. Measure outcomes by language so a broken local corpus cannot hide in global averages.

**Interview follow-ups**

1. **What about new trending queries?** Maintain a bounded recent overlay with enough observations to be trustworthy. Merge it with the stable list under an explicit score rule.
2. **How do you prevent offensive suggestions?** Review and filter candidates before publication and maintain a fast blocklist for urgent removals. Apply policy after merging fresh overlays too.
3. **How do you support multiple languages?** Normalize according to locale and choose one corpus or ranking model per relevant language. Avoid assuming [ASCII](#term-formats) case rules work everywhere.
4. **How do you cut memory use?** Compress shared prefix paths and store phrase IDs instead of repeating strings. Compare savings with decoding overhead.
5. **What if a deployment has a broken snapshot?** Validate the data and load before swapping pointers. Retain the last known good version so a partial rollout can revert.
6. **Should results be personalized?** Only if it adds meaningful value and the privacy requirements are clear. Use a separate authorized layer instead of placing private results in shared cache entries.
7. **How do clients avoid rendering old responses?** Tag each request with its input version and ignore replies to older prefixes. Debounce keystrokes to reduce unnecessary lookups.
8. **How do you evaluate quality?** Measure relevant selection and query completion rates, watch latency by prefix length, and check small language cohorts rather than only global averages.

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

**Why this approach.** Use one atomic decision for a key when an exact recent count matters; prefer a bucket when constant memory matters more.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Sliding-window log | Tracks an exact recent event count on a healthy primary | Memory grows with allowed events | Modest limits needing precise windows |
| Token bucket | Constant state and controlled bursts | Does not enforce an exact sliding count | General admission control |

**Walk-through.** Build the key from tenant and operation. On the responsible primary, remove expired events, check remaining events, then add a fresh attempt or reject. With a 100-event limit and 5,000 simultaneously full keys, there can be up to 500,000 stored events before overhead.

**Failure drill.** Exercise same-millisecond arrivals and a promoted asynchronous replica. Unique IDs keep simultaneous admissions distinct; replica lag can still lose recent admissions. Do not describe replica promotion as enforcing a hard cap.

**Interview follow-ups**

1. **What happens at the exact window boundary?** Define the interval precisely. This example drops events at or before now minus the window, so those events no longer count.
2. **Why not use a fixed window?** It is cheap, but clients can consume one quota just before a boundary and another just after. Pick it only if that burst is acceptable.
3. **What if a request gets retried after a timeout?** Distinguish counting attempts from counting business operations. This script expects a unique attempt ID; deduplicating logical operations needs a separate policy and state.
4. **What if a Redis primary fails?** An asynchronously promoted replica may have lost admissions. If the product requires a strict quota even then, use a stronger authority or fail closed until safe.
5. **How do you divide a global quota?** Lease nonoverlapping budgets to regions for a hard cap or permit a documented overage. Plan for quota that sits unused in one region while another runs out.
6. **Can a hot tenant overload its limiter?** Yes. Bound work, place particularly hot keys on dedicated capacity, or lease small budgets to workers if the change in precision is acceptable.
7. **When should a failed limiter allow traffic?** Decide by risk. Low-risk browsing might use a conservative local fallback; sensitive writes may fail closed to protect their dependency.
8. **How should clients react to a rejection?** Return the appropriate 429 with usable retry guidance when known. Clients should back off and respect deadlines rather than retry in a tight loop.

<a id="distributed-cache"></a>

#### 5. Distributed Cache
- **Problem Statement:** Serve 200,000 lookups/s for a read-heavy product catalog; tolerate brief staleness on browsing, not on checkout. With a 95% hit rate, the store sees about 10,000 lookups/s before retries. A cold cache could expose it to all 200,000.
- **Design:** Expose `Get(key)`, `Set(key, value, ttl)`, and `Delete(key)`. Store durable state in the database, use cache-aside for browsing, and route keys with a versioned consistent-hash ring. Add a small local cache for exceptionally hot, safe-to-stale keys.
- **Writes and membership:** Commit a catalog update to the database and publish a versioned invalidation. A node joining or leaving changes only some assignments; warm frequently used keys gradually rather than migrating all cached entries. If duplicating hot keys, apply the same invalidation/version rule to all copies.
- **Failure path:** Coalesce concurrent fills, cap concurrent database reads, and serve bounded stale values or shed traffic when the cache is unavailable. Monitor hit rate by keyspace, p99 latency, evictions, and origin QPS. Checkout always reads authoritative stock and price.

**Why this approach.** Cache expendable catalog values and keep product changes durable in the database. Consistent hashing reduces reassignment when membership changes.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Client-side consistent-hash cache | Low routing cost and bounded movement | Membership view can drift | Clients can use a controlled library |
| Proxy-routed cache | Centralizes routing and policy | Extra hop and proxy capacity | Many client stacks |

**Walk-through.** Hash the lookup key, read its owner, and coalesce an origin fill on a miss. On write, commit first and invalidate with a version. At 200,000 reads/s and 95% hits, origin traffic is about 10,000/s; cold cache traffic could be 20 times higher.

**Failure drill.** Restart owners of several popular keys. Limit fills across keys, not just duplicates for one key. Replay an earlier fill after a catalog change and verify it cannot replace the new version.

**Interview follow-ups**

1. **What if clients see different ring versions?** Allow bounded dual reads or treat the old owner as a miss during the transition. Reject stale refill versions so divergent routing cannot restore old values.
2. **Do you replicate every cache key?** Not necessarily for expendable data. Replicate hot or costly keys only where the origin load saved pays for the extra memory and invalidation cost.
3. **How do you keep prices safe?** Serve brief staleness on informational pages only. Checkout reads and confirms authoritative versions or requires a fresh quote.
4. **How do you choose TTLs?** Start from acceptable staleness and memory pressure. Add modest jitter to avoid synchronized expiry and explicitly invalidate urgent changes.
5. **What if an old read races with invalidation?** Attach versions to values and invalidations. Reject a fill older than the known invalidation, or have relevant callers validate their required version.
6. **How do you handle one large or hot tenant?** Set tenant quotas and item-size limits. Replicate or locally serve very hot values rather than assuming a ring distributes load within one key.
7. **Does more memory always improve performance?** No. If the miss pattern has no reuse, memory makes little difference. Measure hit rate by workload and compare origin load with baseline.
8. **How do you roll out a node replacement?** Add gradually, warm hot keys, and enforce a refill budget. Monitor origin load and stop the rollout if the primary store approaches saturation.
