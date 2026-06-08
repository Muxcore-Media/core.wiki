# Module Types

Core defines no module kind taxonomy. The kind strings below are **conventions** used by the contract repos and marketplace. Modules may define additional kinds. Consumers find modules by kind string.

---

## 1. Auth Modules

**Authenticate users and manage sessions.**

### Contract
`contracts.AuthProvider` (fabric — in core)

### Examples
- **Local accounts** — Email/password with TOTP 2FA
- **OAuth/OIDC** — Authentik, Authelia, Keycloak, Google, GitHub
- **LDAP/AD** — Enterprise directory integration
- **Plex Auth** — Reuse existing Plex credentials
- **API tokens** — Scoped, revocable programmatic access

---

## 2. Downloader Modules

**Acquire content from any source.**

### Contract
`github.com/Muxcore-Media/contracts-downloader` — `Downloader`, `DownloadTask` (with `Extra map[string]any` for HTTP URLs, streaming params, etc.)

### Examples
- **Torrent engines** — qBittorrent, Transmission, Deluge, rTorrent
- **Usenet bridges** — SABnzbd, NZBGet
- **Debrid services** — Real-Debrid, AllDebrid
- **Direct HTTP** — S3 presigned URLs, CDN downloads
- **Streaming sources** — Apple Music, Spotify (via `Extra` field for API keys, track IDs, streaming mode)

---

## 3. Indexer Modules

**Search content indexes.**

### Contract
`github.com/Muxcore-Media/contracts-indexer` — `Indexer`, `SearchQuery`

### Examples
- **Jackett/Prowlarr** — Torznab/Newznab API aggregators
- **Native Usenet indexers** — Direct NZBGeek, NZBPlanet
- **Private trackers** — Custom API integrations
- **Streaming catalogs** — Apple Music, Spotify search APIs

---

## 4. Media Manager Modules

**Manage media libraries. One platform, all media types.**

### Contract
`github.com/Muxcore-Media/contracts-media` — `MediaLibrary`, `MediaObject`, `MediaFilter` (with `Extra map[string]any` for type-specific filters)

### Examples
- **Movies** — Radarr replacement
- **TV Shows** — Sonarr replacement
- **Music** — Lidarr replacement with album/artist/track hierarchy
- **Books / Audiobooks** — Readarr replacement
- **Manga / Comics** — ComicRack/Mylar replacement
- **Anime** — Specialized anime metadata and grouping

---

## 5. Playback Modules

**Serve, stream, and track media playback.**

### Contract
`github.com/Muxcore-Media/contracts-playback` — `Playback`, `StreamSource`, `StreamOptions`, `StreamResult`

### Examples
- **Media servers** — Jellyfin, Plex, Emby connectors
- **Direct streaming** — Apple Music, Spotify, Tidal native providers
- **Streaming proxy** — HLS/DASH transcoding on-the-fly
- **DLNA** — Local network casting
- **Watch state sync** — Cross-device playback position

---

## 6. Processor Modules

**Transform and analyze media.**

### Contract
`github.com/Muxcore-Media/contracts-transcoder` — `Transcoder`, `TranscodeProfile` (with `Extra` for audio-only profiles)

### Examples
- **Transcoding** — FFmpeg-based, GPU-accelerated
- **Media Analysis** — Codec detection, bitrate analysis, quality scoring
- **Thumbnail Generation** — Scene detection, sprite sheets
- **Content Tagging** — Classification, NSFW detection, genre prediction
- **Intro/Outro Detection** — Chapter marker generation

---

## 7. Workflow Modules

**Define end-to-end pipelines.**

### Contract
`github.com/Muxcore-Media/contracts-workflow` — `WorkflowEngine`

### Example Pipeline
```
Request -> Metadata -> Search -> Download -> Verify -> Extract -> Analyze -> Transcode -> Content Fetch -> Import -> Notify
```

---

## 8. Storage Modules

**Abstract all filesystem and object storage.**

### Contract
`contracts.StorageProvider` (fabric — in core). Capability interfaces: `Streamable`, `Seekable`, `Watchable`, `AtomicMovable`, `Hardlinkable`, `TieredProvider`.

### Examples
- **Local FS** — Direct disk access
- **RAM FS** — In-memory storage for streaming caches
- **SMB/NFS** — Network shares
- **S3 / MinIO / R2** — Object storage
- **Ceph / GlusterFS** — Distributed storage
- **Overlay providers** — Caching, encryption, compression, replication

---

## 9. UI Modules

**User interfaces and dashboards.**

### Contract
`contracts.RouteRegistrar` (fabric — in core)

### Examples
- **Admin UI** — HTMX + Go templates + Tailwind CSS
- **Media Browser** — SvelteKit-based media exploration

---

## 10. API Modules

**API endpoints beyond core /health.**

### Contract
`contracts.RouteRegistrar` (fabric — in core)

---

## 11. Event Bus Modules

**Distributed messaging backends.**

### Contract
`contracts.EventBus` (fabric — in core)

### Examples
- **NATS** — Clustered pub/sub with JetStream
- **Kafka** — High-throughput event streaming
- **RabbitMQ** — AMQP-based messaging

---

## 12. Scheduler Modules

**Task scheduling and execution.**

### Contract
`contracts.Scheduler` (fabric — in core), `SchedulerTask` with `Extra map[string]any`

---

## 13. Infrastructure Modules

**Platform services discovered via `FindByCapability()`.**

| Interface | Capability | Discovery |
|-----------|-----------|-----------|
| `SecretsProvider` | `"secrets"` | `FindByCapability("secrets")` |
| `DatabaseProvider` | `"database"` | `FindByCapability("database")` |
| `CacheProvider` | `"cache"` | `FindByCapability("cache")` |
| `CacheLayer` | `"cache.local"` | `FindByCapability("cache.local")` |
| `MetricsProvider` | `"metrics"` | `FindByCapability("metrics")` |
| `NotificationProvider` | `"notification.*"` | `FindByCapability("notification.discord")` |
| `ImportListProvider` | `"importlist.*"` | `FindByCapability("importlist.trakt")` |
| `MediaInfoProvider` | `"mediainfo.*"` | `FindByCapability("mediainfo.ffprobe")` |
| `FileWatcher` | `"filewatcher.*"` | `FindByCapability("filewatcher.inotify")` |
| `HealthMonitor` | — | Picked up automatically by core |
| `RateLimiterProvider` | — | Picked up automatically by core |
| `AuditLogger` | — | Injected via `ModuleDeps.Audit` |
| `Cluster` | — | Injected via `ModuleDeps.Cluster` |
| `TracingProvider` | `"tracing"` | `FindByCapability("tracing")` |
| `CircuitBreaker` | `"circuitbreaker"` | `FindByCapability("circuitbreaker")` |
| `ConfigWatcher` | `"config.watcher"` | `FindByCapability("config.watcher")` |
| `DeadLetterProvider` | `"deadletter"` | `FindByCapability("deadletter")` |
| `CallPolicyProvider` | `"call.policy"` | `FindByCapability("call.policy")` |
| `IdentityProvider` | `"identity"` | `FindByCapability("identity")` |
| `StructuredLogger` | `"logging"` | `FindByCapability("logging")` |
| `RetryProvider` | `"retry"` | `FindByCapability("retry")` |
| `IdempotencyProvider` | `"idempotency"` | `FindByCapability("idempotency")` |
| `FeatureFlagProvider` | `"feature.flags"` | `FindByCapability("feature.flags")` |
| `SerializationProvider` | `"serialization"` | `FindByCapability("serialization")` |
| `EncryptionProvider` | `"encryption"` | `FindByCapability("encryption")` |
| `DistributedLockProvider` | `"distributed.lock"` | `FindByCapability("distributed.lock")` |
| `DataRedactionProvider` | `"data.redaction"` | `FindByCapability("data.redaction")` |
| `EventStore` | `"event.store"` | `FindByCapability("event.store")` |
| `Authorizer` | — | Core picks up automatically |
| `WorkerPool` | — | Injected via `ModuleDeps.WorkerPool` |
---

## 14. Tracing Modules

**Export distributed traces to observability backends.**

### Contract
`contracts.TracingProvider` + `contracts.Span` (fabric — in core)

Provider-agnostic — modules create spans through the contract; the backend is swappable (OpenTelemetry, Jaeger, Zipkin, or future protocols). If no provider registered, spans are no-ops.

### Examples
- **OpenTelemetry** — OTLP export to Jaeger, Grafana Tempo, Honeycomb
- **Zipkin** — Legacy Zipkin-compatible tracing
- **Datadog APM** — Proprietary APM integration

---

## 15. Resilience Modules

**Protect the platform from cascading failures.**

### Contract
`contracts.CircuitBreaker` (fabric — in core)

Closed/Open/HalfOpen states. Modules wrap `Mesh.Call()` in `Execute()` to gain circuit breaking without implementing it themselves.

---

## 16. Configuration Watch Modules

**Notify modules of runtime infrastructure changes.**

### Contract
`contracts.ConfigWatcher` (fabric — in core)

Modules subscribe by capability string. When a new module registers or disappears, handlers fire. Replaces polling with event-driven re-discovery.

---

## 17. Dead Letter Modules

**Store and replay failed events.**

### Contract
`contracts.DeadLetterProvider` (fabric — in core)

`Store` records failed deliveries. `Replay` re-processes them. `Discard` removes resolved entries. Prevents silent data loss in critical event pipelines.

---

## 18. Call Policy Modules

**Enforce inter-module access control.**

### Contract
`contracts.CallPolicyProvider` (fabric — in core)

`AllowCall(caller, target, method)` checked by the mesh client before every cross-module call. Modules set their identity via `contracts.WithCallerID(ctx, "my-id")`. If no policy module registered, open mode.

---

## 19. Identity Modules

**Extract caller identity from authentication context.**

### Contract
`contracts.IdentityProvider` (fabric — in core)

`ExtractIdentity(ctx)` returns `Identity{ID, Kind, Roles, Claims, Extra}`. Provider-agnostic: works with JWT validation, API key lookup, mTLS cert extraction, or future protocols. If no provider registered, callers are anonymous — modules apply their own default access policy.

### Examples
- **JWT Validator** — validates RS256/ES256 tokens, extracts claims
- **API Key Lookup** — validates keys against database or external service
- **mTLS Extractor** — reads certificate Subject CN as identity
- **OAuth2 Proxy** — validates OAuth2 tokens via introspection endpoint

---

## 20. Logging Modules

**Provide leveled, structured logging for all modules.**

### Contract
`contracts.StructuredLogger` (fabric — in core)

General-purpose logger with debug/info/warn/error levels and structured fields. Distinct from `AuditLogger` which handles security-relevant audit events. Provider-agnostic: swappable backend (slog, zap, zerolog, or future standard). No-ops when unregistered.

### Examples
- **slog Adapter** — wraps Go standard library `log/slog`
- **zap Adapter** — high-performance structured logging via Uber zap
- **Loki Exporter** — ships structured logs directly to Grafana Loki
- **File Logger** — writes JSON lines to disk for log rotation

---

## 21. Retry Modules

**Execute operations with configurable retry policies.**

### Contract
`contracts.RetryProvider` (fabric — in core)

`Execute(ctx, policy, fn)` runs fn with exponential backoff, jitter, and max attempts. Policy struct: `MaxAttempts`, `InitialDelay`, `MaxDelay`, `BackoffFactor`, `Jitter`. Complementary to `CircuitBreaker`: retry handles transient failures, circuit breaker prevents cascading failures.

### Examples
- **Exponential Backoff** — standard exponential with configurable factors
- **Fixed Delay** — constant interval retries for rate-limited APIs
- **Adaptive Retry** — adjusts backoff based on error type or response headers

---

## 22. Idempotency Modules

**Prevent duplicate processing of requests.**

### Contract
`contracts.IdempotencyProvider` (fabric — in core)

`Store(key, result, ttl)` records a processed request. `Exists(key)` checks for duplicates. `Result(key)` retrieves cached responses. Pairs with `RetryProvider` for safe retries. Provider-agnostic (in-memory, Redis, database). No-ops when unregistered.

### Examples
- **Redis Idempotency** — TTL-based key storage in Redis
- **In-Memory** — local map for single-node deployments
- **Database** — persistent idempotency table for auditability

---

## 23. Feature Flag Modules

**Control feature rollout with flags and variants.**

### Contract
`contracts.FeatureFlagProvider` (fabric — in core)

`IsEnabled(ctx, flag, default)` for boolean flags. `GetVariant(ctx, flag, default)` for A/B testing. Context carries identity for percentage-based rollouts. Provider-agnostic (config file, LaunchDarkly, database, or future service). Falls back to defaultValue when unregistered.

### Examples
- **Config File** — YAML/JSON file with flag definitions
- **LaunchDarkly** — SaaS feature management with targeting
- **Database Backed** — flags stored in a database table with caching

---

## 24. Serialization Modules

**Handle content-type negotiation for inter-module data.**

### Contract
`contracts.SerializationProvider` (fabric — in core)

`Marshal(contentType, v)` and `Unmarshal(contentType, data, v)` with format negotiation. `SupportedTypes()` for discovery. Provider-agnostic: modules produce/consume JSON, protobuf, msgpack without knowing the wire format.

### Examples
- **JSON + Protobuf** — supports the two most common wire formats
- **Multi-Format** — JSON, protobuf, msgpack, YAML, XML
- **Schema Registry** — validates against schemas during marshal/unmarshal

---

## 25. Encryption Modules

**Handle envelope encryption for data at rest.**

### Contract
`contracts.EncryptionProvider` (fabric — in core)

`Encrypt(plaintext)` produces self-describing ciphertext with key metadata. `Decrypt(ciphertext)` reads metadata to select the correct key. `RotateKey()` enables key rotation without re-encrypting existing data. Provider-agnostic (AES-GCM, AWS KMS, GCP KMS, Vault transit).

### Examples
- **AES-GCM Local** — simple symmetric encryption with static keys
- **AWS KMS** — envelope encryption backed by AWS Key Management Service
- **GCP KMS** — envelope encryption backed by Google Cloud KMS
- **Vault Transit** — encryption-as-a-service via HashiCorp Vault

---

## 26. Distributed Lock Modules

**Provide standalone distributed locking.**

### Contract
`contracts.DistributedLockProvider` (fabric — in core)

`Acquire(key, ttl)` returns `DistributedLockHandle` with `Unlock()` and `Renew(ttl)`. Non-blocking — returns `ErrLockHeld` if key is taken; compose with `RetryProvider.Execute` for blocking semantics. Provider-agnostic (Redis, etcd, Consul, Postgres advisory locks). Decoupled from `CacheProvider.Lock` — modules that need coordination without caching use this.

### Examples
- **Redis Lock** — SET NX with TTL, Lua-based release with ownership check
- **etcd Lock** — lease-based locking with automatic expiry
- **Consul Lock** — session-based locking with health-check fencing
- **Postgres Advisory** — pg_advisory_lock for database-native coordination

---

## 27. Data Redaction Modules

**Redact sensitive data before logging or storage.**

### Contract
`contracts.DataRedactionProvider` (fabric — in core)

`Redact(data, rules)` returns a new map with sensitive values replaced by placeholders. Rules are provider-specific identifiers (field names like `"email"`, path expressions like `"user.address"`, regex patterns, or category tags like `"pii"`). Provider-agnostic (regex engine, field allowlist, external DLP service). No-op when unregistered.

### Examples
- **Field-Name Redactor** — matches keys like "email", "password", "token"
- **Regex Redactor** — matches patterns like credit card numbers, SSNs
- **Path Redactor** — matches nested paths like "user.personal.email"
- **DLP Service** — delegates to external data loss prevention API

---

## 28. Event Store Modules

**Provide durable, append-only event logs for event sourcing.**

### Contract
`contracts.EventStore` (fabric — in core)

`Append(stream, events)` writes atomically with monotonic sequence numbers. `Read(stream, fromSeq, limit)` for historical replay. `Subscribe(stream, fromSeq)` for live tailing. `Streams()` lists known streams. Distinct from `EventBus` (pub/sub) — EventStore is the source of truth; state is reconstructed by replaying events in order.

### Examples
- **PostgreSQL** — events table with stream+sequence indexing
- **Kafka** — topic-per-stream with offset-based positioning
- **NATS JetStream** — stream-per-aggregate with sequence tracking
- **In-Memory** — append-only slice for testing and single-node use
