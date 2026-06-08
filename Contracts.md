# Contracts & API Reference

## Overview

All module capabilities are defined by **versioned contracts**. MuxCore uses a two-layer contract architecture:

1. **Fabric contracts** — in `core/pkg/contracts/`. These define the platform infrastructure: module lifecycle, event bus, service registry, storage orchestration, auth sessions, cluster membership. 55 interfaces in 33 files.

2. **Domain contracts** — in 17 independent versioned repos under `github.com/Muxcore-Media/contracts-*`. These define media-specific concepts: download tasks, indexer queries, playback sessions, transcode profiles, media objects, metadata, artwork, notifications, quality profiles, etc.

Core imports NONE of the domain contract repos. Modules import what they need.

---

## Fabric Contracts (in core)

These are the only contracts that live in `github.com/Muxcore-Media/core/pkg/contracts/`.

### Module (module.go)

```go
type ModuleKind = string  // core has no taxonomy
type Module interface {
    Info() ModuleInfo
    Init(ctx context.Context) error
    Start(ctx context.Context) error
    Stop(ctx context.Context) error
    Health(ctx context.Context) error
}
type ModuleInfo struct {
    ID           string
    Name         string
    Version      string
    Kinds        []string
    Description  string
    Author       string
    Capabilities []string
    Contracts    []ContractDeclaration
    DependsOn    []string              // module IDs this module requires initialized first
}
type ContractDeclaration struct {
    Repo      string
    Version   string
    Interface string
}
```

Every module implements this. Core performs NO interface validation — consumer modules, contract repos, and the marketplace handle compatibility.

### ServiceRegistry (module.go)

```go
type ServiceRegistry interface {
    FindByKind(kind string) []ModuleEntry
    FindByCapability(cap string) []ModuleEntry
    SupportsCapability(moduleID, cap string) bool
    Resolve(id string) (ModuleEntry, error)
    ListAll() []ModuleEntry
}
```

No `RegisterMediaSchema`, `MediaSchema`, or `MediaSchemas` — media schemas are managed by `contracts-media`.

### ModuleDeps (module.go)

```go
type ModuleDeps struct {
    Registry   ServiceRegistry
    EventBus   EventBus
    Routes     RouteRegistrar
    Cluster    Cluster
    Storage    StorageOrchestrator
    WorkerPool WorkerPool
    Audit      AuditLogger
    Mesh       ModuleMeshClient
}
```

NOT pre-wired: `SecretsProvider`, `DatabaseProvider`, `CacheProvider`, `CacheLayer`, `MetricsProvider`, `NotificationProvider`, `TracingProvider`, `CircuitBreaker`, `ConfigWatcher`, `DeadLetterProvider`, `CallPolicyProvider`, `IdentityProvider`, `StructuredLogger`, `RetryProvider`, `IdempotencyProvider`, `FeatureFlagProvider`, `SerializationProvider`, `EncryptionProvider`, `DistributedLockProvider`, `DataRedactionProvider`, `EventStore`. Discovered via `Registry.FindByCapability()`.

### EventBus (events.go)

Core defines only infrastructure events: module-lifecycle (`module.registered`, `module.unregistered`, `module.degraded`), cluster membership (`cluster.node.joined`, `cluster.node.left`, `cluster.node.degraded`, `cluster.leader.changed`), and storage (`storage.tier.transition`, `StorageEventType`). All other event types are in domain contract repos.

### Storage (storage.go)

`StorageOrchestrator` — high-level storage with `Get`, `Put`, `Delete`, `Move`, `Exists`, `Stat`, `List`, `Stream`, `CapabilityCheck`, `ProviderCount`. `StorageProvider` — base blob storage. Capability interfaces: `Streamable`, `Seekable`, `Watchable`, `AtomicMovable`, `Hardlinkable`, `TieredProvider`.

### Auth (auth.go)

`AuthProvider`, `Authorizer`.

### Scheduler (scheduler.go)

`Scheduler` with `SchedulerTask` (includes `Extra map[string]any`).

### Cache (cache.go)

`CacheProvider` with `Get`, `Set`, `Delete`, `Exists`, `Incr`, `CompareAndSwap`, `Lock`/`LockHandle`, `Publish`, `Subscribe`. `CacheLayer` for storage read-through caching.

### Other fabric contracts

`Cluster`, `WorkerPool`/`Executor`, `DatabaseProvider`, `AuditLogger`, `RateLimiterProvider`, `SecretsProvider`, `MetricsProvider`, `HealthMonitor`, `BackupProvider`/`Backupable`, `SettingsProvider`, `ModuleMeshClient`/`MeshHandler`.

### Tracing (tracing.go)

`TracingProvider` + `Span` — provider-agnostic distributed tracing. Not tied to OpenTelemetry; backend is swappable. StartSpan/SetAttribute/SetStatus/End.

### Resilience (circuitbreaker.go)

`CircuitBreaker` — Closed/Open/HalfOpen states. `Execute()` wraps calls; `State()` queries. Protects downstream modules from cascading failures.

### Configuration (configwatch.go)

`ConfigWatcher` — subscribe to capability changes. `OnChange()` fires when modules matching a capability are added or removed.

### Events (deadletter.go)

`DeadLetterProvider` — `Store`, `Replay`, `Discard` for failed event deliveries. Prevents silent data loss in critical event handlers.

### Security (callpolicy.go)

`CallPolicyProvider` — inter-module access control. `AllowCall(caller, target, method)` checked by mesh client before dispatch. `WithCallerID()` / `CallerIDFromContext()` for identity propagation.

### Identity (identity.go)

`IdentityProvider` — extracts caller identity from context. Returns `Identity{ID, Kind, Roles, Claims, Extra}`. Provider-agnostic: works identically with JWT validation, API key lookup, mTLS cert extraction, or future protocols. If no provider registered, callers are anonymous.

### Logging (logger.go)

`StructuredLogger` — leveled structured logging (debug/info/warn/error). General-purpose logger distinct from `AuditLogger`. Provider-agnostic: swappable backend (slog, zap, zerolog, or future standard). No-ops when unregistered.

### Retry (retry.go)

`RetryProvider` — retry with configurable backoff, jitter, and max attempts. `RetryPolicy` struct carries `MaxAttempts`, `InitialDelay`, `MaxDelay`, `BackoffFactor`, `Jitter`, `Extra`. Complementary to `CircuitBreaker`: Retry handles transient failures, CircuitBreaker prevents cascading failures. No-ops (single attempt) when unregistered.

### Idempotency (idempotency.go)

`IdempotencyProvider` — `Store(key, result, ttl)` records request keys with cached results. `Exists(key)` checks for duplicates. `Result(key)` retrieves cached responses. Pairs with `RetryProvider` for safe retries in distributed systems. Provider-agnostic (in-memory, Redis, database). No-ops (always new) when unregistered.

### Feature Flags (featureflag.go)

`FeatureFlagProvider` — `IsEnabled(ctx, flag, default)` for boolean flags and kill switches. `GetVariant(ctx, flag, default)` for multivariate A/B testing. Provider-agnostic (config file, LaunchDarkly, database, or future service). Falls back to `defaultValue` when unregistered.

### Serialization (serialization.go)

`SerializationProvider` — `Marshal(contentType, v)` and `Unmarshal(contentType, data, v)` with content-type negotiation. `SupportedTypes()` for format discovery. Provider-agnostic: modules produce/consume JSON, protobuf, msgpack without knowing the wire format. Modules handle serialization themselves when unregistered.

### Encryption (encryption.go)

`EncryptionProvider` — envelope encryption with `Encrypt(plaintext)` producing self-describing ciphertext. `Decrypt(ciphertext)` reads key metadata to select the correct key post-rotation. `RotateKey()` for key rotation without re-encrypting existing data. Provider-agnostic (AES-GCM, AWS KMS, GCP KMS, Vault transit). Modules handle encryption themselves when unregistered.

### Coordination (distributedlock.go)

`DistributedLockProvider` — standalone distributed locking decoupled from `CacheProvider.Lock`. `Acquire(key, ttl)` returns `DistributedLockHandle` with `Unlock()` and `Renew(ttl)`. Non-blocking — returns `ErrLockHeld` if key is taken; compose with `RetryProvider` for blocking. Provider-agnostic (Redis, etcd, Consul, Postgres advisory locks).

### Security (dataredaction.go)

`DataRedactionProvider` — `Redact(data, rules)` returns a new map with sensitive values replaced by redacted placeholders. Call before logging or audit to prevent PII leakage. Rules are provider-specific (field-name matching, regex, path expressions, category tags). Provider-agnostic (regex engine, field allowlist, external DLP service). No-op when unregistered.

### Events (eventstore.go)

`EventStore` — durable append-only event log for event sourcing. `Append(stream, events)` writes atomically with sequence numbers. `Read(stream, fromSeq, limit)` for historical replay. `Subscribe(stream, fromSeq)` for live tailing. `Streams()` for discovery. Distinct from `EventBus` (pub/sub) — EventStore is for state reconstruction via replay. Provider-agnostic (PostgreSQL, Kafka, NATS JetStream, in-memory).

---

## Domain Contracts (in contract repos)

| Repo | Key Types |
|------|-----------|
| `contracts-media` | `MediaType`, `MediaObject`, `MediaFilter`, `MediaLibrary` |
| `contracts-downloader` | `DownloadTask`, `Downloader`, `DownloadRouter` |
| `contracts-playback` | `PlaybackSession`, `Playback`, `StreamSource`, `StreamOptions` |
| `contracts-indexer` | `IndexerResult`, `SearchQuery`, `Indexer`, `IndexerAggregator` |
| `contracts-transcoder` | `TranscodeProfile` (with `Extra`), `TranscodeJob`, `Transcoder` |
| `contracts-workflow` | `WorkflowDefinition`, `WorkflowEngine` |
| `contracts-metadata` | `MetadataResult`, `MetadataProvider` |
| `contracts-artwork` | `ArtworkCandidate`, `ArtworkProvider` |
| `contracts-content` | `ContentCandidate`, `SupplementaryContentProvider` |
| `contracts-discovery` | `DiscoveryItem`, `MediaDiscovery` |
| `contracts-quality` | `QualityProfile`, `ReleaseDecider`, `FormatMatcher` |
| `contracts-mediainfo` | `MediaInfo`, `MediaInfoProvider` |
| `contracts-resolver` | `ResolveResult`, `MediaResolver` |
| `contracts-notification` | `Notification`, `NotificationProvider` |
| `contracts-importlist` | `ImportListItem`, `ImportListProvider` |
| `contracts-tag` | `Tag`, `TagProvider` |
| `contracts-filewatcher` | `FileEvent`, `FileWatcher` |

### Using a Domain Contract

```go
import (
    "github.com/Muxcore-Media/core/pkg/contracts"
    dl "github.com/Muxcore-Media/contracts-downloader"
)

entries := reg.FindByKind("downloader")
for _, e := range entries {
    if d, ok := e.Module.(dl.Downloader); ok {
        d.Add(ctx, dl.DownloadTask{
            MagnetURI: "magnet:?...",
            Extra: map[string]any{"priority": "high"},
        })
    }
}
```

- Core provides `reg.FindByKind()` and `ModuleEntry.Module` for type assertion
- Domain types (`dl.Downloader`, `dl.DownloadTask`) from the contract repo
- `Extra` carries module-specific context
- Core never imports `contracts-downloader`
