# Module System

**Everything in MuxCore is a module.** Downloading, indexing, playback, transcoding, storage, notifications — every feature is a pluggable module behind a standard interface. This page explains how modules work, how they find each other, and every type of module you can add.

---

## What Is a Module?

A module is a Go package that:

1. Implements a standard lifecycle (Init, Start, Stop, Health)
2. Declares its role, capabilities, and which contracts it implements
3. Registers itself with the platform at startup
4. Can be discovered by other modules at runtime

Think of a module like an app on your phone. Each one does something specific — a downloader, a media manager, a notification sender. But unlike phone apps, modules can see each other and work together automatically.

---

## Module Lifecycle

Every module goes through the same lifecycle:

```
Register → Init → Start → Running → Stopping → Stopped
                            ↓
                         Degraded
```

| State | What it means |
|-------|--------------|
| **Registered** | Module has declared itself to the platform |
| **Starting** | Module is being initialized |
| **Running** | Module is active and working |
| **Degraded** | Module is running but with reduced capability |
| **Stopping** | Module is shutting down |
| **Stopped** | Module has cleanly shut down |

A module becomes **Degraded** when it depends on another module that isn't available. For example, if a media manager needs a database module and none is registered, it starts in degraded state.

---

## How Modules Register

Modules register themselves automatically when the program starts:

```go
package mymodule

import "github.com/Muxcore-Media/core/pkg/contracts"

func init() {
    contracts.Register(func(fabric contracts.Fabric) contracts.Module {
        return NewModule(fabric.EventBus, fabric.Registry, fabric.Storage)
    })
}
```

The `init()` function runs at program startup. The `Fabric` struct carries all the platform services the module needs. This is compile-time registration — no runtime discovery needed for the module itself.

---

## The Fabric — What Every Module Gets

When a module registers, it receives a `Fabric` struct with eight platform services:

| Service | Interface | What it does |
|---------|-----------|-------------|
| `Registry` | `Registry` | Find other modules by role or capability |
| `EventBus` | `EventBus` | Publish and subscribe to events |
| `Routes` | `RouteRegistrar` | Register HTTP handlers |
| `Cluster` | `Cluster` | Cluster membership (nil if standalone) |
| `Storage` | `StorageOrchestrator` | Store and retrieve files by ID |
| `WorkerPool` | `WorkerPool` | Schedule tasks across machines |
| `Audit` | `AuditLogger` | Record security-relevant actions |
| `Mesh` | `ModuleMeshClient` | Call other modules directly |

These eight are the loom — the fixed set of services core provides. Everything else modules discover at runtime.

---

## Finding Other Modules

Modules discover each other through the Registry. There are three ways to find a module:

### By Role (broad)

```go
// Find all downloaders
entries := fabric.Registry.FindByRole("downloader")
```

Roles are just strings — there's no fixed list. A module can declare any roles it wants.

### By Capability (specific)

```go
// Find modules that provide secrets
entries := fabric.Registry.FindByCapability("secrets")

// Find a specific cache implementation
entries := fabric.Registry.FindByCapability("cache.local")
```

Capabilities are fine-grained tags that describe what a module can do.

### By ID (direct)

```go
entry, err := fabric.Registry.Resolve("downloader-qbittorrent")
```

---

## Services Discovered at Runtime

The Fabric struct carries eight services. Everything else — two dozen more service types — modules discover at runtime. This is how core stays small while supporting unlimited functionality.

### How Discovery Works

```go
// A module needs a secrets provider
entries := fabric.Registry.FindByCapability("secrets")
if len(entries) > 0 {
    secrets := entries[0].Module.(contracts.SecretsProvider)
    apiKey, _ := secrets.Get(ctx, "my_api_key")
}
```

If no module provides the capability, the module handles it gracefully — using a default, falling back to a simpler mode, or logging a warning. This means every service is optional.

### Complete Service Discovery Table

| Service | Capability String | Interface | What It Provides |
|---------|------------------|-----------|-----------------|
| Secrets | `"secrets"` | `SecretsProvider` | API keys, passwords, tokens |
| Database | `"database"` | `DatabaseProvider` | Persistent storage (SQLite, Postgres) |
| Cache | `"cache"` | `CacheProvider` | Ephemeral state, locks, pub/sub |
| Cache Layer | `"cache.local"` | `CacheLayer` | Read-through storage caching |
| Metrics | `"metrics"` | `MetricsProvider` | Counters, gauges, histograms |
| Tracing | `"tracing"` | `TracingProvider` | Distributed request tracing |
| Circuit Breaker | `"circuitbreaker"` | `CircuitBreaker` | Fail-fast protection between modules |
| Config Watcher | `"config.watcher"` | `ConfigWatcher` | Runtime service change notifications |
| Dead Letter | `"deadletter"` | `DeadLetterProvider` | Store and replay failed events |
| Call Policy | `"call.policy"` | `CallPolicyProvider` | Inter-module access control |
| Identity | `"identity"` | `IdentityProvider` | Extract caller identity from context |
| Logging | `"logging"` | `StructuredLogger` | Structured, leveled logging |
| Retry | `"retry"` | `RetryProvider` | Retry with backoff and jitter |
| Idempotency | `"idempotency"` | `IdempotencyProvider` | Prevent duplicate processing |
| Feature Flags | `"feature.flags"` | `FeatureFlagProvider` | Gradual rollouts, kill switches |
| Serialization | `"serialization"` | `SerializationProvider` | Content-type negotiation |
| Encryption | `"encryption"` | `EncryptionProvider` | Envelope encryption for data at rest |
| Distributed Lock | `"distributed.lock"` | `DistributedLockProvider` | Coordination across machines |
| Data Redaction | `"data.redaction"` | `DataRedactionProvider` | Strip PII before logging |
| Event Store | `"event.store"` | `EventStore` | Durable append-only event log |

---

## Types of Modules

Modules are organized by what they do. Here are all the categories:

### Core Infrastructure

These modules provide platform-level services that other modules depend on.

| Module Type | Role | Contract |
|-------------|------|----------|
| **Auth Provider** | `"auth"` | `AuthProvider` — authenticate users, validate tokens |
| **Authorizer** | — | `Authorizer` — check permissions (auto-detected) |
| **Rate Limiter** | — | `RateLimiterProvider` — throttle API requests (auto-detected) |
| **Health Monitor** | — | `HealthMonitor` — periodic module health checks (auto-detected) |
| **Cluster** | — | `Cluster` — node membership, leader election (auto-detected) |
| **Worker Pool** | — | `WorkerPool` — distributed task scheduling (auto-detected) |
| **Audit Logger** | — | `AuditLogger` — record all security-relevant actions (auto-detected) |
| **Call Policy** | — | `CallPolicyProvider` — inter-module access control (auto-detected) |

### Media Capabilities

These are the modules users interact with — the features you'd find in separate *arr programs.

| Module Type | Role | Domain Contract Repo |
|-------------|------|---------------------|
| **Downloader** | `"downloader"` | `contracts-downloader` |
| **Indexer** | `"indexer"` | `contracts-indexer` |
| **Media Manager** | `"media_manager"` | `contracts-media` |
| **Playback Provider** | `"playback"` | `contracts-playback` |
| **Transcoder** | `"transcoder"` | `contracts-transcoder` |
| **Metadata Provider** | `"metadata"` | `contracts-metadata` |
| **Artwork Provider** | `"artwork"` | `contracts-artwork` |
| **Content Provider** | `"content"` | `contracts-content` |
| **Discovery Provider** | `"discovery"` | `contracts-discovery` |
| **Quality Decider** | `"quality"` | `contracts-quality` |
| **Media Info** | `"mediainfo"` | `contracts-mediainfo` |
| **Resolver** | `"resolver"` | `contracts-resolver` |
| **Notification** | `"notification"` | `contracts-notification` |
| **Import List** | `"importlist"` | `contracts-importlist` |
| **Tag Provider** | `"tag"` | `contracts-tag` |
| **File Watcher** | `"filewatcher"` | `contracts-filewatcher` |

### Storage

Storage providers are modules too — they implement storage backends the platform can use.

| Module Type | Role | Contract |
|-------------|------|----------|
| **Storage Provider** | `"storage"` | `StorageProvider` — basic blob storage |
| **Streamable** | (capability) | `Streamable` — range-request streaming |
| **Seekable** | (capability) | `Seekable` — random access within files |
| **Watchable** | (capability) | `Watchable` — filesystem event notifications |
| **Atomic Movable** | (capability) | `AtomicMovable` — atomic file moves |
| **Hardlinkable** | (capability) | `Hardlinkable` — hardlink support |
| **Tiered** | (capability) | `TieredProvider` — hot/warm/cold storage tiering |

### Infrastructure Services (Discovered)

These are runtime services modules discover and use:

| Service | Capability | Contract |
|---------|-----------|----------|
| **Secrets** | `"secrets"` | `SecretsProvider` |
| **Database** | `"database"` | `DatabaseProvider` |
| **Cache** | `"cache"` | `CacheProvider` |
| **Cache Layer** | `"cache.local"` | `CacheLayer` |
| **Metrics** | `"metrics"` | `MetricsProvider` |
| **Tracing** | `"tracing"` | `TracingProvider` |
| **Circuit Breaker** | `"circuitbreaker"` | `CircuitBreaker` |
| **Config Watcher** | `"config.watcher"` | `ConfigWatcher` |
| **Dead Letter** | `"deadletter"` | `DeadLetterProvider` |
| **Identity** | `"identity"` | `IdentityProvider` |
| **Logging** | `"logging"` | `StructuredLogger` |
| **Retry** | `"retry"` | `RetryProvider` |
| **Idempotency** | `"idempotency"` | `IdempotencyProvider` |
| **Feature Flags** | `"feature.flags"` | `FeatureFlagProvider` |
| **Serialization** | `"serialization"` | `SerializationProvider` |
| **Encryption** | `"encryption"` | `EncryptionProvider` |
| **Distributed Lock** | `"distributed.lock"` | `DistributedLockProvider` |
| **Data Redaction** | `"data.redaction"` | `DataRedactionProvider` |
| **Event Store** | `"event.store"` | `EventStore` |

### UI & API

| Module Type | Role | What It Does |
|-------------|------|-------------|
| **UI Module** | `"ui"` | Register HTTP handlers for a user interface |
| **API Module** | `"api"` | Register HTTP handlers for a REST API |

---

## How Auto-Detection Works

Some modules don't need to be discovered by capability string — the platform picks them up automatically. When core starts, it checks every registered module for these interfaces:

```go
for _, mod := range modules {
    if c, ok := mod.(contracts.Cluster); ok           { cluster = c }
    if w, ok := mod.(contracts.WorkerPool); ok         { workerPool = w }
    if a, ok := mod.(contracts.AuditLogger); ok        { audit = a }
    if r, ok := mod.(contracts.RateLimiterProvider); ok { rateLimiter = r }
    if az, ok := mod.(contracts.Authorizer); ok         { authorizer = az }
    if cp, ok := mod.(contracts.CallPolicyProvider); ok { callPolicy = cp }
    if hm, ok := mod.(contracts.HealthMonitor); ok      { healthMonitor = hm }
}
```

If none is found, that service is simply unavailable. The platform works without them.

---

## Late Binding with InfrastructureAware

Some modules need cluster, worker pool, or audit services — but those services are discovered *after* the module registers. The `InfrastructureAware` interface handles this:

```go
type InfrastructureAware interface {
    SetInfrastructure(cluster Cluster, workerPool WorkerPool, audit AuditLogger)
}
```

If a module implements this, core calls `SetInfrastructure` after discovering those services, giving the module the real implementations.

---

## Next Steps

- [Contracts Reference](Contracts) — every interface in detail
- [Writing Modules](Writing-Modules) — build your own module
- [Event System](Event-System) — how modules communicate
