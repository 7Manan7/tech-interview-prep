# HLD Interview Problems: Eight Worked Designs

| Problem | Core challenges | Key technologies |
|---|---|---|
| [1. URL Shortener (TinyURL)](#url-shortener) | Fast reads and writes; short codes made from 64-bit IDs | Redis, Base62, Snowflake IDs, NoSQL / RDBMS |
| [2. Distributed Rate Limiter](#distributed-rate-limiter) | Share one limit across servers; make nearby checks very fast | Redis `INCR` with TTL, Lua, token bucket |
| [3. Chat Application (WhatsApp / Slack)](#chat-application) | Send messages both ways; show who is online; keep messages in order | WebSockets, Cassandra / HBase, Redis Pub/Sub, Kafka |
| [4. Video Streaming (Netflix / YouTube)](#video-streaming) | Make different versions of each video; deliver from nearby servers; switch quality as needed | CDN, chunked uploads, HLS / DASH, S3 |
| [5. Ride-Sharing (Uber / Lyft)](#ride-sharing) | Find nearby drivers; adjust prices; match drivers and riders quickly | Google S2 / Uber H3, Redis GEO, WebSockets |
| [6. Flash Sale / Ticket Booking](#flash-sale-ticket-booking) | Handle sudden crowds without selling more than you have | Redis distributed locks, Kafka queue, optimistic locking |
| [7. Distributed ID Generator](#distributed-id-generator) | Make unique 64-bit IDs that sort roughly by time without asking another server for each one | Twitter Snowflake: timestamp, node ID, sequence |
| [8. Web Crawler](#web-crawler) | Find many pages without repeats; recover after failures; pace visits to each site | Bloom filters, priority queues, host queues, S3 |

Use the table to jump to a design. The numbers are examples. We use decimal KB, MB, and GB, and 86,400 seconds per day. Each design says what it must always do. It also gives speed or size goals to check by sending it realistic traffic (a load test). The [interview framework](./hld-guide.md#15-hld-interview-framework) shows how to explain a design.

Start with the [technical glossary](#glossary) for terms used in the table and solutions.

<a id="glossary"></a>

## Technical glossary

[Interfaces, measurements, and identifiers](#glossary-1) · [Storage and correctness](#glossary-2) · [Traffic and messaging](#glossary-3) · [Media, location, and crawling](#glossary-4)

<a id="glossary-1"></a>

### Interfaces, measurements, and identifiers

<a id="term-api"></a>

**API and endpoint.** An API is a list of things one program can ask another program to do. An endpoint is one item on that list, like GET /orders/123. Think of an API as a restaurant menu.

<a id="term-http"></a>

**HTTP, HTTPS, and status codes.** HTTP is how a browser asks a website for something and gets a reply. HTTPS protects the exchange while it travels. Status codes are short labels. A 201 means created. A 202 means accepted for later. A 302 means a temporary move. A 404 means not found. A 409 means conflict. A 410 means gone. A 429 means too many requests. A 503 means temporarily unavailable. A 301 means a permanent move. A 304 means the saved copy is still good. Think of these codes as signs on a shop door.

<a id="term-url"></a>

**URL, alias, and redirect.** A URL is a web address. An alias is another name for that address. A redirect tells the browser the new address in a reply field called Location. Think of mail forwarding.

<a id="term-json"></a>

**JSON and schema.** JSON writes information as text, such as a name followed by its value. A schema says which names, kinds of values, and rules apply. Think of a filled-out form and its blank template.

<a id="term-authentication"></a>

**Authentication and authorization.** Authentication checks who you are. Authorization checks what you may do. A concert ticket office can check your ID, then check which seats your ticket covers.

<a id="term-cursor"></a>

**Cursor, pagination, snapshot, and replay.** A cursor marks where to continue. Pagination splits a long list into pages. A snapshot saves what things look like at one point in time. Replay goes through changes after that point again. Think of a bookmark and a saved copy of a notebook.

<a id="term-latency"></a>

**Latency, throughput, p99, QPS, and SLO.** Latency is how long one request takes. Throughput is how much work finishes per unit of time. QPS means queries per second. A p99 of 50 ms means about 99% finish within 50 milliseconds. An SLO sets a target across many requests, not a promise for each one. Think of wait time and customers served at a checkout.

<a id="term-capacity"></a>

**Peak load, headroom, ingress, and egress.** Peak load is demand at a busy time. Headroom is spare room for more work or for a breakdown. Ingress is traffic coming in. Egress is traffic going out. MB counts bytes. Mb counts bits. One byte has eight bits. Picture the doors and spare seats on a bus.

<a id="term-hot-path"></a>

**Hot path, bottleneck, and backpressure.** The hot path does work that runs often or must be fast. A bottleneck sets the pace for everything else. Backpressure asks the sender to slow down before work piles up. Think of a busy checkout with a line that reaches the door.

<a id="term-base62"></a>

**Base62.** Base62 writes numbers using 62 symbols: digits and both cases of letters. It can make a number shorter to write, but it does not hide it. Think of switching from ten symbols to a bigger alphabet.

<a id="term-snowflake"></a>

**Snowflake ID, epoch, timestamp, and sequence.** A Snowflake ID combines three numbers: time in milliseconds since a chosen start, a worker number, and a counter. The start is the epoch. The recorded time is the timestamp. The counter gives each ID in that millisecond a different number. Sorting the IDs gives rough time order, not always the true order. Think of a dated ticket with a counter and a booth number.

<a id="term-bits"></a>

**Bit layout, int64, and IEEE-754.** A bit is a zero or one. A bit layout says which places in a number mean what. A signed int64 uses 64 bits and can hold negative numbers. Browsers usually read JSON numbers as IEEE-754 doubles. These cannot hold every 64-bit integer exactly. Think of a calculator with too few digits to show a long serial number.

<a id="term-uuid"></a>

**UUIDv7, database sequence, and block allocation.** A UUIDv7 is a 128-bit label. It starts with time and usually includes randomly chosen values. A database sequence hands out numbers in order. Block allocation sets aside a batch of numbers for one worker. Think of giving each ticket booth its own booklet.

<a id="term-clock"></a>

**Clock rollback, monotonic time, and high-water mark.** A wall clock can jump backward when corrected. A monotonic clock measures passing time without going backward. A high-water mark records the largest number or range end already used or set aside. Think of writing down the highest ticket number issued before you close.

<a id="glossary-2"></a>

### Storage and correctness

<a id="term-databases"></a>

**RDBMS, SQL, NoSQL, and key-value store.** A relational database (RDBMS) keeps rows in tables. SQL is a language for asking it questions or making changes. NoSQL covers databases that organize data differently. A key-value store finds a value by its label, like finding a locker by its number.

<a id="term-index"></a>

**Primary key, unique index, and B-tree.** A primary key names one row. A unique index stops two rows from using the same indexed value. A B-tree keeps entries in order so a program can find one or read a range quickly. Think of an alphabetical phone book with no duplicate entry numbers.

<a id="term-cassandra"></a>

**Cassandra, HBase, and wide rows.** Cassandra and HBase spread stored data across machines. They suit lots of writes and reads in a known order. A wide row groups many related entries under one label. Split a long chat into smaller groups, like storing its history in numbered volumes.

<a id="term-transaction"></a>

**Transaction, commit, rollback, and atomicity.** A transaction groups changes. Commit saves them. Rollback drops unsaved changes. Atomicity means all the changes happen or none do. Think of moving money between accounts: both balances change, or neither does.

<a id="term-authority"></a>

**Source of truth and consistency.** The source of truth is the record you trust to settle a question. Consistency rules say which answers people may see. With eventual consistency, copies can differ for a while. They should agree once updates stop and have reached every copy. Think of a master calendar and copies that arrive later.

<a id="term-read-your-writes"></a>

**Read-your-writes, staleness, and version.** Read-your-writes means you can see your own change right away. A stale copy is out of date. A version number helps a program tell which copy is newer. Think of submitting an edit and checking the revision number on the returned document.

<a id="term-replication"></a>

**Replication, primary, replica lag, and failover.** Replication makes copies on other machines. The primary usually accepts changes. Replica lag is how far a copy trails the primary. Failover moves work to a surviving machine or location. Think of switching to a backup shop that may not have today's stock list yet.

<a id="term-quorum"></a>

**Quorum.** A quorum is the minimum group of copies that must take part in a decision. Three out of five is a majority. Sharing a copy between two decisions does not, by itself, guarantee a fresh answer. Think of a vote with rules for both attendance and counting.

<a id="term-sharding"></a>

**Sharding, partition key, and hot key.** Sharding splits data across groups of machines. The partition key tells you which group has the data. A hot key gets so many requests that its group struggles while others stay quiet. Think of sorting mail by ZIP code when one ZIP gets most of the mail.

<a id="term-hashing"></a>

**Hash, content hash, and consistent hashing.** A hash turns input into a number. A content hash is a short fingerprint for comparing data. Consistent hashing moves fewer entries when machines join or leave. Think of adding a checkout lane without making most people switch lines.

<a id="term-cache"></a>

**Cache, hit rate, Redis, and invalidation.** A cache keeps a temporary copy close by. A hit finds a usable copy. A miss means the copy is not there or usable. The hit rate is the share of requests that find one. Invalidation removes a copy or marks it out of date. Redis can keep shared copies and counters in fast memory. Think of keeping frequently used books on your desk.

<a id="term-ttl"></a>

**TTL (time to live).** TTL is how long a copy or record may be used. Think of a sign that says to check again in 30 seconds.

<a id="term-idempotency"></a>

**Idempotency and deduplication.** Idempotency means repeating the same action does not repeat its effect. Deduplication spots copies of the same work. An idempotency key labels an action so the server can return the old result. Think of a receipt number that stops a clerk charging you twice.

<a id="term-locking"></a>

**Optimistic and pessimistic locking.** Optimistic locking saves a change only if no one has changed the version you read. Pessimistic locking makes other writers wait while you decide and save. Think of checking whether a shared form changed versus taking it off the desk while you edit it.

<a id="term-leases"></a>

**Lease, distributed lock, and fencing token.** A lease gives someone temporary permission. A distributed lock picks one holder across machines. A fencing token is a number that goes up with each grant. The system receiving the work rejects older numbers. Think of keys to a room plus a guard who only accepts the newest pass.

<a id="term-outbox"></a>

**Transactional outbox and webhook.** An outbox saves a note about work to send later together with the change that created it. A worker can read the note even after a crash. A webhook is a message one service sends another over the web when something happens. Think of leaving a reminder to post a letter in the same folder as the signed form.

<a id="term-payments"></a>

**Authorization, capture, void, and reconciliation.** Payment authorization sets money aside. Capture collects it. A void releases money that was set aside but not collected. Reconciliation compares your records with the payment company's confirmed results. Think of checking a bank statement against your receipts.

<a id="term-two-phase-commit"></a>

**Two-phase commit (2PC) and saga.** Two-phase commit asks every participant to get ready, then gives them one decision: save or cancel. They may have to wait if they cannot get that decision. A saga uses separate steps and makes new changes to undo earlier effects, such as giving a refund. People may see the steps in between. Think of a group booking versus canceling individual bookings after one fails.

<a id="glossary-3"></a>

### Traffic and messaging

<a id="term-token-bucket"></a>

**Token bucket, quota, and burst.** A quota is an allowance. A token bucket adds tokens at a set pace. Each request spends one. The bucket's size limits how many requests can pass at once. Think of a jar of tickets that someone refills a little at a time.

<a id="term-rate-windows"></a>

**Fixed window, sliding window, and leaky bucket.** A fixed window counts requests in set blocks of time. A sliding window counts only requests in the most recent span. A leaky bucket lets waiting work out at a steady pace. Think of counting visitors by the hour, by the past hour, or admitting them one at a time.

<a id="term-lua"></a>

**Lua script, Redis INCR, and Redis hash.** Lua is a language Redis can use to run several steps together on one machine. Other callers cannot slip a command between those steps. INCR adds one to a number. A Redis hash keeps named values together. Think of one cashier updating several boxes on the same form.

<a id="term-redis-cluster"></a>

**Redis Cluster and hash slot.** Redis Cluster spreads entries across main machines. A hash slot is a numbered group that tells Redis where an entry goes. A hash tag is the part inside braces in a name. Share a tag to put related entries in the same slot for one operation. Think of putting papers for one account in the same drawer.

<a id="term-failure-policy"></a>

**Fail open, fail closed, retry, and backoff.** Fail open lets work through if the check is down. Fail closed stops it. A retry tries again. Backoff waits longer between tries so the troubled service gets a break. Think of a broken turnstile and a choice to open or lock it.

<a id="term-websocket"></a>

**WebSocket, SSE, and long polling.** A WebSocket keeps a connection open for messages in both directions. Server-sent events (SSE) only send updates from server to browser. Long polling lets a browser ask and wait until an update arrives or time runs out. Think of a phone call, a radio, or waiting for the next announcement.

<a id="term-presence"></a>

**Presence, session, heartbeat, and ACK.** Presence is a guess about whether someone is online. A session is one active connection or visit. A heartbeat is a small message that says it is still active. An ACK says a specific step happened: for example, a device got the message. Think of a check-in and a signed receipt.

<a id="term-streams"></a>

**Kafka, partition, offset, retention, and consumer.** Kafka saves a list of events. A partition is one piece of the list with its own order. An offset is a numbered position. Consumers read the list. Retention says how long it is kept for rereading. Think of separate notebooks with numbered pages kept for a set time.

<a id="term-pubsub"></a>

**Pub/Sub, fan-out, and bounded buffers.** Pub/Sub sends news to people or programs listening to a channel. Fan-out sends one item to many places. A bounded buffer is a waiting area with a size limit. Think of a mailing list and a mail tray that cannot grow forever.

<a id="term-encryption"></a>

**End-to-end encryption (E2EE) and key rotation.** With end-to-end encryption, the devices open scrambled messages. The service passing them along cannot read them. Key rotation replaces the digital keys, for example after a membership change. Use an established protocol and library. Think of sending a locked box through a courier who has no key.

<a id="glossary-4"></a>

### Media, location, and crawling

<a id="term-s3"></a>

**S3, object storage, multipart upload, and presigned URL.** Object storage saves files under names. S3 is one example. Multipart upload sends a file in separate parts so you can retry one part. A presigned URL lets someone do one specific operation for a short time without sharing account credentials. Think of sending a parcel in numbered boxes with a temporary pickup slip.

<a id="term-cdn"></a>

**CDN, edge, origin, and origin shield.** A CDN keeps copies near viewers. An edge is a nearby place that serves them. The origin is where the original lives. An origin shield is a shared store for copies between the edges and the origin. Think of local libraries, a regional library, and a central archive.

<a id="term-video"></a>

**Codec, transcoding, bitrate, rendition, and keyframe.** A codec is a way to squeeze media into less space and read it back. Transcoding makes another version (a rendition), such as a smaller video. Bitrate measures bits per second. A keyframe can be read without earlier pictures. Think of making a smaller edition of a picture book with straight starting points.

<a id="term-dag"></a>

**DAG, worker, and autoscaling.** A DAG is a task map with no loops. It says which jobs must finish before others start. Workers run the jobs. Autoscaling changes the number of workers with demand. Think of a recipe that lets people chop while the oven heats.

<a id="term-streaming"></a>

**HLS, DASH, CMAF, manifest, and segment.** HLS and DASH tell players how to download small pieces of a video. A manifest lists those pieces. DASH calls its manifest an MPD. CMAF can package pieces both formats can share. Think of a table of contents that tells two readers where to find the same chapters.

<a id="term-abr"></a>

**Adaptive bitrate (ABR), buffer, and rebuffering.** Adaptive bitrate (ABR) changes picture quality as the connection or playback changes. A buffer holds video the player has already downloaded. Rebuffering is a pause when it runs out. Think of a tank that must keep filling as you use the water.

<a id="term-drm"></a>

**Digital rights management (DRM) and entitlement.** DRM controls playback of protected video through a supported player and a license check. Entitlement means the viewer has permission. Think of showing a ticket before a theater lets you in.

<a id="term-geo"></a>

**Geospatial index, Geohash, S2, H3, and Redis GEO.** A geospatial index helps find nearby points without checking every point. Geohash uses rectangles. S2 uses smaller cells inside larger ones on a sphere. H3 uses mostly six-sided cells. Redis GEO can look up nearby points. Think of using a map grid to find shops around you.

<a id="term-dispatch"></a>

**Dispatch, road ETA, and surge pricing.** Dispatch finds a driver for a rider. Road ETA estimates how long the trip takes on real roads. Surge pricing changes the price as ride demand and driver supply change. Think of a taxi stand at rush hour.

<a id="term-gps"></a>

**GPS and PostGIS.** GPS uses satellite signals to estimate location. PostGIS lets PostgreSQL store locations and ask map questions. Think of a dot on a map and a tool for finding nearby dots.

<a id="term-watermark"></a>

**Stream watermark and ordering epoch.** Here a watermark marks the last position the service knows it saved safely. An ordering epoch is a numbered period when one writer or group chooses the order. A new owner uses a new period so positions do not repeat. Think of a bookmark and a new numbered notebook.

<a id="term-operations"></a>

**Load shedding, saturation, and guardrail.** Load shedding turns some work away so the rest can finish. Saturation means a resource is near its limit. A guardrail says when to stop or change a trial. Think of a full restaurant that stops seating people when its kitchen cannot keep up.

<a id="term-state-machine"></a>

**State machine and conditional update.** A state machine lists allowed steps, like held, then awaiting payment, then confirmed. A conditional update checks a rule as it writes, like saving only if the version is still 14. Think of a door that opens only for the current ticket.

<a id="term-partitions"></a>

**Network partition and region.** A region is a place that runs part of the service. Locations can have different delays and failures. A network partition means groups cannot reliably talk to one another. A data shard is a planned slice of stored data, not a break in communication. Think of stores cut off by a phone outage.

<a id="term-control-plane"></a>

**Control plane and critical section.** The control plane sets rules or grants access. It need not run on every request. A critical section is work on shared data that only one thread may do at a time. Think of someone handing out room keys and letting just one person edit the sign-up sheet.

<a id="term-testing"></a>

**Load test and matched comparison.** A load test sends realistic work to see what the system can handle and how long it takes. A matched comparison uses similar groups to reduce, but not remove, other differences. Think of testing two checkout layouts with similar queues.

<a id="term-admission"></a>

**Admission control and FIFO.** Admission control limits what work comes in. FIFO means first in, first out within the line or group that promises it. Think of a door attendant letting people in a few at a time.

<a id="term-crawler"></a>

**Crawler, URL frontier, priority queue, and host queue.** A crawler finds and downloads pages. Its frontier is the list left to visit. A priority queue puts more important tasks first. A host queue schedules work for one website. Think of a delivery route with urgent parcels and limits on visits to each building.

<a id="term-robots"></a>

**robots.txt and crawl politeness.** A website can put rules for crawlers in robots.txt. Crawl politeness also means spacing visits out and slowing down when the site is busy. Think of reading a shop's visiting rules before knocking.

<a id="term-canonical"></a>

**Canonicalization and content deduplication.** Canonicalization writes equivalent addresses in one standard form without changing what they mean. Content deduplication spots matching content from different addresses. Think of finding the same house under two spellings, or the same flyer at two houses.

<a id="term-bloom"></a>

**Bloom filter and false positive.** A Bloom filter uses little space to check whether it has seen an item. A “no” rules out membership in the set it represents. A “maybe” can be wrong (a false positive). Check the full list if missing a new item would hurt. Think of a rough guest list that sometimes asks you to double-check.

<a id="term-conditional-http"></a>

**ETag and conditional request.** An ETag is a label for one version of a web reply. A conditional request asks if that version changed. If not, a 304 reply can skip sending the page again. Think of asking a library whether it has a newer edition.

<a id="url-shortener"></a>

## 1. URL Shortener (TinyURL)

A URL is a web address. An alias is a name you pick for a short link. A redirect sends the browser from that link to the original address. A cache keeps a fast, temporary copy.

**Requirements.** Create a short link, redirect by code, and support optional expiration and custom aliases. After creation, the owner should be able to use the link immediately. Aim for about 99% of redirects to finish in under 50 ms in the region that serves them ([p99](#term-latency)). Keeping saved redirects working matters more than creating new aliases during a failure. Count clicks separately so users do not wait. The counts may be behind for a while (eventual consistency).

**Estimates.** Suppose people create 10M links and open 1B redirects per day. That averages about 116 writes/s and 11,574 reads/s. At 4× peak, budget about 463 writes/s and 46,300 reads/s. At 300 bytes per link record, one year takes about 1.10 TB. That excludes lookup lists (indexes) and extra copies (replicas).

**API.** Send `{url, alias?, expires_at?}` to `POST /v1/links`. It returns `201 {code, short_url}`. Accept an [idempotency key](#term-idempotency), a label that stops retries from creating a second link. `GET /{code}` → `302 Location`, or `404` if missing and `410` if a known link expired. Return `409` for alias conflicts.

**Data model.** `Link(code PK, destination, owner_id, created_at, expires_at, status)`. The main database keeps each code unique. [Redis](#term-cache) is a fast data store that keeps information in memory. It saves a copy of the destination, expiration, and status under that code. Cache [TTL](#term-ttl) (time to live, or how long a copy remains usable) must not exceed the remaining link lifetime.

**Architecture.**

```text
Create -> API -> Snowflake generator -> SQL / NoSQL primary
Open   -> Redirect service -> Redis -> mapping store on miss
                  +-------> optional buffered analytics events
```

### Deep dive: Who owns a code, when it expires, and how to read it quickly

**In simple words:** Give every short link its own code. Keep a fast copy, but check that the link still works.

Generate a number on the same machine. Write it with [Base62](#term-base62), an alphabet of 62 symbols. Seven characters represent 3,521,614,606,208 values. A positive 63-bit [Snowflake](#term-snowflake) ID combines time, a worker number, and a counter. It can take 11 characters. For exactly seven characters, pick from a limited range or choose random codes. If a random code is already taken, try again. Do not chop off part of a Snowflake ID. Save the link, then fill the cache. To let creators see new links right away (read-your-writes), send misses to the main database or an up-to-date copy. Knowing a code does not grant permission.

- **Namespace:** Keep generated and custom codes in the same uniqueness domain. Reserve routes such as `/health` and decide whether aliases are case-sensitive. Normalize custom aliases before insert, but do not lowercase generated Base62 codes.
- **State transitions:** A link is active, expired, or disabled. Check expiration at read time; cleanup can lag without extending access. Keep a small record for retired codes if old links must never point to a different destination. A 410 requires knowing a link existed; after deleting that record, only 404 is possible.
- **Hot and cold reads:** Cache a versioned mapping and combine requests that miss at the same time for the same code. Bound total misses separately: a cold cache filled with requests for different codes would not benefit from per-key combining. After a failed lookup, distinguish temporary failure from absence so one outage does not poison caches.
- **Regional ownership:** Write a code at one authority, replicate for reads, and define when a miss must consult the primary. During a partition, prioritize safety for alias ownership and explicitly bound how long cached redirects may continue.

**Failure drill.** A reader starts loading version 4 just before an edit publishes version 5. If it finishes after invalidation, a version-aware cache must reject its old fill. Remember the oldest version you will accept until every pending load could have finished. TTL limits how long an old copy lasts but cannot stop that copy from arriving late.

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

**Scale and bottlenecks.** Hash-partition by code when needed; local caches or a CDN can absorb a viral redirect. Remember missing codes for only a short time (negative caching). Clear that saved “missing” answer when someone creates the alias. Cap number of cache misses handled at once to protect storage.

**Failure modes.** Keep idempotency state with the create operation so an API timeout does not generate a second mapping. If Redis is down, do not return “not found.” When you delete or block a link, clear its saved copies (invalidation). Limit how long any old copies can last. Do not cache permanent redirects if you need to remove access quickly.

**Trade-offs.** An RDBMS with a unique index is a simple starting point; a key-value store with conditional insert fits larger key-only workloads. A permanent redirect (`301`) can reduce server traffic. Browsers have more control over how long they keep it. A temporary redirect (`302`) with clear cache rules is easier to remove and measure.

### Walk through a request

1. **Create:** Check that the destination URL uses HTTP or HTTPS. Look up the [idempotency key](#term-idempotency) and reject reuse with a different request. Generate a [Snowflake ID](#term-snowflake), encode it in [Base62](#term-base62), and insert the mapping and retry record together. A [unique index](#term-index) stops the database from saving two copies of the same alias. Use it to decide who wins. An earlier availability check can be wrong by the time you write.
2. **Open:** Look up the code in the [Redis cache](#term-cache). Check the link's own expiration even on a hit. If the cache has no usable copy, read the main link record. Return the right status. Save the copy only for the remaining [TTL](#term-ttl). Keep click counting off the redirect path.
3. **Edit or delete:** Commit a new version or a deleted state first, then send notices to clear old copies. Make old cache fills conditional on version where possible. If origin lookup fails, return temporary failure rather than caching a false 404.

**Worked example.** At peak, expect 46,300 redirects/s. If the shared cache has a usable copy for 95%, the database gets about 2,315 lookups/s before retries. A cold cache could send it all 46,300. Limit requests that miss at the same time and combine simultaneous fills for the same code.

### Why this tech and other options

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| **Redis plus authoritative database** | Shared cache absorbs repeated lookups; durable data survives cache loss | Clear old copies and plan for an empty cache | This workload has many more reads than creates and may have viral links |
| Local cache or CDN only | Skips the call to the shared cache | More copies; updates and removals are slower to reach them | Add for hot, public links that can safely use an older copy for a short time |
| RDBMS with a unique index | Enforces aliases and retry records in one transaction | One main server can eventually limit write speed | Start here at the stated write rate if a load test supports it |
| Distributed key-value store | Scales key-based lookups and conditional inserts | Harder to update several records together or list links by owner | Switch when measured load outgrows the relational design |
| Snowflake + Base62 | Generate compact IDs without a network call per create | Manage workers and clocks. People can predict the IDs. | Use for generated aliases when width can vary |
| Random aliases or database sequence | Fixed-width aliases with randomness; simple allocation with a sequence | Random collisions require retries; sequences need a shared allocator | Choose randomness for fixed width, or a sequence when one database suffices |

### Interview follow-ups: model answers

**How would you guarantee read-your-writes across regions?** Return a region and version with the successful create. Send the creator's next lookup to the region that saved the link. Or use the local copy (replica) only if it already has that version. If it hasn't, fall back to the region that saved the link rather than returning 404. If everyone must see the link right away, routing only the creator is not enough. On a miss, ask the database that settles the answer. Or wait for a copy in another region before reporting success. Decide what to return when the authority is unreachable; don't silently swap the guarantee for a out of date read.

**How would you support editable destinations without serving an old redirect indefinitely?** Serve editable links with a 302 and explicit short cache lifetimes, not a permanent redirect. After editing, publish a durable invalidation with the new version. Version-aware fills reject delayed old data, and TTL bounds how out of date a copy can be if an invalidation is lost. For strict takedowns, do an authoritative status check or bypass the cache; prior responses already cached by a browser cannot be recalled.

**Would you let two users claim the same custom alias in different regions?** No. Normalize the alias under a clear case policy, then let one authoritative conditional insert decide ownership. An out-of-date availability check is only a hint. Route the alias to a home region or use a store with a strong cross-region uniqueness rule. If the authority cannot be reached, fail the create temporarily rather than returning two successful claims.

**What happens when a link expires but the cleanup job is down?** The redirect path checks the expiration field on every lookup, including cache hits, so cleanup is not part of correctness. Run a background job to remove or archive expired mappings in batches. Keep a small retired-code record if you promise 410 or forbid reuse. Never let maintenance load compete with active redirects during peak traffic.

**How would you count clicks without slowing the redirect?** After deciding the redirect, enqueue a small analytics event with the link ID and timestamp. Aggregate events separately from serving links. Retry with a stable event ID if counts must be exact, or sample if approximate counts are enough. Say whether you count bots, repeat opens, and redirects saved in browsers. A missing event can change the count without breaking the link.

**A celebrity shares one link and sends almost all traffic to one key. Does sharding help?** Not for that key: ordinary hashing still sends every read of it to one shard. Put a short-lived copy in local caches or a CDN if the link is public. Combine concurrent refreshes so only one store lookup is needed per cache instance. Hold back traffic if the origin cannot cope, and practice disabling the link despite the extra copies.

**How would you handle malicious destinations without inspecting every redirect synchronously?** Check allowed schemes and destination policy on create, use a reputation service or queued scan, and let abuse reports trigger review. For untrusted links, show a warning or withhold the redirect until checks finish if policy requires it. On takedown, disable the official link record and purge shared copies. Measure false blocks and provide an owner appeal path without promising browsers will forget an already cached redirect.

**What if one region goes down just after a successful create?** Start by saying whether success meant one-region durability or acknowledged cross-region replication. With asynchronous copies, a recent link may be temporarily unavailable after failover, or lost if its only durable copy is destroyed. Do not let a out of date region claim the same alias again while ownership is uncertain. For links that cannot be lost, acknowledge only after a durable remote copy, accepting added write latency.

<a id="distributed-rate-limiter"></a>

## 2. Distributed Rate Limiter

A rate limiter decides how many requests someone may make in a given time. A gateway is the front door for requests. A region is a location running part of the service. A tenant is a customer account that may contain many users.

**Requirements.** Set limits by account (tenant), user, or route. Allow a short burst up to a set limit. If a request cannot pass, return `429` and say when to try again. Clusters should share a policy and enforce a known bound on combined requests let through. Aim for a microsecond-scale *local* decision; measure networked [Redis](#term-cache) (a fast data store that keeps information in memory) latency separately. A cross-region call cannot meet a microsecond budget.

**Estimates.** At 100,000 checks/s across three regions, a remote check per request would make 100,000 Redis calls/s. Suppose regional gateways ask for 100 tokens at a time and spend them all. At steady load, they make about 1,000 refill calls/s. If they use only part of a batch or it expires, they need more calls. One million active buckets at 100 bytes of raw state is about 100 MB, before overhead and replicas.

**API.** Gateway-internal `check(policy_id, subject, cost) -> {allowed, remaining, retry_after_ms}`. Return `Retry-After` in whole seconds (round up) on HTTP denials. Keep policy version, capacity, refill rate, and failure policy explicit. The minimal [Lua](#term-lua) (a small program Redis can run without other requests interrupting its steps) example below handles unit-cost requests.

**Data model.** `Policy(policy_id, version, capacity, tokens_per_second)`; Redis hash per policy version and subject with `credits` (1,000 units per token) and `last_ms`. For regional leases, store granted token count, expiration and lease ID at the authority; each gateway tracks unspent tokens locally.

**Architecture.**

```text
Request -> gateway -> local lease bucket -> upstream or 429
              +----> Redis authority on refill / exact shared check
Policy distribution -> gateways and Redis checks (versioned)
```

### Deep dive: Counting requests, sharing tickets, and keeping time

**In simple words:** Give each request a ticket to spend. Hand out small batches so nearby servers can check tickets quickly.

A fixed window counts requests in set time blocks. In Redis, include the block ID in the key. Use one Lua operation to run `INCR` and set a time to live (TTL) on the first increase. Redis runs those steps together (atomically). Separate commands can leave a key without an expiration if the process crashes. Fixed windows can also allow nearly double the limit around a boundary. A [token bucket](#term-token-bucket) works like a jar of tickets. Add tokens based on time passed, up to the bucket's size. Take one token in the same operation. The Redis 7+ example uses Redis's main server clock. Check that capacity and refill rate are positive whole numbers within safe limits. Use one policy per key.

- **Exact shared check:** Keep capacity, current credit, and last refill together at one authority. Refill and spend in one operation. Use that authority's clock, not a timestamp supplied by the client. A backward clock adjustment must not mint credit; a long forward jump can refill a bucket up to capacity immediately.
- **Local grants:** The authority deducts the grant when issuing it, not when a gateway later reports use. A gateway uses its own [monotonic timer](#term-clock) (a timer that measures passing time without going backward) to enforce a cautious expiration. Take back unused grants only when the authority can rule out further spending. Choose small grants for strict burst control and larger grants only for trusted steady traffic.
- **Key lifecycle:** Redis can remove an idle bucket once it would have refilled completely. Expiration before that point resets it early and can let through too many requests. Conversely, keeping idle keys forever lets one-time callers consume memory.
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

**Scale and bottlenecks.** Spread independent buckets across servers (sharding). Splitting one heavily used global key changes how its limit works. For a strict total limit during an outage, give each region a separate allowance. Do not lend tokens that another region may still spend. Temporary grants (leases) make each check faster. But servers can spend saved-up tokens later in one burst. Cap unused tokens and give them short deadlines. Use a shared check if you must control the exact timing across all locations.

**Failure modes.** Redis can switch to a backup that has not copied the latest decisions. Some recent requests may no longer count. Do not promise an exact limit in that case. When disconnected, spend only valid local tokens. For low-risk traffic, you can instead choose to let requests through if the check fails ([fail-open](#term-failure-policy)). Lost responses to lease requests require grant IDs that stay the same on retries to avoid double allocation.

**Trade-offs.** Central enforcement is simple and precise on a healthy primary but adds a network hop. Local quotas are fast and partition-resilient but can strand unused capacity. A token bucket bounds burst size while a sliding window bounds the count over a rolling interval.

### Walk through a request

1. **Check:** The gateway resolves policy from the authenticated caller and route, then checks a local grant or the shared [token bucket](#term-token-bucket). Never derive the tenant from a caller-supplied field alone.
2. **Update:** For an exact count on one main server, use the [Lua script](#term-lua). It loads credits, adds the refill, and saves the result in one operation. For a [leased](#term-leases) budget, the gateway atomically spends a local token and requests a new grant only as needed.
3. **Respond:** Forward an request that passed the check. A denied request receives 429 and the estimated time until the next token. If enforcement is unavailable, apply the policy's [fail-open or fail-closed](#term-failure-policy) behavior; distinguish service outage from a real quota denial.

**Worked example.** With capacity 3 and a rate of 2 tokens/s, three simultaneous unit-cost requests pass; the fourth waits about 500 ms. After 250 ms the bucket has half a token, not a full token. Keeping fractional credit avoids losing refill progress on frequent requests.

### Why this tech and other options

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| **Redis Lua + token bucket** | Shared decision, atomic read/refill/spend, constant state per bucket | Network hop; an asynchronously promoted replica may lose requests let through | Use for shared policies that need controlled bursts |
| Redis INCR + TTL fixed window | Simple and cheap | Can admit nearly two windows' worth across a boundary | Use for coarse abuse guards where edge bursts are acceptable |
| Exact sliding-window log | Enforces a rolling count | Keeps timestamps per request and must clean up expired entries | Use for low-volume expensive routes needing a rolling cap |
| Local budgets with central grants | Frequent checks skip the network | Some servers may have unused tokens. Others can spend saved tokens at once. | Use for the microsecond-scale local target and bound outstanding grants |
| Quorum-backed authority | Saves the decision before replying | Machines take time to agree. Some checks may fail if machines cannot talk. | Use when losing granted budget on failover is unacceptable |

### Interview follow-ups: model answers

**What maximum overshoot is acceptable on failover?** Choose a number based on what happens if you let too many requests through. For an expensive write, start with zero extras when switching regions (failover). Set aside separate budgets that do not overlap. Do not give out the same grant while another gateway can still use it. Stop taking requests when the budget runs out. For low-risk reads, agree on a small numerical error budget and measure it. Suppose three regions can each still spend an old grant of 100 tokens. If the replacement hands out those same tokens again, up to 300 extra requests can get through. That is not a system-wide bound unless the number of outstanding grants and repeat failovers are also bounded. Track lost and outstanding grants, and do not claim exactness with asynchronous replication.

**How do you enforce both a per-user quota and a total tenant quota without partially consuming the wrong bucket?** Refill and check both buckets in one operation so another request cannot interrupt it. Take tokens from both only if both have enough. If you deny the request, return the longer wait time. In [Redis Cluster](#term-redis-cluster) (Redis spread across machines), use the tenant as the hash tag for both keys so one script owns both. This can turn a very large tenant into a slot with too much traffic. For that tenant, consider separate and non-overlapping tenant-budget allocations to gateways and enforce each user's quota at one owner. Don't independently debit two shards and assume a compensating refund is atomic.

**What if a client retries the same request after the limit service timed out?** Decide whether the policy counts each attempt or one logical action. Login guards often count each attempt; a billing quota may need to remove duplicates by a stable operation ID. Store a prior decision alongside the debit for the latter, with a time you keep the records that covers retries. Deduplicating limiter checks does not make the next action itself idempotent.

**How do you change the limit while old gateways still have valid grants?** Version the policy and send the update before switching. For an increase, new grants can follow the higher rule once the authority switches. For a strict reduction, stop old grants and wait for their cautious expiration, or revoke them through a check gateways must honor. A version change that simply starts a fresh full bucket can create an unintended second burst.

**Can you enforce a rolling limit with just two counters?** Use the part of the previous time block that falls inside the current window. Count the same share of its requests. Then add the current block's count. It assumes previous requests were spread evenly, which may be wrong for bursts. For an exact count over the latest time window, keep the request times. If the goal is to smooth bursts instead, use a token bucket.

**What identity would you limit when many users share one IP address?** Prefer a verified account or tenant for signed-in actions. Use an IP-based rule as a secondary coarse protection, not as the only limit; a school or office may share one IP. For public traffic, use the route and trusted connection details. Set a generous shared limit and stricter rules for expensive actions. Do not trust forwarding headers from arbitrary clients.

**How would you keep the limiter's own p99 low under high traffic?** Measure the path in pieces: policy lookup, local check, network round trip, and Redis execution. Cache policy and use local budgets where the permitted error allows it. Avoid routing every request to one global key. Limit calls to Redis so a slow server does not build a long queue. Test both the busiest keys and traffic spread evenly across keys.

**What should happen when only one Redis shard is unavailable?** Keep independent healthy shards serving their keys. For affected keys, use only previously granted local capacity or follow the route's documented outage policy. Fail closed for expensive actions if necessary; do not claim a real quota denial when the check did not run. Return a temporary error where appropriate and monitor how many requests used fallback.

<a id="chat-application"></a>

## 3. Chat Application (WhatsApp / Slack)

A chat gateway connects devices to the service. A socket is an open connection that can carry messages. A receipt tells the sender what happened to a message. Offline sync catches a device up when it reconnects.

**Requirements.** Support direct messages and group chats. Show an estimate of who is online ([presence](#term-presence)). Report when messages arrive or get read. Let devices catch up when they reconnect. Never acknowledge “sent” before saving the message so it survives a crash. Guarantee order within a conversation, not globally. Aim for p99 online delivery below 300 ms within a region; presence may be out of date by one heartbeat window.

**Estimates.** 20M users × 40 sent messages/day = 800M/day, about 9,260 messages/s average or 46,300/s at 5× peak. At 1 KB each, 30 days of messages are 24 TB raw. Suppose a load test shows each gateway can hold 50,000 connections. Two million online sessions need at least 40 gateways, before adding spare capacity. Count the work of sending to many people (fan-out) and the network capacity for media separately.

**API.** Verify who connects. A [WebSocket](#term-websocket) stays open so both ends can send messages. Messages on that connection include `SEND(chat_id, client_message_id, body)`, `ACCEPTED(sequence)`, `MESSAGE(sequence, body)`, `ACK_DELIVERED(sequence)`, `ACK_READ(sequence)`. `GET /chats/{id}/messages?after={cursor}&limit=50` fetches missed history. Verify membership on send, delivery and history paths.

**Data model.** Store `Message(chat_id, segment, sequence, sender_id, client_message_id, body_ref)` in numbered groups with a size limit. Sort each group by `sequence`. Store chat access in `Membership(chat_id, user_id, role)`. Each device has markers for read and delivered messages. Its online record can expire: `Presence(user_id, device_id, gateway_id, expires_at)`. Keep attachments in object storage.

**Architecture.**

```text
Clients <-> WebSocket gateways -> durable ingress (Kafka, keyed by chat)
                  ^                        |
                  |                 ordered writer
           Redis Pub/Sub <--- fan-out <----+----> Cassandra / HBase
                                           +----> durable acceptance reply
Reconnect -> history API -> message store
```

### Deep dive: Keeping message order when devices reconnect

**In simple words:** Save messages in conversation order. After a disconnect, let devices ask for anything they missed.

[Kafka](#term-streams) saves events in ordered lists called partitions. Route each chat through one writer using its partition. Order messages by their position (offset) in the saved list. Use a numbered period with stable routing (ordering epoch). Other chats can share the list, so gaps are normal. Save a record that matches each sender and client message ID to its first order number. That lets you spot retries (removing duplicates). Save acceptance with history or make sure you can rebuild it before sending a receipt (ACK). Redis Pub/Sub sends live alerts to listeners. Look up which gateway holds each device connection, but do not use alerts as history. Devices send small check-ins (heartbeats) to renew their expiration (TTL). A user appears online while at least one device connection remains active.

- **Ordering:** Assign a chat one writer at a time. Use a stable message ID across retries and an order key assigned by the writer. Ordering between two different chats is irrelevant, so split the load between chats. For an unusually hot chat, split delivery work before splitting the write sequencer.
- **Acceptance vs. delivery:** Acknowledge sent only once the durable path can reproduce the message after a crash. A quick online notification is safe to lose; the message is not. Save a device's receipt independently of whether the sender's socket is still connected.
- **Catch-up:** Subscribe to live updates before loading a limited range of past messages. Set aside a little room for new messages while history loads (a buffer). Merge messages by their order number. If the buffer fills, retry from the last saved position. Periodic sync repairs lost notifications even when the socket never dropped.
- **Storage boundaries:** Segment long conversations to keep partitions manageable. Store attachments separately so replaying text history does not download media. Check access when reading, particularly when membership changes while a client is offline.

**Failure drill.** A device receives sequence 125 on its socket while the history query is still returning entries through 124. Hold 125 briefly, apply the history in order, and remove duplicates if history also included 125. Save the cursor only after applying the data. Otherwise a crash could record progress past an unseen message.

**Scale and bottlenecks.** [Cassandra](#term-cassandra) and HBase spread stored messages across machines. Group Cassandra partitions or HBase row keys by chat and segment. That limits how much history each lookup reads. Large groups can make fan-out, not writes, the main load. Page history, fan out only to active sessions, and bound gateway send buffers. Keep strict sequencing for the hot chat even if delivery work is parallel.

**Failure modes.** If a gateway disconnects or misses a Pub/Sub alert, read history again from the saved position ([cursor](#term-cursor)). If that position is too old, load a current saved view (snapshot). A writer replay must not duplicate accepted messages. When moving a chat to a new partition, stop the old writer from saving more messages (fencing). Switch at a known saved position. Then begin a new numbered period for ordering messages (ordering epoch).

**Trade-offs.** One writer per chat makes it easier to read messages again in order. That writer also limits how fast a busy chat can accept messages. Approximate timestamp sorting scales more freely but does not give strict order. Cassandra/HBase support history scans with deliberate partitioning; relational storage is simpler for modest volume and richer queries.

### Walk through a request

1. **Send:** A connected client sends its message ID over a [WebSocket](#term-websocket). The gateway checks current membership and sends to [Kafka](#term-streams) using the conversation key. The ordered writer keeps the original ID and sequence on retry.
2. **Deliver:** Once the message and acceptance record are durable, the gateway acknowledges the sender. A fan-out worker publishes a lightweight event via [Pub/Sub](#term-pubsub) to gateways with active recipients. A recipient separately acknowledges delivery and marks the message read.
3. **Reconnect:** Renew device [presence](#term-presence), then load messages after the last stored [cursor](#term-cursor). Buffer live events briefly during catch-up and duplicate check them by sequence. Detect gaps using a stream watermark or explicit sync checks; missing Kafka offset numbers alone are not a gap for that conversation.

**Worked example.** Suppose you save a 1 KB message once. Sending it to 10,000 active devices still moves about 10 MB. Send once per gateway when possible, and disconnect persistently slow sockets with a resume cursor rather than growing their buffers indefinitely.

### Why this tech and other options

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| **WebSockets** | One connection for incoming messages, sends and receipts | Gateways must remember open connections and handle reconnects | Best fit for interactive two-way chat |
| SSE plus HTTP writes | Simpler one-way delivery over HTTP | Sending needs a separate path. The service must handle reconnects. | Choose for mostly read-only updates |
| **Kafka keyed by chat** | Saves arrivals in order and lets you read them again | Partition changes need care; one hot chat has one ordering path | Use at this write volume and when ordering matters |
| Transactional database inbox | Fewer systems and one step to save and block duplicates | The database can slow down when many writes arrive together | Start here for a smaller deployment |
| **Cassandra or HBase** | Handles many writes and reads limited sections of chat history in order | Combining membership with messages or searching freely needs separate data | Use for history at the stated retention and write volume |
| Relational history store | Straightforward transactions and support for joins | Saving many messages for a long time may require dividing data across servers | Use when a measured smaller workload fits comfortably |
| **Redis Pub/Sub** | Fast signal to online gateways, independent of history queries | Can lose signals when a gateway is offline | Use only as a hint; Kafka and stored history remain durable |
| Durable delivery stream | Allows gateways or services that read the events to replay signals | More saved positions and data to manage. A slow reader can fall behind. | Use when missed notifications must be replayed without a history read |

### Interview follow-ups: model answers

**How do you handle a huge public channel without creating a copy of every message for every member?** Store one ordered channel log. Save a read cursor per member or device, not a mailbox copy per message. Notify connected gateways, which can send to local members in batches; inactive members fetch pages from their cursor later. Combine unread updates, and use sequence ranges for catch-up. This saves storage writes, but sending the bytes still costs bandwidth for every connected recipient. Isolate very large channels so their fan-out does not stall direct messages.

**What must change for end-to-end encrypted group chats or multi-device key rotation?** With [E2EE](#term-encryption), only the intended devices can read messages. The sender's device protects the message and the recipient's device opens it. Use a vetted group messaging protocol and library. The server stores encrypted messages and routes them using details such as sender and destination. Model membership per device and track the current group key version. When a device joins or leaves, change the keys used for future messages. Use the protocol's membership rules to send new keys only to devices that still have access. Reconnect must handle pending key updates before decrypting later messages. Removing a device does not erase data it previously decrypted, and server-side search or moderation cannot assume readable messages.

**A message arrived on one device but not another. What does delivered mean?** Define the badge before implementing it: delivered may mean at least one recipient device acknowledged, while read means an explicit read action. Keep per-device cursors, and derive the user badge using the agreed rule. Update each cursor only forward so a slow device cannot remove a newer receipt. In large groups, summarize receipts instead of sending every device update to everyone.

**How do you attach a large file without blocking chat writes?** Issue an authorized multipart upload to object storage, then send a small message referencing the finalized attachment. Check size, completion, and access; delay publication if scanning is required. Fetch authorization depends on current conversation membership, not possession of the object key. Clean up abandoned uploads and avoid routing large data through WebSocket gateways or the ordered chat log.

**How do you preserve order when a client sends several messages and reconnects mid-send?** Keep unacknowledged client message IDs locally and retry them after reconnect. The server returns existing sequence numbers for duplicates. Display confirmed messages in server order, and mark pending messages separately rather than pretending their local order is final. If preserving a device's submission order is required too, send them sequentially or explicitly enforce a client sequence.

**What if a user is removed while they are offline?** Enforce membership on history reads and new delivery, not just at socket login. Store the removal point and decide whether former members may read earlier messages; this is product policy. In encrypted groups, change the group state for future messages. Neither the server nor key rotation can take back content already downloaded by the removed user.

**How do you support edits and deletes without confusing offline clients?** Send edits and deletes as ordered events referencing the original message ID. Store the current view for efficient reads, but retain enough event history to replay changes after reconnect. Apply newer versions only and keep a deletion marker through the replay window so a delayed old message cannot reappear. Set expectations about backups and copies recipients already saved.

**How do you make presence useful without flooding the system with updates?** Renew expiration per device on heartbeats, but publish only meaningful user-level changes such as first active device and last device going inactive. Show presence only to authorized viewers and combine rapid transitions. Treat an expired session as a hint rather than proof a person left; mobile apps sleep or lose connectivity. A lost presence signal should not affect durable delivery.

<a id="video-streaming"></a>

## 4. Video Streaming (Netflix / YouTube)

A rendition is one version of a video, such as a smaller picture for a slow connection. Transcoding makes those versions. A segment is one short video piece. A manifest lists those pieces for the player.

**Requirements.** Resumable uploads, upload status, multiple renditions, global on-demand playback, and access checks for private videos. Aim for time-to-first-frame below two seconds on a supported network; prioritize playback over new transcoding during a disruption. Live ingestion is out of scope.

**Estimates.** One million viewers at 3 Mb/s need 3 Tb/s from nearby servers (edges). Suppose those servers already have copies of 95% of the bytes. The source servers (origins) then send about 150 Gb/s before overhead. 100,000 daily uploads at 500 MB add 50 TB/day of source files plus rendition outputs. At four-second segments, viewers request about 250,000 video segment GETs/s before manifests or separate audio tracks.

**API.** `POST /uploads` returns an upload ID and short-lived addresses you can use to send parts (presigned URLs). Send the part IDs to `POST /uploads/{id}/complete`. `GET /videos/{id}` tells you how processing is going. `GET /videos/{id}/playback` checks access and returns the manifest address. Upload bytes directly to [S3](#term-s3) (a service that keeps files under names); retries reuse the upload ID.

**Data model.** `Video(id, owner_id, visibility, source_key, status, published_version)`; `Rendition(video_id, version, codec, bitrate, dimensions, manifest_key)`; `Job(video_id, version, stage, rendition, state)`. Store source and versioned output objects in S3, and details about the data in a database.

**Architecture.**

```text
Creator -> upload API -> multipart URLs -> S3 source
S3 source -> event queue -> DAG scheduler
                                 |
              probe -> parallel encode -> package/QC -> publish
                                                           |
Viewer <- HLS/DASH segments <- CDN <- versioned S3 renditions
```

### Deep dive: Making, publishing, and playing video pieces

**In simple words:** Make several versions of each video. Let the player switch versions as the connection changes.

Inspect the uploaded file first. Start a separate encoding job for each rendition. Line up segment boundaries and keyframes, which players can read without earlier pictures. That lets the player switch qualities. Package segments for [HLS](#term-streaming) or DASH. These formats tell a player how to fetch pieces using a list. DASH calls its list an MPD. CMAF lets them share pieces when devices support the same way of encoding and protecting the video. Publish the manifest only when all its pieces are safely saved. The player checks download speed and how much video it already has (buffer). It uses those to choose picture quality (adaptive bitrate or [ABR](#term-abr)). Switch down before the buffer runs out.

- **Pipeline inputs:** Verify the finalized source object, inspect audio/video tracks, and choose compatible codecs and target bitrates. Treat jobs as repeatable by source version and output profile. A slow or broken rendition should not require encoding successful renditions again.
- **Publication:** Write segments to unchanging versioned paths first, then publish a manifest that references only verified outputs. Keep the previous version active until the new version passes playback checks. An interrupted publish must leave either the old playable version or a complete new one.
- **Playback:** Start at a cautious bitrate, then combine measured download speed with buffer health. Make switches at aligned segment boundaries. Switch to lower quality quickly when the buffer falls; raise quality cautiously so short bandwidth spikes do not cause repeated swings.
- **Edge behavior:** Cache shareable segments under stable keys and validate access before serving protected content. Keep playback and upload capacity separate. Measure startup time, quality switches, and rebuffer time by device and region so a good overall average cannot hide a broken platform.

**Failure drill.** A transcoder publishes a playlist before its last segment is available. Clients then see a valid playlist but fail partway through playback. Keep new outputs private to the processing workflow until verification passes, then switch the published version in one update. Retain the previous version for players already using it.

**Scale and bottlenecks.** Size transcode workers from uploaded minutes, measured encode speed and rendition count rather than file bytes alone. Use queue age for autoscaling. Cache unchanging segments under versioned keys and use origin shielding to limit sudden miss bursts. Keep short-lived or signed authorization separate from the shared segment cache policy; validate access at the edge for protected content.

**Failure modes.** Duplicate upload events should not duplicate work: key jobs by video, version, stage and rendition. On a failed rendition, retry or publish a manifest that excludes it. Keep the previous playable version until the new one is ready. A [CDN](#term-cdn) keeps video copies close to viewers. If it fails, use another CDN if you have one. Lower video quality instead of sending too much traffic to the source servers.

**Trade-offs.** Short segments speed up ABR switching but increase request overhead. More rungs improve quality across devices but consume encoding and storage. Faster encoders reduce pipeline latency at the cost of compression efficiency.

### Walk through a request

1. **Upload:** Ask for an [S3 multipart upload](#term-s3), upload parts in parallel, retry missing parts only, then complete the upload. Verify the finalized object before accepting a processing job; clean up abandoned multipart uploads when they expire.
2. **Prepare:** The [DAG](#term-dag) (a task map that shows what must finish before another job starts) waits for source inspection, then runs per-rendition [transcoding](#term-video). The packager aligns segment boundaries and writes versioned [HLS/DASH manifests and segments](#term-streaming). A publish step changes the visible version only when references are ready.
3. **Play:** Check access and return a manifest. The player requests segments from the [CDN](#term-cdn), starts at a cautious quality, then uses [ABR](#term-abr) to change it. CDN misses go to an origin shield or storage, not through the upload API.

**Worked example.** A four-second segment at 3 Mb/s is about 1.5 MB. At a steady 2 Mb/s, the piece takes about six seconds to download. It only provides four seconds of video. While playing, that costs about two seconds of saved video (buffer) per piece. Switch down before the buffer is gone.

### Why this tech and other options

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| **Direct multipart S3 upload** | Retries individual parts; app servers don't relay video bytes | Must manage incomplete uploads, access and completion | Use for large creator uploads |
| Upload through the app | The app checks uploads in one place. The device has fewer steps. | Adds bandwidth and long-lived connections to the app | Use for small files or files that must be inspected during upload |
| **DAG rather than one encoding job** | Makes versions at the same time and retries each step separately | Needs scheduling, versioning and cleanup | Use when several steps need to finish before packaging can start |
| One encoding job per video | Simple tracking and fewer moving parts | One failure can force every rendition to be encoded again | Use for small upload volume and only a few quality levels |
| **HLS/DASH with CDN** | Works on many devices. Lets players switch quality and reuse nearby copies. | Manifests and many segment requests add complexity | Use for global on-demand video with variable network speeds |
| Progressive single-file playback | Few processing steps and easy download | One quality by default and less adaptation | Use for small clips or offline download |

### Interview follow-ups: model answers

**How would you add live streaming or DRM?** For live, replace completed-file input with a continuous ingest stream, segment as media arrives, and update a rolling manifest. Keep segment addresses unchanged. Cache the live manifest only briefly. Measure how far the player trails the live feed. Plan how to switch to backups if workers that receive or encode video fail. [DRM](#term-drm) requires a supported player and a license for protected video. Use established tools to package and encrypt it. Give the player a license only after checking that the viewer has permission. Keep the license service separate from segment delivery; the CDN can cache encrypted segments without holding viewer licenses. Plan for platform compatibility and license-service failure.

**What metrics distinguish a slow origin from a client whose network cannot sustain the selected bitrate?** Split segment timing into time to first byte and download duration. At the CDN, compare cache hits and misses, origin fetch latency and errors by region, and origin saturation. If many users at one edge have slow misses but normal hits, investigate the origin path or shielding. Suppose replies start quickly, but users on one network download slowly and often switch to lower quality. Check that network first. Correlate with chosen bitrate, buffer level, rebuffer time and device network; neither signal alone proves the cause.

**How would you estimate how many transcoding workers to start with?** For each video quality, test how much video one worker can process in a minute. Use that rate to find the work needed per uploaded minute. Multiply by the total uploaded minutes. Divide by useful worker time in the target processing window. Leave room for retries and variable source complexity. Prefer queue age and time-to-playable over average worker share of time in use when deciding whether to add capacity.

**Can you play a video before every resolution is ready?** Yes, if the product permits partial publication. Publish a manifest only with verified complete renditions, perhaps low and medium first. Add higher qualities in a new manifest version after they pass checks. Keep old segment URLs valid long enough for existing players. Mark unavailable features such as a promised caption track explicitly rather than silently publishing an incomplete accessibility experience.

**How do you stop private videos leaking through a shared CDN cache?** Validate the viewer's entitlement before serving a cached response, ideally at the edge. Keep media bytes shareable only when the authorization layer gates every request, including segment requests. Do not put user-specific manifest content in a shared cache. Use short grants and define a removal of access window; a downloaded unprotected copy cannot be recalled.

**What if a popular new video produces a cold-cache storm?** Prewarm the safest high-demand renditions at key edges and use an origin shield to combine identical misses. Limit outstanding origin fetches and avoid invalidating every segment at once. If necessary, start users on a cached lower bitrate. Monitor origin request rate and cache miss latency separately so you can see whether the shield actually absorbs the surge.

**Why not choose one segment duration for every client and use case?** Short segments help startup, quality switches, and live delay, but increase requests and may lower compression efficiency. Longer segments are easier on request overhead but slower to switch when bandwidth drops. Choose by playback mode and test on weak networks. Compare startup, rebuffering, quality and origin load rather than optimizing for one metric.

**How would you roll out a new codec without breaking older devices?** Keep older encodes available and select the manifest from known device capabilities. Start the new codec on a small eligible group and compare decode errors, startup delay, bitrate, and battery impact. Roll back by restoring the prior manifest choice, not by deleting media during active playback. Only remove old versions after the compatibility and retention windows end.

<a id="ride-sharing"></a>

## 5. Ride-Sharing (Uber / Lyft)

Dispatch matches riders with drivers. A quote is a price the service offers for a short time. A cell is a small area on a map. GPS estimates where a device is.

**Requirements.** Drivers send their location and say whether they are free. Riders ask for a price and a ride. The service makes offers to eligible drivers. Both sides get live updates. A driver cannot be assigned to two active rides. Aim to find a candidate within two seconds when the city's service is healthy. [GPS](#term-gps) and driver counts can be slightly out of date. Confirmed assignments must be current.

**Estimates.** 500,000 online drivers publishing every five seconds produce 100,000 updates/s. At 120 bytes per update, that is 12 MB/s of raw incoming traffic before protocol overhead. Two million rides per day average about 23 requests/s. At a 5× peak, expect about 116 requests/s. A stadium crowd can still overload one local group of servers. A [surge](#term-dispatch) price can rise when many riders compete for few drivers.

**API.** Driver [WebSocket](#term-websocket) (a connection that stays open so both ends can send messages) `LOCATION(driver_seq, lat, lon)`, `TRIP_OFFER(offer_id, expires_at)` and `ACCEPT(offer_id)`. `POST /quotes` → price and expiration; `POST /rides` with quote ID and idempotency key → ride ID and dispatch state; `GET /rides/{id}` gives a snapshot after reconnect.

**Data model.** `DriverLocation(driver_id, cell_id, lat, lon, sequence, updated_at)`; `DriverAssignment(driver_id PK, active_ride_id, version)`; `Ride(id, rider_id, driver_id, status, quote_id, version)`; `Offer(id, ride_id, driver_id, deadline)`. Put assignment and trip state under one transactional authority per dispatch region; short-lived GPS data stays in the geo layer.

**Architecture.**

```text
Driver -> WebSocket -> location ingest -> metro geo-index
Rider  -> quote API -> pricing (local demand + available supply)
Rider  -> rides API -> matcher -> geo candidates -> ETA ranking
                         +----> driver offer -> transactional assignment
                         +----> state events -> rider and driver sockets
```

### Deep dive: Finding drivers, making offers, and assigning rides

**In simple words:** Look nearby for drivers, then check who can reach the rider fastest. Give each driver only one active ride.

Use [S2](#term-geo) or H3 to split the map into cells of different sizes. Search nearby cells too. Redis GEO finds points within a distance in each city data group (shard). Drop out-of-date locations and unavailable drivers. Rank a short list by estimated travel time on real roads (road ETA). The map suggests drivers; it does not decide who is free. For surge pricing, compare recent requests with the number of available drivers nearby. Smooth sudden changes and cap the price multiplier. Give every quote an expiration time. When a driver accepts, check that neither side has an assignment. Save both assignments in one all-or-nothing change. Save a note to send the update later (outbox).

- **Location intake:** Keep the latest location per driver, with a session identifier and a sequence. When a device reconnects and starts counting again, accept updates only from its current session. Remove old cell entries eventually and confirm freshness from the latest location record before ranking.
- **Candidate search:** Start close to the pickup and widen the area only as needed. Check neighboring cells and remove duplicates drivers that show up in both after a move. Use road ETA for a short list, and skip candidates whose trip history or current state says they cannot take the ride.
- **Offer and accept:** Give each offer a deadline and retain the ride and driver identities. Two drivers can accept a parallel batch, but one transaction decides which valid offer wins. Send a definite outcome to the others; a lost response must not appear as a second assignment.
- **Pricing and updates:** Hold a quote until its stated expiration. Smooth local demand changes and keep pricing separate from assignment. Publish committed trip versions so reconnecting apps can replace out of date state without replaying out of date GPS points.

**Failure drill.** A driver accepts an old offer after receiving a newer one. Validate the offer identity and deadline against authoritative state and check that the ride and driver are both still free for assignment. An out-of-date notification may briefly confuse the app, but it must never override a committed trip.

**Scale and bottlenecks.** Partition by metro and subdivide dense cells. Combine location updates before fan-out, and rate-limit expensive ETA queries to the best geometric candidates. Give matching and assignment separate capacity from high-volume GPS ingestion.

**Failure modes.** Ignore older location updates from the same connection. Remove drivers who have not checked in for too long. A driver crossing map cells can appear twice; handle the duplicate. Late or duplicate accepts cannot win an expired or already assigned offer. On reconnect, send a saved view (snapshot) and updates after its saved position. If pricing is overloaded, reuse a recent quote only before it expires.

**Trade-offs.** Offering rides one at a time reduces competition but can be slower. Offering to a few drivers at once is faster. It can interrupt more drivers and turn away more drivers who accept too late. Finer geo cells reduce per-cell work but increase boundary queries.

### Walk through a request

1. **Location write:** Accept a GPS update only if its sequence is newer for the driver's active session. Store the latest location and update its [geospatial cell](#term-geo). Drop candidates whose last update is too old even if their cell entries remain.
2. **Quote and match:** Use the local demand/supply picture for a time-limited quote. Read nearby cells, include neighbors, filter for availability, then calculate road ETA for a short list. A driver across the river may be geometrically close but slow to reach the rider.
3. **Accept and read:** When an offer comes back, check the offer deadline. Save the assignment only if the ride still needs a driver and the driver has no active trip. Do both checks and the write together. Serve the authoritative trip status through the API; push versioned updates to both apps. On reconnect, use a snapshot when earlier updates cannot be replayed.

**Worked example.** If the geo lookup returns 200 candidates but you calculate road ETAs for only 20, you make one-tenth as many route estimates. Measure how often the shortlist misses a faster driver before making it smaller.

### Why this tech and other options

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| **H3 or S2 + Redis GEO** | Cells help route across shards; Redis finds nearby points quickly | Neighbor checks and cleanup of old locations are essential | Use for high-rate live locations; choose the cell system the team can operate |
| PostGIS | Answers map questions, combines rows, and saves lasting records | High-frequency GPS writes compete with queries | Use for smaller live workloads or durable trip geography |
| **WebSockets** | Carries driver GPS, offers and replies on one connection | Requires reconnects and size limits on waiting messages | Use for frequent interactive updates |
| HTTPS uploads + push/SSE | Simpler independent upload and delivery paths | Delays can vary. You must manage two channels. | Use for background clients or as a fallback |
| **Transactional assignment + outbox** | Prevents two assignments even with duplicate offers; publishes after commit | Requires one place to decide assignments and rules for competing writes | Use for final matches, never Redis GEO alone |
| One matcher at a time per zone | Easier local ordering and fewer concurrent writes | Ownership changes and busy zones need care | Use when concurrent assignment retries become the bottleneck |
| **Bounded local surge rules** | Easy to explain and adjust; responds to supply gaps | Prices can swing if demand estimates jump | Use smoothed rules first and monitor outcomes by zone |
| Fixed price or learned dynamic pricing | Fixed prices are predictable. Learned pricing can use more information. | Fixed prices cannot respond to local gaps; learned pricing is harder to validate and audit | Use fixed prices if people need to know what to expect. Try learned pricing only after collecting reliable results. |

### Interview follow-ups: model answers

**How would you handle drivers crossing a regional ownership boundary during a trip?** Separate routing GPS from owning the trip. The original region remains authoritative for the active ride while the new region may relay GPS updates. Exclude the driver from new matches on both sides until the trip ends. Then transfer availability by recording a new ownership version and rejecting writes with the older version. If the old region is down, do not let the new region assign that driver on its own. An agreed handover must settle who owns the assignment first.

**How would you measure whether surge improves matching rather than just raising prices?** Compare similar geo/time groups, such as matched time blocks across comparable zones. Use area-level tests because drivers can move between offers. Measure the share of requests matched within the target, time to match, pickup ETA, cancellation, and whether additional drivers become available. Watch prices and how many people book after seeing a price (conversion). If people give up on expensive rides, the match rate can rise without serving more rides. Use safety, affordability and revenue guardrails and stop if they are breached.

**How do you avoid sending offers to drivers who have gone offline?** Give live location and driver presence short validity windows. Filter again before making the offer and require a current session plus timely accept. If the candidate becomes unavailable before the transaction, try the next candidate. Do not make a driver available merely because an old point still appears in Redis.

**What if a rider cancels while the driver accepts?** Order both actions through the same authoritative ride state. If cancellation wins first, the assignment predicate fails and the driver gets a clear cancellation. If assignment wins first, use the post-assignment cancellation policy and release the driver in a valid transition. Send the latest state on reconnect so both apps converge.

**How would you handle a stadium exit that overloads one cell?** Split intake for the dense cell and combine candidate results, but keep one authority for each driver's assignment. Combine GPS updates, limit ETA calls, and expand to nearby cells only when needed. Delay or decline new requests rather than allowing an unbounded dispatch queue. Watch wait times for nearby normal neighborhoods too.

**How do you avoid sending drivers in circles to reach nearby riders?** Rank a short list by road ETA, not straight-line distance alone. Include constraints such as one-way roads, highway barriers, pickup side, and whether a driver can legally stop there. If the routing service times out, use a cautious fallback and track how often fallback rankings lead to late pickups.

**How do you keep a quote fair when surge changes before a rider confirms?** Store the accepted quote version with its expiration, route estimate, and price rules. Honor it within that window and present any refreshed price for explicit confirmation after expiration. Do not recalculate the multiplier halfway through booking without telling the rider. Separately define changes allowed for material trip changes, such as a new destination.

**How do you handle loss of GPS connectivity during an active ride?** Keep the committed assignment even if live dots stop moving. Show the last update with its age and avoid claiming a precise ETA. When connectivity returns, accept updates from the current session, restore the trip summary, and replay only needed state changes. Provide a separate recovery path if a driver cannot report trip completion.

<a id="flash-sale-ticket-booking"></a>

## 6. Flash Sale / Ticket Booking

A hold sets seats or stock aside for a buyer until a deadline. A waiting room limits how many people can try to buy at once. An admission token is a pass from the waiting room to checkout.

**Requirements.** Queue burst traffic, show availability, hold stock or selected seats for a limited time, accept payment, and confirm or release. Never oversell; browse views may be out of date, but hold and confirmation outcomes must be authoritative. Give queued users a status without overloading checkout.

**Estimates.** Two million arrivals in one minute average about 33,300 requests/s in that minute. Suppose checkout handles 1,000 hold attempts/s in a test. If 120,000 attempts are still waiting when arrivals stop, they take at least 120 seconds to finish. With 20,000 seats and two per order, at most 10,000 orders can succeed. Limit how many buyers leave the queue for checkout.

**API.** `POST /sales/{id}/join` returns `202 {queue_token, status_url}`. Send your pass and chosen items to `POST /holds` to get a hold ID and deadline. `POST /holds/{id}/checkout` starts payment. Send a label for that payment attempt (idempotency key) to avoid paying twice on a retry. `GET /orders/{id}` returns pending, confirmed, or failed. Scope admission tokens to the sale and user.

**Data model.** `Seat(sale_id, seat_id, state, hold_id, expires_at, version)` for assigned seats, or `Inventory(sku, available, version)` for stock with interchangeable units. Store `Order(id, hold_id, user_id, payment_ref, status)` and make retry keys unique. Save the payment work in an [outbox](#term-outbox), a record another part of the service reads to send it later.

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

### Deep dive: Letting buyers in, holding seats, and collecting payment

**In simple words:** Let buyers in a few at a time. Hold seats while they pay, and ask the database who got each seat.

[Kafka](#term-streams) keeps waiting-room work where it can survive a crash. Use the sale ID or data group (shard) to choose an ordered list (partition). It serves entries in order within that list, not across all lists (global FIFO). A [Redis distributed lock](#term-leases) asks machines to take turns. Give the holder a unique pass and a time limit (TTL). This can reduce competition for one row. A pause, expiration, or change to a backup server can still let another holder start. Release a lock only if the pass still matches. If another system relies on the pass, make that system reject older pass numbers (fencing). Let the database decide who gets the stock. For interchangeable items, subtract only if enough remain and the row version still matches. For seats, check the version and hold owner. Save all seats together, or undo the whole attempt.

- **Admission:** A waiting-room token identifies a buyer's attempt; rejoining after a refresh should not create another place. Rate admission by measured ability to acquire holds, not raw queue size. Reduce requests let through when commit latency, conflicts, or payment backlog rise.
- **Inventory:** Seats move from available to held to payment pending to booked. Unpaid holds can run out; payment-pending seats require a known payment outcome before release. Use database time and only release rows still tied to the current hold. For a product with interchangeable units, validate that stock stays nonnegative in the same write that claims it.
- **Contention:** A short Redis lock can reduce failed database attempts but does not replace the version or ownership predicate. Retry ordinary conflicts only while it still helps. If a seat sold, let the buyer pick another before sending them back to the queue.
- **Payment handoff:** Record the payment request before sending it, duplicate check callbacks, and use a monotonic order state machine. Track how long orders have waited. Check unknown results against the payment company's records (reconciliation). Do not sell a seat again just because a call timed out.

**Failure drill.** Redis reports that a hold lock expired while the original process was paused. Another process can acquire the lock. The old process's database update must still fail if its version or hold ID is out of date. Test the pause at the point between acquiring the lock and making the database write.

**Scale and bottlenecks.** Separate browse and checkout capacity; serve approximate availability from a cache. Split seats by section to limit competing writes if most buyers pick seats in one section. For a popular item (hot SKU), process requests one at a time in each stock group. Or set aside separate stock pools so the same unit never goes into two pools. More checkout workers cannot make one inventory row accept more writes at once.

**Failure modes.** Hold expiration uses database time and only reclaims seats still owned by that hold. Ask the payment company to set money aside outside the database transaction. Check the hold again when saving the pending booking. Save a request to collect the money. Confirm only after the collection succeeds. Void a late authorization; reconcile an unknown capture before releasing a pending booking. Outbox delivery and payment calls must tolerate retries.

**Trade-offs.** With [optimistic locking](#term-locking), save only if the version you read still matches. This works when few buyers compete for the same stock. Many buyers can cause a flood of retries. One writer or a queue can give steadier results. Global FIFO is expensive and can reduce work completed per second. Report the specific fairness guarantee you implement, such as FIFO within a sale partition.

### Walk through a request

1. **Queue write and status read:** The waiting room gives each buyer a stable place and throttles checkout admission. Publish admission work to [Kafka](#term-streams) and let buyers poll a lightweight status endpoint with a suggested interval. Do not have every buyer repeatedly query the inventory database.
2. **Hold:** Validate the admission token. Optionally take a short [Redis lease](#term-leases) to reduce collisions. Claim all requested seats in one database transaction. Check their versions and expiration times. If any claim fails, undo the whole transaction (roll back). A catalog snapshot never guarantees a hold.
3. **Checkout:** Authorize payment, check that the same hold is still valid, and save a pending order and [outbox](#term-outbox) entry together. Capture using a stable payment key and confirm only when the result is known. On failure, release only holds or reservations owned by that order.

**Worked example.** Buyers A and B both see seat 7 at version 14. A's conditional update wins and writes version 15. B's version-14 update affects zero rows. If B requested seat 8 too, roll back B's changes to seat 8 in the same transaction.

### Why this tech and other options

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| **Waiting room + Kafka** | Keeps burst traffic away from checkout and preserves admitted work | Adds queue delay and requires explicit fairness rules | Use when arrivals greatly exceed safe checkout capacity |
| In-memory queue or direct load shedding | Low overhead | Loses position on restart or makes users retry | Use only if retaining a queue position is not required |
| **Optimistic database update** | Prevents selling too much without making typical buyers wait | Conflicts can trigger many retries | Use for authoritative updates; bound retries on hot stock |
| Pessimistic database row locks | Transactions wait instead of repeatedly conflicting | Lock waits and deadlocks; avoid external calls while holding locks | Use for short multi-seat decisions when conflicts are frequent |
| **Optional Redis distributed lock** | Reduces competing database attempts | Expiration/failover mean it cannot enforce correct inventory | Use only if tests show it reduces competing writes |
| Single writer per stock pool | Predictable ordering for a hot item | One writer limits speed. Take care when switching owners. | Use when many buyers compete for one item |

### Interview follow-ups: model answers

**How do multi-seat bookings remain all-or-nothing when inventory is partitioned?** Prefer partitioning by show so all seats for a typical purchase are in one transaction. Detect cross-partition orders before holding anything. If the order must be all-or-nothing, use a database that can save across groups (cross-shard transaction). Another option is a [two-phase commit](#term-two-phase-commit) coordinator that saves its decision. A failure can leave some participants waiting for that decision. A saga reserves seats in separate steps. Other buyers can see partial holds. Release those holds if a step fails. Do not call this all-or-nothing. Never confirm until all seats are secured.

**What happens when the user is charged but the application sees a timeout?** Treat a timeout as unknown, not declined. Save the order and payment key before calling the payment company. Keep the seats tied to that pending order. Ask the company for the result or wait for a verified message from it (webhook). Record the result once. Confirm if captured; release if definitively failed. If capture succeeded but the order cannot be fulfilled, record and issue an idempotent refund. Show “payment pending” while reconciling instead of asking the customer to pay again.

**How do you preserve a buyer's place if they refresh or switch devices?** Save admission identity separately from the browser connection. Tie the pass to the sale and buyer. Let signed-in devices see the same status. Do not give the buyer a new place after a reload. Run out abandoned places under a published rule. A queue position is not a promise that any particular seat will remain available.

**How do you make seat-map colors useful when the cache is stale?** Serve an approximate view with a recent update time and check against the database at hold time. On conflict, return the seats that can no longer be requested and refresh the affected section. Avoid implying a green seat is reserved for that user. Do not run all browse reads on the transaction path just to make colors perfectly current.

**How do you prevent a single buyer from sitting on all the stock?** Limit active holds and total seats per account or sale policy. Use a short deadline and do not extend a hold indefinitely on each request. Enforce these limits alongside stock changes or with a firm rule limiting how many buyers enter. Handle accessibility and group booking exceptions through explicit policy rather than hidden bypasses.

**What if the hold expiry worker and checkout start at the same moment?** Have both transactions condition their update on the same hold identity and current state. Checkout can move an unexpired hold to payment pending; expiration can take back only an eligible held row. Only one transition should win. Reconcile any previous payment authorization instead of assuming a losing checkout never reached the provider.

**When would you choose a queue over letting buyers retry immediately?** Use a queue when arrivals far exceed hold capacity and preserving order has value. Bound its length and tell buyers when to poll. Shedding load is simpler if waiting would be misleading or inventory is already exhausted. A queue buys time, not capacity, and a long queue can turn a short spike into a long period of bad service.

**How do you test that the system never oversells?** Start with known stock, then race many holds, expiries, checkouts, and repeated payment callbacks against it. Assert that active claims plus booked units never exceed the pool and no seat has two winners. Repeat with process restarts and timeouts after database commits. Inspect database state and durable outcomes, not just HTTP success counts.

<a id="distributed-id-generator"></a>

## 7. Distributed ID Generator

An ID is a label that tells two things apart. A bit is a zero or one. A worker is a running copy of the ID generator. A sequence is a counter.

**Requirements.** Generate unique, approximately time-sortable 64-bit IDs without a remote call for each ID. Keep the hot path local. Preserve uniqueness across workers, restarts, and clocks moving backward; total event order is out of scope.

**Estimates.** [Snowflake](#term-snowflake) makes an ID from time, a worker number, and a counter. The classic layout uses one zero sign bit. It gives 41 bits to time, 10 to the worker, and 12 to the counter. That supports 1,024 workers, 4,096 IDs per worker per millisecond, and an epoch span of about 69.7 years. Spread 2M IDs/s evenly across 100 workers. Each makes 20 IDs per millisecond on average. Sudden bursts and clock behavior affect the actual limit.

**API.** Application-local `next_id() -> int64`; surface overload or clock rollback as a retryable failure. Serialize as a decimal string in browser-facing JSON to avoid [IEEE-754](#term-bits) (the number format browsers usually use) integer precision loss.

**Data model.** `WorkerSlot(worker_id, owner, valid_until, timestamp_high_water)` only if worker assignment is dynamic; the process maintains last emitted millisecond and sequence. Every generator must share an epoch and bit layout.

**Architecture.**

```text
Startup/control plane -> allocate exclusive worker slot -> process
Application -> local library -> clock + worker ID + sequence -> 64-bit ID
```

### Deep dive: Splitting up the bits and reusing worker numbers safely

**In simple words:** Build each ID from the time, a worker number, and a counter. Never let two workers use the same combination.

Put the elapsed milliseconds, worker number, and counter into one number. Increase the counter for every ID in the same millisecond. If it runs out, wait for the next millisecond or reject the request. If the clock goes back (clock rollback), stop until it catches up. An alternative is to use a saved rule that lets the program choose a time within strict limits. The example runs in one thread on one machine. In production, let only one call at a time change the counter. Handle worker number reuse separately.

- **Bit budget:** Preserve the agreed field widths and epoch at every caller. More worker slots cost either sequence space or lifetime. Treat a format change as a compatibility decision for storage, API clients, and routing, not just a new shift in the generator.
- **Fast path:** Serialize work within a process, read the elapsed millisecond, and increment only if it matches the last timestamp. No remote call is needed on this path. When the sequence reaches its limit, wait or return a retryable failure instead of wrapping it.
- **Restart safety:** Bind the worker slot to a saved time range that survives a crash. When another process gets that worker number, it uses a higher range with no overlap. Never let a paused worker make IDs outside its reserved range. This holds even if its temporary permission (lease) still looks valid after a pause.
- **Operational limits:** Monitor clocks moving backward, rejected IDs, range exhaustion, and time until epoch rollover. Test continuous near-capacity bursts and cold starts. The store's unique key still protects the record if a caller misconfigures a generator.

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

**Scale and bottlenecks.** Put the library in each process to avoid a network bottleneck. Allocate worker bits according to expected total instances; adding worker bits costs timestamp span or each worker's speed. Date-locality can help B-tree indexes but concentrating these IDs into one range shard can create a write hot spot.

**Failure modes.** Never let two processes emit with the same worker ID for overlapping ranges of time values. If workers come and go, give only one process each worker number at a time. Save the highest time set aside (high-water mark) before using that range. Start a replacement strictly above that saved time. An issuer that cannot renew must stop before its permit runs out. A lease alone does not protect against paused or partitioned issuers. Alert on clocks moving backward and plan the epoch rollover in advance.

**Trade-offs.** A database sequence simplifies uniqueness but introduces a dependency; block allocation amortizes that dependency and tolerates gaps. [UUIDv7](#term-uuid) is a 128-bit label that starts with time, so it sorts in rough time order. Random values make duplicates unlikely without handing out worker numbers. The trade-off is using 128 bits. Snowflake order across workers is approximate and not causal.

### Walk through a request

1. **Startup:** Obtain a worker number and a separate and non-overlapping timestamp range. Save the reservation before making any IDs. If a worker crashes, it may waste some numbers. Do not guess which ones are safe to reuse.
2. **Generate:** Read the clock, check the range, and update the counter together. Let only one call do these steps at a time (critical section). Pack the fields. The sample shows field packing and local checks, not the startup protocol or concurrency control.
3. **Use and read:** A caller inserts the resulting ID under a unique key and exposes it as text in JSON if needed. Given an ID, reading its packed timestamp needs only the agreed layout and epoch, not a service lookup. Approximate time order is useful for sorting, not for proving causality.

**Worked example.** Take elapsed millisecond 1, worker 2, and counter 3. They contribute 4,194,304 for time, 8,192 for the worker, and 3 for the counter. The combined ID is 4,202,499. That worker starts its counter at zero in the next millisecond.

### Why this tech and other options

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| **Local Snowflake generator** | Compact 64-bit ID and no network call per ID | Clock, slot, and restart rules require care | Use when compact time-sortable numeric IDs are required |
| Database sequence | Straightforward uniqueness managed by database | Network call or database dependency for allocation | Use when one database already owns creation and load is modest |
| Sequence block allocation | Makes IDs on the same machine without relying on the clock | The IDs can have gaps. Sorting them may not show the true order. | Use for numeric IDs that need uniqueness but not timestamp fields |
| UUIDv7 | No worker numbers to hand out. Works with 128-bit storage. | Larger IDs. Duplicates are unlikely, not impossible. | Use when broad support and less coordination matter more than fitting in 64 bits |

### Interview follow-ups: model answers

**How would you change the layout to support 4,096 workers?** Use 12 worker bits instead of 10. One choice is sign 1, timestamp 41, worker 12, sequence 10. That keeps the same epoch span and reduces each worker to 1,024 IDs per millisecond. If burst capacity is more important, keep 12 sequence bits and use 39 time bits, about 17.4 years. When switching, give the new layout a version label or use a separate set of IDs. Do not let old clients read new IDs using the old rules.

**How would you prove an ID cannot be reused after a crash with a backward clock?** Show that the three fields cannot all match for two IDs. Different worker IDs already differ. Every time the same worker number starts again, give it a time range that does not overlap earlier ranges. Save those reservations so they survive a crash. Inside a range, serialize increments, reject clock rollback, and reject a full sequence until time advances. On restart, read the durable upper bound and wait or use a allowed time chosen by the program above it. Fail closed if reservation state cannot be trusted; merely waiting for a local clock tick after restart does not suffice.

**Why not use the machine's IP address as the worker number?** IP addresses change, can be reused, and may collide across networks or environments. Truncating or hashing an IP into ten bits adds more collisions. Assign an explicit worker slot with a durable ownership rule. For static deployments a registry can assign slots ahead of time; elastic fleets need a reuse protocol.

**What happens when a process reaches its sequence limit early in a millisecond?** Do not wrap to zero: that would repeat an ID under the same timestamp and worker. Wait until a later authorized millisecond or return an busy error. Track how often this happens and shift load to other workers if needed. If you use logical time to advance early, bound the lead over real time and save the reserved range.

**How do you roll out a new epoch or layout with old clients still running?** Keep old IDs separate from new ones. Save a format label beside each ID or choose a range the old format did not use. Publish the new decoding rules and migrate readers before switching writers. An epoch reset alone may recreate old numeric values. Keep legacy decoding until old records and dependencies no longer need it.

**Can you derive an exact order of operations from the generated ID?** No. Different workers can have skewed clocks, and the worker field breaks equal-millisecond ties without knowing which event occurred first. Use the ID for rough time sorting and stable tie-breaking only. For the order of chat messages or ledger writes, use the sequence or commit order from the relevant authority.

**What if worker assignment is down while the application is running?** A process with a saved range that survives a crash and is still valid may continue within it if policy permits. A new process should not guess a worker number, and an exhausted process should stop until it can renew. Return a retryable failure rather than risking duplicates. Monitor remaining usable range so operators get warning before all issuers stall.

**How would you test uniqueness under restart and heavy concurrency?** Use a controllable clock to keep multiple calls in one millisecond, then force rollover and rollback. Make IDs from several workers at once. Restart one worker using the same number and its saved range record. Check that no two IDs match. Test a crash just after reserving a range. Test another just after making an ID. You may lose unused IDs, but never reuse them.

<a id="web-crawler"></a>

## 8. Web Crawler

A crawler is a program that finds and fetches web pages. A host is the site the crawler visits. The frontier is the list of pages it still needs to visit.

**Requirements.** Discover URLs from seeds and permitted links, fetch and parse public pages, store raw content, and revisit according to freshness. Respect [robots.txt](#term-robots) (the file where a site posts rules for crawlers), host scheduling rules, and site throttling. Preserve [frontier](#term-crawler) progress over worker failure; exactly-once HTTP fetches are not required.

**Estimates.** One billion fetches over 30 days averages about 386 fetches/s. At 100 KB per response, storing one pass takes 100 TB. The average storage rate is 38.6 MB/s before retries and extra record details. At 200 bytes per URL, a list of 200M pages to visit needs 40 GB before overhead. A [Bloom filter](#term-bloom) quickly answers “no” or “maybe” when asked whether it has seen a URL. At 10 bits per URL, it uses 1.25 GB for 1B URLs. With seven hashes and typical assumptions, about 0.8% of unseen URLs get a wrong “maybe” (a false positive).

**API.** Internal `POST /crawl/seeds`, `GET /crawl/jobs/{id}`, and frontier operations `claim(worker, lease_ms)` and `complete(task_id, attempt, result)`. Workers use HTTP to fetch pages. When a site supports [conditional requests](#term-conditional-http), ask if the page changed before downloading it again. Use `If-None-Match` or `If-Modified-Since`.

**Data model.** `FrontierTask(canonical_url_key, host_key, priority, next_fetch_at, lease_until, attempt)`; `HostState(host_key, next_allowed_at, robots_policy, policy_expiry)`; `FetchResult(url_key, fetched_at, status, content_hash, object_key)`. Store task and duplicate check state so it survives a crash; store raw responses under deterministic result keys in S3.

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

### Deep dive: Planning visits, avoiding repeats, and saving results

**In simple words:** Keep a list of pages to visit. Space out visits to each site and save results before marking the work done.

Choose pages by age, importance, and the remaining visit budget. Only take work for sites allowed to run now. Keep a waiting list for each host and another list ordered by when each host can run. Wait longer when a site asks you to slow down (backoff). Do not leave less important sites waiting forever. Standardize addresses only when you know their meaning will stay the same (canonicalization). For example, remove fragments but do not assume different query parameters mean the same page. Use a “no” from a Bloom filter only when it covers the full current list. Check any “maybe” against the full list if missing a new page matters. A short fingerprint (content hash) can spot identical bytes from different addresses.

- **Discovery:** Normalize only URL parts known to preserve meaning. Atomically register first discovery in the durable set; two workers finding the same URL should not create two tasks. A Bloom filter can skip an existence read on a reliable negative, but the conditional insert still resolves races.
- **Host scheduling:** Separate priority from permission to fetch. Order each site's tasks by importance and due time. Keep a second list of sites that can send out work now. Delay a throttled or slow host so ready hosts can continue. Bound both total in-flight work and per-host concurrency.
- **Fetch and publish:** Lease a task, enforce scope and size limits, store the bytes, then commit a versioned fetch result. Only the live attempt can commit. Parse results or replay parsing from storage that survives a crash without re-fetching the site.
- **Recovery:** A worker may crash before or after an HTTP response. Accept that another attempt might fetch again; preserve polite pacing and make result publication repeatable. Watch oldest due work and lease expiration, not just total fetches.

**Failure drill.** A host starts returning 429 while a worker still has queued tasks for it. Update that host's next eligible time using its retry guidance, and stop letting new claims through until then. Other hosts continue. A queue retry policy must not bypass the shared host schedule.

**Scale and bottlenecks.** Partition frontier ownership by host so adding workers doesn't multiply per-host request rates. Keep only active queue heads in memory and spill the backlog to storage that survives a crash. Scale fetch and parse independently; network concurrency, slow hosts, and retention are separate bottlenecks. Restrict fetching to approved public destinations and bound redirect chains, response sizes, and per-site scope.

**Failure modes.** When a worker's temporary claim (lease) expires, put the task back in the queue after a delay (backoff). Reject completion from the old worker. Use the same file name and result for repeated writes from the same attempt. Saving a page and then crashing before marking its task complete should not corrupt progress. A failed robots lookup should cause deferral under a cautious policy, not immediate unrestricted crawling.

**Trade-offs.** Bloom-only removing duplicates is compact but misses some unseen URLs; an exact set is larger but preserves coverage. Aggressive recrawls improve freshness but consume host budget and infrastructure. Leases enable recovery but cannot guarantee an external fetch ran only once.

### Walk through a request

1. **Discover:** Normalize a URL conservatively, check scope and the [Bloom filter](#term-bloom), then perform a durable insert-if-absent for discovery. Use the exact store for scheduling decisions and keep the filter up to date. Track due dates separately so removing duplicates does not block a legitimate revisit.
2. **Schedule:** One owner checks each site's [robots rules and politeness](#term-robots). It puts the site on a list ordered by the next allowed visit. It gives the next task to a worker only when a visit is allowed. A worker claims a bounded amount of work; throttled hosts are delayed so others can continue.
3. **Fetch and read:** Use conditional requests when the last version supplied a validator. Store the result and commit its status, then make parsed links available to discovery. An indexer reads the durable result and its S3 object reference rather than fetching the public URL again.

**Worked example.** If a site allows one request every two seconds, it can serve at most 0.5 requests/s. At that pace, 386 requests/s needs at least 772 hosts ready at once. Plan extra room for slow downloads and pauses. Adding workers for the same host cannot raise that host's budget.

### Why this tech and other options

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| **Host queues plus a ready-time scheduler** | Paces requests per site and skips sites that are not ready | Must save who runs each site queue, time visits, and move work between servers | Use for a large frontier with uneven host speeds |
| Single global priority queue | Simple to rank URLs | High-priority items for one blocked host can crowd out ready work | Use for a small, controlled set of sites with admission checks |
| **Bloom filter + durable exact set** | Saves many reads while preserving coverage | Keep the filter current. The full list still takes space. | Use when visited lookups dominate and false positives cannot silently drop pages |
| Exact set only | Easy and reliable way to tell if a page is on the list | More storage reads | Use when the set fits in memory or load is modest |
| **S3 for raw responses** | Low-cost storage that survives a crash for large data; replay parsing without refetching | Requires a separate index and retention policies | Use for saved pages you need to keep |
| Put response bytes in the frontier database | One storage system; easy small batches | Bytes compete with scheduling and writes about page details | Use only for small crawl workloads |

### Interview follow-ups: model answers

**How do you spread slow or popular hosts without breaking politeness?** Assign one scheduler or fenced owner per host, not one owner per URL. Rebalance whole host queues across schedulers. Use an independent pool for slow hosts so they do not hold all worker slots. If a popular site can handle several workers, have them share one allowance. Do not give each worker its own copy of the allowance. When ownership moves, fence the old owner and carry over the next permitted request time and outstanding allowances.

**How do you prioritize revisits when the frontier grows faster than fetch capacity?** Give each crawl a total budget and each host its own cap. Reserve some global capacity for discovery so revisits cannot consume everything. Rank revisits by value, time since the last fetch, and observed change rate; check important frequently changing pages first. Back off on unchanged pages and use conditional requests to save bytes. Delay or discard low-value out of date work when the queue ages. Track overdue important pages and fresh discoveries, not just total fetch work completed per second.

**What if different URLs return identical content?** Keep independent URL records for redirect behavior, permissions, scheduling, and where the content came from. Use a content hash to remove duplicates the stored bytes when retaining only one copy is appropriate. Store references from both results to the shared object and enforce deletion policy before removing it. Do not assume two URLs should share a revisit schedule just because they once had the same body.

**What if a site redirects you many times or to a destination outside scope?** Set a redirect limit and repeat scope, destination, and site-policy checks at each hop before fetching it. Avoid letting a public seed trigger access to internal services. Save the final allowed address and status if they help you spot duplicates. A temporary redirect does not make two addresses the same forever.

**What happens if the Bloom filter is lost or behind the exact set?** Continue using the durable exact set and conditional inserts while rebuilding the filter. A filter behind behind writes cannot reliably prove absence from the durable store. Load a snapshot then apply later changes before declaring it current. Treat the filter as a performance aid and measure how many storage reads the fallback adds.

**How do you recover if a worker saves a page but crashes before acknowledging the task?** Let the lease run out and let a new worker claim the task. Use a deterministic object key for the same attempt, and accept a result only for the currently authorized attempt. The old worker may have saved the file but not recorded its result. Reuse the file only if you know it matches and is valid. Otherwise, clean it up later. Preserve the host pacing rule on the retry.

**How do you crawl sites that rarely change without wasting transfer or storage?** Track observed change rates and extend revisit intervals for stable content. Send conditional HTTP requests using saved saved version labels when available. A not-modified response can refresh the revisit record without writing the body again. It still consumes a host request, so keep it inside that site's schedule and treat validator behavior as site-specific.

**How would you spot a crawler trap or runaway discovery?** Track newly discovered URLs per host, repeated path shapes, and the ratio of novel content to fetched pages. Cap work per host and per crawl even if more links appear. Quarantine suspicious patterns for review rather than attempting to normalize arbitrary query parameters globally. Keep legitimate large catalogs eligible through a reviewed exception.
