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

<a id="url-shortener"></a>

## 1. URL Shortener (TinyURL)

**Requirements.** Create a short link, redirect by code, and support optional expiry and custom aliases. After creation, the owner should be able to use the link immediately. Target p99 below 50 ms for redirects within a serving region; availability matters more on cached redirects than on creating aliases. Click analytics are eventually consistent and outside the redirect's critical path.

**Estimates.** At 10M creates and 1B redirects/day, average load is about 116 writes/s and 11,574 reads/s. At 4× peak, budget roughly 463 writes/s and 46,300 reads/s. At 300 bytes per mapping, one year costs about 1.10 TB raw, before indexes and replicas.

**API.** `POST /v1/links` with `{url, alias?, expires_at?}` → `201 {code, short_url}`; accept an idempotency key for retries. `GET /{code}` → `302 Location`, or `404` if missing and `410` if a known link expired. Return `409` for alias conflicts.

**Data model.** `Link(code PK, destination, owner_id, created_at, expires_at, status)`. Unique code in the authoritative store; Redis caches the destination, expiry, and status under that same code. Cache TTL must not exceed the remaining link lifetime.

**Architecture.**

```text
Create -> API -> Snowflake generator -> SQL / NoSQL primary
Open   -> Redirect service -> Redis -> mapping store on miss
                  +-------> optional buffered analytics events
```

**Deep dive.** Generate an integer locally and encode it with a fixed Base62 alphabet. Seven characters represent 3,521,614,606,208 values; a full positive 63-bit Snowflake value can take 11 characters. If seven characters are required, use a bounded allocator or random aliases plus retries on uniqueness conflicts, not truncated Snowflake IDs. For immediate reads, populate the cache after the write commits and route misses that require read-your-writes to the primary (or a replica known to be caught up). Codes are identifiers, not permissions.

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

**Interview follow-ups.** How would you guarantee read-your-writes across regions? How would you support editable destinations without serving an old redirect indefinitely?

<a id="distributed-rate-limiter"></a>

## 2. Distributed Rate Limiter

**Requirements.** Limit by tenant, user, or route; allow bounded bursts and return `429` with usable retry guidance when denied. Clusters should share a policy and enforce a known bound on combined admissions. Aim for a microsecond-scale *local* decision; measure networked Redis latency separately. A cross-region call cannot meet a microsecond budget.

**Estimates.** At 100,000 checks/s across three regions, a remote check per request would make 100,000 Redis calls/s. If regional gateways replenish chunks of 100 tokens and consume each chunk, steady-state replenishment averages about 1,000 calls/s; partially used or expired chunks add overhead. One million active buckets at 100 bytes of raw state is about 100 MB, before overhead and replicas.

**API.** Gateway-internal `check(policy_id, subject, cost) -> {allowed, remaining, retry_after_ms}`. Return `Retry-After` in whole seconds (round up) on HTTP denials. Keep policy version, capacity, refill rate, and failure policy explicit. The minimal Lua example below handles unit-cost requests.

**Data model.** `Policy(policy_id, version, capacity, tokens_per_second)`; Redis hash per policy version and subject with `credits` (1,000 units per token) and `last_ms`. For regional leases, store granted token count, expiration and lease ID at the authority; each gateway tracks unspent tokens locally.

**Architecture.**

```text
Request -> gateway -> local lease bucket -> upstream or 429
              +----> Redis authority on refill / exact shared check
Policy distribution -> gateways and Redis checks (versioned)
```

**Deep dive.** For a fixed window, use an atomic Redis Lua operation to `INCR` a key containing the window ID and set its TTL on the first increment. Separate commands leave a crash gap; fixed windows also permit a near-double burst across a boundary. For controlled bursts, refill a token bucket by elapsed time, cap at capacity and subtract one token atomically. The following Redis 7+ script uses the primary's clock; pass validated, bounded positive integers for capacity and refill rate and use one policy per key.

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

**Failure modes.** Redis failover can forget recent admissions with asynchronous replication; don't advertise an exact limit in that case. Only spend valid local budgets when disconnected, or explicitly choose a fail-open policy for low-risk traffic. Lost responses to lease requests require idempotent grant IDs to avoid double allocation.

**Trade-offs.** Central enforcement is simple and precise on a healthy primary but adds a network hop. Local quotas are fast and partition-resilient but can strand unused capacity. A token bucket bounds burst size while a sliding window bounds the count over a rolling interval.

**Interview follow-ups.** What maximum overshoot is acceptable on failover? How do you enforce both a per-user quota and a total tenant quota without partially consuming the wrong bucket?

<a id="chat-application"></a>

## 3. Chat Application (WhatsApp / Slack)

**Requirements.** Direct and group chat, online/offline presence, delivery/read receipts, and offline sync. Never acknowledge “sent” before durable acceptance. Guarantee order within a conversation, not globally. Aim for p99 online delivery below 300 ms within a region; presence may be stale by one heartbeat window.

**Estimates.** 20M users × 40 sent messages/day = 800M/day, about 9,260 messages/s average or 46,300/s at 5× peak. At 1 KB each, 30 days of messages are 24 TB raw. Two million online sessions on measured capacity of 50,000 sockets per gateway need at least 40 gateways before headroom; delivery fan-out and media bandwidth are separate.

**API.** Authenticated WebSocket frames: `SEND(chat_id, client_message_id, body)`, `ACCEPTED(sequence)`, `MESSAGE(sequence, body)`, `ACK_DELIVERED(sequence)`, `ACK_READ(sequence)`. `GET /chats/{id}/messages?after={cursor}&limit=50` fetches missed history. Verify membership on send, delivery and history paths.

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

**Deep dive.** Route a chat to one ordered writer via its Kafka partition. Use its accepted-log position as an order key (e.g., offset within a stable chat routing epoch); gaps are normal because other chats may share the partition. A durable per-chat dedupe record maps sender and client message ID to the original sequence; persist acceptance and history together or replay reliably before ACK. Route online delivery via Redis Pub/Sub and a device-to-gateway registry, but never use Pub/Sub as history. Heartbeats refresh per-device TTLs; a user is online if at least one live session remains.

**Scale and bottlenecks.** Bucket Cassandra partitions or HBase row keys by chat and segment to bound history scans. Large groups can make fan-out, not writes, the main load. Page history, fan out only to active sessions, and bound gateway send buffers. Keep strict sequencing for the hot chat even if delivery work is parallel.

**Failure modes.** A disconnected gateway or lost Pub/Sub event is repaired by cursor-based replay; an expired cursor needs a snapshot. A writer replay must not duplicate accepted messages. When migrating a chat to a new partition, fence the old writer and cut over at a known cursor before issuing a new ordering epoch.

**Trade-offs.** A single conversation ordering point simplifies replay but bounds hot-chat write throughput. Approximate timestamp sorting scales more freely but does not give strict order. Cassandra/HBase support history scans with deliberate partitioning; relational storage is simpler for modest volume and richer queries.

**Interview follow-ups.** How do you handle a huge public channel without creating a copy of every message for every member? What must change for end-to-end encrypted group chats or multi-device key rotation?

<a id="video-streaming"></a>

## 4. Video Streaming (Netflix / YouTube)

**Requirements.** Resumable uploads, upload status, multiple renditions, global on-demand playback, and access checks for private videos. Aim for time-to-first-frame below two seconds on a supported network; prioritize playback over new transcoding during a disruption. Live ingestion is out of scope.

**Estimates.** One million concurrent viewers at 3 Mb/s average need 3 Tb/s edge egress; with a 95% byte hit rate, origins serve about 150 Gb/s before overhead. 100,000 daily uploads at 500 MB add 50 TB/day of source files plus rendition outputs. At four-second segments, viewers request about 250,000 video segment GETs/s before manifests or separate audio tracks.

**API.** `POST /uploads` → upload ID and presigned part URLs; `POST /uploads/{id}/complete` supplies part identifiers; `GET /videos/{id}` returns processing status; `GET /videos/{id}/playback` returns an authorized manifest URL. Upload bytes directly to S3; retries reuse the upload ID.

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

**Deep dive.** Probe the source, then fan out per-rendition encoding jobs. Align keyframes and segment boundaries so a player can switch quality. Package into HLS playlists or DASH MPDs; common CMAF media segments can be shared where clients support the same codec/encryption profile. Publish only when the manifest references durable segments. The player uses throughput and buffer estimates to select an adaptive bitrate (ABR) rendition; downshift before the buffer empties.

**Scale and bottlenecks.** Size transcode workers from uploaded minutes, measured encode speed and rendition count rather than file bytes alone. Use queue age for autoscaling. Cache immutable segments under versioned keys and use origin shielding to limit sudden miss bursts. Keep short-lived or signed authorization separate from the shared segment cache policy; validate access at the edge for protected content.

**Failure modes.** Duplicate upload events should not duplicate work: key jobs by video, version, stage and rendition. On a failed rendition, retry or publish a manifest that excludes it. Keep the previous playable version until the new one is ready. For CDN outages, use alternate CDN routing if available and degrade bitrate rather than flooding the origin.

**Trade-offs.** Short segments speed up ABR switching but increase request overhead. More rungs improve quality across devices but consume encoding and storage. Faster encoders reduce pipeline latency at the cost of compression efficiency.

**Interview follow-ups.** How would you add live streaming or DRM? What metrics distinguish a slow origin from a client whose network cannot sustain the selected bitrate?

<a id="ride-sharing"></a>

## 5. Ride-Sharing (Uber / Lyft)

**Requirements.** Drivers publish location and availability; riders request a quote and trip; dispatch offers a trip to eligible drivers; both sides receive live state updates. A driver cannot be assigned to two active rides. Aim to find a candidate within two seconds in a healthy metro; GPS and supply estimates can be briefly stale, confirmed assignments cannot.

**Estimates.** 500,000 online drivers publishing every five seconds produce 100,000 updates/s. At 120 bytes per update, that is 12 MB/s of raw ingress before protocol overhead. Two million rides/day average about 23 requests/s, or about 116 at a 5× peak; a stadium surge can still dominate one local partition.

**API.** Driver WebSocket `LOCATION(driver_seq, lat, lon)`, `TRIP_OFFER(offer_id, expires_at)` and `ACCEPT(offer_id)`. `POST /quotes` → price and expiry; `POST /rides` with quote ID and idempotency key → ride ID and dispatch state; `GET /rides/{id}` gives a snapshot after reconnect.

**Data model.** `DriverLocation(driver_id, cell_id, lat, lon, sequence, updated_at)`; `DriverAssignment(driver_id PK, active_ride_id, version)`; `Ride(id, rider_id, driver_id, status, quote_id, version)`; `Offer(id, ride_id, driver_id, deadline)`. Put assignment and trip state under one transactional authority per dispatch region; transient GPS data stays in the geo layer.

**Architecture.**

```text
Driver -> WebSocket -> location ingest -> metro geo-index
Rider  -> quote API -> pricing (local demand + available supply)
Rider  -> rides API -> matcher -> geo candidates -> ETA ranking
                         +----> driver offer -> transactional assignment
                         +----> state events -> rider and driver sockets
```

**Deep dive.** Use S2 or H3 cells for hierarchical partitioning and neighborhood expansion. Redis GEO can do a radius lookup within metro shards; query neighboring shards too, then filter stale or unavailable candidates and rank a short list by road ETA. Treat GEO results as candidates, not authoritative availability. Set surge using recent demand and *available* supply in a local area, smooth noisy ratios, bound the multiplier, and attach an expiry to each quote. On acceptance, atomically condition the write on both the ride being unassigned and the driver having no active ride; publish the resulting state via an outbox.

**Scale and bottlenecks.** Partition by metro and subdivide dense cells. Coalesce location updates before fan-out, and rate-limit expensive ETA queries to the best geometric candidates. Give matching and assignment separate capacity from high-volume GPS ingestion.

**Failure modes.** Reject older location sequences within a session, expire silent drivers, and tolerate duplicate candidates during cell moves. Late or duplicate accepts cannot win an expired or already assigned offer. Reconnect clients to a snapshot plus events after a known sequence; during pricing overload, use a recent quote only within its declared validity.

**Trade-offs.** Sequential offers reduce contention but can take longer; small parallel offer batches improve response time at the cost of more declined accepts and driver interruptions. Finer geo cells reduce per-cell work but increase boundary queries.

**Interview follow-ups.** How would you handle drivers crossing a regional ownership boundary during a trip? How would you measure whether surge improves matching rather than just raising prices?

<a id="flash-sale-ticket-booking"></a>

## 6. Flash Sale / Ticket Booking

**Requirements.** Queue burst traffic, show availability, hold stock or selected seats for a limited time, accept payment, and confirm or release. Never oversell; browse views may be stale, but hold and confirmation outcomes must be authoritative. Give queued users a status without overloading checkout.

**Estimates.** Two million arrivals in one minute average about 33,300 requests/s in that minute. If measured checkout capacity is 1,000 hold attempts/s, a backlog of 120,000 admitted attempts takes at least 120 seconds to drain after arrivals stop. For 20,000 seats and two seats per successful order, at most 10,000 orders can succeed; the queue needs bounded admission rather than accepting everyone into the purchase path.

**API.** `POST /sales/{id}/join` → `202 {queue_token, status_url}`; `POST /holds` with admission token and requested items → hold ID and expiry; `POST /holds/{id}/checkout` with an idempotency key begins payment; `GET /orders/{id}` returns pending, confirmed, or failed. Scope admission tokens to the sale and user.

**Data model.** `Seat(sale_id, seat_id, state, hold_id, expires_at, version)` for assigned seats, or `Inventory(sku, available, version)` for fungible stock. `Order(id, hold_id, user_id, payment_ref, status)`, with unique idempotency keys and a durable payment outbox.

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

**Deep dive.** Kafka can buffer admission work durably; use a sale or shard key when order matters, and acknowledge that ordering is per partition, not global FIFO across shards. A Redis distributed lock with an owner token and TTL can reduce hot-row collisions, but expiry, pauses, or failover mean it cannot guarantee exclusive access. Release only if the token still matches; if external writes depend on a lease, fence stale holders at the resource. Enforce correctness in the database: for fungible stock, condition the decrement on sufficient availability and the expected row version. For assigned seats, validate version and hold ownership and update all seats in one transaction or roll the whole batch back.

**Scale and bottlenecks.** Separate browse and checkout capacity; serve approximate availability from a cache. Seat sections can isolate contention if the common request fits one section. For one hot SKU, serialize requests per stock partition or preallocate disjoint stock pools; adding checkout workers does not remove a single inventory row's write bottleneck.

**Failure modes.** Hold expiry uses database time and only reclaims seats still owned by that hold. Authorize payment outside the DB transaction; validate the hold again when creating a pending booking, persist a capture intent, and confirm after successful capture. Void a late authorization; reconcile an unknown capture before releasing a pending booking. Outbox delivery and payment calls must tolerate retries.

**Trade-offs.** Optimistic locking works well at low contention but can create retry storms under high contention; a single writer or ordered admission can be more predictable. Global FIFO is expensive and can reduce throughput. Report the specific fairness guarantee you implement, such as FIFO within a sale partition.

**Interview follow-ups.** How do multi-seat bookings remain all-or-nothing when inventory is partitioned? What happens when the user is charged but the application sees a timeout?

<a id="distributed-id-generator"></a>

## 7. Distributed ID Generator

**Requirements.** Generate unique, approximately time-sortable 64-bit IDs without a remote call for each ID. Keep the hot path local. Preserve uniqueness across workers, restarts, and clock regressions; total event order is out of scope.

**Estimates.** The classic Snowflake layout uses one zero sign bit, 41 timestamp bits, 10 worker bits, and 12 sequence bits. That supports 1,024 workers, 4,096 IDs per worker per millisecond, and an epoch span of about 69.7 years. At 2M IDs/s evenly spread across 100 workers, the average is 20 IDs per worker per millisecond; burst and clock behavior determine actual capacity.

**API.** Application-local `next_id() -> int64`; surface overload or clock rollback as a retryable failure. Serialize as a decimal string in browser-facing JSON to avoid IEEE-754 integer precision loss.

**Data model.** `WorkerSlot(worker_id, owner, valid_until, timestamp_high_water)` only if worker assignment is dynamic; the process maintains last emitted millisecond and sequence. Every generator must share an epoch and bit layout.

**Architecture.**

```text
Startup/control plane -> allocate exclusive worker slot -> process
Application -> local library -> clock + worker ID + sequence -> 64-bit ID
```

**Deep dive.** Pack the elapsed milliseconds, worker number and sequence. Within one worker and millisecond, increment the sequence; when it is exhausted, wait for the next millisecond or reject. On rollback, stop until the clock catches up or use a durable, bounded logical timestamp policy. The sample is a single-threaded local issuer; production callers must serialize calls and guard worker reuse separately.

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

**Trade-offs.** A database sequence simplifies uniqueness but introduces a dependency; block allocation amortizes that dependency and tolerates gaps. UUIDv7 is approximately time-sortable and avoids explicit worker assignment through probabilistic uniqueness, but it uses 128 bits. Snowflake order across workers is approximate and not causal.

**Interview follow-ups.** How would you change the layout to support 4,096 workers? How would you prove an ID cannot be reused after a crash with a backward clock?

<a id="web-crawler"></a>

## 8. Web Crawler

**Requirements.** Discover URLs from seeds and permitted links, fetch and parse public pages, store raw content, and revisit according to freshness. Respect robots.txt, host scheduling rules, and site throttling. Preserve frontier progress over worker failure; exactly-once HTTP fetches are not required.

**Estimates.** One billion fetches over 30 days averages about 386 fetches/s. At 100 KB per stored response, that is 100 TB per pass and 38.6 MB/s of stored payload on average, before retries and metadata. A 200M-entry frontier at 200 bytes per URL needs 40 GB raw; a Bloom filter at 10 bits per URL for 1B URLs uses 1.25 GB and about 0.8% false positives with seven hashes under standard assumptions.

**API.** Internal `POST /crawl/seeds`, `GET /crawl/jobs/{id}`, and frontier operations `claim(worker, lease_ms)` and `complete(task_id, attempt, result)`. Workers fetch pages using HTTP; where supported, use conditional requests with `If-None-Match` or `If-Modified-Since` on recrawls.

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

**Deep dive.** Prioritize by freshness, importance and crawl budget, but dequeue only from hosts that are eligible. Maintain per-host queues and a scheduler ordered by next allowed time, with backoff on throttling; prioritize ready work without starving lower-priority hosts. Normalize conservatively (e.g., remove URL fragments but don't assume query parameters are interchangeable). A Bloom negative is useful only for a complete, current filter; confirm positives in an exact seen set if skipping new URLs is unacceptable. A content hash catches duplicate bytes across distinct URLs.

**Scale and bottlenecks.** Partition frontier ownership by host so adding workers doesn't multiply per-host request rates. Keep only active queue heads in memory and spill the backlog to durable storage. Scale fetch and parse independently; network concurrency, slow hosts, and retention are separate bottlenecks. Restrict fetching to approved public destinations and bound redirect chains, response sizes, and per-site scope.

**Failure modes.** Requeue expired task leases with backoff and reject obsolete completion attempts. Use deterministic writes and idempotent result updates so a crash between storing a response and acknowledging the frontier doesn't corrupt progress. A failed robots lookup should cause deferral under a conservative policy, not immediate unrestricted crawling.

**Trade-offs.** Bloom-only deduplication is compact but misses some unseen URLs; an exact set is larger but preserves coverage. Aggressive recrawls improve freshness but consume host budget and infrastructure. Leases enable recovery but cannot guarantee an external fetch ran only once.

**Interview follow-ups.** How do you spread slow or popular hosts without breaking politeness? How do you prioritize revisits when the frontier grows faster than fetch capacity?
