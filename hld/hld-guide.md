# 🏛️ High-Level Design (HLD) & Distributed Systems Master Guide

A guide to system design interviews, from SDE-2 and SDE-3 to Staff and Principal Engineer. Start with how the pieces fit together. Then work through examples and practice answering interview questions.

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

<a id="glossary-5"></a>

### Guide-specific terms

<a id="term-cap"></a>

**CAP, PACELC, and linearizability.** CAP asks what happens if groups of machines cannot talk. Must every working machine answer successfully, or must each read see the latest completed write (linearizability)? PACELC also asks how long you wait for agreement when the network works. Think of two ticket desks that lose their phone line.

<a id="term-consistency-models"></a>

**Sequential, causal, and eventual consistency.** Sequential consistency gives everyone one order while keeping each person's actions in their original order. Causal consistency keeps causes ahead of their effects. Eventual consistency says copies agree after changes stop and reach everyone. Think of a shared diary, a reply after its question, and printed schedules that catch up later.

<a id="term-repair"></a>

**Read repair, hinted handoff, and CRDT.** Read repair fixes an old copy when a read finds it. Hinted handoff saves work for a machine until it comes back. A CRDT uses rules that let copies combine changes and reach the same result. Think of correcting one address book from another or leaving mail for an absent colleague.

<a id="term-reliability"></a>

**SLI, SLA, error budget, RPO, and RTO.** An SLI is something you measure, such as the share of requests that work. An SLA is a promise in a contract. An error budget is the number of failures your target allows. RPO says how much recent work you can lose. RTO says how long you can take to recover. Think of a repair shop's delivery promise and its room for delays.

<a id="term-network"></a>

**TCP, UDP, QUIC, multiplexing, and head-of-line blocking.** TCP delivers a stream of bytes in order. UDP sends separate packets without promising arrival or order. QUIC uses UDP and keeps separate streams in order. Multiplexing puts several streams on one connection. Head-of-line blocking means something missing holds up what follows. Think of several lines for one checkout area.

<a id="term-application-protocols"></a>

**REST, gRPC, Protobuf, GraphQL, and OpenAPI.** REST usually lets you read or change named things over HTTP. gRPC calls named actions, often described with Protocol Buffers. GraphQL lets you ask for just the fields you need. OpenAPI describes what an HTTP service offers. Think of ordering from a menu or choosing items from a buffet.

<a id="term-edge"></a>

**DNS, Anycast, L4/L7 load balancing, API gateway, and WAF.** DNS turns a name into an address. Anycast offers the same address from several places. L4 directs connections. L7 directs individual requests using what they ask for. A gateway applies rules at the entrance. A web application firewall (WAF) filters risky web requests. Think of a switchboard and a front desk.

<a id="term-identity"></a>

**TLS, mTLS, OAuth, OpenID Connect, and RBAC.** TLS protects data on the way. With mutual TLS, both sides check who they are talking to. OAuth lets someone act with limited permission. OpenID Connect adds sign-in identity. RBAC gives people permissions based on their roles. Think of a sealed envelope and a staff badge.

<a id="term-storage-engines"></a>

**B+ tree, LSM tree, WAL, SSTable, and compaction.** A B+ tree keeps sorted entries in pages. An LSM tree collects writes in memory and then saves sorted files (SSTables). A write-ahead log (WAL) records changes for recovery. Compaction merges files and drops old entries when safe. Think of sorting loose receipts into folders.

<a id="term-indexes"></a>

**Inverted, spatial, and vector indexes.** An inverted index lists the documents that contain each word. A spatial index helps find nearby places. A vector index finds items with similar number patterns, which can represent similar meaning. Think of a book index, a street map, and a shelf grouped by subject.

<a id="term-isolation"></a>

**ACID, isolation, and serializable transactions.** ACID means atomicity, consistency, isolation, and durability. Isolation controls which changes one transaction can see from another. Serializable means the result matches some order in which they ran one at a time. Think of two tellers whose work must add up as if they took turns.

<a id="term-eviction"></a>

**LRU, LFU, eviction, and cache stampede.** Eviction removes entries to make room. LRU removes items that went unused the longest. LFU favors keeping items used more often. A stampede happens when many callers miss and all try to fetch the same thing. Think of a crowded bookshelf and shoppers rushing for a restock.

<a id="term-delivery"></a>

**At-most-once, at-least-once, and exactly-once processing.** At most once means work may be lost but will not repeat. At least once means it can repeat. Exactly once means the effect happens once within a stated boundary, such as one database transaction. Think of mailing a form once versus resending it and having the clerk check for duplicates.

<a id="term-dlq"></a>

**Dead-letter queue (DLQ), poison message, and jitter.** A dead-letter queue holds jobs the usual process cannot finish. A poison message fails again for a lasting reason. Jitter adds a random delay so retries do not all arrive together. Think of a tray for damaged parcels and staggered delivery times.

<a id="term-cdc"></a>

**Change data capture (CDC).** CDC reads saved database changes and sends them elsewhere. An outbox can use it to send events that survive a crash. Readers must still handle repeats. Think of a clerk copying completed orders onto a delivery list.

<a id="term-consensus"></a>

**Consensus, Raft, Paxos, and leader election.** Consensus lets machines agree even if some fail. Raft and Paxos give them rules for reaching agreement. Leader election decides which machine can coordinate the work. Think of a committee voting before opening a meeting.

<a id="term-resilience"></a>

**Circuit breaker, bulkhead, and retry budget.** A circuit breaker stops calls to a failing service for a time. A bulkhead keeps one part's failure from using everything. A retry budget limits extra work from retries. Think of shutting a faulty water line and keeping the rest of the building open.

<a id="term-telemetry"></a>

**Metrics, logs, traces, spans, and cardinality.** Metrics summarize numbers. Logs record what happened. A trace follows one request through several services, and a span covers one step. Cardinality counts distinct sets of labels. Too many combinations make metrics expensive. Think of a scorecard, a diary, and a travel itinerary.

<a id="term-collaboration"></a>

**Operational transformation (OT) and CRDT in editing.** Operational transformation adjusts an edit to account for other edits. A CRDT uses rules to combine copies that changed separately. Think of shifting a note down after someone adds a line, or merging shopping lists with agreed rules.

<a id="term-ranking"></a>

**Sorted set, rank, trie, and top-K.** A sorted set keeps unique items ordered by score. Rank tells you an item's place. A trie shares common word beginnings. Top-K means the best K results under one ranking rule. Think of a scoreboard and a branching word list.

<a id="term-ledger"></a>

**Double-entry ledger, settlement, and reversal.** A double-entry ledger records offsetting debits and credits for each currency. Settlement is when money finishes moving at the provider. A reversal adds new entries to undo an earlier effect without erasing it. Think of keeping both sides of a transfer in a checkbook.

<a id="term-many"></a>

**WebRTC, APNs, FCM, and SMS.** WebRTC carries live sound, video, or data. APNs and FCM send push messages to supported devices. SMS sends texts over mobile networks. Think of a video call, a doorbell alert, and a text message.

<a id="term-geo-extensions"></a>

**Quadtree, H3, S2, and Dijkstra's algorithm.** A quadtree keeps splitting map areas into four. H3 and S2 group places into map cells. Dijkstra's algorithm finds a shortest route when travel costs cannot be negative. Think of folding a map into sections and comparing routes between towns.

<a id="term-search-analytics"></a>

**PageRank, SimHash, MinHash, Spark, and Flink.** PageRank estimates importance from links. SimHash and MinHash give different ways to estimate how alike things are. Spark and Flink divide data work among machines for batch or live processing. Think of counting recommendations, comparing summaries, and sharing the counting among people.

<a id="term-vendor-examples"></a>

**Named tools in this guide.** PostgreSQL and MySQL store tables. DynamoDB and Redis find values by name. Elasticsearch and Solr help search. Kafka and Kinesis keep streams of events. RabbitMQ and SQS hand out jobs. Prometheus collects numbers, OpenTelemetry records what programs do, Jaeger follows requests, and OpenSearch helps search records. Think of a toolbox with different tools for different jobs.

<a id="term-transport-details"></a>

**ACK, 0-RTT, HTTP versions, and connection draining.** An ACK confirms a named step, such as receipt. It does not necessarily say the whole job worked. 0-RTT lets a returning connection send early data under rules about repeats. HTTP versions change how data travels. Draining stops new work from going to a server that is about to leave. Think of a receipt and a checkout lane closing after its last customer.

<a id="term-setup"></a>

**HLD, functional requirements, non-functional requirements, and invariant.** High-level design shows the pieces, how they work together, and what they promise. Functional requirements say what users can do. Non-functional requirements say how well it must work. An invariant is a rule that must stay true, like one buyer per seat. Think of a floor plan rather than a wiring diagram.

<a id="term-network-routing"></a>

**Region, availability zone, routing, and health check.** A region groups nearby hosting locations. A zone is a site designed to fail separately. Routing picks where to send a request. A health check helps decide whether that place should get work. Think of a delivery company with several depots and a check for which are open.

<a id="term-split-brain"></a>

**Network partition, split brain, vector clock, and last-write-wins.** A network partition stops groups of machines from talking. A split brain happens when both sides claim to be in charge. Vector clocks track which changes came before others. Last-write-wins picks one update by an agreed order and can drop another. Think of two shop managers issuing conflicting prices during a phone outage.

<a id="term-capacity-model"></a>

**DAU, concurrency, and Little's law.** DAU counts distinct people who use a service each day. Concurrency counts work in progress at the same time. With steady traffic, Little's law says average work in progress equals arrivals per unit of time times average time inside. Think of customers in a shop and how long they stay.

<a id="term-http-contract"></a>

**ETag, HTTP headers, cookies, and 301 versus 302.** Headers carry extra details in a web request or reply. Cookies are values a browser sends under matching rules. An ETag labels one version. A 301 means a permanent move. A 302 means a temporary move. Caching still depends on the rules. Think of a parcel label and a forwarding address.

<a id="term-access-policy"></a>

**Least privilege, tenant isolation, token claims, and audit log.** Least privilege gives people only the access they need. Tenant isolation keeps one customer's records away from another. Token claims say things like who issued a pass and who should accept it. An audit log records important actions. Think of keycards and a visitor book.

<a id="term-lb-policy"></a>

**Round robin, least connections, and sticky session.** Round robin takes turns among servers. Least connections picks a server with fewer open connections, which may not mean less work. A sticky session sends related requests to the same server. Think of choosing checkout lines or going back to the same clerk.

<a id="term-memtable"></a>

**MemTable, skip list, and red-black tree.** A MemTable keeps recent writes in sorted order in memory. A skip list adds shortcut layers. A red-black tree follows balancing rules to keep paths short. Think of a desk tray and a directory with shortcuts.

<a id="term-amplification"></a>

**Read, write, and space amplification.** Amplification measures extra work or space used to handle a request. For example, one saved record may get copied several times while files are merged. Think of a form that is printed again at each desk.

<a id="term-vector-methods"></a>

**HNSW, IVF, and embedding.** An embedding turns an item into numbers so similar items may be close. HNSW searches through layers of connected points. IVF narrows a search to a few groups. Think of finding books on nearby shelves instead of checking the whole library.

<a id="term-data-views"></a>

**Secondary index, materialized view, and projection.** A secondary index finds rows by a second label. A materialized view saves an answer ahead of time. A projection makes a source record easier to read for a specific job. Think of looking up a person by either name or number, or keeping a ready-made report.

<a id="term-cache-patterns"></a>

**Cache-aside, read-through, write-through, and write-behind.** With cache-aside, the app fetches missing items. With read-through, the cache fetches them. Write-through updates the original during a write. Write-behind puts that update off and must protect the waiting work. Think of who fetches a library book and when the main catalog gets updated.

<a id="term-cache-failures"></a>

**Cache penetration, breakdown, negative caching, and request coalescing.** Penetration happens when requests for missing things keep hitting storage. Breakdown happens when a popular copy expires. Negative caching remembers a missing answer for a short time. Coalescing lets callers share one fresh copy. Think of several people asking one clerk for the same book.

<a id="term-queue-terms"></a>

**Visibility timeout, consumer lag, and retention.** A visibility timeout hides a queue item while someone is working on it. If time runs out, another worker can try. Consumer lag is how far readers fall behind. Retention says how long events stay. Think of holding a library book and keeping old issues for a set time.

<a id="term-latency-controls"></a>

**Deadline, timeout, exponential backoff, and load shedding.** A deadline is when a caller must stop waiting. A timeout limits one wait. Exponential backoff grows the delay between retries. Load shedding turns work away so the rest can finish. Think of a busy shop asking customers to come back later.

<a id="term-coordination-terms"></a>

**Term, prepared transaction, and compensation.** A term is a numbered period of leadership. A prepared transaction promises it can save later but has not made the change public. Compensation is a new step that offsets an earlier action. Think of holding a reservation and giving a refund if a plan fails.

<a id="term-queues-and-push"></a>

**Fan-out, notification intent, and OTP.** Fan-out sends one thing to many places. A notification intent says what to send, why, and to whom. A one-time password (OTP) works once or for a short time. Think of routing one announcement to many mailboxes.

<a id="term-media-pipeline"></a>

**FFmpeg, manifest, segment, rendition, and bitrate.** FFmpeg helps process video and audio. A rendition is one video version. A segment is one piece. A manifest lists the pieces. Bitrate says how many bits a second needs. Think of an abridged audiobook with a chapter list.

<a id="term-locality"></a>

**Graph, road ETA, and surge pricing.** A graph connects points with lines, like roads between junctions. ETA estimates arrival time. Surge pricing changes the price when demand or available drivers change. Think of a taxi stand during rush hour.

<a id="term-observability-tools"></a>

**Trace context, structured logging, and saturation.** Trace context carries labels that tie steps to the same request. Structured logging stores named details you can search. Saturation tells you how near a resource is to being full. Think of a package tracking number and a warehouse capacity chart.

<a id="term-operations-more"></a>

**Batch job, streaming overlay, immutable version, and tombstone.** A batch job handles a pile of work together. A streaming overlay adds newer results to an older base. An immutable version does not change in place. A tombstone marks something as deleted so old copies do not bring it back. Think of a printed map with fresh notes and crossed-out stops.

<a id="term-redis-commands"></a>

**Redis GEO and sorted-set commands.** Redis GEO stores locations and finds nearby entries. ZINCRBY adds to a score. ZREVRANGE lists scores from high to low. ZREVRANK finds an item's place in that order. Think of a map finder and a scoreboard.

<a id="term-formats"></a>

**ASCII, UTF-8, decimal units, and GiB.** ASCII covers a small set of characters. UTF-8 can write characters from Unicode. A decimal GB has one billion bytes. A GiB has 1,073,741,824 bytes. Think of two rulers that use different units.

<a id="term-release"></a>

**Cold start, warmup, canary, and cutover.** A cold start begins without useful saved copies. Warmup builds them before full traffic. A canary sends a small share of traffic to a change first. Cutover switches the active destination or owner. Think of opening one checkout before sending the whole line there.

---

<a id="1-distributed-systems-fundamentals--trade-offs"></a>

# 1. Distributed Systems Fundamentals & Trade-Offs

<a id="11-cap-and-pacelc-theorems"></a>

### 1.1 CAP and PACELC Theorems

**In simple words:** When machines lose contact, decide what must stay correct and what can keep answering.

#### The CAP Theorem
Sometimes groups of machines lose contact. Then you must choose. Do all working machines keep answering? Or must every successful read see the latest completed write? Here are the three parts of CAP:
- **Consistency ([Linearizability](#term-cap)):** A successful read sees the latest completed write or a later one.
- **Availability:** Every working machine gives a successful reply. The reply may not include the latest write.
- **Partition Tolerance:** The system keeps operating even when groups of machines cannot talk reliably.

> [!IMPORTANT]
> A [network partition](#term-partitions) breaks communication between groups of machines. You cannot promise successful replies from all working machines and still promise that every read sees the latest completed write. An operation that needs a minimum number of copies ([quorum](#term-quorum)) may reject requests in the smaller group. A system that keeps answering may return old data. It may also accept updates that it must compare and fix later ([reconciliation](#term-payments)).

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
[CAP](#term-cap) explains the choice when groups cannot talk. [PACELC](#term-cap) also asks what you trade for agreement when machines can talk:
- **If Partition (`P`):** Trade-off between **Availability (`A`)** and **Consistency (`C`)**.
- **Else (`E`):** Trade-off between **[Latency](#term-latency) (`L`)** and **Consistency (`C`)**.

| System Classification | Description | Typical Examples |
|---|---|---|
| **PC/EC** | Consistent on partition; Consistent on normal operation (sacrifices latency for multi-replica sync). | Google Spanner, [HBase](#term-cassandra), Bigtable |
| **PA/EL** | Available on partition; Prefers low latency on normal operation (asynchronous [replication](#term-replication)). | Apache [Cassandra](#term-cassandra), Amazon DynamoDB, CouchDB |
| **PA/EC** | Available on partition; favors consistency when replicas can communicate. | A service that synchronously coordinates writes when healthy but queues local updates during partitions |
| **PC/EL** | Rejects operations that cannot be made safe when groups of machines cannot talk; optimizes latency on other paths. | A main server that relies on agreement from a group of copies that rejects unsafe writes but serves configured fast replica reads when healthy |

Ask what this operation does with these settings. The product name alone does not give the answer. A database can reject a majority write on an isolated replica while still serving a stale local read. CAP availability is not an uptime percentage, and CAP consistency is not the “C” in [ACID](#term-isolation) (rules that help a database save changes safely).

**Why this approach.** Keep the [invariant](#term-setup) (a rule that must always stay true) where it is enforced; choose what each operation does when machines lose contact.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Majority-controlled booking | Avoids duplicate seat ownership | Minority cannot confirm | Irreversible writes |
| Local feed reads | Remain useful during splits | May miss updates | Derived data |

**Walk-through.** Split five voters into three and two. Try a write on each side, then heal the split. The minority must not acknowledge a conflicting booking.

---

<a id="12-consistency-models--quorum-tunings"></a>

### 1.2 Consistency Models & Quorum Tunings

**In simple words:** Decide how fresh an answer must be. Then choose how many copies must take part (a quorum).

#### Spectrum of Consistency Models
1. **Linearizability:** Each operation looks as if it happened at one moment between the call and the reply. A read started after a completed write returns that value or a later one. This differs from [transaction](#term-transaction) (a group of changes saved together) isolation, which governs interactions between multi-operation transactions.
2. **[Sequential Consistency](#term-consistency-models):** Everyone sees the same order. Each program still sees its own actions in the order it issued them.
3. **Causal Consistency:** Everyone sees a cause before its effect. Independent actions may appear in different orders.
4. **Eventual Consistency:** When updates stop, copies eventually agree. This does not say how long they can disagree.
5. **Session Guarantees:** [Read-your-writes](#term-read-your-writes) (seeing your own change right away) lets a user see changes they just made; monotonic reads prevent their view from moving backward. Route the session to the primary or pass a minimum version and wait for a replica to catch up.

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
- **[Read Repair](#term-repair):** If a read finds different versions, the database decides which version wins. It can then fix copies that are behind. Whether repair happens on the request path or in the background is implementation-specific.
- **[Hinted Handoff](#term-repair):** If the writer cannot reach a copy, it saves a note about the change. It sends the change when the copy comes back.

**Why this approach.** Use the weakest read guarantee that still meets the user's expectation.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Leader or verified quorum read | Can enforce current-state reads with the right protocol | Coordination increases latency | Balances and claims |
| Session version | Preserves read-your-writes for one client | Other clients may see older data | Profile edits |

**Walk-through.** With N=3, R=2 and W=2 overlap by at least one. Verify conflict and rules for writes that did not finish before calling this linearizable.

---

<a id="13-availability-slas--fault-tolerance"></a>

### 1.3 Availability, SLAs & Fault Tolerance

**In simple words:** Make a plan for when things break. Decide how much downtime and data loss users can accept.

#### Calculating Uptime ("Nines")
| Availability | Downtime per Year | Downtime per Month | Target Type and amount of work |
|---|---|---|---|
| **99% ("Two Nines")** | 3.65 days | 7.30 hours | Batch jobs, non-critical internal tools |
| **99.9% ("Three Nines")** | 8.76 hours | 43.8 minutes | Standard web APIs, e-commerce backends |
| **99.99% ("Four Nines")** | 52.6 minutes | 4.38 minutes | Financial transactions, cloud platform control planes |
| **99.999% ("Five Nines")** | 5.26 minutes | 26.3 seconds | Telecoms, critical healthcare, global [DNS](#term-edge) roots |

The monthly column uses one-twelfth of a 365-day year.

#### High Availability Topologies
- **Active-Passive ([Failover](#term-replication)):** Primary processes all traffic; Standby receives replication stream. On primary [heartbeat](#term-presence) failure, standby is promoted via automated virtual IP / DNS failover.
- **Active-Active (Multi-Master):** Both instances accept reads and writes concurrently. Requires conflict resolution strategies ([Last-Write-Wins](#term-split-brain), [Vector Clocks](#term-split-brain), or CRDTs).
- **Split-Brain Prevention:** With [consensus](#term-consensus), machines follow rules to reach agreement. An election or saved decision needs more than half the votes. Take half, round down, and add one. Two separate groups cannot both get that many votes. Odd voter counts are efficient, not a correctness requirement. Fence former leaders if they can write to an external system.
- **Reliability targets:** An [SLI](#term-reliability) measures what users see, such as the share of requests that succeed. An [SLO](#term-latency) sets a target, such as 99.9% over 30 days. An [SLA](#term-reliability) says what happens under the contract if you miss the target. A 99.9% SLO allows 0.1% bad requests; use how quickly that budget is spent to guide paging and release decisions.
- **Disaster Recovery:** [RPO](#term-reliability) says how much recent data you can afford to lose. [RTO](#term-reliability) says how long you can afford to be down. Replicas help with node loss but can copy bad writes or deletions. Test point-in-time restores and region failover, including whether the surviving region has enough capacity.

**Why this approach.** Set targets from visible failures, then design recovery separately from replication.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Standby with tested promotion | Simple ownership | Recovery time and potential replication loss | Critical writes |
| Active-active serving | Fast local routing | Conflicts and costs more to run | Read-heavy or mergeable state |

**Walk-through.** A 99.9% request SLO allows 1,000 failures per million. Test restoring a backup as well as promoting a replica; they solve different problems.

---

<a id="14-back-of-the-envelope-estimation-framework"></a>

### 1.4 Back-of-the-Envelope Estimation Framework

**In simple words:** Use quick, rounded numbers to find what will get full first.

In an interview, use round numbers to estimate capacity in **under 3 minutes**:

#### Quick Conversion Cheat Sheet
- One day is 86,400 seconds; round to 100,000 for quick estimates.
- 1 million requests/day is about 10 [QPS](#term-latency) (queries per second) with that rounding.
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
- **Assumptions:** Assume 100M [DAU](#term-capacity-model) (daily active users). Each views 20 photos/day and uploads 1 photo/day. A photo averages 200 KB. The details about it take 500 bytes.
1. **Traffic:**
   - Write QPS: `100M × 1 / 100,000 ≈ 1,000 write QPS` (Peak = `2,000`).
   - Read QPS: `100M × 20 / 100,000 ≈ 20,000 read QPS` (Peak = `50,000`).
2. **Bandwidth:**
   - [Ingress](#term-capacity): `1,000 × 200 KB = 200 MB/s`.
   - [Egress](#term-capacity): `20,000 × 200 KB = 4 GB/s` (32 Gbps before [CDN](#term-cdn) send some work elsewhere).
3. **Storage (5 Years):**
   - Daily Photos: `100M × 200 KB = 20 TB/day`.
   - 5-Year Photos: `20 TB × 2,000 = 40 PB` in [object storage](#term-s3).
   - 5-Year Metadata: `100M × 500 B × 2,000 = 100 TB` in the database.
4. **Cache RAM:**
   - Say nearby servers (CDN) have cached copies for 95% of the bytes people request. The original server then sends about 200 MB/s of the 4 GB/s average, before extra traffic. Say the cache holds 10M popular photo records at 500 bytes each. Each copy takes 5 GB for the values alone. Add space for the labels and the program. Cache the photo bytes at the CDN rather than in the metadata cache.
   - **[Concurrency](#term-capacity-model):** 50,000 requests/s at 200 ms mean service time implies about 10,000 in-flight requests in when traffic is steady. Persistent connections need a separate estimate based on concurrent online users.

**Why this approach.** Estimate with units and pick the [bottleneck](#term-hot-path) the estimate exposes.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Peak traffic estimate | Sizes the [hot path](#term-hot-path) | Assumed peak multiplier can be wrong | How much traffic the service can handle |
| Working-set estimate | Sizes a cache from distinct objects | Needs access data | Memory budgeting |

**Walk-through.** At 2,000 requests/s and 150 ms average service time, expect 300 in flight in when traffic is steady. Confirm capacity with a [load test](#term-testing).

---

<a id="15-hld-interview-framework"></a>

### 1.5 HLD Interview Framework & Scaling Decisions

**In simple words:** Start with what users need. Draw the simplest design that meets those needs.

1. **Scope the system:** Clarify actors, top two or three use cases, read/write ratio, and what is out of scope. State invariants and targets: “never confirm two buyers for one seat”; “95% of availability reads complete within 200 ms.”
2. **Estimate what changes the design:** Size peak QPS, storage and retention, bandwidth, or concurrent sockets. State assumptions and identify which limit will be reached first.
3. **Define the [API](#term-api) and data:** Sketch two or three endpoints, key access patterns, ownership of authoritative state, and where you need ordering or [idempotency](#term-idempotency).
4. **Draw the simplest viable architecture:** Start with a service and database when they suffice. Trace a read and a write end to end before adding queues, cache, shards, or regions.
5. **Deep-dive on the bottleneck:** Walk through a [timeout](#term-latency-controls) after commit, a dependency outage, and a [hot key](#term-sharding). Specify what users see and how operators detect and recover from the failure.

| Scaling lever | Use when | What to watch |
|---|---|---|
| **Vertical scaling** | A node needs more CPU, memory, or I/O and still has upgrade spare capacity | Cost, node limits, downtime during changes |
| **Horizontal application scaling** | Requests can run independently across replicas | Move sessions out of individual instances when possible; autoscale on demand or queue age and leave spare capacity for startup time |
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

1. **Can a minority serve anything?** Yes, it can serve stale or unchanging information if the API says so. It should not confirm a write requiring majority agreement.
2. **Can read-your-writes survive switching regions?** Carry a version with the session. Wait for that version in the new region or route the request to a copy that has it.
3. **Does the read and write groups sharing at least one copy (quorum overlap) stop stale reads?** Not by itself. The protocol must also order writes, handle partial successes, and decide which version a read returns.
4. **What if the SLO looks healthy during a partial outage?** Break it down by operation and region. Aggregate success can hide a complete outage for a smaller group.
5. **Is replication a backup?** No. Replicas may copy an accidental deletion. Keep recoverable versions and exercise a restore.
6. **What number should I estimate first?** Start with the number that changes the design. For media it may be bandwidth; for chat it may be simultaneous connections.
7. **Can I size from average traffic alone?** No. Estimate peak arrival, [fan-out](#term-queues-and-push), and capacity during a failure; state uncertain assumptions and measure.
8. **When should I shard on day one?** Only if a plausible type and amount of work exceeds what a simpler design can handle. A premature shard key is hard to unwind.

---

<a id="2-networking-apis--edge-infrastructure"></a>

# 2. Networking, APIs & Edge Infrastructure

<a id="21-transport-protocols"></a>

### 2.1 Transport Protocols

**In simple words:** Choose how machines send data. Some choices favor reliable order; others avoid delays when data is lost.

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

- **[HTTP](#term-http)/1.1:** Keeps a [TCP](#term-network) connection open and can send more requests before replies arrive (pipelining). A slow reply can make later replies wait (head-of-line blocking).
- **HTTP/2:** Carries several streams at once over one TCP connection (multiplexing). It sends data in binary chunks called frames. However, if one packet drops at the TCP level, **all streams stall** (TCP-level HoL blocking).
- **HTTP/3 ([QUIC](#term-network) (keeps independent streams moving over UDP)):** Replaces TCP with QUIC over [UDP](#term-network) (sends packets without promising arrival or order). Loss delays streams whose data was in the lost packet rather than blocking unrelated streams at the transport layer. Congestion control still affects the connection. Use replay-safe operations for [0-RTT](#term-transport-details) requests.

**Why this approach.** Pick transport based on concurrent streams, client support, and network conditions.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| HTTP/2 over TCP | Broad support and [multiplexing](#term-network) | Loss can delay many streams | Internal RPC or stable links |
| HTTP/3 over QUIC | Independent stream recovery | UDP reachability and extra work to run it | Mobile or lossy client links |

**Walk-through.** Compare protocol results under packet loss as well as a clean network. Keep fallback when clients cannot reach UDP.

---

<a id="22-api-paradigms"></a>

### 2.2 API Paradigms

**In simple words:** An API is a list of things one program can ask another to do. Choose how callers describe those requests.

| Metric | [REST](#term-application-protocols) (HTTP/JSON) | [gRPC](#term-application-protocols) (HTTP/2 / [Protobuf](#term-application-protocols)) | [GraphQL](#term-application-protocols) |
|---|---|---|---|
| **Data Format** | [JSON](#term-json) (Text) | Protocol Buffers (Compact Binary) | JSON (Text) |
| **Network Efficiency** | Moderate (verbose [headers](#term-http-contract), strings) | Extremely High (binary serialization, compressed) | High (eliminates over/under-fetching) |
| **Streaming** | Request/Response (unidirectional) | Bi-directional streaming native | Subscriptions (over [WebSockets](#term-websocket)) |
| **Typing** | Optional [OpenAPI](#term-application-protocols) / Swagger | Strict Contract (`.proto` [schema](#term-json)) | Strict Schema (SDL) |
| **Best Used For** | Public client-facing APIs, Web CRUD | Internal microservice-to-microservice RPC | Complex mobile frontends querying nested graphs |

- **[Pagination](#term-cursor):** For long or changing lists, return a [cursor](#term-cursor) that marks where to start next. The caller should not need to read what's inside it. Sort by a stable value such as creation time. Use a unique ID to break ties. Offset pagination is simple for small lists but may skip or repeat items when rows change.
- **Retry contract:** For a payment, tie the retry label (idempotency key) to the caller and action. Save a short record of what they asked for and the result. Save both with the payment or the lasting record that says to make it. Reuse with a different data should fail. Define key retention and what to return while the first attempt is still running.
- **Evolution and cost:** Prefer additive changes; do not reuse Protobuf field numbers. Bound GraphQL query depth or cost and batch resolver lookups to avoid one database query per item.

**Why this approach.** Start with an API built around named things, such as orders. Change it if callers have a clear need.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| REST | Easy client tooling and HTTP caching | Several calls may assemble a screen | Public resource APIs |
| gRPC or GraphQL | Typed internal calls or flexible client field selection | More contract or query-cost management | Internal RPC or varied clients |

**Walk-through.** For a retryable create, store the result and request identity together. The same key with a different data should conflict.

---

<a id="23-real-time-communication"></a>

### 2.3 Real-Time Communication

**In simple words:** Decide how updates get to users. The server can wait for a request or send updates over an open connection.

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
- **Use WebSockets:** Chat messaging, multiplayer games, collaborative editing (two-way fast messaging).
- **Use [WebRTC](#term-many) (a way to carry live calls or data):** 1-on-1 video calls, voice chat, peer-to-peer file sharing.
- **Connection lifecycle:** SSE and WebSockets need reconnect, heartbeat, idle-timeout, and slow-consumer policies. Use a last-seen event ID or [sequence](#term-snowflake) number to [replay](#term-cursor) missed events; send a fresh [snapshot](#term-cursor) if the replay window has expired.

**Why this approach.** Keep the connection open only if updates are frequent or users need fast replies.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| SSE | Simple one-way updates and [resumable](#term-operations) IDs | Writes need another request path | Progress feeds |
| [WebSocket](#term-websocket) | Two-way flow over one connection | Requires socket state and slow-client policy | Chat and collaboration |

**Walk-through.** Disconnect a client during updates. Resume from its last saved event; if retention expired, send a snapshot.

---

<a id="24-edge-routing--load-balancing"></a>

### 2.4 Edge Routing & Load Balancing

**In simple words:** Send requests to healthy servers and keep common files close to users.

#### Layer 4 vs. Layer 7 Load Balancer
- **[L4](#term-edge) Load Balancer (Transport Level - IP & Port):**
  - Examines TCP/UDP headers without decrypting or parsing payloads.
  - Lower per-request inspection overhead than [L7](#term-edge); benchmark connection churn and [TLS](#term-identity) handling for the actual type and amount of work. Examples: AWS NLB, Linux Virtual Server (IPVS), HAProxy in TCP mode.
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

- **Routing policy:** Use [Round robin](#term-lb-policy) to take turns when servers and requests are similar. Use [Least connections](#term-lb-policy) when connections stay open for different lengths of time. [Consistent hashing](#term-hashing) can keep related requests together. It can also put too much of one busy customer's work on one server. Readiness checks and [connection draining](#term-transport-details) keep traffic off unready or retiring instances. DNS steering is coarse because resolvers cache answers.
- **CDN policy:** Give unchanging, versioned assets long TTLs. Use explicit cache keys and shorter TTLs or purge for changeable content. Keep personalized or authenticated responses out of shared caches unless the cache policy correctly isolates viewers. An origin shield can reduce duplicate cache misses across edge locations.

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

**In simple words:** First check who is asking (authentication). Then check what they may do (authorization).

- **[Authentication](#term-authentication) (Who are you?):** Use [OpenID Connect](#term-identity) as the standard way to sign users in. Use short-lived [OAuth](#term-identity) tokens to give limited API access. Validate token signature, issuer, audience, and expiry. Give each service its own identity (workload identity), or use a connection where both sides prove who they are (mutual TLS). Do not pass the user's credentials to every service by default.
- **Authorization (What may you do?):** Apply [least privilege](#term-access-policy) and deny by default. [RBAC](#term-identity) gives people access based on their roles. Some rules check other facts instead, such as who owns the file or which customer it belongs to. For `GET /orders/{id}`, validate the caller’s right to that specific order, not just their right to call the [endpoint](#term-api). Enforce this where the data is accessed, even behind a gateway.
- **Data protection:** Encrypt in transit and at rest, manage and rotate keys separately from application code, and define retention and deletion for sensitive fields. Redact secrets and personal data from logs and traces. Keep an access audit trail for sensitive actions.
- **Abuse and failure:** Limit request and data sizes, apply per-tenant quotas, and audit denied requests. Fail closed for sensitive writes if policy cannot be verified; define explicitly whether public reads can continue.

**Why this approach.** Use a standard way to sign users in. Check their permissions where the service reads or changes the item.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| OIDC plus scoped tokens | Standard sign-in and delegated access | Token lifetime and validation need care | Seen by users APIs |
| Server-side session | Easy immediate revocation | Requires session storage and lookup | First-party applications |

**Walk-through.** Test two authenticated tenants requesting the same object ID. The service checks object ownership, not merely whether both have valid tokens.

**Section interview follow-ups**

1. **Why keep HTTP fallback?** Some client networks block UDP. Fall back to an available HTTP transport and monitor the effect on latency, rather than excluding those clients.
2. **Does HTTP retry make POST safe?** No. A timeout could hide a successful create. Use a client operation ID and save its result together with the change.
3. **How do you paginate changeable results?** Use an ordered cursor with a unique tie-breaker. If the product needs a stable snapshot, carry a snapshot identifier instead of pretending ordinary paging is stable.
4. **When is polling enough?** When delays of one poll interval are acceptable and clients are few. Back off idle clients and use conditional reads to avoid sending unchanged bodies.
5. **What if a socket cannot keep up?** Bound its queue. Combine replaceable updates; disconnect and resume from a saved position for durable events.
6. **May a CDN cache an authenticated response?** Only with an explicit safe policy. Private responses normally bypass shared caches because a missing identity dimension can reveal another user's data.
7. **Why not authenticate only at the gateway?** The gateway knows identity, but the service knows object ownership. Enforce resource permissions in the service as well.
8. **How do you rotate signing keys without downtime?** Publish the new verification key before use and keep the old one until issued tokens expire. Test refresh when a verifier sees an unknown key ID.

---

<a id="3-data-storage-internals--database-scaling"></a>

# 3. Data Storage, Internals & Database Scaling

<a id="31-sql-vs-nosql-selection-matrix"></a>

### 3.1 SQL vs. NoSQL Selection Matrix

**In simple words:** Pick a database that fits the questions you need to ask and the rules your data must follow.

```mermaid
graph TD
    DataReq{What is the Primary Access Pattern?}
    DataReq -->|ACID, Complex Joins, Strict Schema| SQL[Relational SQL: PostgreSQL, MySQL]
    DataReq -->|High Write QPS, Append-Only, Time-Series| Col[Wide-Column: Apache Cassandra, ScyllaDB]
    DataReq -->|Ultra-Low Latency, Simple Lookup by Key| KV[Key-Value: Redis, AWS DynamoDB]
    DataReq -->|Dynamic Hierarchical Documents, Nested JSON| Doc[Document DB: MongoDB, Couchbase]
    DataReq -->|Graph Traversal, Relationships, Social Networks| Graph[Graph DB: Neo4j, Amazon Neptune]
```

- **Start with access patterns and invariants:** If checkout needs uniqueness, multi-row transactions, and flexible joins, start with a relational database. If most requests know the [partition key](#term-sharding), a [key-value](#term-databases) or wide-column store may handle high traffic well. That key tells you which group holds the record. New questions may need data saved in a different shape. Fill that new view from old records first (backfill).
- **Secondary indexes:** Design them for queries you actually serve. An index on `(tenant_id, created_at, id)` supports a per-tenant ordered history and cursor pagination. Each additional index uses space and adds work to writes. Check query plans and measure selectivity before and after adding one.
- **Isolation:** Read committed hides changes that have not been saved. Another transaction may save changes between two reads in yours. With [Serializable](#term-isolation), the result matches some order in which transactions took turns. That protects rules across transactions, but your app may have to retry an aborted transaction. For a single-row invariant, a conditional write such as “decrement only if stock is positive” may be simpler.

**Why this approach.** Choose a database for the questions it must answer and the rules it must enforce. User count alone does not decide.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| [SQL](#term-databases) with transactions | Relations and constraints close to the data | Adding more servers can take work | Orders and accounting |
| Partitioned key-value | Predictable key lookup scaling | New query shapes may require new data copies | High-volume key access |

**Walk-through.** For tenant history, design an index on tenant and ordered [timestamp](#term-snowflake) with an ID tie-breaker. Confirm the actual query uses it.

---

<a id="32-storage-engine-internals"></a>

### 3.2 Storage Engine Internals

**In simple words:** A storage engine decides how a database saves and finds records. Different engines suit different mixes of reads and writes.

#### B+ Tree (Read-Optimized Engines - PostgreSQL, MySQL InnoDB)
- **Structure:** A balanced tree can have up to `M` branches per node. It stores data on disk in fixed-size pages, such as 16 KB.
- **Properties:** The bottom pages (leaves) sit at the same depth. Links between them let you read entries in order. Point lookups visit a logarithmic number of pages; high fan-out keeps the tree shallow.
- **Write Cost:** Updating a row requires finding its leaf page and performing an in-place write. May trigger disk page splits, making random writes heavy on disk I/O.

#### LSM Tree (Log-Structured Merge Tree - Write-Optimized Engines: Cassandra, RocksDB)
- **Structure:**
  1. **[MemTable](#term-memtable):** In-memory sorted write buffer (backed by a [Red-Black tree](#term-memtable) or [SkipList](#term-memtable)). All `INSERT` and `UPDATE` operations write here, along with an append-only Write-Ahead Log ([WAL](#term-storage-engines)) on disk for durability.
  2. **SSTables (Sorted String Tables):** When MemTable fills, it is flushed to disk as an unchanging [SSTable](#term-storage-engines) file sorted by key.
  3. **[Bloom Filters](#term-bloom):** A negative result rules out a key in the indexed set; a positive result may be false and needs a lookup. Size the filter for the expected key count and target false-positive rate. For a changing dataset, keep the filter current before treating a negative as authoritative.
  4. **[Compaction](#term-storage-engines) (merging files and clearing old records):** Background threads merge SSTables and discard obsolete values. Drop a [tombstone](#term-operations-more) only when doing so cannot expose an older value again.
- **Trade-off:** This handles many writes per second ([throughput](#term-latency)) without jumping around the disk for each write. Reads may check the MemTable and several SSTables ([read amplification](#term-amplification)). Merging files can write the same data again ([write amplification](#term-amplification)).

**Why this approach.** Pick an engine around its read, write, and maintenance costs.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| B+ tree | Efficient point lookups and sorted ranges | Page splits and random writes | Mixed read workloads |
| LSM tree | Batched sequential writes | Compaction and read amplification | Write-heavy ingestion |

**Walk-through.** Test while compaction runs, not just after it ends. A fast average can hide a saturated disk and high [p99](#term-latency) (the time about 99% of requests finish within).

---

<a id="33-replication--sharding-strategies"></a>

### 3.3 Replication & Sharding Strategies

**In simple words:** Make extra copies for recovery (replication). Split data across groups to share work (sharding).

#### Replication Models
1. **Single-Leader (Primary-Replica):** Send all writes to one leader. It copies changes to machines that serve reads (read replicas). Stale read risk if replication lag occurs.
2. **Multi-Leader (Active-Active):** More than one region accepts writes. Use rules to handle conflicts, such as CRDTs or Last-Write-Wins.
3. **Leaderless (Dynamo-Style):** Any replica may coordinate reads and writes. The read and write acknowledgement counts are configurable; choose overlapping sets when the protocol requires overlap.

#### Sharding Techniques & Hot Key Mitigation
- **Range-Based [Sharding](#term-sharding):** Split keys into ranges that sit next to one another. Easy range queries, but causes hot spots if data is sequentially incrementing.
- **Hash-Based Sharding:** `ShardID = hash(key) mod N`. A good hash spreads keys across groups. Reading a range may now require asking several groups.
- **Hot Key Salt Mitigation:** For append-only events or mergeable counters, append a bucket to the key:
  `salted_key = userId + "_" + random(1, 20)`
  Writes spread across 20 logical buckets; readers query the buckets and aggregate. Use a stable event-to-bucket hash when retries must route to the same place. Adding a bucket to a key (salting) does not fix a rule that must hold for one record. Try processing those writes one at a time. If reads are the problem, make more copies or cache popular results.
- **Replication vs. partitioning:** Replicas copy the same data for read scale and ability to keep going when parts fail. Partitions split data and load. Waiting for a write in another zone before replying takes longer. It can reduce data loss when the service switches to a backup. A backup that copies writes later can fall behind. Switching to it may lose writes that callers thought had succeeded.
- **Resharding:** Copy the existing data to the new groups first. Send later changes until the copies catch up. Compare counts and versions. Then switch to a new version of the map that directs requests. Fence stale writers at [cutover](#term-release) and define a [rollback](#term-transaction) plan. Prefer a key that keeps frequent joins or transactions within one shard.

**Why this approach.** Replicate for copies; shard to divide work. They solve different problems.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Hash partitioning | Spreads different keys | Range scans [span](#term-telemetry) shards; one hot key stays hot | Uniform point queries |
| Range partitioning | Efficient range reads | Sequential writes can concentrate | Time-range scans with balancing |

**Walk-through.** Copy old rows to new shards, apply intervening changes, then switch routing only after comparing versions. Block the old writers when you switch to the new owner (cutover).

---

<a id="34-specialized-indexing"></a>

### 3.4 Specialized Indexing

**In simple words:** An index helps find items without checking them all. Choose one that fits the search.

| Index Type | Engine | Mechanism | Ideal Use Case |
|---|---|---|---|
| **[Inverted Index](#term-indexes)** | Elasticsearch, Solr | Maps terms to a posting list of Document IDs | Full-text search, autocomplete, log analytics |
| **[Geospatial](#term-geo) ([Geohash](#term-geo) / [H3](#term-geo-extensions) / [QuadTree](#term-geo-extensions))** | [Redis GEO](#term-redis-commands), Google [S2](#term-geo-extensions), PostGIS | Discretizes 2D coordinates into hierarchical spatial buckets | Uber driver lookup, nearby restaurant search |
| **[Vector Index](#term-indexes) ([HNSW](#term-vector-methods) / [IVF](#term-vector-methods))** | Milvus, Pinecone, pgvector | Graph traversal (HNSW) or clustered candidate lists (IVF) | Semantic search, recommendation engines |
| **Blob / Object Store** | AWS [S3](#term-s3), Google Cloud Storage | Flat key-value namespace optimized for large binary unchanging files | Video files, images, database backups |

- **Geospatial query:** Geohash/H3/S2 buckets narrow the candidate set; a quadtree subdivides space into four children per level. Search neighboring cells so candidates across boundaries are not missed, then apply the exact radius or travel-time filter. Dense areas may require smaller cells or subpartitions.

**Why this approach.** Use a specialized index to suggest matches. Check the main records before making a final decision.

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
4. **How do you move a shard without losing writes?** Copy a known snapshot, catch up changes, fence old writes, and switch clients. When you switch owners (cutover), compare row versions.
5. **How do replicas affect read-after-write?** A follower may lag. Read from the writer or wait for a reported minimum version for that session.
6. **When does compaction hurt?** When background merges compete with foreground reads and writes. Track disk [saturation](#term-observability-tools), write stalls, and delay for the slowest requests together.
7. **Why verify spatial candidates?** A cell can overlap the radius while an item in it lies outside. Expand to neighboring cells then check exact distance.
8. **Can a vector index be the [source of truth](#term-authority)?** Usually not. Use it to propose matches, then retrieve records and enforce current permissions or deletion state.

---

<a id="4-caching-consistent-hashing--performance"></a>

# 4. Caching, Consistent Hashing & Performance

<a id="41-caching-patterns"></a>

### 4.1 Caching Patterns

**In simple words:** A cache keeps a fast, temporary copy. Decide who fills it and when to replace old copies.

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
- **[Write-Behind](#term-cache-patterns) (Write-Back):** Application writes to cache; cache batches writes and updates database in the background. High write throughput, but risks data loss if cache crashes before flushing.

- **Invalidation:** Commit the database update before deleting the cached key. A concurrent reader can still refill an old snapshot after the delete; use versioned values or keys if stale refill matters. Publish invalidations durably via an [outbox](#term-outbox) when multiple caches need to observe the change, and use a [TTL](#term-ttl) as a backstop. Read authoritative state for decisions such as creating a seat booking.

**Why this approach.** Treat the database as the source of truth. Make sure you can lose the temporary copy without losing data.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Cache-aside | Simple independent cache | Old fills and extra work when the cache is empty | Read-heavy derived views |
| Write-through | Can refresh a cache during writes | Extra latency and still needs failure handling | Read-after-write-heavy views |

**Walk-through.** Commit first, invalidate, then reject older refill versions when needed. If 95% of 20,000 requests/s hit, storage sees about 1,000 lookups/s before retries.

---

<a id="42-cache-failure-mitigation"></a>

### 4.2 Cache Failure Mitigation

**In simple words:** Many failed lookups can overwhelm the database. Limit how much work passes through when the cache cannot help.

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

**Why this approach.** First protect the database from too many requests. Then improve how you replace individual copies.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Single refill per key | Suppresses duplicate loads | Does not protect against many different misses | One viral item |
| Serve older copies for a limited time | Keeps reads flowing in an outage | Users can see old values | Noncritical views |

**Walk-through.** Flush the cache under test. Limit how many requests reach the original server at once, even when every miss has a different key. Saving a “not found” reply ([negative caching](#term-cache-failures)) must not hide new items.

---

<a id="43-eviction-policies--consistent-hashing"></a>

### 4.3 Eviction Policies & Consistent Hashing

**In simple words:** Decide what to remove when memory is full. Decide separately how to move as few entries as possible when servers change.

#### Eviction Policies
- **[LRU](#term-eviction):** Evicts the least recently used item. Good for temporal locality; one large scan can displace a hot items people use often (working set).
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

**Why this approach.** Decide which copies to remove (eviction) separately from where each key goes.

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
6. **Can an eviction policy fix an oversized value?** Not by itself. Cap per-value size or store a pointer elsewhere so one item cannot evict the items people use often (working set).
7. **How do virtual nodes help?** They split each server's ownership into many ranges. Moving several smaller ranges typically balances better than moving one large range.
8. **How do you prove the cache helps?** Keep user traffic the same and compare the work reaching the source. Measure the time users wait. Test when you release the cache and when it starts empty.

---

<a id="5-asynchronous-messaging--event-streaming"></a>

# 5. Asynchronous Messaging & Event Streaming

<a id="51-message-queues-vs-append-only-log-streams"></a>

### 5.1 Message Queues vs. Append-Only Log Streams

**In simple words:** A queue hands out work. A saved event list lets several readers go back and read the same history.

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

**Why this approach.** Use a queue to hand a job to a worker. Use a saved list of events (log) when several readers need the history.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Work queue | Simple acknowledgment and redelivery | Consumed work usually cannot be replayed later | Sending email |
| Append-only stream | Independent offsets and replay | Retention and partition capacity need planning | Multiple consumers |

**Walk-through.** Produce one business event and let two groups consume it separately. Pause one group and verify the other is unaffected.

---

<a id="52-delivery-semantics--consumer-idempotency"></a>

### 5.2 Delivery Semantics & Consumer Idempotency

**In simple words:** A job may arrive twice. Make sure repeating it does not repeat its effect (idempotency).

1. **[At-Most-Once](#term-delivery):** Message sent without retry. Lowest overhead, but messages may be lost.
2. **[At-Least-Once](#term-delivery):** An unacknowledged message can be redelivered, subject to retention and retry policy. A crash after completing the side effect but before acknowledging causes a duplicate.
3. **[Exactly-Once](#term-delivery) Processing:** [Kafka](#term-streams) can atomically commit output records and input offsets within Kafka. It cannot guarantee that an outside database update or payment happens once. Make the receiver safe to call again (idempotent sink). Or save the event and the update together (transactional inbox). For a payment, use the provider's retry key.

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

**Why this approach.** Name the change that can safely happen again. For example, a retry must not charge someone twice.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| At-least-once plus check for repeats | Recovers after worker crashes | Requires durable operation IDs | Database writes and jobs |
| Transactional stream processing | Atomically updates outputs and offsets inside the service that stores and delivers events | Does not cover unrelated external effects | Kafka-to-Kafka pipelines |

**Walk-through.** Crash after committing a database update but before acknowledgment. Retry should find the operation ID and avoid a second mutation.

---

<a id="53-backpressure-dlqs--fault-handling"></a>

### 5.3 Backpressure, DLQs & Fault Handling

**In simple words:** Ask senders to slow down when work piles up (backpressure). Set aside jobs that keep failing for review.

- **[Backpressure](#term-hot-path):** Later consumers communicate saturation to sending producers by blocking queue writes or signaling rate limits, preventing out-of-memory crashes.
- **[Dead-Letter Queue](#term-dlq) ([DLQ](#term-dlq)):** After `N` failed retries, send the message to this separate queue for review. A broken JSON message is one example. Other messages can still move forward.
- **[Exponential Backoff](#term-latency-controls) with Full [Jitter](#term-dlq):**
  `delay = random(0, min(maxDelay, baseDelay × 2^attempt))`
  Adding random jitter prevents synchronized retry storms from hitting recovering backend systems.

**Why this approach.** Limit the number of retries and the size of the queue. This keeps failures from creating more work.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Longer waits between retries plus a random delay (backoff with jitter) | Spreads transient retries | Adds delay and cannot fix invalid input | Temporary overload |
| DLQ and review | Isolates persistent failures | Requires alerts and safe replay | Poison messages |

**Walk-through.** Classify a timeout separately from malformed input. Retry the timeout within a budget; report permanent failure without filling the queue with repeated work.

**Section interview follow-ups**

1. **What if strict one order for all items is requested?** Ask which effects need it. Order per account or conversation when possible; total order usually reduces parallel writes.
2. **Does a producer acknowledgment prove processing?** No. It normally means the broker accepted the message according to its durability rules. Track the business outcome separately.
3. **Can two consumer groups see the same event?** Yes, on a retained log they can advance independent positions. In a single work-queue group workers normally compete for one message.
4. **What if a slow consumer falls past retention?** Replay from an archive or rebuild a snapshot, then resume at a known position. Alert well before the retention boundary.
5. **When do I acknowledge a message?** After its business change that survives a crash, or after reliably staging that change. A crash between the two can cause a repeat.
6. **How long should check for repeats IDs live?** At least as long as legitimate retries and replays. For money movement, the ledger operation ID may need permanent uniqueness.
7. **Does a DLQ preserve ordering?** Not automatically. Skipping a failed item can let later effects run first; stall or quarantine that entity if order matters.
8. **Can more workers always drain lag?** No. You may hit a partition or later capacity limit. Check saturation and lag distribution before adding workers.

---

<a id="6-microservices-coordination-resilience--observability"></a>

# 6. Microservices Coordination, Resilience & Observability

<a id="61-distributed-transactions"></a>

### 6.1 Distributed Transactions

**In simple words:** When several services change data, decide what must happen together and how to recover if one step fails.

#### Two-Phase Commit (2PC)
- **Prepare:** A coordinator asks each participant to durably promise that it can commit. Prepared participants may hold locks.
- **Decide:** If all vote yes, the coordinator durably records and sends commit; otherwise it sends abort. A prepared participant may have to wait for the outcome if the coordinator is unavailable.
- **When to use:** Prefer one local transaction if you can. Use [2PC](#term-two-phase-commit) when every participant supports it and all parts must succeed or fail together. Expect extra waiting and less availability during failures. 2PC does not itself let machines agree on a shared record (consensus). A separate consensus protocol can keep copies of the coordinator's decisions.

#### The Saga Pattern (Alternative to Blocking 2PC)
A [Saga](#term-two-phase-commit) is a sequence of local transactions. If a step fails, **compensating transactions** can counteract earlier effects; they are not a database rollback and may be visible or fail themselves. Save progress, retry idempotently, and define a manual resolution path for irreversible effects.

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
2. A tool such as **Debezium** reads saved database changes and sends them elsewhere ([change data capture, or CDC](#term-cdc)). It reads the database's record of changes (WAL) and sends events from the outbox to Kafka.
3. Use stable event IDs because CDC or a polling relay can publish more than once. Monitor relay lag and keep consumers idempotent; include entity versions if consumers need to reject old updates.

**Why this approach.** Try to save related changes together in one database transaction. Involve other services only if needed.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| 2PC | One atomic decision across prepared participants | May block and holds resources | Supported stores with strict [atomicity](#term-transaction) |
| Saga plus outbox | Works across service boundaries and retries | Intermediate state visible; compensation may fail | Business workflows |

**Walk-through.** Save the step before sending it; if payment is uncertain, query its prior result rather than charging again. Compensation is a new action, not rollback.

---

<a id="62-distributed-coordination--unique-ids"></a>

### 6.2 Distributed Coordination & Unique IDs

**In simple words:** Machines sometimes need to agree on a leader or an owner. They can make IDs locally once they have safe worker numbers.

#### Consensus & Leader Election (Raft / Paxos)
- **Why:** Replicas agree on durable state despite crashes and partitions. Use consensus-backed stores for coordination metadata such as membership, leader ownership, or configuration; avoid building a protocol from heartbeats alone.
- **[Raft](#term-consensus) (rules machines can use to agree on an order):** Candidates seek majority votes in a numbered term after randomized election timeouts. The elected leader copies entries to other machines. It can commit an entry from its current leadership period (term) once a majority has saved it. That also commits the earlier entries. Raft's election rules keep committed entries in future leaders' logs.
- **[Paxos](#term-consensus):** Basic Paxos reaches agreement on one value using proposals and intersecting quorums. Multi-Paxos uses a stable leader to agree on successive log entries. Raft exposes [leader election](#term-consensus) (choosing a machine to coordinate the work) and log replication as separate mechanisms for the same general replicated-log problem.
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
Do not trust the lock's time limit (TTL) alone. The program may pause to clear memory, or the network may slow down. The lock can expire while that client is still writing.
- **[Fencing Token](#term-leases) Solution:** The lock manager issues a higher token with each grant. The protected service saves the highest pass number and rejects older numbers in one step. It can allow repeated operations with the current token and must enforce the check itself.

**Why this approach.** Use a trusted agreement service to choose an owner. Do the everyday work locally when you can.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Consensus-backed coordination | Reliable ownership and durable decisions | Requires a majority and adds round trips | Leader or configuration state |
| Reserved worker slots with local IDs | No shared call per ID | Clock and restart constraints | High-rate ID generation |

**Walk-through.** In a five-voter group, stop the leader and one follower. Three can still elect under a healthy network; validate that external storage rejects older [fencing tokens](#term-leases).

---

<a id="63-resilience--rate-limiting"></a>

### 6.3 Resilience & Rate Limiting

**In simple words:** Limit what comes in and how long work waits. Keep one failing service from using all the resources.

#### Circuit Breaker Pattern
Monitors outbound service calls and transitions across three states:
- **Closed:** Traffic flows normally. Failure counter increments on timeouts.
- **Open:** Failure threshold reached (e.g., `>50%` errors). Immediately fails fast with fallback response without hitting later.
- **Half-Open:** After timeout window, allows probe requests through. If successful, resets to Closed; if failure occurs, returns to Open.

#### Rate Limiting Algorithms
1. **[Token Bucket](#term-token-bucket) (a jar of tickets that refills at a steady pace):** Tokens added at fixed rate; bursts allowed up to capacity.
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

**In simple words:** Measure what users see. Then follow requests and read event records to find what went wrong.

- **[Metrics](#term-telemetry) (Prometheus):** Aggregated numerical data over time (counters, gauges, histograms) for system health, CPU, memory, and latency percentiles (P95, P99).
- **Distributed [Tracing](#term-telemetry) (OpenTelemetry, Jaeger):** Tracks requests across microservice boundaries using unique `TraceId` and `SpanId` headers passed via [W3C Trace Context](#term-observability-tools).
- **Centralized Logging (ELK / OpenSearch):** Structured JSON logs aggregated across containers with searchable tags and correlation IDs.
- **What to page on:** Track request rate, errors, and duration by operation, plus saturation signals such as queue age and connection pool usage. Page on sustained error-budget burn; use component signals to diagnose it. Keep high-cardinality IDs out of metric labels and use traces or [structured logs](#term-observability-tools) for per-request details.

**Why this approach.** Use three clues together. Numbers (metrics) show a problem. A request's path (trace) shows where it happened. Event records (logs) help explain why.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Metrics and SLO alerts | Cheap trends and actionable paging | Cannot reconstruct every request | Seen by users health |
| Sampled traces and structured logs | Show request context and slow hops | Sampling may miss rare events; storage costs | Debugging |

**Walk-through.** Start when requests get slower. Follow a request's steps (trace spans) to find where it waited. Check how busy that service was before naming the cause.

**Section interview follow-ups**

1. **Why not use a distributed transaction for everything?** Cross-service coordination adds failure modes and cost. Start with one local invariant and use durable messages between independent owners.
2. **Can saga compensation always undo a step?** No. A delivered email cannot be unsent. Choose reversible holds before irreversible actions and define a recovery workflow.
3. **Why do we need fencing with a lease?** An old owner may pause and resume after its lease expires. The resource rejects its older number even if the process still believes it owns the lease.
4. **Does consensus make reads immediately current?** Not every read path. Use the protocol's leader or quorum read mechanism and reject stale followers for strict reads.
5. **What if a worker's clock goes backward?** Avoid minting an ID that could repeat. Pause or fail closed and recover using the generator's durable restart rules.
6. **What goes wrong with retries at every layer?** Attempts multiply and overload a failing service. Put retries at a known layer and cap them with a budget.
7. **What should trigger an incident page?** A fast seen by users error-budget burn generally requires urgent action. An isolated CPU spike without user impact is usually a diagnostic signal.
8. **Why avoid account IDs on metric labels?** Each distinct value increases time series count. Keep aggregate dimensions for metrics and use access-controlled traces or logs for specific requests.

---

<a id="7-must-practice-hld-system-archetypes"></a>

# 7. Must-Practice HLD System Archetypes

---

<a id="71-social-feeds--notifications"></a>

### 7.1 Social Feeds & Notifications

#### 1. Twitter / Instagram News Feed

**In simple words:** Save each post once. Send it ahead of time to some feeds and fetch it on demand for others.
- **Problem Statement:** Design a home feed for 500M users. Let users create posts and follow other people. Build each feed from posts it should show.
- **Architectural Bottleneck (Celebrity Problem):**
  - **Fan-Out on Write (Push):** Save the post's ID in a ready-made feed for each follower (materialized timeline). This avoids asking every author for posts when a reader opens the feed. But a post to 100M followers can cause 100M feed updates.
  - **Fan-Out on Read (Pull):** Fetch recent posts from followed authors and merge them when the reader opens the feed. More authors and possible posts mean more work. Fetch posts in groups to avoid a separate network call for each author.
- **Solution (Hybrid Architecture):**
  - **Regular Users:** When someone posts, send the post to active followers' feeds (fan-out on write). Remove duplicates by post ID when retrying a fan-out batch.
  - **High-Fan-Out Users:** Pull their posts when a reader opens the feed and merge with the cached timeline. Choose when to send ahead (push) or fetch later (pull) based on real usage. Count active followers and the work it takes to reach them. Do not use one fixed follower count for everyone. Recheck visibility and deletions at read time.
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
2. **How do you handle deleted posts?** Keep the post store authoritative for visibility. Suppress deleted IDs on reads immediately and remove obsolete timeline entries in the background.
3. **Can a retry show the same post twice?** Not if each timeline insertion uses a unique recipient and post ID. Remove duplicate posts when you merge the two lists. A post can arrive from both paths.
4. **What if workers fall minutes behind?** Monitor oldest event age, not just queue depth. Display allowed recent posts from a bounded pull path and prioritize active readers while recovering.
5. **Does pagination survive ranking changes?** Use a stable tie-breaker and carry a feed snapshot or ranking version when stability matters. A changeable live rank can cause skips and repeats.
6. **How do you handle unfollows?** Stop new fan-out after the graph change. Check the current relationship on reads for private or blocked content so old timeline entries do not bypass access.
7. **How do inactive readers catch up?** Do not push indefinitely to dormant timelines. Build a recent timeline on return and resume ordinary push only while the reader is active.
8. **What if ranking is unavailable?** Use a chronological fallback from already authorized candidates. Track the what users see when part of the system fails and keep ranking off the critical publish path.

**Failure drill.** Stop workers halfway through a batch. Replaying it must not duplicate any recipient/post pair. Use a bounded pull path for recent posts so recovery does not overload every author's store.

#### 2. Scalable Notification System

**In simple words:** Give urgent alerts their own line so a large campaign cannot hold up a security code.
- **Problem Statement:** Send 100M notifications/day ([dispatch](#term-dispatch)). Use Apple's [APNs](#term-many) and Google's [FCM](#term-many) for app alerts. Use Twilio for text messages ([SMS](#term-many)) and SendGrid for email.
- **Key Solution Points:**
  - **Priority Queuing:** Route OTPs and security alerts to a High-Priority Kafka partition with dedicated workers; route marketing blasts to Low-Priority queues.
  - **User Preference & Rate Limiting:** Enforce user notification settings (Do Not Disturb windows, frequency caps).
  - **Third-Party Provider Fallback:** Use isolated workers and circuit breakers for providers. After a timeout, delivery may already have happened; check provider status when possible before switching providers. Remove duplicates internal sends by notification ID and channel, and record final status from provider callbacks.

**Why this approach.** Separate priority lanes and provider pools. A bulk marketing backlog must not consume the resources reserved for security alerts.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Separate queues | Clear capacity isolation | More dispatch policies | Distinct urgency and capacity classes |
| One priority queue | Fewer components | Bulk work may still monopolize workers | Small homogeneous workloads |

**Walk-through.** Save [notification intent](#term-queues-and-push) with a unique ID. Evaluate preferences, select channel and queue, attempt delivery, then ingest provider callbacks. At 100M notifications/day the average is about 1,157/s; a 5× peak is about 5,787/s before channel fan-out.

**Failure drill.** Lose a response after the provider accepted an SMS. Keep it in an unknown state so fallback does not send blindly. Verify that an [OTP](#term-queues-and-push) still wins reserved capacity over a stalled campaign.

**Interview follow-ups**

1. **How do you avoid duplicate SMS after a timeout?** Keep the provider attempt in an unknown state and query its status if possible. Retry with the same supported provider key before deciding whether to switch.
2. **Which preference version wins?** Check the latest opt-out before dispatch. Record the evaluated version for auditing and treat a legally required opt-out as stronger than a queued campaign.
3. **What if users need local quiet hours?** Store a time zone and evaluate send time in that zone. Define daylight-saving behavior and whether security notices may override the rule.
4. **Does accepted mean delivered?** No. Track intent, provider acceptance, and device delivery as separate states. Not every channel can reliably report the last state.
5. **How do you expire one-time codes?** Put an expiry on the intent and check it just before dispatch. Do not deliver a stale code after a queue delay.
6. **How do you handle provider throttling?** Throttle per provider and channel, honor retry guidance, and keep urgent traffic on reserved capacity. Expired bulk jobs should be dropped rather than retried.
7. **How do you avoid sending an alert on every device?** Choose by alert type. Send a push alert to several devices when useful. For SMS, save one request to send per account. Remove duplicates independently at each intended destination.
8. **How do you replay a bad batch?** Identify unaffected, known failed intents first. Preserve original IDs and exclude successful or unknown attempts until reconciled.

---

<a id="72-real-time--stateful-systems"></a>

### 7.2 Real-Time & Stateful Systems

#### 1. WhatsApp / Slack Chat System

**In simple words:** Save messages before telling the sender they arrived at the service. Let devices catch up after a disconnect.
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

- **Retries and offline sync:** Use the sender and client message ID to spot a retry. Use an [ACK](#term-transport-details) to report what happened. Report “sent” after saving the message. Report “delivered” when a device gets it. Report “read” when the device says it was read. On reconnect, page from the last stored cursor. Use an explicit per-chat sequence if strict chat order is required; Snowflake IDs across workers are only approximately ordered.

**Why this approach.** Use sockets for prompt delivery, but let durable conversation history recover what sockets miss.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| WebSocket plus durable store | Interactive writes and recovery | Gateway state and reconnect work | Active chat clients |
| SSE plus HTTP sends | Simple server stream | Separate write channel | Mostly one-way messaging |

**Walk-through.** Check membership, store the message under a client check for repeats key, then acknowledge the send. Deliver to active devices and sync history on reconnect. At 100,000 active sockets across 20 evenly loaded gateways, plan for 5,000 each before failover spare capacity.

**Failure drill.** Drop the sender connection after persistence but before acknowledgment. The retry must return the existing message ID. Confirm a recipient who comes back later can get the same message from history.

**Interview follow-ups**

1. **How do you order messages?** Pick a durable conversation order when strict order matters. Time-sortable IDs alone do not guarantee causal or acceptance order across writers.
2. **How does a device recover after disconnecting?** Request messages after its last durable cursor. Continue paging until caught up, then merge any live messages using message IDs.
3. **What do read receipts mean with multiple devices?** Save a per-user progress marker that advances monotonically when a device reads. Decide whether to expose per-device delivery separately.
4. **How do you scale a massive group?** Store each message once and push lightweight notifications to active members. Others pull history; cap pending data per socket.
5. **How do you show presence accurately?** Expire heartbeats and represent uncertain presence as unknown or recently active. Absence of a heartbeat is not proof the user signed out.
6. **What changes with [end-to-end encryption](#term-encryption)?** Servers store and route ciphertext but cannot index plaintext. Devices manage keys via an established protocol; group membership changes affect future key distribution.
7. **How do you send media without overloading gateways?** Upload blobs separately with scoped access and put only a reference in chat. Check current permissions when retrieving attachments.
8. **What if fan-out fails after the send acknowledgment?** The send is still durable. Retry delivery from durable work and let clients sync history so missed live pushes do not become lost messages.

#### 2. Collaborative Documents (Google Docs / Notion)

**In simple words:** Save small edits rather than replacing the whole document. Use rules to combine changes from different people.
- **Problem Statement:** Multiple concurrent users editing the same rich text document in real time without conflicting overwrites.
- **Mechanisms:**
  - **[Operational Transformation](#term-collaboration) (adjusting an edit to account for other edits) (OT):** Used by Google Docs. A central server acts as the single source of truth, transforming incoming insert/delete operation offsets against concurrent edits.
  - **Conflict-free Replicated Data Types (CRDTs):** Used by Figma and Notion. Mathematically guaranteed eventual convergence without a centralized ordering server. Characters assigned unique fractional positional identifiers.

**Why this approach.** For connected sessions, ordered operations simplify history. Choose a [CRDT](#term-repair) when offline peers must merge without one real-time order.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Server-ordered OT | Central revision simplifies tracking | Transformation logic is tricky | Mostly online clients |
| CRDT | Concurrent offline edits can merge | Metadata growth and data-model complexity | Offline-first editing |

**Walk-through.** Send an edit and its base revision. Rebase against intervening edits or apply the CRDT merge. Save before broadcasting; reconnect from a snapshot plus later operations. Processing 20 editors at 2 edits/s yields 40 incoming edits/s for one document before broadcasts.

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

**In simple words:** Keep scores in order so you can show the leaders and find any player's place.
- **Problem Statement:** Real-time game ranking system tracking 10M players, handling 50,000 score updates/sec, displaying Top-100 and surrounding ranks.
- **Solution ([Redis Sorted Sets](#term-ranking)):**
  - **Update Score:** `ZINCRBY leaderboard:global 50 "user_123"` ( `O(log N)` ).
  - **Get Top-100:** `ZREVRANGE leaderboard:global 0 99 WITHSCORES` ( `O(log N + K)` ).
  - **Get User Rank:** `ZREVRANK leaderboard:global "user_123"` ( `O(log N)` ).
  - **Partitioning for Scale:** Shard leaderboards by country or game mode; for global aggregation, maintain tiered buckets or read replicas.

**Why this approach.** Keep a list of unique players in score order ([sorted set](#term-ranking)). It can quickly show the top players or the players near you. This works while one main server can handle the board.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Sorted set | Fast exact rank queries | Global writes can saturate one owner | A leaderboard fits one node |
| Partitioned score store | Independent updates scale out | Exact global rank is expensive | Approximate or periodic global views |

**Walk-through.** Check whether you have already handled the game event before adding its score. Update the ranking view, then query by rank or fetch neighbors. Split 50,000 updates/s evenly across 10 independent modes. Each mode gets 5,000/s. This does not reduce the work of updating one shared global board.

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

**In simple words:** Look near the rider for available drivers. Let the database decide who gets a ride if two requests compete.
- **Problem Statement:** Real-time driver location tracking, spatial matching within radius `R`, [surge pricing](#term-locality), and [ETA](#term-locality) calculation.
- **Key Solutions:**
  - **Geospatial Indexing:** Divide the globe into hierarchical spatial tiles using **Google S2** (Hilbert curve) or **Uber H3** (hexagonal grid).
  - **Location Ingestion:** Drivers stream [GPS](#term-gps) coordinates every 4 seconds over WebSockets. Ingestion workers update the driver's current H3 cell in Redis GEO / in-memory spatial caches.
  - **Driver Dispatch:** Turn the rider's location into an H3 cell number. Search the nearby cells for available drivers. Use a shortest-route search ([Dijkstra](#term-geo-extensions)) to estimate each driver's arrival time. Send offers based on those estimates.
- **Failure path:** Drop stale GPS updates using sequence numbers or timestamps, and expire drivers who stop sending updates. The location search only suggests a driver. Change the driver's state from free to assigned only if they are still free. Make the check and change together so two riders cannot claim the same driver.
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

**In simple words:** Let buyers in a few at a time. Hold seats while they pay, and check every claim in the database.
- **Problem Statement:** Thousands of concurrent users attempting to book the exact same high-demand concert seats simultaneously. Prevent double-booking.
- **Solution: Authoritative reservation with TTL**
  1. **Hold seats:** In one database transaction, lock the selected seat rows in a stable order. If all are available or have expired holds, write a unique hold ID and expiry to each. Use Redis only for cached availability or admission control, not as the source of truth.
  2. **Authorize payment:** Call the provider outside the seat transaction with an idempotency key. A timeout means the outcome is unknown; reconcile before attempting another authorization.
  3. **Finalize the hold:** In a short transaction, check the hold ID. Use the database clock to check that the hold is still valid. Move the held seats to a booking waiting for payment. Update every requested seat, or undo the whole change (roll back):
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
| Transactional row lock | Clear multi-seat all-or-nothing rule | Busy rows wait | Named seats and small groups |
| Conditional inventory decrement | Simple for interchangeable stock | Does not assign exact seats | General-admission inventory |

**Walk-through.** Admit shoppers at a manageable rate, reserve seats, authorize payment, and finalize against the hold ID and database time. If 30,000 people arrive over 30 seconds, expect 1,000/s on average. If you let in only 200/s, decide who waits and who you turn away.

**Failure drill.** Delay a successful capture response until after checkout times out. A retry must look up the pending booking rather than buy again; only a reconciled result can confirm or release the seats.

**Interview follow-ups**

1. **What if two buyers want an overlapping group?** Lock the chosen rows in the same order and either hold all the rows or roll back. Do not return a partial group unnoticed.
2. **Can Redis availability decide checkout?** No. It can show a hint or govern admission, but the booking transaction rechecks every requested seat.
3. **What if [payment authorization](#term-payments) outlives the hold?** Do not finalize an expired hold. Void the authorization or reconcile it according to the provider outcome.
4. **Why not hold the database transaction during payment?** Network calls can run for seconds or time out. Commit a bounded hold and do payment outside the lock.
5. **How do you release a pending seat after a capture timeout?** First determine whether money settled. Keep the seat pending until the outcome is known or a controlled fix after checking the payment recordses both sides.
6. **How do you make a waiting room fair?** Issue durable ordered admission tickets and make reconnect recover existing position. Define how expired tickets and multiple sessions are treated.
7. **How do you stop abandoned holds hurting availability?** Enforce a hold deadline using database time and let new transactions reclaim safely. Cleanup makes browsing fresher but is not required for correctness.
8. **What if a whole payment provider is down?** Pause new payment attempts and show a clear queued or unavailable state. Keep capacity to check payment records for attempts already submitted.

---

<a id="74-media--content-delivery"></a>

### 7.4 Media & Content Delivery

#### 1. YouTube / Netflix Video Streaming

**In simple words:** Make several versions of each video. Let players switch versions as their connections change.
- **Problem Statement:** Ingest high-definition video uploads, transcode into multiple resolutions, and deliver globally with minimal buffering.
- **Solution Architecture:**
  - **Upload Pipeline:** Client requests [presigned](#term-s3) S3 [URL](#term-url); performs chunked resumable upload.
  - **[Transcoding](#term-video) Pipeline:** S3 upload triggers an event to Kafka. Workers use FFmpeg to make video versions. A [task map (DAG)](#term-dag) tells them which jobs must finish first. Produce different qualities: 4K, 1080p, 720p, and 480p. Package the pieces as **[HLS](#term-streaming)** (`.m3u8` master [manifest](#term-media-pipeline) and `.ts` [segments](#term-media-pipeline)) or **MPEG-DASH**.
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
5. **What if CDN bytes are corrupted or missing?** Use unchanging segment versions and verify the publication checks. Retry another allowed server or rendition without changing the content version.
6. **How do you remove a video quickly?** Revoke access before relying on cache expiry. Purge or deny edge requests and use short-lived playback authorization for entitled content.
7. **What changes for live streams?** Segments are produced continuously and manifests have a moving window. Smaller chunks can cut delay at the cost of more requests and less buffer margin.
8. **How do you measure viewing quality?** Collect startup delay, time spent buffering, errors, and rendition shifts. Compare by device and network so global averages do not hide a bad group.

#### 2. TinyURL / Pastebin (High-Read Services)

**In simple words:** Give each link a unique code. Keep a fast copy for people who open it.
- **Problem Statement:** Shorten URLs and store long-form text pastes with configurable expiry. System is read-heavy (`100:1` read-to-write ratio).
- **Solution:**
  - **64-bit ID Generation:** Twitter Snowflake generates a unique 64-bit integer.
  - **[Base62](#term-base62) (writing numbers with 62 symbols) Encoding:** Seven characters represent about 3.52 trillion values. A positive 63-bit Snowflake ID may need up to 11 characters. For fixed-length aliases, allocate within that smaller space or generate random aliases and retry on a uniqueness conflict. Encoding an incrementing ID does not make a private URL unguessable.
  - **Caching:** Keep the most used 20% of URLs in Redis. Return HTTP `302 Found` when you want later visits to reach your service for counting. With `301 Moved Permanently`, a browser can save the [redirect](#term-url) and skip your service.
  - **Pastebin Storage:** Metadata in PostgreSQL/MongoDB; paste data (`>1 MB`) stored as unchanging blob in S3 with presigned read URLs.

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
4. **How accurate are click counts?** Application redirects count requests that reach the service, not unique humans. Label metrics clearly and remove duplicates event retries separately from bot classification.
5. **What if one link becomes hot?** Keep it in local or edge caches and combine fills. Do not let analytics writes block redirects or make every click update one counter synchronously.
6. **How do you handle harmful destinations?** Apply creation limits and destination review, allow reporting, and enforce blocks on the read path. Expire or invalidate cached allow decisions when policy changes.
7. **How do regions coordinate custom alias creation?** Assign the namespace one write authority or a strongly consistent conditional write. Allow edge reads with a declared staleness budget.
8. **What about a private paste?** Check access before issuing a short-lived read URL. Never share a private response through a public cache key.

---

<a id="75-fintech--core-infrastructure"></a>

### 7.5 FinTech & Core Infrastructure

#### 1. Payment Gateway & Digital Wallet

**In simple words:** Save both sides of each money movement. Check uncertain payments against the provider's records.
- **Problem Statement:** Process monetary transfers between user accounts with strict ACID guarantees, zero money loss, and auditability.
- **Key Solutions:**
  - **[Double-Entry Bookkeeping](#term-ledger):** Money is never created or destroyed. Every transaction consists of balanced debit and credit entries across ledger accounts:
    `total debits = total credits (per transaction, per currency)`
  - **Idempotency Key:** Claim the client key with a uniqueness constraint and save the payment intent before calling the provider. Send a stable provider idempotency key on retries. If a timeout obscures the result, keep the state pending or unknown until a provider query, webhook, or [settlement](#term-payments) record resolves it.
  - **Checking records against each other (reconciliation) Engine:** Asynchronous nightly batch process compares internal ledger transactions against external bank settlement files to detect discrepancies.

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
| Transactional double-entry ledger | Strong balance and history invariants | Busy accounts need care | Wallet and transfers |
| Provider-only balance view | Less accounting infrastructure | Limited control and visibility into how the records compare | Simple provider-hosted checkout |

**Walk-through.** Validate currency and funds, claim the operation ID, and book balanced entries in one transaction. Suppose someone sends $25 and pays a $1 fee. Take $26 from the sender and add $25 to the recipient. Record $1 in the fee account.

**Failure drill.** Replay a provider callback after posting the ledger entry. The stable provider reference must prevent reposting. A conflicting final status creates a record that an operator must review, not an unexplained balance edit.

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

**In simple words:** Keep a list of pages to visit. Space out visits to each site and save results before marking work done.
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

**Walk-through.** Normalize a discovered URL, check scope and visited state, and enqueue it by host. Fetch when the host is allowed, store content, then emit links. Suppose each site lets you make one request per second. If 5,000 sites are ready at once, you can make up to 5,000 fetches/s. Workers and network links may lower that number.

**Failure drill.** Crash after storing a page but before acknowledging its frontier job. A replacement must respect the host's next allowed time and avoid adding the same discovered links again.

**Interview follow-ups**

1. **Can a Bloom filter decide what to skip?** Only if missing some new pages is acceptable. Otherwise check positive results against a durable visited set.
2. **How do you respect robots rules?** Evaluate them before page fetches and refresh according to policy. Apply a conservative fallback when the rules cannot be confirmed.
3. **How do you handle redirect loops?** Limit the redirect chain and recheck scope and host eligibility on each hop. Save the final outcome for troubleshooting.
4. **What if a host returns 429 or 503?** Honor retry guidance and back off at host level. Keep other hosts moving while the overloaded one waits.
5. **How do you recover a worker crash?** Lease frontier work and give it back on expiry. Use the URL and crawl version to spot duplicate saved results.
6. **How do you choose recrawl dates?** Use observed change rate, importance, and a host budget. Conditional requests can skip downloading an unchanged body.
7. **Do identical URLs imply identical content over time?** No. Keep URL identity distinct from content versions and near-duplicate grouping. Caption or language changes may matter to search.
8. **How do you keep an endless site from consuming resources?** Bound URL depth, per-host discoveries, and query-pattern expansion. Apply limits and manually review valuable sites that hit them.

#### 3. Search Typeahead (Autocomplete)

**In simple words:** Prepare likely suggestions before users type. Then return the ones that match what they typed.
- **Problem Statement:** Provide real-time top-5 search completions as the user types, with latency `<50 ms` at 50,000 QPS.
- **Solution:**
  - **Prefix [Trie](#term-ranking) (a tree that shares common word beginnings) Structure:** Store search phrases in a Trie. To avoid traversing subtrees at runtime, pre-compute and store the **[Top-K](#term-ranking) search phrases directly inside each node**:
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
8. **How do you evaluate quality?** Check how often people pick a useful suggestion and finish a search. Measure wait time for short and long prefixes. Check smaller language groups too, not just the overall average.

#### 4. Distributed Rate Limiter

**In simple words:** Each request uses part of an allowance. Decide when to refill it and what happens if the check is down.
- **Problem Statement:** Protect later services from abuse by limiting users to `N` requests per minute across a distributed cluster of microservices.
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

**Failure drill.** Exercise same-millisecond arrivals and a promoted asynchronous replica. Unique IDs keep simultaneous admissions distinct; how far a copy is behind (replica lag) can still lose recent admissions. Do not describe replica promotion as enforcing a hard cap.

**Interview follow-ups**

1. **What happens at the exact window boundary?** Define the interval precisely. This example drops events at or before now minus the window, so those events no longer count.
2. **Why not use a fixed window?** It is cheap, but clients can consume one quota just before a boundary and another just after. Pick it only if that burst is acceptable.
3. **What if a request gets retried after a timeout?** Distinguish counting attempts from counting business operations. This script expects a unique attempt ID; deduplicating logical operations needs a separate policy and state.
4. **What if a Redis primary fails?** An in the background promoted replica may have lost admissions. If the product requires a strict quota even then, use a stronger authority or fail closed until safe.
5. **How do you divide a global quota?** Lease nonoverlapping budgets to regions for a hard cap or permit a documented overage. Plan for quota that sits unused in one region while another runs out.
6. **Can a hot tenant overload its limiter?** Yes. Bound work, place particularly hot keys on dedicated capacity, or lease small budgets to workers if the change in precision is acceptable.
7. **When should a failed limiter allow traffic?** Decide by risk. Low-risk browsing might use a conservative local fallback; sensitive writes may fail closed to protect their dependency.
8. **How should clients react to a rejection?** Return the appropriate 429 with usable retry guidance when known. Clients should back off and respect deadlines rather than retry in a tight loop.

<a id="distributed-cache"></a>

#### 5. Distributed Cache

**In simple words:** Keep popular copies near callers. Always ask the database for facts that matter at checkout.
- **Problem Statement:** Serve 200,000 lookups/s for a read-heavy product catalog; tolerate brief staleness on browsing, not on checkout. With a 95% hit rate, the store sees about 10,000 lookups/s before retries. A cold cache could expose it to all 200,000.
- **Design:** Expose `Get(key)`, `Set(key, value, ttl)`, and `Delete(key)`. Store durable state in the database, use cache-aside for browsing, and route keys with a versioned consistent-hash ring. Add a small local cache for exceptionally hot, safe-to-stale keys.
- **Writes and membership:** Commit a catalog update to the database and publish a versioned invalidation. A node joining or leaving changes only some assignments; warm frequently used keys gradually rather than migrating all cached entries. If duplicating hot keys, apply the same invalidation/version rule to all copies.
- **Failure path:** When several callers miss the same item, let them share one refill. Limit how many database reads run at once. If the cache fails, serve safe older values for a short time or turn some requests away. Monitor hit rate by keyspace, p99 latency, evictions, and origin QPS. Checkout always reads authoritative stock and price.

**Why this approach.** Cache expendable catalog values and keep product changes durable in the database. Consistent hashing reduces reassignment when membership changes.

**Other options**

| Option | Pros | Cons | When to pick it |
|---|---|---|---|
| Client-side consistent-hash cache | Low routing cost and bounded movement | Membership view can drift | Clients can use a controlled library |
| Proxy-routed cache | Centralizes routing and policy | Extra hop and proxy capacity | Many client stacks |

**Walk-through.** Hash the lookup key, read its owner, and combine an origin fill on a miss. On write, commit first and invalidate with a version. At 200,000 reads/s and 95% hits, origin traffic is about 10,000/s; cold cache traffic could be 20 times higher.

**Failure drill.** Restart owners of several popular keys. Limit fills across keys, not just duplicates for one key. Replay an earlier fill after a catalog change and verify it cannot replace the new version.

**Interview follow-ups**

1. **What if clients see different ring versions?** Allow bounded dual reads or treat the old owner as a miss during the transition. Reject stale refill versions so divergent routing cannot restore old values.
2. **Do you replicate every cache key?** Not necessarily for expendable data. Replicate hot or costly keys only where the origin load saved pays for the extra memory and invalidation cost.
3. **How do you keep prices safe?** Serve brief staleness on informational pages only. Checkout reads and confirms authoritative versions or requires a fresh quote.
4. **How do you choose TTLs?** Start from acceptable staleness and memory pressure. Add modest jitter to avoid synchronized expiry and explicitly invalidate urgent changes.
5. **What if an old read races with invalidation?** Attach versions to values and invalidations. Reject a fill older than the known invalidation, or have relevant callers validate their required version.
6. **How do you handle one large or hot tenant?** Set tenant quotas and item-size limits. Replicate or locally serve very hot values rather than assuming a ring distributes load within one key.
7. **Does more memory always improve performance?** No. If the miss pattern has no reuse, memory makes little difference. Measure hit rate by type and amount of work and compare origin load with baseline.
8. **How do you roll out a node replacement?** Add gradually, warm hot keys, and enforce a refill budget. Monitor origin load and stop the rollout if the primary store approaches saturation.
