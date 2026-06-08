# Roadmap

**What's built, what's in progress, and where MuxCore is going.**

> Tracked in [GitHub Project: MuxCore Roadmap](https://github.com/orgs/Muxcore-Media/projects/1)

---

## MVP (Current)

**Status:** Deployed and operational.

### Core Platform
- [x] Module system — lifecycle, registry, auto-registration
- [x] Event bus — in-memory pub/sub (NATS available as module)
- [x] REST API gateway with health endpoint
- [x] Admin UI shell (HTMX + Go templates + Tailwind)
- [x] gRPC mesh — inter-module communication with TLS
- [x] Storage orchestrator — capability-based provider routing
- [x] Auto-join cluster membership with join token auth

### Infrastructure Contracts
- [x] AuthProvider + Authorizer — pluggable authentication and RBAC
- [x] SecretsProvider — API keys and passwords
- [x] DatabaseProvider — persistent storage (SQLite, Postgres)
- [x] CacheProvider + CacheLayer — ephemeral state, locks, pub/sub
- [x] RateLimiterProvider — API request throttling
- [x] HealthMonitor — periodic module health checks
- [x] AuditLogger — security-relevant action recording
- [x] WorkerPool — distributed task scheduling
- [x] Cluster — node membership, leader election
- [x] Scheduler — cron-style task scheduling
- [x] BackupProvider — backup and restore
- [x] SettingsProvider — module configuration UI
- [x] MetricsProvider — counters, gauges, histograms
- [x] TracingProvider — distributed request tracing
- [x] CircuitBreaker — fail-fast inter-module protection
- [x] ConfigWatcher — runtime service change notifications
- [x] DeadLetterProvider — failed event storage and replay
- [x] CallPolicyProvider — inter-module access control
- [x] IdentityProvider — caller identity extraction
- [x] StructuredLogger — structured leveled logging
- [x] RetryProvider — retry with backoff and jitter
- [x] IdempotencyProvider — duplicate request prevention
- [x] FeatureFlagProvider — gradual rollouts and kill switches
- [x] SerializationProvider — content-type negotiation
- [x] EncryptionProvider — envelope encryption with key rotation
- [x] DistributedLockProvider — cross-machine coordination
- [x] DataRedactionProvider — PII stripping before logging
- [x] EventStore — durable append-only event log

### SDK
- [x] Go mock package — in-memory bus, mock registry for testing
- [x] Module metadata format (`muxcore.json`)
- [x] Marketplace catalog format (`catalog.json`)

### Domain Contracts
- [x] contracts-downloader
- [x] contracts-playback
- [x] contracts-media
- [x] contracts-indexer
- [x] contracts-transcoder
- [x] contracts-workflow
- [x] contracts-metadata
- [x] contracts-artwork
- [x] contracts-content
- [x] contracts-discovery
- [x] contracts-quality
- [x] contracts-mediainfo
- [x] contracts-resolver
- [x] contracts-notification
- [x] contracts-importlist
- [x] contracts-tag
- [x] contracts-filewatcher

---

## Phase 2: Distributed

**Status:** Infrastructure complete. Modules in development.

### Modules (Shipped)
- [x] Distributed worker pool (`worker-pool`)
- [x] Storage tiering engine (`storage-tiering`)
- [x] Audit logger module (`audit-logger`)
- [x] Prometheus metrics module (`prometheus-metrics`)
- [x] PostgreSQL database provider (`database-postgres`)
- [x] Redis cache provider (`cache-redis`)

- [x] WorkflowEngine — multi-step tapestry orchestration (contract defined, May 2026)
- [x] Gap remediation — Registry.StartupOrder/DependencyGraph, WorkerPool.Reassign/IdempotencyKey, EventBus.SubscribeModule/UnsubscribeAll

### Modules (In Development)
- [ ] Native torrent engine (built-in, no qBittorrent dependency)
- [ ] SABnzbd downloader
- [ ] Debrid downloader (Real-Debrid, AllDebrid)
- [ ] TV Manager (Sonarr replacement)
- [ ] Music Manager (Lidarr replacement)
- [ ] Subtitle/Lyrics provider (Bazarr replacement)
- [ ] FFmpeg transcoder with GPU support
- [ ] OIDC/SSO auth provider
- [ ] S3/MinIO storage provider

---

## Phase 3: Platform

**Goal:** K8s-native, multi-tenant, language-agnostic modules.

- [ ] Kubernetes operator
- [ ] Helm chart
- [ ] Multi-tenant support
- [ ] Language-agnostic module SDK (Python, TypeScript, Rust)
- [x] Contract reconciliation engine (contracts-reconciler)
- [ ] Module marketplace with runtime install
- [ ] Module sandboxing (gVisor/Firecracker isolation)

### Modules (Planned)
- [ ] Book Manager (Readarr replacement)
- [ ] Manga/Comic Manager
- [ ] Audiobook Manager
- [ ] Content tagging and classification
- [ ] Intro/outro detection
- [ ] Storage overlay: encryption, compression, dedup
- [ ] Ceph/Rook storage provider

---

## Long-Term Vision

### Features Undifferentiated in the Current Market

| Feature | Why It Matters |
|---------|---------------|
| **Distributed transcoding pool** | GPU workers anywhere on the network — use that old gaming PC |
| **Intelligent orchestration** | Move work to idle GPUs, auto-balance storage, predictive pre-transcoding |
| **Unified media graph** | Single system across movies, TV, books, manga, music, audiobooks, podcasts |
| **Multi-tenant** | Almost nonexistent in homelab media — share one instance with friends |
| **Cross-media awareness** | Request an anime → discovers manga + light novel adaptations |
| **Storage abstraction** | Local, S3, Ceph, Glacier — transparent to the user |

### Positioning

> **"Distributed event-driven media orchestration platform"**
>
> Not "replacement for Sonarr."

MuxCore is not just a better *arr. It's a fundamentally different architecture — a fabric where every capability is a pluggable thread and the loom never changes.

---

## Next Steps

- [Core Concepts](Core-Concepts) — understand the architecture behind the roadmap
- [Getting Started](Getting-Started) — try it yourself
