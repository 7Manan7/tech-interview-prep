# HLD Interview Problems: Eight Worked Designs

| Problem | Core challenges | Key technologies |
|---|---|---|
| [1. URL Shortener (TinyURL)](#url-shortener) | Low-latency reads and writes, Base62 encoding, 64-bit ID generation | Redis, Base62, Snowflake IDs, NoSQL / RDBMS |
| [2. Distributed Rate Limiter](#distributed-rate-limiter) | Synchronized state across clusters, microsecond-latency hot path | Redis `INCR` with TTL, Lua, token bucket |
| [3. Chat Application (WhatsApp / Slack)](#chat-application) | Bidirectional communication, presence, message ordering | WebSockets, Cassandra / HBase, Redis Pub/Sub, Kafka |
| [4. Video Streaming (Netflix / YouTube)](#video-streaming) | Transcoding DAGs, global edge delivery, adaptive bitrate | CDN, chunked uploads, HLS / DASH, S3 |
| [5. Ride-Sharing (Uber / Lyft)](#ride-sharing) | Geospatial indexing, dynamic pricing, real-time dispatch | Google S2 / Uber H3, Redis GEO, WebSockets |
| [6. Flash Sale / Ticket Booking](#flash-sale-ticket-booking) | Massive bursts, preventing inventory overselling | Redis distributed locks, Kafka queue, optimistic locking |
| [7. Distributed ID Generator](#distributed-id-generator) | Unique, time-sortable 64-bit IDs without per-ID coordination | Twitter Snowflake: timestamp, node ID, sequence |
| [8. Web Crawler](#web-crawler) | Politeness, deduplication, fault tolerance, massive URL frontier | Bloom filters, priority queues, host queues, S3 |

The table doubles as the contents. Numbers below are illustrative; use decimal KB/MB/GB and 86,400 seconds per day. The examples distinguish guarantees the design enforces from targets it must validate with load tests. See the [interview framework](./hld-guide.md#15-hld-interview-framework) for a repeatable way to present a design.

Start with the [technical glossary](#glossary) for terms used in the table and solutions.

<a id="glossary"></a>

## Technical glossary

[Interfaces, measurements, and identifiers](#glossary-1) · [Storage and correctness](#glossary-2) · [Traffic and messaging](#glossary-3) · [Media, location, and crawling](#glossary-4)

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

<a id="url-shortener"></a>

## 1. URL Shortener (TinyURL)

**Requirements.** Create a short link, redirect by code, and support optional expiry and custom aliases. After creation, the owner should be able to use the link immediately. Target [p99](#term-latency) below 50 ms for redirects within a serving region; availability matters more on cached redirects than on creating aliases. Click analytics are eventually consistent and outside the redirect's critical path.

**Estimates.** At 10M creates and 1B redirects/day, average load is about 116 writes/s and 11,574 reads/s. At 4× peak, budget roughly 463 writes/s and 46,300 reads/s. At 300 bytes per mapping, one year costs about 1.10 TB raw, before indexes and replicas.

**API.** `POST /v1/links` with `{url, alias?, expires_at?}` → `201 {code, short_url}`; accept an [idempotency key](#term-idempotency) for retries. `GET /{code}` → `302 Location`, or `404` if missing and `410` if a known link expired. Return `409` for alias conflicts.

**Data model.** `Link(code PK, destination, owner_id, created_at, expires_at, status)`. Unique code in the authoritative store; [Redis](#term-cache) caches the destination, expiry, and status under that same code. Cache [TTL](#term-ttl) must not exceed the remaining link lifetime.

**Architecture.**

```text
Create -> API -> Snowflake generator -> SQL / NoSQL primary
Open   -> Redirect service -> Redis -> mapping store on miss
                  +-------> optional buffered analytics events
```

### Deep dive: Code ownership, expiry, and read latency

Generate an integer locally and encode it with a fixed [Base62](#term-base62) alphabet. Seven characters represent 3,521,614,606,208 values; a full positive 63-bit [Snowflake](#term-snowflake) value can take 11 characters. If seven characters are required, use a bounded allocator or random aliases plus retries on uniqueness conflicts, not truncated Snowflake IDs. For immediate reads, populate the cache after the write commits and route misses that require read-your-writes to the primary (or a replica known to be caught up). Codes are identifiers, not permissions.

- **Namespace:** Keep generated and custom codes in the same uniqueness domain. Reserve routes such as `/health` and decide whether aliases are case-sensitive. Normalize custom aliases before insert, but do not lowercase generated Base62 codes.
- **State transitions:** A link is active, expired, or disabled. Check expiry at read time; cleanup can lag without extending access. Keep a small record for retired codes if old links must never point to a different destination. A 410 requires knowing a link existed; after deleting that record, only 404 is possible.
- **Hot and cold reads:** Cache a versioned mapping and combine concurrent misses for the same code. Bound total misses separately: a cold cache filled with requests for different codes would not benefit from per-key combining. After a failed lookup, distinguish temporary failure from absence so one outage does not poison caches.
- **Regional ownership:** Write a code at one authority, replicate for reads, and define when a miss must consult the primary. During a partition, prioritize safety for alias ownership and explicitly bound how long cached redirects may continue.

**Failure drill.** A reader starts loading version 4 just before an edit publishes version 5. If it finishes after invalidation, a version-aware cache must reject its old fill. Keep the version floor for as long as an outstanding fill could arrive; TTL alone bounds staleness but does not stop this race.

```python
ALPHABET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"

def base62(value: int) -> str:
    if value < 0:
        raise ValueError("expected a nonnegative ID")
    if value == 0:
        return ALPHABET[0]
    digits = []
    while value:
        value, remainder = divmod(value, 62)
        digits.append(ALPHABET[remainder])
    return "".join(reversed(digits))
```

**Scale and bottlenecks.** Hash-partition by code when needed; local caches or a CDN can absorb a viral redirect. Use short negative-cache TTLs and invalidate a negative entry when a custom alias is created. Cap cache-miss concurrency to protect storage.

**Failure modes.** Keep idempotency state with the create operation so an API timeout does not generate a second mapping. An unavailable Redis should not be treated as “not found.” Deletion and abuse takedowns need invalidation and a bounded stale window; do not cache permanent redirects if fast revocation matters.

**Trade-offs.** An RDBMS with a unique index is a simple starting point; a key-value store with conditional insert fits larger key-only workloads. A `301` reduces server traffic but gives clients more control over caching; a `302` with an explicit cache policy is easier to revoke and measure.

### Walk through a request

1. **Create:** Check that the destination URL uses HTTP or HTTPS. Look up the [idempotency key](#term-idempotency) and reject reuse with a different request. Generate a [Snowflake ID](#term-snowflake), encode it in [Base62](#term-base62), and insert the mapping and retry record together. Let a [unique index](#term-index) decide custom alias races; don't check availability and then assume it hasn't changed.
2. **Open:** Look up the code in the [Redis cache](#term-cache). Check the link's own expiry even on a hit. On a miss, read the authoritative mapping, return the appropriate status, and fill the cache for no longer than the remaining [TTL](#term-ttl). Keep click counting off the redirect path.
3. **Edit or delete:** Commit a new version or a deleted state first, then send invalidations. Make old cache fills conditional on version where possible. If origin lookup fails, return temporary failure rather than caching a false 404.

**Worked example.** If the shared cache hits 95% at the estimated 46,300 peak redirects/s, the database receives about 2,315 lookups/s before retries. A cold cache could send it all 46,300. Limit concurrent misses and combine simultaneous fills for the same code.

### Why this tech and other options

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| **Redis plus authoritative database** | Shared cache absorbs repeated lookups; durable data survives cache loss | Requires invalidation and cold-cache planning | This workload has many more reads than creates and may have viral links |
| Local cache or CDN only | Avoids the shared-cache network hop | More copies; updates and removals are slower to reach them | Add for hot, public links whose stale window is acceptable |
| RDBMS with a unique index | Enforces aliases and retry records in one transaction | One primary eventually becomes the write bottleneck | Start here at the stated write rate if a load test supports it |
| Distributed key-value store | Scales key-based lookups and conditional inserts | Cross-record transactions and owner-based queries are harder | Switch when measured load outgrows the relational design |
| Snowflake + Base62 | Generate compact IDs without a network call per create | Worker and clock management; IDs are predictable | Use for generated aliases when width can vary |
| Random aliases or database sequence | Fixed-width aliases with randomness; simple allocation with a sequence | Random collisions require retries; sequences need a shared allocator | Choose randomness for fixed width, or a sequence when one database suffices |

### Interview follow-ups: model answers

**How would you guarantee read-your-writes across regions?** Return a region and version with the successful create. Route the creator's subsequent lookup to the writing region, or let a local replica answer only if it has applied that version. If it hasn't, fall back to the authoring region rather than returning 404. If anyone with the URL must see it immediately, creator routing is not enough: use one authoritative lookup on a miss, or require cross-region replication before returning success. Decide what to return when the authority is unreachable; don't silently swap the guarantee for a stale read.

**How would you support editable destinations without serving an old redirect indefinitely?** Serve editable links with a 302 and explicit short cache lifetimes, not a permanent redirect. After editing, publish a durable invalidation with the new version. Version-aware fills reject delayed old data, and TTL bounds staleness if an invalidation is lost. For strict takedowns, do an authoritative status check or bypass the cache; prior responses already cached by a browser cannot be recalled.

**Would you let two users claim the same custom alias in different regions?** No. Normalize the alias under a clear case policy, then let one authoritative conditional insert decide ownership. A stale availability check is only a hint. Route the alias to a home region or use a store with a strong cross-region uniqueness rule. If the authority cannot be reached, fail the create temporarily rather than returning two successful claims.

**What happens when a link expires but the cleanup job is down?** The redirect path checks the expiry field on every lookup, including cache hits, so cleanup is not part of correctness. Run a background job to remove or archive expired mappings in batches. Keep a small retired-code record if you promise 410 or forbid reuse. Never let maintenance load compete with active redirects during peak traffic.

**How would you count clicks without slowing the redirect?** After deciding the redirect, enqueue a small analytics event with the link ID and timestamp. Aggregate events separately from serving links. Retry with a stable event ID if counts must be exact, or sample if approximate counts are enough. Define whether bots, repeated opens, and cached browser redirects count, and disclose that a dropped event can affect analytics without breaking the link.

**A celebrity shares one link and sends almost all traffic to one key. Does sharding help?** Not for that key: ordinary hashing still sends every read of it to one shard. Put a short-lived copy in local caches or a CDN if the link is public. Combine concurrent refreshes so only one store lookup is needed per cache instance. Hold back traffic if the origin cannot cope, and rehearse disabling the link despite the extra copies.

**How would you handle malicious destinations without inspecting every redirect synchronously?** Check allowed schemes and destination policy on create, use a reputation service or queued scan, and let abuse reports trigger review. For untrusted links, show a warning or withhold the redirect until checks finish if policy requires it. On takedown, disable the authoritative mapping and purge shared copies. Measure false blocks and provide an owner appeal path without promising browsers will forget an already cached redirect.

**What if one region goes down just after a successful create?** Start by saying whether success meant one-region durability or acknowledged cross-region replication. With asynchronous copies, a recent link may be temporarily unavailable after failover, or lost if its only durable copy is destroyed. Do not let a stale region claim the same alias again while ownership is uncertain. For links that cannot be lost, acknowledge only after a durable remote copy, accepting added write latency.

<a id="distributed-rate-limiter"></a>

## 2. Distributed Rate Limiter

**Requirements.** Limit by tenant, user, or route; allow bounded bursts and return `429` with usable retry guidance when denied. Clusters should share a policy and enforce a known bound on combined admissions. Aim for a microsecond-scale *local* decision; measure networked [Redis](#term-cache) latency separately. A cross-region call cannot meet a microsecond budget.

**Estimates.** At 100,000 checks/s across three regions, a remote check per request would make 100,000 Redis calls/s. If regional gateways replenish chunks of 100 tokens and consume each chunk, steady-state replenishment averages about 1,000 calls/s; partially used or expired chunks add overhead. One million active buckets at 100 bytes of raw state is about 100 MB, before overhead and replicas.

**API.** Gateway-internal `check(policy_id, subject, cost) -> {allowed, remaining, retry_after_ms}`. Return `Retry-After` in whole seconds (round up) on HTTP denials. Keep policy version, capacity, refill rate, and failure policy explicit. The minimal [Lua](#term-lua) example below handles unit-cost requests.

**Data model.** `Policy(policy_id, version, capacity, tokens_per_second)`; Redis hash per policy version and subject with `credits` (1,000 units per token) and `last_ms`. For regional leases, store granted token count, expiration and lease ID at the authority; each gateway tracks unspent tokens locally.

**Architecture.**

```text
Request -> gateway -> local lease bucket -> upstream or 429
              +----> Redis authority on refill / exact shared check
Policy distribution -> gateways and Redis checks (versioned)
```

### Deep dive: Shared accounting, local grants, and time

For a fixed window, use an atomic Redis Lua operation to `INCR` a key containing the window ID and set its TTL on the first increment. Separate commands leave a crash gap; fixed windows also permit a near-double burst across a boundary. For controlled bursts, refill a [token bucket](#term-token-bucket) by elapsed time, cap at capacity and subtract one token atomically. The following Redis 7+ script uses the primary's clock; pass validated, bounded positive integers for capacity and refill rate and use one policy per key.

- **Exact shared check:** Keep capacity, current credit, and last refill together at one authority. Refill and spend in one operation. Use that authority's clock, not a timestamp supplied by the client. A backward wall-clock correction must not mint credit; a long forward jump can refill a bucket up to capacity immediately.
- **Local grants:** The authority deducts the grant when issuing it, not when a gateway later reports use. A gateway uses its own [monotonic timer](#term-clock) to enforce a conservative expiry. Reclaim unused grants only when the authority can rule out further spending. Choose small grants for strict burst control and larger grants only for trusted steady traffic.
- **Key lifecycle:** An idle bucket can expire after it would have refilled completely. Expiry before that point resets it early and can over-admit. Conversely, keeping idle keys forever lets one-time callers consume memory.
- **Failure boundary:** Decide what a healthy shared primary promises and what replica promotion can lose. Track fallback decisions separately from regular denials, and bound how much traffic a partitioned gateway can admit.

**Failure drill.** A gateway times out while asking for a grant. It must retry the same grant ID rather than ask for a fresh one. If the authority cannot answer, it may spend only tokens it already knows it owns. That can reject traffic unnecessarily, but it does not spend an unknown grant twice.

```lua
-- KEYS[1]: bucket key; ARGV[1]: burst capacity; ARGV[2]: tokens/second
local key = KEYS[1]
local capacity = tonumber(ARGV[1]) * 1000
local rate = tonumber(ARGV[2])
local clock = redis.call("TIME")
local now = tonumber(clock[1]) * 1000 + math.floor(tonumber(clock[2]) / 1000)
local state = redis.call("HMGET", key, "credits", "last_ms")
local credits = tonumber(state[1]) or capacity
local last = tonumber(state[2]) or now
local effective = math.max(now, last)
local fill_ms = math.ceil(capacity / rate)
credits = math.min(capacity, credits + math.min(effective - last, fill_ms) * rate)
local allowed, wait_ms = 0, 0
if credits >= 1000 then
    credits, allowed = credits - 1000, 1
else
    wait_ms = effective - now + math.ceil((1000 - credits) / rate)
end
redis.call("HSET", key, "credits", credits, "last_ms", effective)
redis.call("PEXPIRE", key, effective - now + fill_ms + 1000)
return {allowed, math.floor(credits / 1000), wait_ms}
```

**Scale and bottlenecks.** Shard independent buckets; one hot global key cannot be split without changing semantics. For a hard combined ceiling during an outage, use disjoint regional quotas and avoid lending capacity that another region may still spend. Leases reduce hot-path latency but can compress grants into a later burst: bound outstanding unspent tokens and choose short expiry, or use a shared check if the exact global admission timeline matters.

**Failure modes.** Redis failover can forget recent admissions with asynchronous replication; don't advertise an exact limit in that case. Only spend valid local budgets when disconnected, or explicitly choose a [fail-open](#term-failure-policy) policy for low-risk traffic. Lost responses to lease requests require idempotent grant IDs to avoid double allocation.

**Trade-offs.** Central enforcement is simple and precise on a healthy primary but adds a network hop. Local quotas are fast and partition-resilient but can strand unused capacity. A token bucket bounds burst size while a sliding window bounds the count over a rolling interval.

### Walk through a request

1. **Check:** The gateway resolves policy from the authenticated caller and route, then checks a local grant or the shared [token bucket](#term-token-bucket). Never derive the tenant from a caller-supplied field alone.
2. **Update:** For exact shared enforcement on one primary, the [Lua script](#term-lua) loads credits, refills for elapsed time, and records the result in one operation. For a [leased](#term-leases) budget, the gateway atomically spends a local token and requests a new grant only as needed.
3. **Respond:** Forward an admitted request. A denied request receives 429 and the estimated time until the next token. If enforcement is unavailable, apply the policy's [fail-open or fail-closed](#term-failure-policy) behavior; distinguish service outage from a real quota denial.

**Worked example.** With capacity 3 and a rate of 2 tokens/s, three simultaneous unit-cost requests pass; the fourth waits about 500 ms. After 250 ms the bucket has half a token, not a full token. Keeping fractional credit avoids losing refill progress on frequent requests.

### Why this tech and other options

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| **Redis Lua + token bucket** | Shared decision, atomic read/refill/spend, constant state per bucket | Network hop; an asynchronously promoted replica may lose admissions | Use for shared policies that need controlled bursts |
| Redis INCR + TTL fixed window | Simple and cheap | Can admit nearly two windows' worth across a boundary | Use for coarse abuse guards where edge bursts are acceptable |
| Exact sliding-window log | Enforces a rolling count | Keeps timestamps per request and must clean up expired entries | Use for low-volume expensive routes needing a rolling cap |
| Local budgets with central grants | Hot path avoids a network call | Can strand capacity; outstanding grants can bunch into a later burst | Use for the microsecond-scale local target and bound outstanding grants |
| Quorum-backed authority | Can make durable decisions before acknowledgment | Adds coordination latency and may deny during a partition | Use when losing granted budget on failover is unacceptable |

### Interview follow-ups: model answers

**What maximum overshoot is acceptable on failover?** Tie the limit to the downstream consequence. For a costly write API, start with zero extra admissions due to regional failover: preallocate disjoint budgets, never reissue a grant while another gateway can spend it, and deny on exhaustion. For low-risk reads, agree on a small numerical error budget and measure it. If one old grant of 100 could still be spent in each of three regions while a replacement authority grants those same tokens again, that scenario contributes up to 300 duplicate admissions. That is not a system-wide bound unless the number of outstanding grants and repeat failovers are also bounded. Track lost and outstanding grants, and do not claim exactness with asynchronous replication.

**How do you enforce both a per-user quota and a total tenant quota without partially consuming the wrong bucket?** Refill and check both in one atomic operation, deduct from both only if both have enough credit, and return the larger of their delays on denial. In [Redis Cluster](#term-redis-cluster), use the tenant as the hash tag for both keys so one script owns both. This can turn a very large tenant into a hot slot. For that tenant, consider disjoint tenant-budget allocations to gateways and enforce each user's quota at one owner. Don't independently debit two shards and assume a compensating refund is atomic.

**What if a client retries the same request after the limit service timed out?** Decide whether the policy counts each attempt or one logical action. Login guards often count each attempt; a billing quota may need to deduplicate by a stable operation ID. Store a prior decision alongside the debit for the latter, with a retention window that covers retries. Deduplicating limiter checks does not make the downstream action itself idempotent.

**How do you change the limit while old gateways still have valid grants?** Version the policy and send the update before switching. For an increase, new grants can follow the higher rule once the authority switches. For a strict reduction, stop old grants and wait for their conservative expiry, or revoke them through a check gateways must honor. A version change that simply starts a fresh full bucket can create an unintended second burst.

**Can you enforce a rolling limit with just two counters?** You can approximate it by weighting the previous fixed window based on how much overlaps the current rolling interval, then adding the current count. It assumes previous requests were spread evenly, which may be wrong for bursts. For an exact rolling cap, retain request times, or use a token bucket if smoothing is what the product really wants rather than enforcing a rolling count.

**What identity would you limit when many users share one IP address?** Prefer a verified account or tenant for signed-in actions. Use an IP-based rule as a secondary coarse protection, not as the only limit; a school or office may share one IP. For public traffic, combine route and trusted connection metadata and set generous shared limits with stricter rules for expensive actions. Do not trust forwarding headers from arbitrary clients.

**How would you keep the limiter's own p99 low under high traffic?** Measure the path in pieces: policy lookup, local check, network round trip, and Redis execution. Cache policy and use local budgets where the permitted error allows it. Avoid routing every request to one global key. Bound calls to Redis so a slow shard does not build an unbounded queue, and test the hottest keys as well as uniform traffic.

**What should happen when only one Redis shard is unavailable?** Keep independent healthy shards serving their keys. For affected keys, use only previously granted local capacity or follow the route's documented outage policy. Fail closed for expensive actions if necessary; do not claim a real quota denial when the check did not run. Return a temporary error where appropriate and monitor how many requests used fallback.

<a id="chat-application"></a>

## 3. Chat Application (WhatsApp / Slack)

**Requirements.** Direct and group chat, online/offline [presence](#term-presence), delivery/read receipts, and offline sync. Never acknowledge “sent” before durable acceptance. Guarantee order within a conversation, not globally. Aim for p99 online delivery below 300 ms within a region; presence may be stale by one heartbeat window.

**Estimates.** 20M users × 40 sent messages/day = 800M/day, about 9,260 messages/s average or 46,300/s at 5× peak. At 1 KB each, 30 days of messages are 24 TB raw. Two million online sessions on measured capacity of 50,000 sockets per gateway need at least 40 gateways before headroom; delivery fan-out and media bandwidth are separate.

**API.** Authenticated [WebSocket](#term-websocket) frames: `SEND(chat_id, client_message_id, body)`, `ACCEPTED(sequence)`, `MESSAGE(sequence, body)`, `ACK_DELIVERED(sequence)`, `ACK_READ(sequence)`. `GET /chats/{id}/messages?after={cursor}&limit=50` fetches missed history. Verify membership on send, delivery and history paths.

**Data model.** `Message(chat_id, segment, sequence, sender_id, client_message_id, body_ref)`, ordered by sequence within a bounded segment; `Membership(chat_id, user_id, role)`; per-device read/delivery cursors and expiring `Presence(user_id, device_id, gateway_id, expires_at)`. Keep attachments in object storage.

**Architecture.**

```text
Clients <-> WebSocket gateways -> durable ingress (Kafka, keyed by chat)
                  ^                        |
                  |                 ordered writer
           Redis Pub/Sub <--- fan-out <----+----> Cassandra / HBase
                                           +----> durable acceptance reply
Reconnect -> history API -> message store
```

### Deep dive: Durable ordering, reconnect, and device state

Route a chat to one ordered writer via its [Kafka](#term-streams) partition. Use its accepted-log position as an order key (e.g., offset within a stable chat routing epoch); gaps are normal because other chats may share the partition. A durable per-chat dedupe record maps sender and client message ID to the original sequence; persist acceptance and history together or replay reliably before ACK. Route online delivery via Redis Pub/Sub and a device-to-gateway registry, but never use Pub/Sub as history. Heartbeats refresh per-device TTLs; a user is online if at least one live session remains.

- **Ordering:** Assign a chat one writer at a time. Use a stable message ID across retries and an order key assigned by the writer. Ordering between two different chats is irrelevant, so split the load between chats. For an unusually hot chat, split delivery work before splitting the write sequencer.
- **Acceptance vs. delivery:** Acknowledge sent only once the durable path can reproduce the message after a crash. A quick online notification is expendable; the message is not. Persist a device's receipt independently of whether the sender's socket is still connected.
- **Catch-up:** Subscribe to live updates before loading a bounded history range. Keep a small buffer for concurrent arrivals, merge by the order key, and retry from the last saved cursor if the buffer fills. Periodic sync repairs lost notifications even when the socket never dropped.
- **Storage boundaries:** Segment long conversations to keep partitions manageable. Store attachments separately so replaying text history does not download media. Check access at query time, particularly when membership changes while a client is offline.

**Failure drill.** A device receives sequence 125 on its socket while the history query is still returning entries through 124. Hold 125 briefly, apply the history in order, and deduplicate if history also included 125. Save the cursor only after applying the data. Otherwise a crash could record progress past an unseen message.

**Scale and bottlenecks.** Bucket [Cassandra](#term-cassandra) partitions or HBase row keys by chat and segment to bound history scans. Large groups can make fan-out, not writes, the main load. Page history, fan out only to active sessions, and bound gateway send buffers. Keep strict sequencing for the hot chat even if delivery work is parallel.

**Failure modes.** A disconnected gateway or lost Pub/Sub event is repaired by [cursor](#term-cursor)-based replay; an expired cursor needs a snapshot. A writer replay must not duplicate accepted messages. When migrating a chat to a new partition, fence the old writer and cut over at a known cursor before issuing a new ordering epoch.

**Trade-offs.** A single conversation ordering point simplifies replay but bounds hot-chat write throughput. Approximate timestamp sorting scales more freely but does not give strict order. Cassandra/HBase support history scans with deliberate partitioning; relational storage is simpler for modest volume and richer queries.

### Walk through a request

1. **Send:** A connected client sends its message ID over a [WebSocket](#term-websocket). The gateway checks current membership and sends to [Kafka](#term-streams) using the conversation key. The ordered writer keeps the original ID and sequence on retry.
2. **Deliver:** Once the message and acceptance record are durable, the gateway acknowledges the sender. A fan-out worker publishes a lightweight event via [Pub/Sub](#term-pubsub) to gateways with active recipients. A recipient separately acknowledges delivery and marks the message read.
3. **Reconnect:** Renew device [presence](#term-presence), then load messages after the last stored [cursor](#term-cursor). Buffer live events briefly during catch-up and dedupe them by sequence. Detect gaps using a stream watermark or explicit sync checks; missing Kafka offset numbers alone are not a gap for that conversation.

**Worked example.** A 1 KB message to 10,000 active devices can cause about 10 MB of payload delivery, even though only one message body is stored. Send once per gateway when possible, and disconnect persistently slow sockets with a resume cursor rather than growing their buffers indefinitely.

### Why this tech and other options

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| **WebSockets** | One connection for incoming messages, sends and receipts | Stateful gateways and reconnect handling | Best fit for interactive two-way chat |
| SSE plus HTTP writes | Simpler one-way delivery over HTTP | Separate write path; still needs reconnect state | Choose for mostly read-only updates |
| **Kafka keyed by chat** | Durable ordered intake and replay | Partition changes need care; one hot chat has one ordering path | Use at this write volume and when ordering matters |
| Transactional database inbox | Fewer systems and simple atomic dedupe | Database serialization can limit big bursts | Start here for a smaller deployment |
| **Cassandra or HBase** | High write throughput with ordered, bounded chat history scans | Membership joins and arbitrary searches need separate models | Use for history at the stated retention and write volume |
| Relational history store | Straightforward transactions and support for joins | Large write and retention workloads may need shard management | Use when a measured smaller workload fits comfortably |
| **Redis Pub/Sub** | Fast signal to online gateways, independent of history queries | Can lose signals when a gateway is offline | Use only as a hint; Kafka and stored history remain durable |
| Durable delivery stream | Allows gateways or downstream services to replay signals | More offsets and storage to manage; a slow consumer can fall behind | Use when missed notifications must be replayed without a history read |

### Interview follow-ups: model answers

**How do you handle a huge public channel without creating a copy of every message for every member?** Store one ordered channel log. Save a read cursor per member or device, not a mailbox copy per message. Notify connected gateways, which can send to local members in batches; inactive members fetch pages from their cursor later. Coalesce unread updates, and use sequence ranges for catch-up. This saves storage writes, but sending the bytes still costs bandwidth for every connected recipient. Isolate very large channels so their fan-out does not stall direct messages.

**What must change for end-to-end encrypted group chats or multi-device key rotation?** With [E2EE](#term-encryption), encrypt on sending devices and decrypt on recipient devices using a vetted group messaging protocol and library. The server stores encrypted messages and routes them using non-content metadata. Model membership per device and track the current group key version. When a device joins or leaves, rotate for future messages and distribute updated key material only to eligible devices using the protocol's membership flow. Reconnect must handle pending key updates before decrypting later messages. Removing a device does not erase data it previously decrypted, and server-side search or moderation cannot assume readable messages.

**A message arrived on one device but not another. What does delivered mean?** Define the badge before implementing it: delivered may mean at least one recipient device acknowledged, while read means an explicit read action. Keep per-device cursors, and derive the user badge using the agreed rule. Update each cursor only forward so a slow device cannot remove a newer receipt. In large groups, summarize receipts instead of sending every device update to everyone.

**How do you attach a large file without blocking chat writes?** Issue an authorized multipart upload to object storage, then send a small message referencing the finalized attachment. Check size, completion, and access; defer publication if scanning is required. Fetch authorization depends on current conversation membership, not possession of the object key. Clean up abandoned uploads and avoid routing large payloads through WebSocket gateways or the ordered chat log.

**How do you preserve order when a client sends several messages and reconnects mid-send?** Keep unacknowledged client message IDs locally and retry them after reconnect. The server returns existing sequence numbers for duplicates. Display confirmed messages in server order, and mark pending messages separately rather than pretending their local order is final. If preserving a device's submission order is required too, send them sequentially or explicitly enforce a client sequence.

**What if a user is removed while they are offline?** Enforce membership on history reads and new delivery, not just at socket login. Store the removal point and decide whether former members may read earlier messages; this is product policy. In encrypted groups, change the group state for future messages. Neither the server nor key rotation can take back content already downloaded by the removed user.

**How do you support edits and deletes without confusing offline clients?** Send edits and deletes as ordered events referencing the original message ID. Store the current view for efficient reads, but retain enough event history to replay changes after reconnect. Apply newer versions only and keep a deletion marker through the replay window so a delayed old message cannot reappear. Set expectations about backups and copies recipients already saved.

**How do you make presence useful without flooding the system with updates?** Renew expiry per device on heartbeats, but publish only meaningful user-level changes such as first active device and last device going inactive. Show presence only to authorized viewers and coalesce rapid transitions. Treat an expired session as a hint rather than proof a person left; mobile apps sleep or lose connectivity. A lost presence signal should not affect durable delivery.

<a id="video-streaming"></a>

## 4. Video Streaming (Netflix / YouTube)

**Requirements.** Resumable uploads, upload status, multiple renditions, global on-demand playback, and access checks for private videos. Aim for time-to-first-frame below two seconds on a supported network; prioritize playback over new transcoding during a disruption. Live ingestion is out of scope.

**Estimates.** One million concurrent viewers at 3 Mb/s average need 3 Tb/s edge egress; with a 95% byte hit rate, origins serve about 150 Gb/s before overhead. 100,000 daily uploads at 500 MB add 50 TB/day of source files plus rendition outputs. At four-second segments, viewers request about 250,000 video segment GETs/s before manifests or separate audio tracks.

**API.** `POST /uploads` → upload ID and presigned part URLs; `POST /uploads/{id}/complete` supplies part identifiers; `GET /videos/{id}` returns processing status; `GET /videos/{id}/playback` returns an authorized manifest URL. Upload bytes directly to [S3](#term-s3); retries reuse the upload ID.

**Data model.** `Video(id, owner_id, visibility, source_key, status, published_version)`; `Rendition(video_id, version, codec, bitrate, dimensions, manifest_key)`; `Job(video_id, version, stage, rendition, state)`. Store source and versioned output objects in S3, and metadata in a database.

**Architecture.**

```text
Creator -> upload API -> multipart URLs -> S3 source
S3 source -> event queue -> DAG scheduler
                                 |
              probe -> parallel encode -> package/QC -> publish
                                                           |
Viewer <- HLS/DASH segments <- CDN <- versioned S3 renditions
```

### Deep dive: Encoding dependencies, publication, and playback

Probe the source, then fan out per-rendition encoding jobs. Align keyframes and segment boundaries so a player can switch quality. Package into [HLS](#term-streaming) playlists or DASH MPDs; common CMAF media segments can be shared where clients support the same codec/encryption profile. Publish only when the manifest references durable segments. The player uses throughput and buffer estimates to select an adaptive bitrate ([ABR](#term-abr)) rendition; downshift before the buffer empties.

- **Pipeline inputs:** Verify the finalized source object, inspect audio/video tracks, and choose compatible codecs and target bitrates. Treat jobs as repeatable by source version and output profile. A slow or broken rendition should not require encoding successful renditions again.
- **Publication:** Write segments to immutable versioned paths first, then publish a manifest that references only verified outputs. Keep the previous version active until the new version passes playback checks. An interrupted publish must leave either the old playable version or a complete new one.
- **Playback:** Start at a conservative bitrate, then combine measured download speed with buffer health. Make switches at aligned segment boundaries. Downshift quickly when the buffer falls; raise quality cautiously so short bandwidth spikes do not cause repeated swings.
- **Edge behavior:** Cache shareable segments under stable keys and validate access before serving protected content. Keep playback and upload capacity separate. Observe startup time, quality switches, and rebuffer time by device and region so a good overall average cannot hide a broken platform.

**Failure drill.** A transcoder publishes a playlist before its last segment is available. Clients then see a valid playlist but fail partway through playback. Keep new outputs private to the processing workflow until verification passes, then switch the published version in one update. Retain the previous version for players already using it.

**Scale and bottlenecks.** Size transcode workers from uploaded minutes, measured encode speed and rendition count rather than file bytes alone. Use queue age for autoscaling. Cache immutable segments under versioned keys and use origin shielding to limit sudden miss bursts. Keep short-lived or signed authorization separate from the shared segment cache policy; validate access at the edge for protected content.

**Failure modes.** Duplicate upload events should not duplicate work: key jobs by video, version, stage and rendition. On a failed rendition, retry or publish a manifest that excludes it. Keep the previous playable version until the new one is ready. For [CDN](#term-cdn) outages, use alternate CDN routing if available and degrade bitrate rather than flooding the origin.

**Trade-offs.** Short segments speed up ABR switching but increase request overhead. More rungs improve quality across devices but consume encoding and storage. Faster encoders reduce pipeline latency at the cost of compression efficiency.

### Walk through a request

1. **Upload:** Ask for an [S3 multipart upload](#term-s3), upload parts in parallel, retry missing parts only, then complete the upload. Verify the finalized object before accepting a processing job; expire abandoned multipart uploads.
2. **Prepare:** The [DAG](#term-dag) waits for source inspection, then runs per-rendition [transcoding](#term-video). The packager aligns segment boundaries and writes versioned [HLS/DASH manifests and segments](#term-streaming). A publish step changes the visible version only when references are ready.
3. **Play:** Check access and return a manifest. The player requests segments from the [CDN](#term-cdn), starts at a conservative quality, then uses [ABR](#term-abr) to change it. CDN misses go to an origin shield or storage, not through the upload API.

**Worked example.** A four-second segment at 3 Mb/s is roughly 1.5 MB. At a sustained 2 Mb/s it takes around six seconds to download, so playing that rendition would drain about two seconds of buffer per segment once playback is underway. Switch down before the buffer is gone.

### Why this tech and other options

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| **Direct multipart S3 upload** | Retries individual parts; app servers don't relay video bytes | Must manage incomplete uploads, access and completion | Use for large creator uploads |
| Upload through the app | Central validation and a simple client flow | Adds bandwidth and long-lived connections to the app | Use for small files or a required inline inspection stage |
| **DAG rather than one encoding job** | Parallel renditions and per-stage retries | Needs scheduling, versioning and cleanup | Use when multiple encodes and packaging have dependencies |
| One encoding job per video | Simple tracking and fewer moving parts | One failure can force every rendition to be encoded again | Use for small upload volume and a short rendition ladder |
| **HLS/DASH with CDN** | Broad device support and adaptive quality; cacheable segments | Manifests and many segment requests add complexity | Use for global on-demand video with variable network speeds |
| Progressive single-file playback | Minimal pipeline and easy download | One quality by default and less adaptation | Use for small clips or offline download |

### Interview follow-ups: model answers

**How would you add live streaming or DRM?** For live, replace completed-file input with a continuous ingest stream, segment as media arrives, and update a rolling manifest. Keep immutable segment URLs, use short caching for the live manifest, measure how far behind live the player is, and plan failover for the ingest and encoding workers. For [DRM](#term-drm), encrypt media using an established packaging pipeline and require the supported player to obtain a license after an entitlement check. Keep the license service separate from segment delivery; the CDN can cache encrypted segments without holding viewer licenses. Plan for platform compatibility and license-service failure.

**What metrics distinguish a slow origin from a client whose network cannot sustain the selected bitrate?** Split segment timing into time to first byte and download duration. At the CDN, compare cache hits and misses, origin fetch latency and errors by region, and origin saturation. If many users at one edge have slow misses but normal hits, investigate the origin path or shielding. If edge responses start quickly but one access network has low download throughput and frequent downshifts, the player's network is a better candidate. Correlate with chosen bitrate, buffer level, rebuffer time and device network; neither signal alone proves the cause.

**How would you estimate how many transcoding workers to start with?** Measure how many input minutes one worker can encode per minute for each profile, then multiply uploaded minutes by the measured work per profile. Divide by useful worker time in the target processing window. Leave room for retries and variable source complexity. Prefer queue age and time-to-playable over average worker utilization when deciding whether to add capacity.

**Can you play a video before every resolution is ready?** Yes, if the product permits partial publication. Publish a manifest only with verified complete renditions, perhaps low and medium first. Add higher qualities in a new manifest version after they pass checks. Keep old segment URLs valid long enough for existing players. Mark unavailable features such as a promised caption track explicitly rather than silently publishing an incomplete accessibility experience.

**How do you stop private videos leaking through a shared CDN cache?** Validate the viewer's entitlement before serving a cached response, ideally at the edge. Keep media bytes shareable only when the authorization layer gates every request, including segment requests. Do not put user-specific manifest content in a shared cache. Use short grants and define a revocation window; a downloaded unprotected copy cannot be recalled.

**What if a popular new video produces a cold-cache storm?** Prewarm the safest high-demand renditions at key edges and use an origin shield to combine identical misses. Limit outstanding origin fetches and avoid invalidating every segment at once. If necessary, start users on a cached lower bitrate. Monitor origin request rate and cache miss latency separately so you can see whether the shield actually absorbs the surge.

**Why not choose one segment duration for every client and use case?** Short segments help startup, quality switches, and live delay, but increase requests and may lower compression efficiency. Longer segments are easier on request overhead but slower to switch when bandwidth drops. Choose by playback mode and test on weak networks. Compare startup, rebuffering, quality and origin load rather than optimizing for one metric.

**How would you roll out a new codec without breaking older devices?** Keep older encodes available and select the manifest from known device capabilities. Start the new codec on a small eligible cohort and compare decode errors, startup delay, bitrate, and battery impact. Roll back by restoring the prior manifest choice, not by deleting media during active playback. Only remove old versions after the compatibility and retention windows end.

<a id="ride-sharing"></a>

## 5. Ride-Sharing (Uber / Lyft)

**Requirements.** Drivers publish location and availability; riders request a quote and trip; dispatch offers a trip to eligible drivers; both sides receive live state updates. A driver cannot be assigned to two active rides. Aim to find a candidate within two seconds in a healthy metro; [GPS](#term-gps) and supply estimates can be briefly stale, confirmed assignments cannot.

**Estimates.** 500,000 online drivers publishing every five seconds produce 100,000 updates/s. At 120 bytes per update, that is 12 MB/s of raw ingress before protocol overhead. Two million rides/day average about 23 requests/s, or about 116 at a 5× peak; a stadium [surge](#term-dispatch) can still dominate one local partition.

**API.** Driver [WebSocket](#term-websocket) `LOCATION(driver_seq, lat, lon)`, `TRIP_OFFER(offer_id, expires_at)` and `ACCEPT(offer_id)`. `POST /quotes` → price and expiry; `POST /rides` with quote ID and idempotency key → ride ID and dispatch state; `GET /rides/{id}` gives a snapshot after reconnect.

**Data model.** `DriverLocation(driver_id, cell_id, lat, lon, sequence, updated_at)`; `DriverAssignment(driver_id PK, active_ride_id, version)`; `Ride(id, rider_id, driver_id, status, quote_id, version)`; `Offer(id, ride_id, driver_id, deadline)`. Put assignment and trip state under one transactional authority per dispatch region; transient GPS data stays in the geo layer.

**Architecture.**

```text
Driver -> WebSocket -> location ingest -> metro geo-index
Rider  -> quote API -> pricing (local demand + available supply)
Rider  -> rides API -> matcher -> geo candidates -> ETA ranking
                         +----> driver offer -> transactional assignment
                         +----> state events -> rider and driver sockets
```

### Deep dive: Spatial matching, offers, and trip ownership

Use [S2](#term-geo) or H3 cells for hierarchical partitioning and neighborhood expansion. Redis GEO can do a radius lookup within metro shards; query neighboring shards too, then filter stale or unavailable candidates and rank a short list by road ETA. Treat GEO results as candidates, not authoritative availability. Set surge using recent demand and *available* supply in a local area, smooth noisy ratios, bound the multiplier, and attach an expiry to each quote. On acceptance, atomically condition the write on both the ride being unassigned and the driver having no active ride; publish the resulting state via an outbox.

- **Location intake:** Keep the latest location per driver, with a session identifier and a sequence. When a device reconnects and starts counting again, accept updates only from its current session. Remove old cell entries eventually and confirm freshness from the latest location record before ranking.
- **Candidate search:** Start close to the pickup and widen the area only as needed. Check neighboring cells and deduplicate drivers that show up in both after a move. Use road ETA for a short list, and skip candidates whose trip history or current state says they cannot take the ride.
- **Offer and accept:** Give each offer a deadline and retain the ride and driver identities. Two drivers can accept a parallel batch, but one transaction decides which valid offer wins. Send a definite outcome to the others; a lost response must not appear as a second assignment.
- **Pricing and updates:** Hold a quote until its stated expiry. Smooth local demand changes and keep pricing separate from assignment. Publish committed trip versions so reconnecting apps can replace stale state without replaying obsolete GPS points.

**Failure drill.** A driver accepts an old offer after receiving a newer one. Validate the offer identity and deadline against authoritative state and check that the ride and driver are both still free for assignment. A stale notification may briefly confuse the app, but it must never override a committed trip.

**Scale and bottlenecks.** Partition by metro and subdivide dense cells. Coalesce location updates before fan-out, and rate-limit expensive ETA queries to the best geometric candidates. Give matching and assignment separate capacity from high-volume GPS ingestion.

**Failure modes.** Reject older location sequences within a session, expire silent drivers, and tolerate duplicate candidates during cell moves. Late or duplicate accepts cannot win an expired or already assigned offer. Reconnect clients to a snapshot plus events after a known sequence; during pricing overload, use a recent quote only within its declared validity.

**Trade-offs.** Sequential offers reduce contention but can take longer; small parallel offer batches improve response time at the cost of more declined accepts and driver interruptions. Finer geo cells reduce per-cell work but increase boundary queries.

### Walk through a request

1. **Location write:** Accept a GPS update only if its sequence is newer for the driver's active session. Store the latest location and update its [geospatial cell](#term-geo). Drop candidates whose last update is too old even if their cell entries remain.
2. **Quote and match:** Use the local demand/supply picture for a time-limited quote. Read nearby cells, include neighbors, filter for availability, then calculate road ETA for a short list. A driver across the river may be geometrically close but slow to reach the rider.
3. **Accept and read:** When an offer comes back, verify the offer deadline and condition one transaction on the ride still being unassigned and the driver having no active trip. Serve the authoritative trip status through the API; push versioned updates to both apps. On reconnect, use a snapshot when earlier updates cannot be replayed.

**Worked example.** If the geo lookup returns 200 candidates but you calculate road ETAs for only 20, you make one-tenth as many route estimates. Measure how often the shortlist misses a faster driver before making it smaller.

### Why this tech and other options

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| **H3 or S2 + Redis GEO** | Cells help route across shards; Redis finds nearby points quickly | Neighbor checks and stale entry cleanup are essential | Use for high-rate live locations; choose the cell system the team can operate |
| PostGIS | Handles spatial predicates, joins, and durable records | High-frequency GPS writes compete with queries | Use for smaller live workloads or durable trip geography |
| **WebSockets** | Carries driver GPS, offers and replies on one connection | Requires reconnects and bounded buffers | Use for frequent interactive updates |
| HTTPS uploads + push/SSE | Simpler independent upload and delivery paths | Less uniform latency; two channels to coordinate | Use for background clients or as a fallback |
| **Transactional assignment + outbox** | Prevents two assignments even with duplicate offers; publishes after commit | Requires one authority and contention handling | Use for final matches, never Redis GEO alone |
| Serialized matcher per zone | Easier local ordering and fewer concurrent writes | Ownership changes and zone hotspots need care | Use when concurrent assignment retries become the bottleneck |
| **Bounded local surge rules** | Easy to explain and adjust; responds to supply gaps | Can oscillate if demand estimates jump | Use smoothed rules first and monitor outcomes by zone |
| Fixed price or learned dynamic pricing | Fixed is predictable; learned pricing can use richer signals | Fixed prices cannot respond to local gaps; learned pricing is harder to validate and audit | Use fixed pricing when predictability dominates, or consider learned pricing only after gathering reliable outcome data |

### Interview follow-ups: model answers

**How would you handle drivers crossing a regional ownership boundary during a trip?** Separate routing GPS from owning the trip. The original region remains authoritative for the active ride while the new region may relay GPS updates. Exclude the driver from new matches on both sides until the trip ends. Then transfer availability by recording a new ownership version and rejecting writes with the older version. If the original region is unavailable, don't let the new region independently assign the driver; a deliberate transfer protocol must settle ownership first.

**How would you measure whether surge improves matching rather than just raising prices?** Compare similar geo/time groups, such as matched time blocks across comparable zones. Use area-level tests because drivers can move between offers. Measure the share of requests matched within the target, time to match, pickup ETA, cancellation, and whether additional drivers become available. Also watch price and conversion: a higher match rate caused only by users abandoning expensive quotes does not show more rides were served. Use safety, affordability and revenue guardrails and stop if they are breached.

**How do you avoid sending offers to drivers who have gone offline?** Give live location and driver presence short validity windows. Filter again before making the offer and require a current session plus timely accept. If the candidate becomes unavailable before the transaction, try the next candidate. Do not make a driver available merely because an old point still appears in Redis.

**What if a rider cancels while the driver accepts?** Order both actions through the same authoritative ride state. If cancellation wins first, the assignment predicate fails and the driver gets a clear cancellation. If assignment wins first, use the post-assignment cancellation policy and release the driver in a valid transition. Send the latest state on reconnect so both apps converge.

**How would you handle a stadium exit that overloads one cell?** Split intake for the dense cell and combine candidate results, but keep one authority for each driver's assignment. Coalesce GPS updates, limit ETA calls, and expand to nearby cells only when needed. Delay or decline new requests rather than allowing an unbounded dispatch queue. Watch wait times for nearby normal neighborhoods too.

**How do you avoid sending drivers in circles to reach nearby riders?** Rank a short list by road ETA, not straight-line distance alone. Include constraints such as one-way roads, highway barriers, pickup side, and whether a driver can legally stop there. If the routing service times out, use a conservative fallback and track how often fallback rankings lead to late pickups.

**How do you keep a quote fair when surge changes before a rider confirms?** Store the accepted quote version with its expiry, route estimate, and price rules. Honor it within that window and present any refreshed price for explicit confirmation after expiry. Do not recalculate the multiplier halfway through booking without telling the rider. Separately define changes allowed for material trip changes, such as a new destination.

**How do you handle loss of GPS connectivity during an active ride?** Keep the committed assignment even if live dots stop moving. Show the last update with its age and avoid claiming a precise ETA. When connectivity returns, accept updates from the current session, restore the trip summary, and replay only needed state changes. Provide a separate recovery path if a driver cannot report trip completion.

<a id="flash-sale-ticket-booking"></a>

## 6. Flash Sale / Ticket Booking

**Requirements.** Queue burst traffic, show availability, hold stock or selected seats for a limited time, accept payment, and confirm or release. Never oversell; browse views may be stale, but hold and confirmation outcomes must be authoritative. Give queued users a status without overloading checkout.

**Estimates.** Two million arrivals in one minute average about 33,300 requests/s in that minute. If measured checkout capacity is 1,000 hold attempts/s, a backlog of 120,000 admitted attempts takes at least 120 seconds to drain after arrivals stop. For 20,000 seats and two seats per successful order, at most 10,000 orders can succeed; the queue needs bounded admission rather than accepting everyone into the purchase path.

**API.** `POST /sales/{id}/join` → `202 {queue_token, status_url}`; `POST /holds` with admission token and requested items → hold ID and expiry; `POST /holds/{id}/checkout` with an idempotency key begins payment; `GET /orders/{id}` returns pending, confirmed, or failed. Scope admission tokens to the sale and user.

**Data model.** `Seat(sale_id, seat_id, state, hold_id, expires_at, version)` for assigned seats, or `Inventory(sku, available, version)` for fungible stock. `Order(id, hold_id, user_id, payment_ref, status)`, with unique idempotency keys and a durable payment [outbox](#term-outbox).

**Architecture.**

```text
Buyers -> edge waiting room -> bounded admission -> checkout
                 |                                   |
          Kafka admission events              Redis lock (optional)
                                                     |
                                           authoritative inventory DB
                                                     |
                                             outbox -> payment worker
```

### Deep dive: Admission, holds, and payment boundaries

[Kafka](#term-streams) can buffer admission work durably; use a sale or shard key when order matters, and acknowledge that ordering is per partition, not global FIFO across shards. A [Redis distributed lock](#term-leases) with an owner token and TTL can reduce hot-row collisions, but expiry, pauses, or failover mean it cannot guarantee exclusive access. Release only if the token still matches; if external writes depend on a lease, fence stale holders at the resource. Enforce correctness in the database: for fungible stock, condition the decrement on sufficient availability and the expected row version. For assigned seats, validate version and hold ownership and update all seats in one transaction or roll the whole batch back.

- **Admission:** A waiting-room token identifies a buyer's attempt; rejoining after a refresh should not create another place. Rate admission by measured ability to acquire holds, not raw queue size. Reduce admissions when commit latency, conflicts, or payment backlog rise.
- **Inventory:** Seats move from available to held to payment pending to booked. Unpaid holds can expire; payment-pending seats require a known payment outcome before release. Use database time and only release rows still tied to the current hold. For a fungible SKU, validate that stock stays nonnegative in the same write that claims it.
- **Contention:** A short Redis lock can reduce failed database attempts but does not replace the version or ownership predicate. Retry ordinary conflicts only while useful, and do not immediately requeue a buyer who requested a sold seat without letting them choose another.
- **Payment handoff:** Record the payment request before sending it, dedupe callbacks, and use a monotonic order state machine. Monitor the age of pending orders and route unresolved provider results to reconciliation; a timeout is not permission to sell the seat again.

**Failure drill.** Redis reports that a hold lock expired while the original process was paused. Another process can acquire the lock. The old process's database update must still fail if its version or hold ID is obsolete. Test the pause at the point between acquiring the lock and making the database write.

**Scale and bottlenecks.** Separate browse and checkout capacity; serve approximate availability from a cache. Seat sections can isolate contention if the common request fits one section. For one hot SKU, serialize requests per stock partition or preallocate disjoint stock pools; adding checkout workers does not remove a single inventory row's write bottleneck.

**Failure modes.** Hold expiry uses database time and only reclaims seats still owned by that hold. Authorize payment outside the DB transaction; validate the hold again when creating a pending booking, persist a capture intent, and confirm after successful capture. Void a late authorization; reconcile an unknown capture before releasing a pending booking. Outbox delivery and payment calls must tolerate retries.

**Trade-offs.** [Optimistic locking](#term-locking) works well at low contention but can create retry storms under high contention; a single writer or ordered admission can be more predictable. Global FIFO is expensive and can reduce throughput. Report the specific fairness guarantee you implement, such as FIFO within a sale partition.

### Walk through a request

1. **Queue write and status read:** The waiting room gives each buyer a stable place and throttles checkout admission. Publish admission work to [Kafka](#term-streams) and let buyers poll a lightweight status endpoint with a suggested interval. Do not have every buyer repeatedly query the inventory database.
2. **Hold:** Validate the admission token. Optionally take a short [Redis lease](#term-leases) to reduce collisions. In the database, claim every requested seat in one transaction, checking version and expiry; if any seat can't be claimed, roll back. A catalog snapshot never guarantees a hold.
3. **Checkout:** Authorize payment, check that the same hold is still valid, and persist a pending order and [outbox](#term-outbox) entry together. Capture using a stable payment key and confirm only when the result is known. On failure, release only holds or reservations owned by that order.

**Worked example.** Buyers A and B both see seat 7 at version 14. A's conditional update wins and writes version 15. B's version-14 update affects zero rows. If B requested seat 8 too, roll back B's changes to seat 8 in the same transaction.

### Why this tech and other options

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| **Waiting room + Kafka** | Keeps burst traffic away from checkout and preserves admitted work | Adds queue delay and requires explicit fairness rules | Use when arrivals greatly exceed safe checkout capacity |
| In-memory queue or direct load shedding | Low overhead | Loses position on restart or makes users retry | Use only if retaining a queue position is not required |
| **Optimistic database update** | Clear stock invariant without waiting in ordinary cases | Conflicts can trigger many retries | Use for authoritative updates; bound retries on hot stock |
| Pessimistic database row locks | Transactions wait instead of repeatedly conflicting | Lock waits and deadlocks; avoid external calls while holding locks | Use for short multi-seat decisions when conflicts are frequent |
| **Optional Redis distributed lock** | Reduces competing database attempts | Expiry/failover mean it cannot enforce correct inventory | Use only after measuring a contention benefit |
| Single writer per stock pool | Predictable ordering for a hot item | One writer bounds throughput; ownership changes need care | Use for extreme contention on one stock key |

### Interview follow-ups: model answers

**How do multi-seat bookings remain all-or-nothing when inventory is partitioned?** Prefer partitioning by show so all seats for a typical purchase are in one transaction. Detect cross-partition orders before holding anything. If they must be supported with strict atomicity, use a database offering cross-shard transactions or a durable [two-phase commit](#term-two-phase-commit) coordinator and accept that a failure can temporarily block participants. A saga can reserve seats separately, but partial holds are visible to other buyers; compensate on failure and do not advertise it as atomic. Never confirm until all seats are secured.

**What happens when the user is charged but the application sees a timeout?** Treat a timeout as unknown, not declined. Persist a stable order and payment key before the call, keep the seats associated with the pending order, and ask the provider for the existing payment result or wait for a verified webhook. Record the result once. Confirm if captured; release if definitively failed. If capture succeeded but the order cannot be fulfilled, record and issue an idempotent refund. Show “payment pending” while reconciling instead of asking the customer to pay again.

**How do you preserve a buyer's place if they refresh or switch devices?** Persist admission identity separately from the browser connection. Tie the token to the sale and buyer, let authenticated devices retrieve the same status, and avoid issuing a new place for every reload. Expire abandoned places under a published rule. A queue position is not a promise that any particular seat will remain available.

**How do you make seat-map colors useful when the cache is stale?** Serve an approximate view with a recent update time and check against the database at hold time. On conflict, return the seats that can no longer be requested and refresh the affected section. Avoid implying a green seat is reserved for that user. Do not run all browse reads on the transaction path just to make colors perfectly current.

**How do you prevent a single buyer from sitting on all the stock?** Limit active holds and total seats per account or sale policy. Use a short deadline and do not extend a hold indefinitely on each request. Enforce these limits alongside stock changes or with a carefully bounded admission rule. Handle accessibility and group booking exceptions through explicit policy rather than hidden bypasses.

**What if the hold expiry worker and checkout start at the same moment?** Have both transactions condition their update on the same hold identity and current state. Checkout can move an unexpired hold to payment pending; expiry can reclaim only an eligible held row. Only one transition should win. Reconcile any previous payment authorization instead of assuming a losing checkout never reached the provider.

**When would you choose a queue over letting buyers retry immediately?** Use a queue when arrivals far exceed hold capacity and preserving order has value. Bound its length and tell buyers when to poll. Shedding load is simpler if waiting would be misleading or inventory is already exhausted. A queue buys time, not capacity, and a long queue can turn a short spike into a long period of bad service.

**How do you test that the system never oversells?** Start with known stock, then race many holds, expiries, checkouts, and repeated payment callbacks against it. Assert that active claims plus booked units never exceed the pool and no seat has two winners. Repeat with process restarts and timeouts after database commits. Inspect database state and durable outcomes, not just HTTP success counts.

<a id="distributed-id-generator"></a>

## 7. Distributed ID Generator

**Requirements.** Generate unique, approximately time-sortable 64-bit IDs without a remote call for each ID. Keep the hot path local. Preserve uniqueness across workers, restarts, and clock regressions; total event order is out of scope.

**Estimates.** The classic [Snowflake](#term-snowflake) layout uses one zero sign bit, 41 timestamp bits, 10 worker bits, and 12 sequence bits. That supports 1,024 workers, 4,096 IDs per worker per millisecond, and an epoch span of about 69.7 years. At 2M IDs/s evenly spread across 100 workers, the average is 20 IDs per worker per millisecond; burst and clock behavior determine actual capacity.

**API.** Application-local `next_id() -> int64`; surface overload or clock rollback as a retryable failure. Serialize as a decimal string in browser-facing JSON to avoid [IEEE-754](#term-bits) integer precision loss.

**Data model.** `WorkerSlot(worker_id, owner, valid_until, timestamp_high_water)` only if worker assignment is dynamic; the process maintains last emitted millisecond and sequence. Every generator must share an epoch and bit layout.

**Architecture.**

```text
Startup/control plane -> allocate exclusive worker slot -> process
Application -> local library -> clock + worker ID + sequence -> 64-bit ID
```

### Deep dive: Bit budget, local issuance, and safe worker reuse

Pack the elapsed milliseconds, worker number and sequence. Within one worker and millisecond, increment the sequence; when it is exhausted, wait for the next millisecond or reject. On rollback, stop until the clock catches up or use a durable, bounded logical timestamp policy. The sample is a single-threaded local issuer; production callers must serialize calls and guard worker reuse separately.

- **Bit budget:** Preserve the agreed field widths and epoch at every caller. More worker slots cost either sequence space or lifetime. Treat a format change as a compatibility decision for storage, API clients, and routing, not just a new shift in the generator.
- **Fast path:** Serialize work within a process, read the elapsed millisecond, and increment only if it matches the last timestamp. No remote call is needed on this path. When the sequence reaches its limit, wait or return a retryable failure instead of wrapping it.
- **Restart safety:** Bind the worker slot to a durably reserved timestamp range. A later incarnation of that slot uses only a disjoint higher range. Do not permit a paused process to write beyond its reserved interval, even if a lease appears valid locally after a long pause.
- **Operational limits:** Monitor clock regressions, rejected IDs, range exhaustion, and time until epoch rollover. Test continuous near-capacity bursts and cold starts. The store's unique key still protects the record if a caller misconfigures a generator.

**Failure drill.** A process dies after it reserves timestamps but before it logs any IDs. Its replacement must treat the entire reserved range as potentially used, not just the entries it can prove were issued. Gaps are harmless. Reusing even one timestamp and sequence for that worker could collide with an ID sent before the crash.

```python
class Snowflake:
    def __init__(self, epoch_ms: int, worker: int):
        if not 0 <= worker < (1 << 10):
            raise ValueError("worker outside 10-bit range")
        self.epoch_ms, self.worker = epoch_ms, worker
        self.last_ms, self.sequence = -1, 0

    def next_id(self, now_ms: int) -> int:
        elapsed = now_ms - self.epoch_ms
        if not 0 <= elapsed < (1 << 41):
            raise ValueError("timestamp outside 41-bit epoch")
        if elapsed < self.last_ms:
            raise RuntimeError("clock moved backward")
        sequence = self.sequence + 1 if elapsed == self.last_ms else 0
        if sequence >= (1 << 12):
            raise RuntimeError("millisecond exhausted; retry later")
        self.last_ms, self.sequence = elapsed, sequence
        return (elapsed << 22) | (self.worker << 12) | sequence
```

**Scale and bottlenecks.** Put the library in each process to avoid a network bottleneck. Allocate worker bits according to expected total instances; adding worker bits costs timestamp span or per-worker throughput. Date-locality can help B-tree indexes but concentrating these IDs into one range shard can create a write hot spot.

**Failure modes.** Never let two processes emit with the same worker ID for overlapping timestamp ranges. For elastic workers, enforce exclusive grants and persist a timestamp high-water bound before issuing that range; a replacement starts strictly above the previous reserved range. An issuer that cannot renew must stop before its permit expires. A lease alone does not protect against paused or partitioned issuers. Alert on clock regressions and plan the epoch rollover in advance.

**Trade-offs.** A database sequence simplifies uniqueness but introduces a dependency; block allocation amortizes that dependency and tolerates gaps. [UUIDv7](#term-uuid) is approximately time-sortable and avoids explicit worker assignment through probabilistic uniqueness, but it uses 128 bits. Snowflake order across workers is approximate and not causal.

### Walk through a request

1. **Startup:** Obtain a worker number and a disjoint timestamp range. Persist the reservation before issue; a crashed process may waste the unused range but may not give it back based on a guess.
2. **Generate:** Read the clock, validate that the elapsed timestamp is in the authorized range, and update the local sequence as one critical section. Pack the fields. The sample shows field packing and local checks, not the startup protocol or concurrency control.
3. **Use and read:** A caller inserts the resulting ID under a unique key and exposes it as text in JSON if needed. Given an ID, reading its packed timestamp needs only the agreed layout and epoch, not a service lookup. Approximate time order is useful for sorting, not for proving causality.

**Worked example.** With elapsed millisecond 1, worker 2, sequence 3, the packed value is 4,202,499: 4,194,304 for time, 8,192 for worker, and 3 for sequence. The same worker in the next millisecond starts again at sequence zero.

### Why this tech and other options

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| **Local Snowflake generator** | Compact 64-bit ID and no network call per ID | Clock, slot, and restart rules require care | Use when compact time-sortable numeric IDs are required |
| Database sequence | Straightforward uniqueness managed by database | Network call or database dependency for allocation | Use when one database already owns creation and load is modest |
| Sequence block allocation | Local fast path and no wall-clock dependence | Gaps are normal and global issuance order is not guaranteed | Use for numeric IDs that need uniqueness but not timestamp fields |
| UUIDv7 | No explicit worker slot, widely usable with 128-bit storage | Larger keys; probabilistic uniqueness | Use when interoperability and low coordination matter more than 64-bit size |

### Interview follow-ups: model answers

**How would you change the layout to support 4,096 workers?** Use 12 worker bits instead of 10. One choice is sign 1, timestamp 41, worker 12, sequence 10. That keeps the same epoch span and reduces each worker to 1,024 IDs per millisecond. If burst capacity is more important, keep 12 sequence bits and use 39 time bits, about 17.4 years. Version the layout or use a new namespace when migrating; do not let old clients silently decode new IDs as old ones.

**How would you prove an ID cannot be reused after a crash with a backward clock?** Show that the three fields cannot all match for two issuances. Different worker IDs already differ. For the same worker, issue only from disjoint, durably reserved timestamp ranges across process incarnations. Inside a range, serialize increments, reject clock rollback, and reject a full sequence until time advances. On restart, read the durable upper bound and wait or use a permitted logical time above it. Fail closed if reservation state cannot be trusted; merely waiting for a local clock tick after restart does not suffice.

**Why not use the machine's IP address as the worker number?** IP addresses change, can be reused, and may collide across networks or environments. Truncating or hashing an IP into ten bits adds more collisions. Assign an explicit worker slot with a durable ownership rule. For static deployments a registry can assign slots ahead of time; elastic fleets need a reuse protocol.

**What happens when a process reaches its sequence limit early in a millisecond?** Do not wrap to zero: that would repeat an ID under the same timestamp and worker. Wait until a later authorized millisecond or return an overload error. Track how often this happens and shift load to other workers if needed. If you use logical time to advance early, bound the lead over real time and persist the reserved range.

**How do you roll out a new epoch or layout with old clients still running?** First separate the namespace, for example by storing a format identifier beside the value or using a distinct ID space. Publish the new decoding rules and migrate readers before switching writers. An epoch reset alone may recreate old numeric values. Keep legacy decoding until old records and dependencies no longer need it.

**Can you derive an exact order of operations from the generated ID?** No. Different workers can have skewed clocks, and the worker field breaks equal-millisecond ties without knowing which event occurred first. Use the ID for rough time sorting and stable tie-breaking only. For the order of chat messages or ledger writes, use the sequence or commit order from the relevant authority.

**What if worker assignment is down while the application is running?** A process with a still-valid, durably reserved range may continue within it if policy permits. A new process should not guess a worker number, and an exhausted process should stop until it can renew. Return a retryable failure rather than risking duplicates. Monitor remaining usable range so operators get warning before all issuers stall.

**How would you test uniqueness under restart and heavy concurrency?** Use a controllable clock to keep multiple calls in one millisecond, then force rollover and rollback. Generate concurrently across workers, restart a worker number with its previous range still known, and check that none of the returned values match. Also kill a process just after reserving a range and just after issuing an ID; unused IDs may be lost, not reused.

<a id="web-crawler"></a>

## 8. Web Crawler

**Requirements.** Discover URLs from seeds and permitted links, fetch and parse public pages, store raw content, and revisit according to freshness. Respect [robots.txt](#term-robots), host scheduling rules, and site throttling. Preserve [frontier](#term-crawler) progress over worker failure; exactly-once HTTP fetches are not required.

**Estimates.** One billion fetches over 30 days averages about 386 fetches/s. At 100 KB per stored response, that is 100 TB per pass and 38.6 MB/s of stored payload on average, before retries and metadata. A 200M-entry frontier at 200 bytes per URL needs 40 GB raw; a [Bloom filter](#term-bloom) at 10 bits per URL for 1B URLs uses 1.25 GB and about 0.8% false positives with seven hashes under standard assumptions.

**API.** Internal `POST /crawl/seeds`, `GET /crawl/jobs/{id}`, and frontier operations `claim(worker, lease_ms)` and `complete(task_id, attempt, result)`. Workers fetch pages using HTTP; where supported, use [conditional requests](#term-conditional-http) with `If-None-Match` or `If-Modified-Since` on recrawls.

**Data model.** `FrontierTask(canonical_url_key, host_key, priority, next_fetch_at, lease_until, attempt)`; `HostState(host_key, next_allowed_at, robots_policy, policy_expiry)`; `FetchResult(url_key, fetched_at, status, content_hash, object_key)`. Store task and dedupe state durably; store raw responses under deterministic result keys in S3.

**Architecture.**

```text
Seeds + discovered links -> normalize -> Bloom filter + exact seen set
                                                  |
                               durable frontier: priority -> host queues
                                                  |
                         eligible hosts -> leased fetch workers
                                                  |
                                 S3 raw content <- fetch -> parse/index
                                                               |
                                                           new links
```

### Deep dive: Scheduling, deduplication, and durable results

Prioritize by freshness, importance and crawl budget, but dequeue only from hosts that are eligible. Maintain per-host queues and a scheduler ordered by next allowed time, with backoff on throttling; prioritize ready work without starving lower-priority hosts. Normalize conservatively (e.g., remove URL fragments but don't assume query parameters are interchangeable). A Bloom negative is useful only for a complete, current filter; confirm positives in an exact seen set if skipping new URLs is unacceptable. A content hash catches duplicate bytes across distinct URLs.

- **Discovery:** Normalize only URL parts known to preserve meaning. Atomically register first discovery in the durable set; two workers finding the same URL should not create two tasks. A Bloom filter can skip an existence read on a reliable negative, but the conditional insert still resolves races.
- **Host scheduling:** Separate priority from permission to fetch. Keep each host's queue ordered by value and due time, and maintain a second list of hosts allowed to issue work. Delay a throttled or slow host so ready hosts can continue. Bound both total in-flight work and per-host concurrency.
- **Fetch and publish:** Lease a task, enforce scope and size limits, store the bytes, then commit a versioned fetch result. Only the live attempt can commit. Parse results or replay parsing from durable storage without re-fetching the site.
- **Recovery:** A worker may crash before or after an HTTP response. Accept that another attempt might fetch again; preserve polite pacing and make result publication repeatable. Watch oldest due work and lease expiry, not just total fetches.

**Failure drill.** A host starts returning 429 while a worker still has queued tasks for it. Update that host's next eligible time using its retry guidance, and stop letting new claims through until then. Other hosts continue. A queue retry policy must not bypass the shared host schedule.

**Scale and bottlenecks.** Partition frontier ownership by host so adding workers doesn't multiply per-host request rates. Keep only active queue heads in memory and spill the backlog to durable storage. Scale fetch and parse independently; network concurrency, slow hosts, and retention are separate bottlenecks. Restrict fetching to approved public destinations and bound redirect chains, response sizes, and per-site scope.

**Failure modes.** Requeue expired task leases with backoff and reject obsolete completion attempts. Use deterministic writes and idempotent result updates so a crash between storing a response and acknowledging the frontier doesn't corrupt progress. A failed robots lookup should cause deferral under a conservative policy, not immediate unrestricted crawling.

**Trade-offs.** Bloom-only deduplication is compact but misses some unseen URLs; an exact set is larger but preserves coverage. Aggressive recrawls improve freshness but consume host budget and infrastructure. Leases enable recovery but cannot guarantee an external fetch ran only once.

### Walk through a request

1. **Discover:** Normalize a URL conservatively, check scope and the [Bloom filter](#term-bloom), then perform a durable insert-if-absent for discovery. Use the exact store for scheduling decisions and keep the filter up to date. Track due dates separately so deduplication does not block a legitimate revisit.
2. **Schedule:** One host owner checks [robots rules and politeness](#term-robots), places the host on a time-ordered ready list, and leases the next task only when allowed. A worker claims a bounded amount of work; throttled hosts are delayed so others can continue.
3. **Fetch and read:** Use conditional requests when the last version supplied a validator. Store the result and commit its status, then make parsed links available to discovery. An indexer reads the durable result and its S3 object reference rather than fetching the public URL again.

**Worked example.** If one host permits only one request every two seconds, it contributes at most 0.5 requests/s. A target of 386 requests/s would require at least 772 simultaneously eligible hosts at that pace, before headroom for slow fetches and pauses. Adding workers for the same host cannot raise that host's budget.

### Why this tech and other options

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| **Host queues plus a ready-time scheduler** | Enforces politeness at host scope and skips sleeping hosts | Needs durable ownership, timing and rebalancing | Use for a large frontier with uneven host speeds |
| Single global priority queue | Simple to rank URLs | High-priority items for one blocked host can crowd out ready work | Use for a small, controlled set of sites with admission checks |
| **Bloom filter + durable exact set** | Saves many reads while preserving coverage | Filter needs maintenance; exact set still costs storage | Use when visited lookups dominate and false positives cannot silently drop pages |
| Exact set only | Simple reliable membership decisions | More read I/O | Use when the set fits in memory or load is modest |
| **S3 for raw responses** | Low-cost durable storage for large payloads; replay parsing without refetching | Requires a separate index and retention policies | Use for long-lived crawl artifacts |
| Put response bytes in the frontier database | One storage system; easy small batches | Bytes compete with scheduling and metadata writes | Use only for small crawl workloads |

### Interview follow-ups: model answers

**How do you spread slow or popular hosts without breaking politeness?** Assign one scheduler or fenced owner per host, not one owner per URL. Rebalance whole host queues across schedulers. Use an independent pool for slow hosts so they do not hold all worker slots. If a popular host can safely use several fetch workers, have those workers take permits from the same host budget; do not copy the budget to each worker. When ownership moves, fence the old owner and carry over the next permitted request time and outstanding allowances.

**How do you prioritize revisits when the frontier grows faster than fetch capacity?** Give each crawl a total budget and each host its own cap. Reserve some global capacity for discovery so revisits cannot consume everything. Rank revisits by value, time since the last fetch, and observed change rate; check important frequently changing pages first. Back off on unchanged pages and use conditional requests to save bytes. Defer or discard low-value stale work when the queue ages. Track overdue important pages and fresh discoveries, not just total fetch throughput.

**What if different URLs return identical content?** Keep independent URL records for redirect behavior, permissions, scheduling, and provenance. Use a content hash to deduplicate the stored bytes when retaining only one copy is appropriate. Store references from both results to the shared object and enforce deletion policy before removing it. Do not assume two URLs should share a revisit schedule just because they once had the same body.

**What if a site redirects you many times or to a destination outside scope?** Set a redirect limit and repeat scope, destination, and site-policy checks at each hop before fetching it. Avoid letting a public seed trigger access to internal services. Record the final permitted URL and status when useful for deduplication, but do not collapse two addresses forever based on a temporary redirect.

**What happens if the Bloom filter is lost or behind the exact set?** Continue using the durable exact set and conditional inserts while rebuilding the filter. A filter lagging behind writes cannot reliably prove absence from the durable store. Load a snapshot then apply later changes before declaring it current. Treat the filter as a performance aid and measure how many storage reads the fallback adds.

**How do you recover if a worker saves a page but crashes before acknowledging the task?** Let the lease expire and let a new worker claim the task. Use a deterministic object key for the same attempt, and accept a result only for the currently authorized attempt. If the old object was saved but never committed, reuse it only if its identity and validity are known, or clean up the orphan later. Preserve the host pacing rule on the retry.

**How do you crawl sites that rarely change without wasting transfer or storage?** Track observed change rates and extend revisit intervals for stable content. Send conditional HTTP requests using saved validators when available. A not-modified response can refresh the revisit record without writing the body again. It still consumes a host request, so keep it inside that site's schedule and treat validator behavior as site-specific.

**How would you spot a crawler trap or runaway discovery?** Track newly discovered URLs per host, repeated path shapes, and the ratio of novel content to fetched pages. Cap work per host and per crawl even if more links appear. Quarantine suspicious patterns for review rather than attempting to normalize arbitrary query parameters globally. Keep legitimate large catalogs eligible through a reviewed exception.
