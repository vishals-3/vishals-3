# Hi, I'm Vishal Srinivasan

Software engineer in the Bay Area, interested in backend, systems, and
AI infrastructure. This GitHub is where I build the systems behind
those roles from scratch – distributed caching, inference scheduling,
vector search, API gateways, columnar query execution, cluster
scheduling – and contribute to open source.

## Projects

- **[shardcache](https://github.com/vishals-3/shardcache)** – distributed
  cache in C++17: consistent hashing, quorum replication, WAL
  durability, read repair, failure-mode tests and benchmarks.
- **[inferloop](https://github.com/vishals-3/inferloop)** – LLM inference
  scheduler simulator: continuous batching, paged KV cache, prefix
  sharing, preemption; measured 1.7x throughput vs static batching.
- **[vecforge](https://github.com/vishals-3/vecforge)** – HNSW approximate
  nearest-neighbor search in header-only C++17: multi-layer graph,
  efSearch recall/latency tuning, cosine and L2 distances,
  filtered search and tombstone deletes, benchmarked against brute force.
- **[gateforge](https://github.com/vishals-3/gateforge)** – API gateway
  data-plane core in header-only C++17: routing trie, GCRA and
  hierarchical rate limiting, circuit breaker, retry budget, and
  power-of-two-choices load balancing.
- **[traceforge](https://github.com/vishals-3/traceforge)** – Gorilla-compressed
  time-series database core in header-only C++17: label index, chunk
  sealing, downsampling, retention, and Prometheus-style queries.
- **[kernlab](https://github.com/vishals-3/kernlab)** – OS internals in C++17 with
  multi-core scheduling, virtual memory/COW fork, and buddy allocation.
- **[streamforge](https://github.com/vishals-3/streamforge)** – exactly-once-ish
  event pipeline in Java 21 / Spring Boot: Kafka and PostgreSQL
  transactional outbox, idempotent consumers, DLQ/replay.
- **[lsmforge](https://github.com/vishals-3/lsmforge)** – LSM-tree storage
  engine in C++17: WAL, MVCC memtable, SSTables, bloom filters,
  compaction.
- **[raftforge](https://github.com/vishals-3/raftforge)** – Raft consensus
  with a linearizable key-value store in Python.
- **[queryforge](https://github.com/vishals-3/queryforge)** – vectorized
  columnar SQL query engine in header-only C++17: dictionary-encoded
  strings, selection vectors, hash join/aggregation, predicate
  pushdown, EXPLAIN.
- **[schedforge](https://github.com/vishals-3/schedforge)** – deterministic
  cluster-scheduler simulator in dependency-free Python: DRF fairness,
  gang scheduling, backfill, priority preemption, quotas, anti-affinity,
  node-failure rescheduling.
- **[logforge](https://github.com/vishals-3/logforge)** – partitioned,
  replicated append-only log broker core in dependency-free Python:
  ISR/high-watermark replication, leader failover, idempotent producers,
  consumer groups, compaction and retention.
- **[searchforge](https://github.com/vishals-3/searchforge)** – inverted-index
  search core in header-only C++17: segments, tombstones and merge,
  BM25 ranking, positional phrase queries, delta+varint posting
  compression.
- **[flowforge](https://github.com/vishals-3/flowforge)** – durable
  workflow execution engine in dependency-free Python: event-sourced
  history, deterministic replay, activities with retries, durable timers,
  signals, cancellation, and versioning.
- **[blobforge](https://github.com/vishals-3/blobforge)** – content-addressed
  object storage core in dependency-free Python: gear-hash CDC,
  SHA-256 deduplication, Reed-Solomon erasure coding over GF(256),
  scrub/repair, versioning, range reads, multipart, mark-sweep GC.
- **[syncforge](https://github.com/vishals-3/syncforge)** – CRDT
  document-sync core in dependency-free Python: MV/LWW registers,
  PN-counter, add-wins OR-set, RGA collaborative text, hybrid logical
  clocks, causal delivery, delta anti-entropy, tombstone GC.
- **[windowforge](https://github.com/vishals-3/windowforge)** – event-time
    stream-processing core in dependency-free Python: watermarks,
    tumbling/sliding/session windows, triggers, late data, checkpointing,
    interval join.
- **[authforge](https://github.com/vishals-3/authforge)** – OAuth 2.1 /
  OIDC-style authorization-server core in dependency-free Python: PKCE,
  refresh rotation with reuse detection, JWT key rotation, TOTP MFA,
  RBAC policy.
- **[buildforge](https://github.com/vishals-3/buildforge)** – incremental
  build engine core in dependency-free Python: content-addressed action
  keys, early cutoff, shareable action cache, dynamic depfile
  dependencies, failure isolation, rebuild explanations, deterministic
  parallel scheduling with critical-path analysis.

## Skills

C++ · Python · TypeScript · React · Node.js · Go · Java · SQL ·
Kubernetes · Docker · PostgreSQL · Redis · Kafka

## Elsewhere

- LinkedIn: https://www.linkedin.com/in/vishal-s-650117246
